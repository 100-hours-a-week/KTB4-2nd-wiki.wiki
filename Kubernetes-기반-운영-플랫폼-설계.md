> 선행 설계: [V1 초기 배포 아키텍처](./v1-initial-deployment-architecture.md) <br>
> 선행 설계: [V1 CI 파이프라인 설계](./v1-ci-pipeline-design.md) <br>
> 선행 설계: [V1 CD 파이프라인 설계](./v1-cd-pipeline-design.md) <br>
> 선행 설계: [V2 컨테이너 기반 서비스 확장 설계](./v2-container-scaling-architecture.md)

## 목차

1. [V3의 서비스 규모와 조직](#1-v3의-서비스-규모와-조직)
2. [V3에서 달라지는 처리 구조](#2-v3에서-달라지는-처리-구조)
3. [도메인과 배포 경계](#3-도메인과-배포-경계)
4. [Kubernetes 도입 판단](#4-kubernetes-도입-판단)
5. [Kubernetes 클러스터 선택](#5-kubernetes-클러스터-선택)
6. [노드와 가용 영역 배치](#6-노드와-가용-영역-배치)
7. [애플리케이션 실행 구성](#7-애플리케이션-실행-구성)
8. [Pod 자원 할당과 배치](#8-pod-자원-할당과-배치)
9. [Pod 기동과 장애 판정](#9-pod-기동과-장애-판정)
10. [서비스 연결과 외부 진입](#10-서비스-연결과-외부-진입)
11. [Pod와 Node 자동 확장](#11-pod와-node-자동-확장)
12. [GPU 임베딩 Worker 운영](#12-gpu-임베딩-worker-운영)
13. [영속 볼륨 공통 구성](#13-영속-볼륨-공통-구성)
14. [Kafka 운영](#14-kafka-운영)
15. [MySQL 운영](#15-mysql-운영)

## 1. V3의 서비스 규모와 조직

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다.**

V2의 MAU 1만 명에서, [같은 사용자 범위](./v2-container-scaling-architecture.md#12-v2의-현재-규모)의 약 4명 중 1명이 매달 이용하는 규모를 가정했습니다.

V3에서는 공유 링크로 참여한 사용자가 같은 여행과 스토리를 함께 수정하는 기능도 추가됩니다.

### 1.1 처리 규모

| 구분 | MAU 300만 명 기준 |
| --- | ---: |
| 피크 Backend API 요청 | 약 700 RPS |
| 피크 사진 유입 | 약 1,500~2,000장/초 |
| 월 신규 사진 | 약 2.2억~2.9억 장 |
| 월 신규 S3 원본 | 약 1.8~2.4PB |

여행 빈도와 피크 집중률을 적용한 추정치를 반올림했습니다. API 요청은 V2 호출 기준이며, 공동 수정 등 V3 추가 요청은 제외했습니다. [계산 가정과 원값](./v3-design-calculation-notes.md#1-부하-산정)

### 1.2 서비스 소유와 변경 주기

변경 주기가 다른 서비스 담당 다섯 팀과 플랫폼 팀을 두었습니다. 각 팀은 별도 Repository에서 배포합니다.

| 소유 팀 | 주요 변경 | 배포와 관리 경계 |
| --- | --- | --- |
| Frontend | 화면과 공유 흐름 개선 | Backend와 별도 배포 |
| 회원/인증 | 인증 정책과 OAuth | 인증 API만 교체 |
| 여행/공동 작업 | 앨범과 공동 수정 | API와 Socket 연결 수명 분리 |
| 사진/업로드 | 포맷과 변환 성능 | API와 변환 Worker 개별 교체 |
| AI | 코드와 모델의 다른 변경 주기 | HTTP/작업 조정/GPU 개별 교체 |
| 플랫폼 | 공통 기반 점검과 Upgrade | Ingress, MNG/NodePool과 Kafka 관리 |

팀 간 배포와 자원 사용의 영향을 줄이려고, 변경 권한과 CPU/Memory 할당량을 나눴습니다.

## 2. V3에서 달라지는 처리 구조

V2에서 외부 처리 환경으로 다뤘던 AI를 AWS와 RunPod VLM으로 나눴습니다. 사진 변환은 Backend API에서 분리해 Worker로 실행합니다.

![여담 V3 서비스와 작업 처리 흐름](https://github.com/user-attachments/assets/6380a6b8-68c7-4e6a-a25b-e47591419631)

그림의 AI API는 HTTP FastAPI와 AI 작업 조정 Worker를 묶어 표현합니다.

### 2.1 업로드에서 결과 반영까지

1. **업로드와 접수**  
   브라우저는 원본을 S3에 직접 업로드합니다. Backend는 작업 기록과 Outbox를 MySQL의 한 트랜잭션으로 저장한 뒤 접수에 응답합니다. 변환과 AI 완료는 기다리지 않습니다.

2. **작업 전달**  
   변환이 필요하면 SQS의 작업을 사진 변환 Worker가 처리한 뒤 Kafka로 전달합니다. 변환이 필요하지 않으면 Backend가 Kafka로 바로 전달합니다.

3. **AI 처리와 결과 반영**  
   AI 작업 조정 Worker가 Kafka 요청을 사진/스토리 ZSET에 등록합니다. GPU Worker는 사진 작업을 선점해 처리하고, 조정 Worker는 스토리를 선점해 RunPod VLM을 호출합니다. 여행 전체 결과는 조정 Worker가 취합해 Kafka로 발행하고, Backend 결과 반영 Worker가 MySQL에 저장합니다.

Kafka에는 여행 생성/수정/스토리 생성의 요청과 완료 Topic 세 쌍을 둡니다. 여행 생성은 **사진 10장당 요청 한 건, 여행 전체 처리 후 완료 결과 한 건**으로 전달합니다.

### 2.2 검색, 진행률과 변경 알림

- **검색:** Backend가 HTTP FastAPI 호출
- **진행률:** Backend가 HTTP FastAPI에 GET 폴링하고, FastAPI가 AI Redis의 상태 조회
- **공동 수정 알림:** WebSocket 서버가 같은 여행의 참여자에게 변경 전달

## 3. 도메인과 배포 경계

### 3.1 서비스를 나누는 기준

사진 유입에 따른 확장과 여행 데이터의 정합성을 기준으로 경계를 정했습니다.

| 영역 | 서비스 | 경계를 정한 기준 |
| --- | --- | --- |
| Backend | 회원/인증 | 인증 정책과 OAuth의 독립 변경 |
| Backend | 여행/공동 작업 | 한 여행의 변경 순서와 정합성 |
| Backend | 사진/업로드 | 사진 유입에 따른 독립 확장 |
| AI | AI 처리 | 연산 상태와 최종 여행 데이터의 구분 |

- 업로드 세션/완료 기록/사진 메타데이터는 사진 서비스에 모았습니다. 여행 조회와 별도로 사진 유입에 맞춰 확장합니다.

- 앨범/스토리 수정, 참여자 권한과 AI 결과 반영은 **여행 서비스에 모았습니다.** 한 여행의 변경 순서와 정합성을 서비스 안에서 관리합니다.

- AI는 처리 상태와 검색 색인을 관리하고, 최종 여행 데이터는 여행 서비스가 소유합니다.

### 3.2 독립 배포 단위

도메인 안에서도 확장 기준과 교체 시점이 달라, **애플리케이션 배포 단위를 10개로 나눴습니다.**

| 서비스 | 독립 배포 대상 |
| --- | --- |
| Frontend | Frontend(Next.js) |
| 회원/인증 | 인증 API |
| 여행/공동 작업 | 여행 API<br>Backend 결과 반영 Worker<br>WebSocket 서버 |
| 사진/업로드 | 사진 API<br>사진 변환 Worker |
| AI | HTTP FastAPI<br>AI 작업 조정 Worker<br>임베딩 GPU Worker |

- **API/Worker:** API와 분리해 Worker 적체와 작업 종료에 맞춰 증설/교체합니다.
- **여행 API/WebSocket:** API 배포와 연결 수명을 분리하고, 연결 수에 맞춰 증설합니다.
- **AI:** HTTP 증설이 Kafka 소비자 구성을 바꾸지 않게 작업 조정을 분리했습니다. GPU는 모델 교체 주기로 배포합니다.

MySQL/Redis/Qdrant/Kafka는 이 10개에 포함하지 않고, 애플리케이션과 별도로 교체합니다.

## 4. Kubernetes 도입 판단

V3에서는 하나의 팀도 배포와 확장 주기가 다른 여러 서비스를 관리합니다. 개별 서비스뿐 아니라 팀 전체의 변경 권한과 자원 상한이 필요합니다.

### 4.1 ECS 유지와 Kubernetes 전환

팀별 권한/자원 예산, 역할별 확장과 Kafka 설정 관리를 기준으로 기존 ECS와 비교했습니다.

| 운영 요구 | ECS | Kubernetes |
| --- | --- | --- |
| 팀별 권한과 자원 할당량 | [IAM](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security_iam_service-with-iam.html), Service 상한과 팀 총량 검증 | Namespace/RBAC, [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| 요청/연결 수와 Queue 기반 확장[^scaling-metrics] | [CloudWatch와 Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) | HPA/KEDA |
| CPU/GPU 용량 분리 | Fargate와 [GPU용 ECS on EC2](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html) | 전용 Node와 배치 정책 |
| Kafka 설정 관리 | MSK/EC2, Topic/계정 관리 자동화 | [Strimzi 선언 리소스](https://strimzi.io/docs/operators/latest/full/overview) |

### 4.2 선택과 운영 부담: Kubernetes

**팀별로 독립 배포하는 10개 실행 단위에 권한과 자원 예산, 변경 절차를 공통으로 적용하려고 Kubernetes를 선택했습니다.**

- **팀별 운영 경계:** Namespace/RBAC로 변경 범위를 나누고, ResourceQuota로 예약 자원 총량을 생성 시점에 검사합니다. ECS의 서비스별 상한에 별도 팀 총량 검증을 추가하는 대신 Cluster에서 제한합니다.

- **공통 변경 절차:** 확장 정책은 HPA/KEDA, Kafka Topic/계정은 Strimzi 리소스로 선언해 서비스와 같은 변경 절차로 관리합니다.

정책과 변경 절차를 통일하는 대신, Control Plane/공통 Node의 상시 비용과 확장 도구/Operator 유지보수를 감수했습니다.

[^scaling-metrics]: ZSET 길이와 Socket 연결 수는 ECS/Kubernetes 모두 별도로 수집하므로, 도입 판단에서는 확장 정책의 관리 방식을 비교했습니다.

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

V3에서는 AZ 장애 중에도 Pod 재배치와 증설을 진행할 제어부가 필요합니다. kubeadm으로 직접 다중화하는 방식과 EKS를 비교했습니다.

| 기준 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| AZ 장애 대응 | etcd 3대/3 AZ와 API 접속 경로 구성 | [AWS가 세 AZ에 제어부 분산](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html) |
| 유지/복구 | 인증서, etcd Backup/복원과 패치 | AWS가 제어부 유지/복구 |
| 제어부 비용 | EC2 3대/EBS/API 진입 경로 | [표준 지원 월 약 $73](https://aws.amazon.com/eks/pricing/) |

**EKS를 선택했습니다.** MySQL 승격과 Kafka/Worker 복구는 서비스의 정합성과 재처리 조건에 맞춰 직접 통제합니다.

반면 API Server/etcd는 별도 변경 요구가 없습니다. 제어부 유지와 복구는 AWS에 맡겨, 플랫폼 팀이 데이터 정합성과 미완료 작업의 복구에 집중하도록 했습니다.

비용 비교는 Control Plane만을 대상으로 했고, Node/EBS/Load Balancer는 별도로 산정합니다.

### 5.2 고정 기반은 MNG, 자동 확장은 Karpenter

**고정 용량은 MNG, 부하에 따라 바뀌는 용량은 Karpenter로 관리합니다.**

| 영역 | 선택 | 선택 근거 |
| --- | --- | --- |
| Karpenter/DNS/Operator | [MNG](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | 동적 Node 증감과 무관한 상시 용량 확보 |
| Kafka/MySQL/Redis/Qdrant | MNG | 복제 멤버 수와 PVC의 AZ에 맞춘 용량 확보 |
| 요청 서버/CPU Worker/GPU Worker | [Karpenter](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html) | 서로 다른 자원 요구와 부하 변화에 대응 |

저장소는 요청량/CPU가 줄어도 필요한 복제 멤버 수가 줄지 않아, **Target Tracking/Step Scaling은 제외했습니다.** Node 교체는 저장소별 복제/승격 절차에 맞춰 진행합니다. [ASG 확장 정책](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)

요청 서버와 Worker는 필요한 CPU/Memory/GPU가 서로 달라, **Pod 자원량에 맞춰 서버 종류/크기까지 선택하는 Karpenter를 사용합니다.** 미리 구성한 그룹의 대수를 조절하는 Cluster Autoscaler보다 이 방식이 적합하다고 판단했습니다.

- **[Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)는 선택하지 않았습니다.** GPU/EBS/DaemonSet에 EC2가 필요해, 두 실행 기반을 관리하기보다 EC2로 통일했습니다.
- **[Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)는 제외했습니다.** 추가 관리 요금과 최대 21일 수명에 따른 자동 교체를 피하고, 복제/작업 상태에 맞춰 교체 시점을 직접 정했습니다.

MNG/Karpenter의 추가 관리 요금은 없지만, AMI 검증과 확장/교체 정책은 직접 관리합니다. [EKS 요금](https://aws.amazon.com/eks/pricing/)

## 6. 노드와 가용 영역 배치

**MNG와 Karpenter NodePool을 역할별로 나누고, 각 역할의 복제 구성에 맞춰 AZ를 배정했습니다.**

### 6.1 역할별 Node 관리

서비스별 전용 Node의 유휴 용량을 줄이려고 **같은 역할은 Node를 공유합니다.** 요청/연산/저장소는 자원 경쟁과 교체 영향이 달라 분리했습니다.

| 역할 | 관리 방식 | 실행 대상 | 분리 이유 |
| --- | --- | --- | --- |
| `system` | MNG | DNS/Controller/Operator, Karpenter, A/B Sentinel | 작업 적체 중에도 제어 기능 유지 |
| `kafka` | MNG | Broker/KRaft Controller, C Sentinel | 복제 상태에 맞춘 순차 교체 |
| `mysql` | MNG | MySQL Primary/Replica | DB Memory와 디스크 I/O 격리 |
| `data` | MNG | App/AI Redis, Qdrant | 요청 서버 증감과 저장소 재시작 분리 |
| `api` | Karpenter NodePool | Frontend/API/WebSocket | 요청과 연결 수에 따른 용량 확보 |
| `worker` | Karpenter NodePool | 사진 변환/결과 반영/AI 작업 조정 | 적체에 따른 CPU 용량 확보 |
| `gpu` | Karpenter NodePool | 임베딩 GPU Worker | GPU 전용 자원, 최대 두 대 |

저장소별 Pod/PVC는 분리하며, `api`와 `worker`는 서로의 Node를 사용하지 않습니다.

### 6.2 역할별 AZ 배치

**요청 서버와 CPU Worker는 A/B, Kafka와 Sentinel은 A/B/C로 나눴습니다.** MySQL과 App Redis도 한 AZ에서 두 멤버를 함께 잃지 않도록 A/B에 분산했습니다.

| 배치 역할 | AZ A | AZ B | AZ C |
| --- | --- | --- | --- |
| `system` | 공통 기능 / Sentinel | 공통 기능 / Sentinel | — |
| `api` | 요청 Pod | 요청 Pod | — |
| `worker` | CPU Worker | CPU Worker | — |
| `mysql` | MySQL 멤버 1개 | MySQL 멤버 1개 | — |
| `data` | App Redis 멤버 1개 | App Redis 멤버 1개 | — |
| `kafka` | Broker/Controller | Broker/Controller | Broker/Controller<br>Sentinel |
| `gpu` | GPU 배치 후보 | GPU 배치 후보 | — |

AI Redis와 Qdrant는 A/B 중 한 `data` Node에 각각 단일 Pod로 배치합니다. `data`/`mysql`/`kafka` MNG는 AZ별로 나눠, 기존 EBS를 재연결할 같은 AZ의 용량을 유지합니다.

- **요청 서버/CPU Worker:** A/B에 한 Pod씩 두어, 한 AZ 장애에도 나머지 Pod로 처리합니다.
- **Kafka:** 세 AZ에 한 대씩 배치해, 정상 복제 중 한 AZ를 잃어도 Controller 과반수와 최소 ISR 2를 유지합니다.
- **GPU:** A/B를 허용한 한 NodePool에서 평시 한 대, 증설 시 A/B에 한 대씩 배치합니다. 예비 Node 비용을 줄이는 대신, 장애 후 Node/모델 준비만큼 지연을 허용했습니다.

### 6.3 AZ 장애 시 유지 범위와 용량 한계

**장애 대비 예비 Node의 상시 비용을 줄이는 대신, AZ 장애 중 요청 지연과 작업 적체를 감수했습니다.**

| 경로 | 배치에 따른 유지 범위와 한계 |
| --- | --- |
| Frontend/API/WebSocket | 정상 AZ의 Pod로 처리, 요청 재시도와 Socket 재연결 허용 |
| MySQL/App Redis 의존 요청 | 다른 AZ에 멤버가 있어도 전환 중 조회/인증/접수 일시 중단 |
| CPU Worker | 정상 AZ에서 소비, 처리 용량 감소에 따른 완료 지연 |
| GPU가 실행 중인 AZ 장애 | 정상 AZ의 Node와 모델 준비 시간만큼 임베딩 지연 |
| 단일 Pod인 AI Redis/Qdrant | 해당 AZ 장애 시 AI 처리/진행률 또는 검색/스토리 중단 허용 |

정상 AZ의 기존 Pod로 처리를 이어가며, 요청/Worker의 추가 용량은 Karpenter로 확보합니다. MNG는 설정한 AZ와 대수를 유지하고, 저장소의 역할 전환/복원은 개별 절차로 진행합니다.

## 7. 애플리케이션 실행 구성

### 7.1 Namespace 구성

| Namespace | 실행 대상 | 구분 근거 |
| --- | --- | --- |
| `frontend` | Frontend | 화면/SSR 설정을 Backend와 분리 |
| `auth` | 회원/인증 API | 인증 정책/OAuth의 변경 권한 분리 |
| `trip` | 여행 API, 결과 반영 Worker, WebSocket | 여행 데이터 변경과 알림 설정을 함께 관리 |
| `photo` | 사진 API, 사진 변환 Worker | 업로드/변환 설정을 함께 관리 |
| `ai` | HTTP FastAPI, AI 작업 조정 Worker, 임베딩 GPU Worker | 검색/추론 파이프라인 설정을 함께 관리 |

실행 역할마다 Namespace를 나누면 같은 서비스의 변경 권한을 여러 곳에 관리해야 합니다. **배포는 개별적으로 하되, Namespace는 권한을 함께 관리하는 서비스 단위로 묶었습니다.**

<details>
<summary>LimitRange 초기값과 자원 제한</summary>

기본값은 [배포 단위별 초기 자원값](#81-애플리케이션-cpumemory-설정)에서 가져왔고, Memory 상한은 소속 컨테이너의 가장 큰 limit에 맞췄습니다. request 대비 1.5배는 50% 여유를 둔 초기 가정이며, 실측값은 아닙니다.

| Namespace | 기본 CPU/Memory request | 기본 Memory limit | 컨테이너 Memory 상한 |
| --- | --- | --- | --- |
| `frontend` | 500m / 1Gi | 1536Mi | 1536Mi |
| `auth` | 250m / 512Mi | 768Mi | 768Mi |
| `trip` | 250m / 512Mi | 768Mi | 1536Mi |
| `photo` | 500m / 1Gi | 1536Mi | 3Gi |
| `ai` | 500m / 1Gi | 1536Mi | 12Gi |

| 추가 제한 | 설정값 |
| --- | --- |
| Memory limit/request 비율 | `maxLimitRequestRatio: 1.5` |
| CPU limit | LimitRange 기본값/최대값과 Quota 미지정 |
| GPU Quota | `ai`의 `requests.nvidia.com/gpu: 2`, 교체용 Deployment 포함 |

[초기값과 Quota 산정](./v3-design-calculation-notes.md#28-팀별-quota-산정과-limitrange)

</details>

### 7.2 Deployment와 실행 역할

**10개 배포 단위를 각각 Deployment로 실행합니다.**

- **요청 서버 6개:** HTTP 요청과 WebSocket 연결을 지속적으로 처리합니다.
- **CPU Worker 3개:** [작업별 Job](https://keda.sh/docs/latest/concepts/scaling-jobs/) 대신 상주 소비자로 실행해 수신/처리 루프를 유지합니다.
- **GPU Worker 1개:** 준비된 모델로 여러 Batch를 이어 처리해 모델 적재/워밍업 반복을 줄입니다.

Kafka는 고정된 Broker ID와 디스크를 유지해야 하므로 Strimzi의 `KafkaNodePool`로, MySQL/Redis/Qdrant는 저장소별 StatefulSet으로 관리합니다.

Pod는 서비스/실행 역할 Label로 구분합니다. **버전/Commit SHA는 Selector에서 제외해 교체 중 이전/신규 Pod를 같은 Service로 연결합니다.** 배포 식별 정보로는 보존합니다.

<details>
<summary>서비스/실행 역할 Label과 Selector</summary>

`app.kubernetes.io/name`은 `frontend`/`auth`/`trip`/`photo`/`ai`, `app.kubernetes.io/component`는 실행 역할로 지정합니다. `trip-api`는 `trip + api`, 결과 반영 Worker는 `trip + result-worker`로 구분해 요청 대상이 섞이지 않게 했습니다.

</details>

### 7.3 실행 설정과 비밀값 전달

다른 서비스나 처리 중인 Worker의 설정이 함께 바뀌지 않도록, **배포 단위별 ConfigMap을 환경변수로 전달해 기동 시 읽습니다.**

**비밀값 원본은 Secrets Manager에 두고, [ESO](https://external-secrets.io/latest/provider/aws-secrets-manager/)로 Namespace별 Secret을 생성/갱신합니다.**

| 위치/주체 | 보호와 전달 방식 |
| --- | --- |
| Secrets Manager | 원본을 [AWS KMS로 암호화해 저장](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html) |
| ESO | 허용된 원본을 읽어 Kubernetes Secret에 동기화 |
| EKS | 생성된 Secret은 etcd에 저장, [Kubernetes 1.28 이상 기본 봉투 암호화](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html) 적용 |

Git에는 비밀값 대신 ExternalSecret 참조만 보관합니다. **Base64는 표현 방식이므로 저장 암호화와 [Secret 조회/주입 권한 제한](#191-팀-배포-권한)을 함께 적용합니다.**

<details>
<summary>배포 단위별 ConfigMap 설정 범위</summary>

| 배포 단위 | 비밀이 아닌 실행 설정 |
| --- | --- |
| Frontend | SSR용 Backend Service 주소, 서버 요청 제한 시간 |
| 회원/인증 API | MySQL/Sentinel 주소, OAuth Callback URL, 연결 풀/호출 제한 |
| 여행 API | MySQL/Sentinel/HTTP FastAPI 주소, 연결 풀/요청 제한 |
| 사진 API | S3 Bucket/Region, Presigned URL 유효시간, MySQL/Sentinel 주소, 변환 SQS 주소 |
| WebSocket | Sentinel 주소/감시 이름, 허용 Origin, Ping/연결 관리 |
| Backend 결과 반영 Worker | Kafka 주소, 완료 Topic/소비 그룹, MySQL/Sentinel 주소, 처리 제한 |
| 사진 변환 Worker | SQS 주소, S3 Bucket, Kafka 주소/발행 Topic, 변환 설정/동시 처리 수 |
| HTTP FastAPI | AI Redis/Qdrant 주소, 검색/진행률 호출 제한, 동시 처리 수 |
| AI 작업 조정 Worker | Kafka Topic/소비 그룹, AI Redis/Qdrant/RunPod 주소, Lease/호출 제한 |
| 임베딩 GPU Worker | AI Redis/S3/Qdrant 접속 정보, 모델 버전/참조 위치, 처리 제한 |

- **Frontend:** 표는 SSR 런타임 설정입니다. 빌드 시 고정되는 `NEXT_PUBLIC_` 값은 Image를 다시 빌드해 변경합니다. [Next.js 환경변수](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser)
- **Secret:** DB 비밀번호, JWT 서명키, OAuth Client Secret, Kafka 인증 정보와 RunPod API Key는 표의 접속 주소와 분리합니다.

</details>

<details>
<summary>ConfigMap 변경, 적용 확인과 이전 버전 복원</summary>

1. **설정 생성:** 필수값/형식/범위를 검증한 새 버전의 ConfigMap을 만들고 `immutable: true`를 적용합니다. 복잡한 YAML/JSON이 필요한 경우 읽기 전용 파일로 전달하되 기동 시 읽는 정책은 유지합니다.
2. **참조 변경:** 해당 Deployment의 Pod Template이 새 ConfigMap을 참조하도록 변경하고, Image Digest와 설정 버전을 함께 기록합니다.
3. **교체와 검증:** 해당 역할의 [교체/종료 정책](#20-배포와-작업-재처리-안전한-종료)을 적용하고, Probe와 실제 접수/결과 반영을 확인합니다.
4. **실패 시 복원:** 호환되는 이전 ConfigMap 참조로 되돌립니다. 실행 중인 Pod나 복원 대상이 사용하는 ConfigMap은 보존합니다.

</details>

<details>
<summary>Secret 동기화와 애플리케이션 반영</summary>

**ESO는 `refreshPolicy: Periodic`과 0보다 큰 `refreshInterval`로 동기화합니다.** Secret 갱신과 실행 중 애플리케이션의 적용은 구분합니다. [ESO 갱신 정책](https://external-secrets.io/latest/api/externalsecret/#periodic)

| 반영 단계 | 적용 조건 |
| --- | --- |
| Secrets Manager → Kubernetes Secret | 설정한 주기에 따라 갱신, 즉시 반영은 아님 |
| Secret → 환경변수 | 실행 중 값은 바뀌지 않으므로 컨테이너 재시작 또는 Pod 교체 필요. [반영 조건](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#define-container-environment-variables-using-secret-data) |
| Secret → 파일 | 일반 Volume은 지연 후 갱신하며 앱의 재읽기 필요. `subPath` 마운트는 자동 갱신 제외. [반영 조건](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod) |

환경변수로 사용하는 Deployment는 **동기화 확인 → [역할별 정책으로 Pod 교체](#20-배포와-작업-재처리-안전한-종료) → 새 자격 증명의 연결 성공 확인 → 기존 값 폐기** 순서로 적용합니다. 파일로 사용하는 경우에는 앱이 새 값을 읽어 연결했는지 확인합니다.

</details>

### 7.4 작업 파일과 모델 전달

사진 변환/GPU Worker의 **임시 파일은 디스크 `emptyDir`에 둡니다.** S3 원본으로 재생성할 수 있어 PVC는 사용하지 않습니다. 디코딩용 Memory를 확보하려고 메모리 Volume도 제외했습니다.

모델은 **S3 고정 버전 → initContainer → 모델 전용 `emptyDir`**로 전달해 읽기 전용으로 사용합니다. 코드와 따로 교체하려고 Image에 넣지 않습니다.

모델 파일은 약 3.98GiB입니다. PVC 캐시 관리 대신 **새 Pod마다 다운로드하는 기동 지연을 감수했습니다.**

<details>
<summary>Volume별 파일 배치와 정리 기준</summary>

| 대상 | 파일 | 보존/정리 기준 |
| --- | --- | --- |
| 사진 변환 Worker | S3 입력 사본, 변환 중간 파일 | 작업 시도별 디렉터리, 처리 종료 후 정리 |
| 임베딩 GPU Worker의 작업 공간 | 사진 입력과 전처리 임시 파일 | 모델 공간과 분리, Batch 처리 종료 후 정리 |
| 임베딩 GPU Worker의 모델 공간 | 가중치/설정/토크나이저 | 같은 Pod에서 재사용, Pod 교체 때 다시 다운로드 |

사진 작업은 결과 저장이나 실패 처리를 마치고 실제 파일 사용이 끝난 뒤 정리합니다. 컨테이너 재시작 뒤에는 실행 중 작업이 사용하지 않는 이전 시도의 파일을 제거합니다. [emptyDir 수명](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir)

`emptyDir.sizeLimit`/`ephemeral-storage` requests/limits와 동시 처리 수로 디스크 사용량을 제한합니다. 작업 전 여유 공간을 확인하며, 모델 임시본/사진/로그/Image 공간을 합산합니다.

</details>

<details>
<summary>모델 버전 검증과 초기화 절차</summary>

모델은 `Qwen/Qwen3-VL-Embedding-2B`, 실행 정밀도는 `bfloat16`입니다. [GPU 서버에서 확인한 파일 크기](./v3-design-calculation-notes.md#65-임베딩-gpu-worker)를 디스크 산정에 사용했습니다.

1. **버전 지정:** ConfigMap에 고정된 모델 Revision과 S3 경로를 기록하고, 같은 버전의 가중치/설정/토크나이저를 묶어 보관합니다. 이전 배포로 복원할 모델도 유지합니다.
2. **다운로드와 검증:** initContainer가 임시 경로로 내려받아 파일 목록/체크섬을 확인한 뒤 같은 Volume의 사용 경로로 전환합니다. 실패한 파일을 완성본으로 사용하지 않고, 다운로드 재시도에도 상한을 둡니다.
3. **마운트:** 모델 경로는 읽기 전용으로 마운트하고 런타임 임시 파일은 작업 공간에 저장합니다.
4. **재시작과 실패:** 같은 Pod의 Worker 컨테이너 재시작은 검증된 파일을 재사용합니다. 새 Pod에서 S3 접근이나 파일 검증에 실패하면 Worker를 시작하지 않으며, 다운로드 복구 뒤 초기화를 재개합니다. [initContainer 실행 순서](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

모델 Revision 변경은 Qdrant Collection/벡터 호환성과 함께 검증합니다.

</details>

## 8. Pod 자원 할당과 배치

### 8.1 애플리케이션 CPU/Memory 설정

**Frontend/API/WebSocket과 CPU/GPU Worker의 10개 Deployment**에 적용한 설정입니다. 저장소와 공통 Controller의 자원 설정은 이 정책에 포함하지 않습니다.

**CPU request와 limit**

SSR/API와 사진 전처리의 순간 부하에 여유 CPU를 사용하려고, **CPU는 request만 지정했습니다.** Node에 CPU가 비어 있어도 처리 속도를 제한하는 limit은 두지 않았습니다. [CPU 제한 동작](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits)

**Memory request와 limit**

**Memory는 개별 컨테이너의 사용량을 제한하려고 limit을 뒀습니다.** JVM Heap 외 Native Memory, 이미지 디코딩과 모델 적재도 이 상한에 포함합니다.

모든 Pod의 최대 사용량만큼 Node를 확보하는 대신, **request를 limit보다 낮게 둔 초기값**으로 배치 용량을 계산했습니다.

그 대신 동시 Memory 피크에는 개별 limit 이내여도 Pod가 퇴출될 수 있습니다. QoS는 `Burstable`입니다. [퇴출 판정](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction), [QoS 조건](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)

<details>
<summary>Deployment별 requests와 Memory limit 초기값</summary>

각 Deployment의 `spec.template.spec.containers[].resources`에 지정합니다. Memory limit/request 비율 1.5는 역할별 피크나 동시 사용량에서 산출한 값이 아닌 초기 가정입니다.

| 배포 대상 | 평시 Pod 수 | CPU request | Memory request | Memory limit |
| --- | ---: | ---: | ---: | ---: |
| Frontend, 여행/사진 API, HTTP FastAPI | 각 2개 | 500m | 1Gi | 1536Mi |
| 인증 API, WebSocket | 각 2개 | 250m | 512Mi | 768Mi |
| 사진 변환 Worker | 2개 | 1000m | 2Gi | 3Gi |
| Backend 결과 반영, AI 작업 조정 Worker | 각 2개 | 500m | 1Gi | 1536Mi |
| 임베딩 GPU Worker | 1개, 최대 2개 | 2 vCPU | 8Gi | 12Gi |

컨테이너 limit에 따른 OOM과 Node 압박 퇴출을 구분하고, 같은 Node의 합산 피크로 request와 용량을 보정합니다. [초기값 산정](./v3-design-calculation-notes.md#21-평시-pod와-자원-요청량)

</details>

<details>
<summary>requests를 Node 수용량으로 계산하는 방법</summary>

Node 후보의 `Allocatable`에서 DaemonSet requests를 뺀 뒤, 역할/AZ 조건을 만족하는 Pod를 배치합니다. initContainer를 포함한 Pod 유효 requests를 사용합니다.

```text
Node별 Pod CPU/Memory requests 합
  ≤ Node Allocatable − 해당 Node의 DaemonSet requests
```

현재 초기값의 AZ별 합계는 요청 서버가 2.5 vCPU/5Gi, CPU Worker가 2 vCPU/4Gi입니다. 각각 `api`/`worker` 후보 Node의 수용량과 비교합니다.

요청 서비스의 Rolling 배포에는 새 Pod 한 개분을 추가합니다. 현재 초기값에서는 최대 0.5 vCPU/1Gi이며, 여러 서비스가 동시에 배포될 용량까지 확보한 값은 아닙니다. [Node 후보별 계산과 교체분](./v3-design-calculation-notes.md#22-산정-기준)

</details>

### 8.2 Pod별 Node 배치

**`nodeSelector`에 관리 주체와 역할 Label을 함께 지정해, 역할이 다른 Node에 배치되지 않도록 했습니다.**

| Pod | `capacity-owner` | `workload` |
| --- | --- | --- |
| 요청 서버 6개 | `karpenter` | `api` |
| CPU Worker 3개 | `karpenter` | `worker` |
| 임베딩 GPU Worker | `karpenter` | `gpu` |
| CoreDNS, Karpenter와 공통 Controller/Operator | `mng` | `system` |
| Kafka Broker/KRaft Controller | `mng` | `kafka` |
| MySQL Primary/Replica | `mng` | `mysql` |
| App Redis, AI Redis, Qdrant | `mng` | `data` |

GPU/Kafka/MySQL/`data`에는 전용 Taint도 적용해 일반 Pod의 진입을 막습니다. **Sentinel은 Node Affinity로 A/B의 `system` 또는 C의 `kafka`만 허용합니다.**

<details>
<summary>전용 Node의 Toleration과 공통 DaemonSet</summary>

GPU/Kafka/MySQL/Redis/Qdrant에는 배치 대상 Taint의 Toleration을 지정합니다. Sentinel은 Kafka Taint의 Toleration도 부여합니다.

VPC CNI/kube-proxy/EBS CSI의 Node 구성요소는 필요한 모든 Node에서, NVIDIA Device Plugin은 GPU Node에서 실행합니다. 각 DaemonSet에도 대상 Node의 Taint를 허용하는 Toleration을 지정합니다.

</details>

DNS와 Controller를 우선 실행하려고, **`PriorityClass`는 `system` > 요청 Pod > CPU Worker 순서**로 뒀습니다.

### 8.3 같은 서비스의 AZ 분산

같은 서비스의 Pod가 한 AZ에 몰려 함께 중단되지 않도록, **AZ 분산은 `ScheduleAnyway` 대신 `DoNotSchedule`로 적용했습니다.** 분산 조건을 만족할 자리가 없으면 새 Pod는 대기합니다.

요청/CPU Worker는 장애 후 정상 AZ의 증설을 우선해 `minDomains: 2`를 생략했습니다. [Pod 분산 규칙](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

<details>
<summary>AZ 분산 설정과 대상 Pod</summary>

| 설정 | 값 |
| --- | --- |
| `topologyKey` | `topology.kubernetes.io/zone` |
| `maxSkew` | `1` |
| `whenUnsatisfiable` | `DoNotSchedule` |

- **요청 Pod/CPU Worker:** 배포 단위별 Label로 선택하고 최소 두 개를 A/B에 분산
- **Kafka Broker:** Cluster의 Broker Label로 선택해 A/B/C에 한 개씩 배치. Rack 설정으로 데이터 복제본도 분산
- **MySQL/App Redis:** StatefulSet의 멤버 Label로 구분해 A/B에 한 개씩 배치
- **Sentinel:** AZ 기준 필수 Pod Anti-Affinity로 같은 AZ의 중복 배치 차단
- **GPU Worker:** Deployment 세대 Label로 선택. 평시 AZ는 고정하지 않고 두 개일 때 A/B에 분산

</details>

저장소 Pod는 기존 PVC의 AZ 조건도 만족하는 Node에 배치합니다. [영속 볼륨 공통 구성](#13-영속-볼륨-공통-구성)

## 9. Pod 기동과 장애 판정

**저장소 장애는 요청별 실패/소비 중단, 실행부 고장은 재시작으로 대응합니다.**

<details>
<summary>공통 Health 경로와 Probe 초기 시간</summary>

**기동 유예는 런타임/모델별로, 재시작 판정은 요청 제외보다 길게 잡았습니다.** 아래는 실측 전 초기값이며, Node 확보/Image Pull/모델 다운로드는 Startup 예산 밖입니다.

- **Frontend:** 실제 Next.js 프로세스의 `/healthz`를 세 Probe에 사용하고 인증/캐싱/Backend 호출을 제외합니다.
- **회원/여행 API:** Startup/Readiness는 `/readyz`, Liveness는 `/livez`를 사용합니다. Spring Readiness 그룹에는 `readinessState`만 포함합니다.
- **사진 API/WebSocket/HTTP FastAPI와 네 Worker:** `/startupz`, `/readyz`, `/livez`로 분리합니다. 요청 서버는 실제 서비스 포트, Worker는 Pod 내부 Health 포트를 사용하며 Probe용 Service/Ingress는 추가하지 않습니다.

| Startup 대상 | 주기 / 응답 제한 / 연속 실패 | 기동 상한 |
| --- | --- | ---: |
| Frontend | 2초 / 2초 / 30회 | 약 60초 |
| HTTP FastAPI | 5초 / 3초 / 12회 | 약 60초 |
| 회원/여행/사진 API, WebSocket<br>Backend 결과 반영/AI 작업 조정 Worker | 5초 / 3초 / 24회 | 약 120초 |
| 사진 변환 Worker | 5초 / 3초 / 36회 | 약 180초 |
| 임베딩 GPU Worker | 10초 / 5초 / 60회 | 약 600초 |

샘플 변환이 필요한 Worker는 180초, 모델 적재/워밍업이 필요한 GPU는 600초로 더 길게 뒀습니다. GPU의 전체 준비 시간은 **Node 확보 → Image Pull → initContainer 다운로드 → 모델 적재/워밍업**을 합산합니다.

| 공통 Probe | 주기 | 응답 제한 | 연속 실패 | 복귀 기준 |
| --- | ---: | ---: | ---: | --- |
| Readiness | 5초 | 2초 | 3회 | 2회 연속 성공 |
| Liveness | 10초 | 3초 | 6회 | 1회 성공 |

`initialDelaySeconds`는 0, Startup의 성공 기준은 1회입니다. [Probe 설정](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

Worker의 재시작 시간은 내부 정지 판정, Liveness 실패 누적과 종료 유예를 합산합니다. [작업별 시간 예산](./v3-design-calculation-notes.md#6-probe와-작업-제한-시간)

</details>

### 9.1 요청 서버의 Probe 구성

**Liveness는 HTTP 실행부를 검사하고, WebSocket은 알림 전송 실행부도 감시합니다.** MySQL/Redis 장애로 컨테이너 재시작과 초기화까지 반복하지 않도록 외부 호출은 제외했습니다.

**Readiness: 요청 대상에서 제외할 상태**

| 요청 서버 | Readiness 실패로 보는 상태 | 선택 이유 |
| --- | --- | --- |
| Frontend | Next.js Health 경로 응답 실패 | Backend 호출은 제외해 Frontend 자체의 요청 처리 여부로 판단 |
| 회원/여행 API | 로컬 요청 수신 중단 또는 종료 중 | 공유 MySQL/App Redis 장애는 다른 Pod에서도 같으므로 해당 요청에 오류 반환 |
| 사진 API | 요청 수신 불가 또는 URL 서명용 AWS 인증 정보 사용 불가 | S3 직접 업로드를 시작할 URL을 발급할 수 없음 |
| WebSocket | 세션 조회/구독/전송 불가 | 새 연결에 인증이나 변경 알림을 제공할 수 없음 |
| HTTP FastAPI | 로컬 초기화 미완료 또는 요청 수신 중단 | AI Redis/Qdrant 장애는 해당 조회만 실패시키고 가능한 기능은 유지 |

<details>
<summary>요청 서버 6개 배포 단위의 검사 조건</summary>

| 배포 단위 | Startup 성공 조건 | Readiness 성공 조건 |
| --- | --- | --- |
| Frontend | Next.js의 동적 Health 경로 응답 | 같은 요청 서버의 HTTP 응답 |
| 회원/인증 API | Spring, JWT 키와 OAuth 필수 설정 초기화 | 요청 수신 허용, 종료 중 아님 |
| 여행 API | Spring, Token 검증과 여행/Outbox 처리 구성 초기화 | 요청 수신 허용, 종료 중 아님 |
| 사진 API | 업로드 설정, Presigner와 완료/작업 기록 구성 초기화 | 요청 수신 가능, 유효한 AWS 인증 정보로 서명 가능 |
| WebSocket 서버 | Handler/인증/구독 관리/전송 실행부 초기화 | 세션 조회 가능, 필요한 채널의 구독 확인, 전송 실행부 정상 |
| HTTP FastAPI | 검색/진행률 경로와 Redis/Qdrant Client 초기화 | 로컬 초기화 완료, 요청 수신 허용 |

- **조회 실패 응답:** HTTP FastAPI는 검색과 진행률 조회를 분리해 실패시키며, 조회 실패를 빈 검색 결과나 진행률 0%/작업 없음으로 반환하지 않습니다.
- **사진 API:** 기존 인증 정보로도 서명할 수 없을 때 준비 실패로 전환합니다. S3 권한/업로드 성공은 별도로 검증합니다.
- **접수 기준:** 사진/여행의 작업 접수는 MySQL 작업 기록과 Outbox Commit으로 확정합니다. Kafka/SQS 전달 지연이나 후속 Worker 중단은 해당 API의 Probe 실패 조건에서 제외했습니다.

WebSocket 서버는 App Redis의 **구독 연결과 구독 확인 응답**을 감시합니다. PING은 10초 간격이며, 3초 내 무응답이 두 번 연속이면 준비 실패입니다.

</details>

### 9.2 Worker의 Probe 구성

**신규 수신/선점 중단은 Probe가 아닌 Worker가 직접 수행합니다.** Readiness 실패만으로 Queue 소비가 멈추지는 않기 때문입니다.

| Worker | 장애 상황 | Readiness | Worker의 대응 |
| --- | --- | --- | --- |
| Backend 결과 반영 | Kafka 소비/Commit 또는 MySQL 반영 불가 | 실패 | 신규 결과 반영 작업 중단 |
| 사진 변환 | SQS/S3/Kafka 접근 불가, 인증 정보/임시 공간 부족 | 실패 | SQS 신규 수신 중단 |
| AI 작업 조정 | 공통 Kafka/AI Redis 접근 불가 | 실패 | Kafka 신규 업무 처리와 신규 선점 중단 |
| AI 작업 조정 | Qdrant/RunPod 접근 불가 | 해당 장애는 실패 조건에서 제외 | 해당 후처리/스토리 호출만 중단 |
| 임베딩 GPU | AI Redis/S3/Qdrant 접근 불가 | 실패 | ZSET 신규 선점 중단 |

Qdrant/RunPod는 요청을 ZSET에 등록하는 단계의 의존성이 아니므로, 이 장애로 **AI 작업 조정 Worker의 Kafka 요청 접수까지 중단하지 않았습니다.**

GPU의 **Startup은 모델 적재와 워밍업 후 성공**하며, 정상 추론은 Liveness 실패 사유에서 제외했습니다. 외부 저장소 장애에는 재시작하지 않고, 복구 불가능한 CUDA 오류나 제한 시간과 정리 유예를 넘긴 실행부 정지는 Liveness 실패로 처리합니다.

<details>
<summary>CPU Worker 3개와 GPU Worker의 상세 검사 조건</summary>

**Health HTTP와 소비/처리 루프를 함께 감시합니다.** 단계 제한과 정리 유예를 넘긴 정지, 필수 실행부 종료는 Liveness 실패입니다. 빈 Queue/정상 작업/제한된 재연결 대기는 제외합니다.

신규 수신/선점을 멈춘 뒤에도 처리 중 작업은 완료를 확인하거나 정리 후 재처리합니다.

| 배포 단위 | Startup 성공 조건 | Readiness 실패 조건 |
| --- | --- | --- |
| Backend 결과 반영 Worker | 완료 메시지 처리기, DB 반영 구성과 소비/감시 루프 시작 | Kafka 소비/Commit 불가, MySQL 반영 불가, 종료 중 |
| 사진 변환 Worker | Codec 로딩, 내장 샘플 변환, 임시 경로와 수신/변환/감시 기능 준비 | 공통 SQS/S3/Kafka 접근 장애, 인증 정보/임시 공간 부족, 종료 중 |
| AI 작업 조정 Worker | Kafka 등록, 결과 취합, VLM 호출과 Lease 관리 루프 준비 | 공통 Kafka/AI Redis 장애, 종료 중 |

Kafka 소비 Worker의 Startup에는 첫 메시지 수신이나 파티션 할당을 요구하지 않습니다.

**GPU 모델 준비와 고장 판정**

| 판정 | GPU Worker에 적용한 조건 |
| --- | --- |
| Startup | CUDA 초기화, 고정 버전 모델 적재, 10장 Batch 워밍업의 GPU 연산 완료와 출력 개수/차원/유한값 확인 |
| Readiness | 모델 준비, AI Redis 선점/Lease 관리와 S3 접근 준비, Qdrant 연결/벡터 차원 일치, 종료 중 아님 |
| Liveness | 로컬 제어/추론 실행부 정상, 단계 제한과 정리 시간 이후에도 복귀하지 못하는 정지 없음 |

시험 추론 대신 Batch의 단계/시작 시각을 감시합니다. 제어/Health와 추론은 Pod 안에서 분리하며, 정상 처리로 슬롯이 차 있어도 Ready를 유지합니다.

- **처리 상한:** 10장 Batch 240초, GPU 추론 120초
- **Lease:** TTL 120초, 30초마다 갱신
- **정지 판정:** 단계 제한 후 20초 내 정리 실패 시 Liveness 실패. Timeout만으로 CUDA 취소를 확정하지 않음

모두 [실측 전 초기 예산](./v3-design-calculation-notes.md#65-임베딩-gpu-worker)입니다.

개별 입력 오류나 복구 가능한 GPU 메모리 부족은 작업별로 처리합니다. 같은 Node에서 CUDA 오류가 반복되면 GPU/드라이버 진단으로 전환합니다.

</details>

## 10. 서비스 연결과 외부 진입

**내부 호출은 Service, 공개 요청은 ALB, 원본 업로드는 S3로 연결합니다.**

### 10.1 Pod 네트워크와 CNI

**연결 방식: VPC IP 직접 연결**

원본은 S3로 직접 업로드하고, 사진 작업은 상주 Worker가 이어서 처리합니다. 별도 Pod 주소 공간보다 **여러 Node에 나뉜 API/Worker/저장소의 연결과 복제 경로를 단순하게 운영하는 쪽**을 우선했습니다.

| 연결 방식 | 확장 시 이점과 제약 | 여담에서의 판단 |
| --- | --- | --- |
| **VPC IP 직접 연결** | Pod별 VPC IP 확보 필요 | Node 간 터널 없이 요청/복제 경로 구성 |
| Overlay | Pod 주소를 VPC 주소 소비와 분리 | 복제 장애 조사에 터널/MTU 확인, 외부 진입 경로 추가 |

따라서 **VPC IP 직접 연결을 선택했습니다.** 대신 AZ별 주소 수요에 최대 Pod 수와 배포 교체분, 장애 재배치와 여유 IP를 포함합니다. Karpenter의 서버 후보도 CPU/Memory뿐 아니라 **ENI/IP 한도와 Pod 수용량**으로 제한합니다.

**정책 구현: VPC CNI + AWS NetworkPolicy**

통신 정책은 플랫폼이 중앙 관리하며, 필요한 제한은 Namespace/Pod Label과 Port 기준입니다. 직접 연결을 지원하는 네 구성은 정책 위임, 장애 추적과 IP 관리 범위로 비교했습니다.

| 구성 | 비교한 차이 | 여담에서의 판단 |
| --- | --- | --- |
| **VPC CNI + AWS NetworkPolicy** | EKS Add-on의 정책 집행과 로그 | 현재 허용 경로와 로그 기반 조사에 적합 |
| VPC CNI + Calico | Tier별 정책 위임 | 서비스 팀에 정책 작성 권한을 위임하지 않아 이점이 작음 |
| VPC CNI + Cilium chaining | Hubble 연결 흐름 관측 | 연결 차단 조사에 AWS 정책 로그를 활용해 추가 구성 제외 |
| Cilium ENI | IP/정책 관리 통합, chaining 제약 해소 | IP 관리까지 대체할 기능 요구가 없음 |

**Amazon VPC CNI와 AWS NetworkPolicy를 사용하고, Calico/Cilium은 추가하지 않았습니다.**

별도 Agent/Flow 관측 도구 대신 AWS 정책 로그의 IP와 Pod 정보를 대조해 차단을 조사합니다. 작업 지연은 작업 ID별 애플리케이션 로그로 추적합니다. [AWS 정책 로그](https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html#network-policy-logs)

**IP 할당: Secondary IP**

API/CPU Worker의 자원 요청량과 GPU/저장소의 낮은 Pod 밀도를 고려하면, Node당 IP 수용량을 늘릴 이점이 작다고 보았습니다.

**Prefix Delegation의 `/28` 묶음 대신, 개별 IP를 확보하는 Secondary IP를 선택했습니다.** [AWS IP 할당 방식 비교](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html)

<details>
<summary>검토한 여섯 구성의 역할 분담</summary>

| 구성 | Pod IP와 기본 연결 | 정책 집행 |
| --- | --- | --- |
| VPC CNI + AWS NetworkPolicy | AWS VPC CNI / VPC IP | AWS 정책 기능 |
| VPC CNI + Calico | AWS VPC CNI / VPC IP | Calico |
| VPC CNI + Cilium chaining | AWS VPC CNI / VPC IP | Cilium |
| Cilium ENI | Cilium / VPC IP | Cilium |
| Cilium Overlay | Cilium / 별도 Pod 대역과 터널 | Cilium |
| Calico VXLAN | Calico / 별도 Pod 대역과 터널 | Calico |

Calico 단독 구성은 [EKS 설치 가이드의 VXLAN 구성](https://docs.tigera.io/calico/latest/getting-started/kubernetes/managed-public-cloud/eks)을 비교 대상으로 삼았습니다.

</details>

<details>
<summary>후보별 운영 차이와 제외 근거</summary>

- **Overlay:** Pod가 많고 VPC 주소 확장이 어려울 때 유리합니다. 여담은 작업별 단기 Pod 대신 상주 Worker를 사용하므로, 사진 유입량을 주소 부족의 근거로 삼지 않았습니다. MySQL/Kafka 복제 장애 조사에 터널 연결과 MTU 확인을 추가하고, 외부/제어부에서 Pod로 들어오는 경로도 구성해야 해 제외했습니다. [터널 조건](https://docs.cilium.io/en/stable/network/concepts/routing/#encapsulation), [EKS 제어부 연결](https://docs.tigera.io/calico/latest/getting-started/kubernetes/managed-public-cloud/eks)

- **Cilium ENI:** Operator가 EC2 API로 ENI/IP를 확보하고 Node Agent가 Pod에 할당합니다. Operator 장애 중에도 확보한 주소는 사용할 수 있지만, 새 Node나 추가 주소 확보는 지연될 수 있습니다. VPC 주소 제약은 그대로여서, 현재는 이 IP 관리 체계까지 운영할 이점이 작다고 판단했습니다. [ENI 관리](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/)

- **Calico:** 플랫폼 공통 제한 아래 서비스 팀이 규칙을 작성하는 Tier 운영에 적합합니다. AWS도 관리자 정책을 제공하고, 여담은 플랫폼이 정책 변경을 전담하므로 별도 위임 체계를 추가하지 않았습니다. [Calico Tier](https://docs.tigera.io/calico/latest/network-policy/policy-tiers/tiered-policy), [AWS 관리자 정책](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)

- **Cilium chaining:** Hubble로 Pod/서비스별 통신 흐름을 확인할 수 있지만, AWS IP 할당과 Cilium 정책 적용의 연동을 관리해야 합니다. 일부 L7 정책/IPsec 제약을 피하려면 단독 구성을 검토해야 하나, 현재는 그 기능을 요구하지 않습니다. [Hubble](https://docs.cilium.io/en/stable/overview/intro/), [chaining 제약](https://docs.cilium.io/en/stable/installation/cni-chaining-aws-cni/)

- **관측 구성:** Calico도 Goldmane/Whisker로 Flow를 관측할 수 있어 관측 유무만으로 후보를 나누지 않았습니다. 선택한 AWS 정책 로그도 별도 활성화와 Agent CPU/수집 용량이 필요합니다. [Calico Flow](https://docs.tigera.io/calico/latest/observability/view-flow-logs), [AWS 로그 운영](https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html#network-policy-logs)

- **증설 시 주소 확보:** 실행 중 Pod 외에 Node/ENI 주소와 Warm Pool, 배포/교체 중 중복 할당을 포함해 AZ별 Subnet 용량을 산정합니다. [VPC CNI 주소 관리](https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html)

</details>

### 10.2 배포 단위별 Service

Pod 교체/증설에도 같은 주소로 호출하려고 **요청 서버 여섯 개에 ClusterIP Service를 하나씩 뒀습니다.** 개별 Pod 선택은 필요 없어 Headless는 제외했고, 외부 공개에는 공용 ALB를 사용합니다.

Frontend SSR은 Backend Service, 검색/진행률은 `ai-http.ai:8000`으로 호출합니다. **Worker 네 개는 SQS/Kafka/Redis에서 작업을 가져오므로 수신용 Service를 두지 않습니다.**

| 배포 대상 | Namespace / Service | 공개 범위 |
| --- | --- | --- |
| Frontend | `frontend / web` | Ingress/ALB |
| 인증 API | `auth / auth-api` | Ingress/ALB |
| 여행 API | `trip / trip-api` | Ingress/ALB |
| 사진 API | `photo / photo-api` | Ingress/ALB |
| WebSocket | `trip / trip-ws` | Ingress/ALB |
| HTTP FastAPI | `ai / ai-http` | Cluster 내부만 |

<details>
<summary>Service의 Selector와 포트</summary>

| Service | `name` / `component` Label | Service/Pod Port |
| --- | --- | ---: |
| `web` | `frontend / web` | 3000 |
| `auth-api` | `auth / api` | 8080 |
| `trip-api` | `trip / api` | 8080 |
| `photo-api` | `photo / api` | 8080 |
| `trip-ws` | `trip / websocket` | 8080 |
| `ai-http` | `ai / http` | 8000 |

Selector에는 `app.kubernetes.io/name`과 `app.kubernetes.io/component`를 함께 사용합니다.

Service `port`/Pod `containerPort`는 표의 번호, 이름과 `targetPort`는 `http`로 통일합니다. VPC CNI NetworkPolicy의 포트/이름 일치 조건에 맞췄습니다. [AWS 적용 조건](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)

</details>

### 10.3 공용 ALB와 Ingress

Frontend/API/WebSocket은 **ALB 한 개로 공개하고, AWS Load Balancer Controller로 관리합니다.**

**선택 근거**

SSR 내부 호출과 Worker의 DB 사용에는 서비스별 처리 한도가 필요합니다. 공개 경로의 추가 연결 제어보다 **공통 HTTP/Socket 처리 용량을 EKS 밖에 두는 쪽**을 우선했습니다.

대신 Pod 증감에는 AWS Target 등록/해제와 ALB Health Check가 필요합니다. Proxy 내부 갱신보다 요청 대상 반영에 단계가 추가됩니다. [Target 동기화와 API 제한](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/scaling/)

**요청 연결 구성**

```mermaid
flowchart LR
  B[브라우저] -->|HTTPS / WebSocket| A[공용 ALB]
  A -->|서비스별 Target Group| P[Frontend / API / WebSocket Pod IP]
  B -->|Presigned URL 업로드| S[S3]
  I[Namespace별 Ingress / Service] -.->|설정 참조| C[AWS Load Balancer Controller]
  C -.->|경로 규칙 / Target 동기화| A
```

| 연결 구간 | 구성 |
| --- | --- |
| 사용자 → ALB | A/B Public Subnet, ACM HTTPS 443, [80 → 443 전환](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/tasks/ssl_redirect/) |
| ALB → 요청 Pod | ALB에서 TLS 종료, Service별 Target Group 5개, [`ip` Target](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#traffic-routing) |
| Cluster 내부 호출 | Service DNS/ClusterIP, HTTP FastAPI는 내부 전용 |

외부 진입은 ALB Security Group으로 제한하고, 내부 호출은 Namespace/Pod Label 기준의 통신 정책으로 허용합니다.

**ALB 공유와 변경 권한**

서비스별 ALB의 기본 비용을 줄이려고 한 개를 공유했습니다. 다른 서비스의 경로에도 영향을 주므로 **IngressGroup 변경은 플랫폼만 수행합니다.**

- **Ingress:** Frontend/인증/여행/사진 Namespace에 하나씩 두고 같은 [IngressGroup](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#ingressgroup)에 연결합니다. `trip`은 여행 API와 WebSocket 경로를 나눕니다.
- **Controller:** Target 동기화 중단을 줄이려고 A/B의 `system` Node에 분산합니다.

| 상황 | 요청 경로에 미치는 영향 |
| --- | --- |
| 한 AZ의 Pod 중단 | 다른 AZ의 정상 Target으로 전달. 전환 중 요청 재시도/Socket 재연결 필요 |
| Controller 또는 Kubernetes API 중단 | 기존 ALB 경로는 작동하지만 새 Target 등록/경로 변경은 지연 |

<details>
<summary>선택 과정: ALB와 Proxy 구성 / Proxy 후보 / 최종 비교</summary>

**1. ALB 직접 연결과 NLB + Proxy**

원본은 S3로 직접 보내고 AI는 비동기로 처리하므로, 진입점의 대용량 본문 버퍼링과 긴 AI 응답 대기는 주요 요구에서 제외했습니다.

| 비교 항목 | ALB 직접 연결 | NLB + Proxy |
| --- | --- | --- |
| API Pod 증감 | AWS Target 등록과 상태 검사 | Proxy의 Backend 목록 갱신 |
| 공통 요청 처리 용량 | AWS가 운영 | Proxy Pod/Node의 CPU/Memory/연결 수 관리 |
| 세밀한 요청 제어 | ALB 기능으로 구성 | Proxy의 연결 상한/대기/전처리 설정 |

Proxy는 API 증감을 AWS 등록과 분리하지만, Proxy 자체의 증감에는 NLB Target 동기화가 필요합니다. 여담의 확장 시간은 Node 확보와 앱 초기화도 포함하므로, Backend 목록 갱신만으로 전체 확장 속도를 판단하지 않았습니다.

외부 요청 제한은 SSR 내부 호출과 Worker 부하를 포함하지 않습니다. ALB도 [Target Optimizer Agent](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/alb-target-agent/)를 추가하면 Target별 동시 요청을 제한할 수 있어, 제한 기능의 유무만으로 후보를 나누지 않았습니다.

**2. Proxy 후보 비교**

**F5 NGINX Ingress Controller의 OSS 구성은 제외했습니다.** 공개 서비스의 Backend 변경을 Reload로 반영하며, 장기 WebSocket 연결이 이전 Worker의 종료를 늦출 수 있습니다. 변경이 반복될 때 이전 Worker의 Memory와 연결 종료 시간을 함께 관리해야 합니다. [Reload와 연결 수명](https://docs.nginx.com/nginx-ingress-controller/overview/design/)

보완 방법도 검토했지만, 여담에 NGINX를 우선할 추가 요구는 작다고 판단했습니다.

| NGINX 보완 방법 | 감수할 점 |
| --- | --- |
| Worker 종료 시간 제한 | 제한 시간을 넘긴 Socket 연결 종료 |
| Service ClusterIP를 Backend로 사용 | 개별 Pod 분산/제어 감소 |
| NGINX Plus의 동적 API | 별도 제품 비용/운영 조건 |

ClusterIP 구성에서는 Pod 주소 변경의 영향을 줄이는 대신, NGINX가 개별 Pod를 구분하는 분산/재시도 설정이 제한됩니다. [ClusterIP 사용 조건](https://docs.nginx.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-annotations/)

Traefik과 HAProxy는 동적 Backend 갱신을 지원하므로, **실제 송신 경로의 상태 검사와 Backend 제어**로 비교했습니다.

| 후보 | 여담에서 비교한 차이 |
| --- | --- |
| Traefik OSS | 일반 Kubernetes Service는 Ready/Endpoint 갱신 기반. Middleware로 경로별 정책 조합 |
| HAProxy Kubernetes Ingress Controller | Proxy → Pod의 HTTP 상태 검사와 Backend별 연결 상한/대기 제어 |

일부 Node 사이의 연결이 실패하면 Pod의 Readiness 검사와 Proxy의 접근 결과가 다를 수 있습니다. **Proxy가 실제 요청 경로를 검사할 수 있는 HAProxy를 대표 대안으로 골랐습니다.** Traefik의 해당 Kubernetes CRD `healthCheck`는 ExternalName Service에 한정됩니다. [Traefik 적용 범위](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/crd/http/service/), [HAProxy HTTP 검사](https://www.haproxy.com/documentation/kubernetes-ingress/community/configuration-reference/service/#check-http)

HAProxy도 서버 슬롯을 사용하는 버전에서는 슬롯 초과 시 Reload가 필요합니다. 동적 갱신 조건은 채택 버전과 Backend 최대 Pod 수를 함께 맞춰야 합니다. [서버 추가 조건](https://www.haproxy.com/documentation/kubernetes-ingress/community/configuration-reference/service/#scale-server-slots)

**3. ALB와 HAProxy의 최종 비교**

HAProxy의 이점은 AWS 등록을 거치지 않는 API 대상 갱신과 Backend 연결/대기 제어입니다. 실제 송신 경로의 상태 검사는 [ALB도 제공](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)하므로 차별 근거에서 제외했습니다.

여담은 내부 호출과 Worker를 포함한 처리 한도를 별도로 관리해야 합니다. HAProxy의 공개 경로 제어만으로 저장소 보호가 끝나지 않으므로, 추가 제어보다 공통 Proxy의 용량/확장/축소를 운영하지 않는 이점을 더 크게 평가했습니다.

</details>

<details>
<summary>ALB와 NLB + Proxy의 비용 비교 조건</summary>

| 구성 | 합산할 비용 |
| --- | --- |
| ALB 직접 연결 | ALB 시간 요금 + LCU |
| NLB + Proxy | NLB 시간 요금 + NLCU + Proxy 실행 용량 |

NLB에서 TLS를 종료하면 ACM을 사용할 수 있고, TCP로 전달해 Proxy에서 TLS를 종료하면 연결 과금과 Proxy CPU/인증서 운영 조건이 달라집니다. 활성/신규 연결 수와 요청/응답 Byte를 함께 비교하며, S3 직접 업로드 원본은 제외합니다. [NLB TLS 종료](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html), [과금 기준](https://aws.amazon.com/elasticloadbalancing/pricing/)

전체 비용은 산정하지 않았으므로 ALB의 가격 우위는 선택 근거에서 제외했습니다.

</details>

### 10.4 WebSocket 연결 유지와 재연결

**연결 이전 대신 배포 중 Socket 종료와 클라이언트 재접속을 허용했습니다.** 수정 내용은 여행 데이터에 저장되므로, 연결을 보존하기보다 재접속 후 재조회로 복구합니다.

ALB 유휴 만료보다 짧은 간격으로 Socket Ping을 보내 연결을 유지합니다. 배포 시에는 새 연결을 멈추고 재접속을 안내하며, 클라이언트의 동시 재접속은 지터로 분산합니다.

변경 알림은 App Redis Pub/Sub으로 전달하며, 신규 연결의 준비 상태에는 실제 구독 연결을 포함했습니다.

구독 단절 시 신규 Handshake를 거부하고 Redis에 재연결합니다. 기존 연결에는 기능 저하를 안내하며, ALB에서 제외되며 끊긴 연결은 재접속합니다. 구독 복구 후에는 유지된 연결에도 재조회를 안내합니다.

**과거 알림의 저장/재전달은 구성하지 않았습니다.** Redis 접근 불가 상태에서 신규 연결의 인증을 우회하지 않습니다. [Pub/Sub 전달 특성](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics)

<details>
<summary>Socket 연결 유지 시간</summary>

- ALB Idle Timeout **120초**, Socket Ping **30초**로 유휴 만료를 방지합니다. [ALB 유휴 시간](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html#connection-idle-timeout)

</details>

## 11. Pod와 Node 자동 확장

**폴링과 Socket 연결, 작업 적체에 맞춰 Pod를 늘리고, 배치할 자원이 부족하면 Node를 추가합니다.**

### 11.1 부하별 Pod 확장 기준

CPU만으로 폴링/연결/작업 적체를 판단하지 않고, **요청 수와 역할별 지표를 함께 사용합니다.**

| 배포 단위 | 확장 방식 | 확장 지표 |
| --- | --- | --- |
| Frontend, 인증/여행/사진 API | HPA | CPU 사용률/Pod당 요청 수 |
| WebSocket | HPA | Pod당 활성 연결 수 |
| HTTP FastAPI | HPA | CPU 사용률/Pod당 폴링/검색 요청 수 |
| 사진 변환 Worker | KEDA SQS Scaler | SQS 미완료 메시지 수[^sqs-scaling-count] |
| Backend 결과 반영/AI 작업 조정 Worker | KEDA Kafka Scaler | 각각 완료/요청 Topic의 소비자 그룹 Lag |
| 임베딩 GPU Worker | KEDA Prometheus Scaler | 사진 처리 ZSET의 대기 수/최장 대기 시간 |

- **HTTP 요청:** 폴링 증가를 반영해 CPU/요청 수 중 더 많은 Pod가 필요한 값을 적용합니다.[^request-scaling-metrics]
- **WebSocket:** 연결 유지 Memory를 반영해 활성 연결 수로 확장합니다. 기존 연결은 새 Pod로 옮기지 않습니다.

Worker는 **Pod당 처리율 × 허용 대기 시간**을 목표 작업 수로 사용합니다.

<details>
<summary>Worker 목표 작업 수와 Pod 수 산정</summary>

```text
Pod당 목표 작업 수 = Worker 처리율(작업/초) × 허용 대기 시간(초)
작업 수 기준 Pod 수 = ceil(집계한 작업 수 ÷ Pod당 목표 작업 수)
```

처리율과 적체의 메시지/Batch 단위를 맞추고 최소/최대 Pod 수를 적용합니다. 처리율은 실측, 허용 대기는 서비스 기준으로 산정합니다. [KEDA Pod 수 계산](https://keda.sh/docs/latest/reference/scaledobject-spec/#triggers)

</details>

AI는 Kafka에서의 접수 지연과 GPU 앞의 처리 지연을 구분했습니다.

- **사진 ZSET → GPU 확장:** 접수 시 Commit하므로 Kafka Lag으로 GPU 적체를 판단할 수 없습니다. Exporter의 대기 수/최장 대기 시간을 [Prometheus Scaler](https://keda.sh/docs/latest/scalers/prometheus/)로 읽습니다. 상태/Lease로 실행 중 항목을 제외하며 `ZCARD` 전체 값은 쓰지 않습니다.
- **스토리 ZSET → 확장 제외:** VLM 한 대의 동시 호출을 Lease 하나로 제한하므로, 조정 Worker 증설로 처리율이 늘지 않습니다.

[^sqs-scaling-count]: 대기 메시지와 처리 중 메시지를 합산하는 SQS Scaler 기본값을 사용합니다. 가장 오래된 메시지의 대기 시간은 별도 경보로 둡니다. [KEDA SQS Scaler](https://keda.sh/docs/latest/scalers/aws-sqs/)

[^request-scaling-metrics]: CPU는 Metrics Server, HTTP 요청/Socket 연결 수는 Prometheus Adapter로 전달합니다. [HPA 다중 지표](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#scaling-on-multiple-metrics)

### 11.2 Pod를 실행할 Node 확보

**Karpenter는 `api`/`worker`/`gpu` NodePool에서 배치할 자원이 부족한 Pod에 맞춰 Node를 확보합니다.** CPU 영역은 검증한 유형/크기 후보를 허용하고, GPU는 `g4dn.xlarge`로 제한합니다.

<details>
<summary>NodePool과 EC2 실행 조건</summary>

NodePool별 역할/AZ/자원 조건을 선언하고, `EC2NodeClass`에 검증한 AMI와 Subnet/Security Group 및 Node 권한을 연결합니다. AMI는 최신값을 자동 추종하지 않고 검증한 버전으로 고정합니다. [Node 구성](https://karpenter.sh/docs/concepts/nodeclasses/)

</details>

### 11.3 Pod와 Node의 확장 상한

DB 연결 고갈과 파티션을 할당받지 못하는 소비자 증설을 피하려고, **Pod 상한의 기준을 DB 연결 수와 Kafka 파티션으로 잡았습니다.** GPU는 두 대의 예산 상한을 적용합니다.

| 대상 | 상한을 정하는 기준 |
| --- | --- |
| DB 사용 API/Worker | 전체 Connection Pool 합계 |
| Kafka 소비 Worker | [구독 Topic 전체의 파티션과 실제 할당](https://keda.sh/docs/latest/scalers/apache-kafka/) |
| GPU | 평시 1대, 최대 2대 |
| 저장소/Sentinel Pod | HPA/KEDA 대상에서 제외, 구성한 멤버 수 유지 |

<details>
<summary>DB 연결 수 기준의 Pod 상한</summary>

DB는 API와 결과 반영 Worker 등 모든 사용 서비스의 최대 연결 수를 합산합니다.

```text
Σ(서비스별 최대 Pod 수 × Pod당 DB Connection Pool 상한)
  ≤ MySQL max_connections − 운영/배치 작업용 여유
```

</details>

NodePool 상한에는 최대 Pod 예약량, Node 공통 자원과 배포/인스턴스 단위 여유를 포함합니다.

**GPU는 생성/교체 중 Node까지 두 대 상한에 포함합니다.**

- **Pod:** KEDA 최대 2개
- **NodePool:** `limits.nvidia.com/gpu: 2`, `limits.cpu: 8`
- **AWS:** 병렬 생성 시 NodePool 검사 지연에 대비해 GPU 할당량 8 vCPU 확인

모델 적재까지 증설 시간에 포함합니다. [NodePool 상한](https://karpenter.sh/docs/concepts/nodepools/#speclimits)

### 11.4 Pod와 Node의 축소 조건

**축소 시 Kafka 리밸런싱과 모델 재적재를 줄이려고 Pod/Node 축소 조건을 나눴습니다.**

**Pod 축소**

HPA의 `scaleDown.stabilizationWindowSeconds`로 일시적인 부하 하락에는 축소하지 않습니다. [HPA 축소 안정화](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#stabilization-window)

| 대상 | 축소 하한 | 유지하는 이유 |
| --- | --- | --- |
| 요청 서버/CPU Worker | 배포 단위별 2개 | A/B의 요청 처리와 작업 소비 유지 |
| GPU Worker | 1개 | 모델이 준비된 Worker 유지, 재기동 대기 방지 |

<details>
<summary>KEDA의 1개 이상 구간 축소 설정</summary>

축소 정책은 `ScaledObject`의 `advanced.horizontalPodAutoscalerConfig.behavior.scaleDown`에 지정합니다. 최소 1개 이상을 유지하므로 `cooldownPeriod` 대신 HPA 정책으로 GPU 2→1도 통제합니다. [HPA 설정](https://keda.sh/docs/latest/reference/scaledobject-spec/#horizontalpodautoscalerconfigbehavior), [cooldown 범위](https://keda.sh/docs/latest/reference/scaledobject-spec/#cooldownperiod)

</details>

**Node 축소**

요청 서버의 재연결과 Worker의 재처리 비용이 달라, **NodePool별 축소 정책을 나눴습니다.**

| NodePool | `consolidationPolicy` | 선택 이유 |
| --- | --- | --- |
| `api` | `WhenEmpty` | 비용 절감만을 위한 API/Socket Pod 이동 억제 |
| `worker` | `WhenEmptyOrUnderutilized` | 여유 용량 통합과 더 저렴한 구성으로 교체 허용 |
| `gpu` | `WhenEmpty` | 실행 중 모델을 옮기지 않고, 두 번째 Worker 종료 뒤 빈 Node 회수 |

CPU Worker의 용량 통합은 종료/재처리 절차를 지키는 조건으로 허용합니다.

<details>
<summary>Node 회수와 계획된 교체의 제한</summary>

`worker`는 재배치 중 처리 용량 감소를 허용하되, AZ 분산과 PDB를 지키고 종료 유예 안에서 저장/Commit을 마칩니다. Node 종료 유예에는 Pod 종료와 Node 정리에 필요한 시간을 포함합니다. [Karpenter 축소와 종료](https://karpenter.sh/docs/concepts/disruption/)

검증하지 않은 AMI 교체가 시작되지 않도록 Node 자동 만료는 `expireAfter: Never`, Drift 사유의 중단 예산은 `nodes: "0"`으로 둡니다. 계획된 Upgrade 때만 교체를 허용하며, MNG의 상시 용량은 축소하지 않습니다.

</details>

### 11.5 VPA를 이용한 requests 조정

HPA/KEDA는 Pod 수를 조절하고, **애플리케이션 10개 Deployment의 VPA는 `updateMode: Off`로 CPU/Memory 권고만 수집합니다.**

CPU request 자동 변경으로 HPA 사용률 기준까지 바뀌지 않도록 자동 적용은 하지 않습니다. [HPA 병행 조건](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/faq.md#how-can-i-configure-vpa-to-manage-only-specific-resources)

권고를 OOM/피크 사용량과 대조한 뒤 Deployment의 requests를 변경합니다. **ResourceQuota/NodePool 상한과 배치 가능 여부를 확인한 설정으로 Pod를 교체합니다.**

<details>
<summary>권고 수집용 VPA 구성</summary>

VPA CRD를 등록하고 Recommender는 `system` MNG에서 실행합니다. 자동 변경용 Updater/Admission Controller는 설치하지 않습니다. [권고 수집 구성](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/components.md#running-the-recommender), [VPA 모드](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/pkg/apis/autoscaling.k8s.io/v1/types.go)

</details>

## 12. GPU 임베딩 Worker 운영

### 12.1 GPU 배치와 교체

**`g4dn.xlarge` 한 대에 임베딩 Pod 한 개, 최대 두 대로 운영합니다.** 두 대 사용 중에도 Image를 배포할 수 있게 기존 Pod부터 교체합니다.

| 교체 대상 | 선택 | 감수한 영향 |
| --- | --- | --- |
| Worker Image | `maxSurge: 0`, `maxUnavailable: 1` | 평시 한 대일 때 임베딩 중단, 두 대일 때 한 개씩 교체 |
| Node AMI | 새 모델 실행 환경 준비 후 전환 | 두 대로 처리 중이면 교체 연기 |

Node AMI 교체는 평시 한 대일 때 진행합니다. 새 Worker의 모델 준비를 확인한 뒤 기존 Worker의 선점을 멈추고, 준비에 실패하면 기존 Worker를 유지합니다.

<details>
<summary>GPU 실행 환경과 Image 교체 설정</summary>

| 구성 | 설정 |
| --- | --- |
| Node 실행 환경 | AL2023 NVIDIA AMI |
| GPU 자원 등록 | NVIDIA Device Plugin |
| Pod GPU 할당 | `resources.limits.nvidia.com/gpu: 1` |

GPU Node/자원을 확보하지 못하면 **CPU Node로 대체하지 않고 `Pending`으로 대기합니다.** [GPU 실행 환경](https://docs.aws.amazon.com/eks/latest/userguide/device-management-nvidia-dra-device-plugin.html)

전처리/모델 적재용 초기 예산은 `requests: 2 vCPU/8Gi`, Memory limit 12Gi입니다.

Image 교체는 [GPU Probe](#92-worker의-probe-구성)를 통과한 뒤 다음 Pod로 진행합니다. Node AMI는 새 NodePool과 별도 Deployment로 준비해, 기존 Worker를 유지한 채 검증합니다. [Deployment 교체 설정](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment)

</details>

<details>
<summary>두 대 상한 안에서의 GPU Node 교체 절차</summary>

1. GPU KEDA를 한 Pod에 일시 정지하고, 생성 중 Node가 없는지 확인합니다.
2. 기존 GPU NodePool을 한 대분으로 제한하고, 새 AMI의 교체용 NodePool도 한 대분으로 준비합니다. 별도 Deployment는 새 NodePool만 선택합니다.
3. 새 Worker의 모델 준비를 확인한 뒤 기존 Worker의 선점을 중단하고, 진행 중 작업을 마친 뒤 기존 Deployment를 0개로 줄입니다.
4. 기존 Node 종료와 이전 NodePool 제거를 확인하고, 새 NodePool/Deployment를 정식 대상으로 전환해 최대 두 대 확장을 복원합니다.

교체 중 기존/신규 GPU 합계와 생성 요청까지 두 대/8 vCPU 안에서 관리합니다. 새 Worker 준비에 실패하면 기존 Worker를 유지하고 전환을 중단합니다. [GPU AMI 교체 절차](./v3-design-calculation-notes.md#3-gpu-node-ami-교체)

</details>

### 12.2 두 대로 처리할 수 있는 양

월 신규 사진의 임베딩에는 평균 **초당 약 85~113장**이 필요합니다. Worker 처리율 `r`은 이미지 읽기부터 결과 저장까지 측정합니다.

<details>
<summary>GPU 처리 용량과 적체 해소 시간 계산</summary>

```text
월 처리 가능량 = r(장/초) × 두 GPU의 실제 처리 시간 합계(초)
피크 뒤 적체 해소 시간 ≈ 대기 사진 수 ÷ (가동 Worker의 처리율 합계 − 유입률)
```

</details>

**두 대는 비용 상한이며 처리량 검증값은 아닙니다.** `2r`이 유입률 이하면 계속 적체됩니다. 월 처리량에는 평시 한 대의 가동 시간도 반영합니다.

ZSET의 최장 대기 시간과 월간 적체 순증가량으로 이 예산이 충분한지 판단합니다. GPU 사용률이 낮아도 CPU 전처리가 포화되면 증설보다 전처리 분리를 검토합니다.

## 13. 영속 볼륨 공통 구성

Kafka 로그와 MySQL/Qdrant의 쓰기/색인 부하를 용량 증설과 별도로 조정하려고, **영속 디스크는 gp2 대신 암호화 gp3 EBS를 선택했습니다.** [EBS 유형과 성능](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)

**Pod 배치 AZ에 볼륨을 생성하고, PVC 삭제 후에도 EBS는 보존합니다.** AZ 불일치와 삭제 실수를 줄이는 대신, 남겨 둔 볼륨의 재연결/삭제와 비용은 운영자가 관리합니다.

| 공통 정책 | 선택한 설정 |
| --- | --- |
| 볼륨 생성 | EBS CSI Add-on, `ebs.csi.aws.com` |
| 디스크/파일시스템 | 암호화 gp3 / ext4 |
| AZ 결정 | `WaitForFirstConsumer` |
| 삭제/증설 | `Retain` / `allowVolumeExpansion: true`, 수동 증설 |

데이터 디렉터리는 `volumeMode: Filesystem`으로 마운트합니다. **직접 관리하는 StatefulSet은 `ReadWriteOncePod`로 동시 사용을 막고, Kafka는 Strimzi의 `ReadWriteOnce`와 순차 교체를 유지합니다.** [PVC 접근 모드](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)

<details>
<summary>StorageClass 필드와 볼륨 생성/보존 절차</summary>

```yaml
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  csi.storage.k8s.io/fstype: ext4
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
allowVolumeExpansion: true
```

- **첫 배치/재연결:** 지연 생성은 최초 AZ를 정하는 데 적용합니다. 생성된 EBS는 같은 AZ에서 재연결하며, AZ 장애의 전환/재구축은 저장소별 복제와 백업 정책을 따릅니다. [EBS CSI 구성](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), [StorageClass 정책](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- **삭제:** Strimzi의 `deleteClaim: false`와 StatefulSet의 PVC 보존 정책을 함께 유지합니다. 삭제된 PVC의 보존 볼륨은 데이터를 확인한 뒤 재연결하거나 최종 삭제하며, `Retain`을 백업으로 간주하지 않습니다.
- **증설:** 운영자가 PVC 요청 용량을 늘리고 EBS/파일시스템의 반영을 확인합니다. 자동 증설이나 축소는 적용하지 않습니다.

</details>

<details>
<summary>저장소별 용량/성능 산정 기준</summary>

| 저장소 | 용량에 포함할 항목 | 성능 판단 기준 |
| --- | --- | --- |
| Kafka | 로그 보존, 복제본, 복구 여유 | 메시지 쓰기/읽기와 복제 복구 처리량 |
| MySQL | 데이터/Index, Binlog, 임시 작업 공간 | Commit 지연과 트랜잭션 I/O |
| App/AI Redis | 영속 파일과 Rewrite 추가 공간 | 영속화 쓰기와 Rewrite 중 지연 |
| Qdrant | 벡터/Index, 최적화/Snapshot 공간 | 검색 지연과 색인/최적화 I/O |
| Sentinel | 재작성되는 설정 파일 | 설정 저장에 필요한 소규모 I/O |

멤버별 독립 PVC에 용량/IOPS를 배정하고, 성능 요구가 다른 신규 PVC는 별도 StorageClass로 구분합니다. Node의 EBS 처리량 한도도 합산합니다. [저장소별 산정 항목](./v3-design-calculation-notes.md#24-mysql-전용-실행-예산)

</details>

<details>
<summary>접근 모드 적용과 백업 시 볼륨 사용</summary>

MySQL/App Redis/AI Redis/Sentinel/Qdrant의 Claim Template에 `ReadWriteOncePod`를 선언합니다. 적용 전 EKS/CSI Sidecar 지원 버전과 재연결을 시험합니다.

백업은 원본 PVC를 공유하지 않고 DB 접속/Snapshot API로 받아 S3에 보관합니다. 복원 시험은 별도 PVC를 사용합니다. 재연결 전에는 이전 실행 종료/쓰기 차단과 볼륨 분리를 확인합니다.

</details>

## 14. Kafka 운영

### 14.1 EKS 안에서 Strimzi로 운영

**전용 `kafka` MNG에서 Strimzi로 운영합니다.**

Broker/Topic/계정을 `KafkaNodePool`/`KafkaTopic`/`KafkaUser`로 선언해 서비스와 같은 변경 절차로 관리합니다. [Strimzi 구성 관리](https://strimzi.io/docs/operators/latest/full/overview)

배포 도구를 공유하는 대신, **EKS 제어부 장애 시 재배치/설정 변경 지연을 감수했습니다.** 실행 중인 Broker의 처리는 유지됩니다.

<details>
<summary>Kafka 실행 환경 비교</summary>

| 방식 | 구성 관리 | 감수할 운영 범위 |
| --- | --- | --- |
| [MSK](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html) | AWS가 Broker 기반 운영 | Topic/계정 자동화와 EKS 연결 |
| EKS 밖 EC2 | Kafka/배포 도구 직접 구성 | 정족수/디스크/복구까지 직접 운영 |
| EKS 안 Strimzi | Kubernetes 리소스로 선언 | Operator/EBS/Upgrade 운영, EKS 장애 영역 공유 |

</details>

### 14.2 세 AZ의 Broker와 데이터 보존

**Broker/KRaft Controller 겸용 Pod 3개**로 별도 Controller 비용을 줄였습니다. 대신 Broker 자원 부족이 Controller에도 영향을 줍니다. [KRaft 역할 구성](https://kafka.apache.org/40/operations/kraft/)

**한 AZ 장애에는 발행을 유지하되, ISR이 한 대면 중단합니다.** 정상 복제를 전제로 아래 세 설정을 함께 적용했습니다. [Kafka 복제 설정](https://kafka.apache.org/40/configuration/broker-configs/#brokerconfigs_min.insync.replicas)

| 설정 | 적용한 값과 조건 |
| --- | --- |
| Topic 복제 수 | `3`, AZ 기준 Rack 배치 |
| `min.insync.replicas` | `2`, 동기화된 복제본이 부족하면 쓰기 거절 |
| Producer `acks` | `all`, 현재 ISR 전체의 저장 응답 확인 |

Controller 투표자도 3대로 구성해, 한 대 중단 시 두 대로 정족수를 유지합니다.

발행 실패는 Producer가 재시도하고, Backend 요청은 Outbox에서 재발행합니다.

Broker별 독립 로그 볼륨을 보존하고, AZ 장애 중에는 정상 AZ의 복제본으로 처리합니다.

<details>
<summary>복제/발행 조건과 Broker별 로그 보존 설정</summary>

**로그는 Broker별 gp3 EBS PVC에 보존합니다.**

- **Volume 배치:** [공통 StorageClass](#13-영속-볼륨-공통-구성)로 Broker의 배치 AZ에 생성합니다. AZ 장애 중에는 다른 AZ에 기존 EBS를 연결하지 않고 정상 복제본으로 처리합니다.[^kafka-volume-zone]
- **삭제 방지:** 공통 `Retain` 정책에 Strimzi의 `deleteClaim: false`를 함께 적용합니다. 스냅샷은 별도 복구 경로로 둡니다. [PVC 보존 설정](https://strimzi.io/docs/operators/latest/full/configuring.html#type-PersistentClaimStorage-reference)

[^kafka-volume-zone]: [Volume 배치](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode), [EBS의 AZ 제약](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)

#### Broker 저장 용량

```text
Broker당 로그 용량 ≈ Σ(Topic별 초당 유입 Byte × 보존 초 × 복제 수 3) ÷ Broker 3대
                    + DLT/복구 여유
```

사진 원본은 S3에 있으므로 Kafka 메시지 Byte와 보존 기간으로 로그 용량을 산정하고, 디스크 사용량과 IOPS도 함께 확인합니다.

</details>

### 14.3 Topic과 접근 권한

요청 Topic 3개와 완료 Topic 3개의 복제 수/보존 정책은 `KafkaTopic`에 선언하고, `KafkaUser`의 SCRAM 인증/ACL로 서비스별 접근을 제한합니다.

AI 요청 소비 그룹과 Backend 결과 소비 그룹은 분리하고, 계정에는 필요한 Topic/소비자 그룹 권한만 부여합니다. [Strimzi 사용자 관리](https://strimzi.io/docs/operators/latest/full/overview)

<details>
<summary>서비스별 Topic 발행/소비 권한</summary>

| 접속 주체 | 발행 | 소비 |
| --- | --- | --- |
| Backend Outbox 발행 주체 | 요청 Topic 3개 | — |
| 사진 변환 Worker | 여행 생성 요청 Topic | — |
| Backend 결과 반영 Worker | 실패 메시지의 DLT | 완료 Topic 3개 |
| AI 작업 조정 Worker | 완료 Topic 3개, 실패 메시지의 DLT | 요청 Topic 3개 |

</details>

반복 실패는 **Topic별 DLT로 격리하고, 발행 확인 후 원본을 Commit합니다.** 발행량을 감시하며 조사/재처리는 소비 서비스 팀이 맡습니다.

### 14.4 Broker 교체와 복구

**교체는 Strimzi가 한 Broker씩 진행하고, ISR과 Controller 정족수가 회복되지 않으면 다음 Node로 넘어가지 않습니다.** 교체용 Node의 일시 추가 비용은 허용하되 Drain 지연을 강제 삭제로 우회하지 않습니다.[^kafka-node-surge]

장애 뒤에는 같은 AZ의 Node/PVC와 Broker 복제를 회복한 뒤, Outbox 재발행과 소비자 Lag으로 지연된 작업의 처리를 확인합니다.

<details>
<summary>Strimzi Broker Probe와 복제 상태의 구분</summary>

Probe는 생성된 Pod가 아닌 Kafka 리소스의 `spec.kafka.livenessProbe`/`readinessProbe`로 관리합니다. Strimzi 검사기를 사용하며, 별도 Startup 대신 Liveness 초기 유예/실패 누적으로 로그 복구를 기다립니다. [Strimzi Probe 설정](https://strimzi.io/docs/operators/latest/full/configuring.html)

- **Liveness:** 로컬 Broker 실행 고장에 대한 재시작 판단. 다른 Broker 단절이나 ISR 부족만으로 재시작하지 않습니다.
- **Readiness:** Strimzi의 로컬 Broker 준비 검사를 통과한 상태. Topic의 `min.insync.replicas` 충족이나 전체 Cluster의 정상 판정으로 사용하지 않습니다.

[초기 시간 예산](./v3-design-calculation-notes.md#66-저장소-probe-초기-예산)은 실제 로그 복구 시간으로 검증하며, 설정은 고정한 Strimzi 버전의 스키마와 검사기에 맞춥니다.

</details>

<details>
<summary>Node 교체 순서와 복구 확인</summary>

1. **같은 AZ에 새 Node 확보:** 기존 EBS를 다시 연결할 수 있는 위치에 교체 용량을 준비합니다.
2. **Strimzi로 한 Broker씩 이동:** Drain Cleaner가 직접 Eviction을 차단하고 재시작 Annotation을 추가하면, Cluster Operator가 Broker를 교체합니다.
3. **복제 회복 후 다음 Node 진행:** Under-replicated Partition이 해소되고 ISR과 Controller 정족수가 정상인지 확인합니다. 회복되지 않으면 다음 교체를 진행하지 않습니다.

Broker PDB로 동시 퇴거를 제한하며, 순차 교체와 복제 상태 판단은 Strimzi가 맡습니다. [Drain Cleaner](https://github.com/strimzi/drain-cleaner)

복구 순서는 `system` Node의 Operator/EBS CSI → 같은 AZ의 Node/PVC → Broker 복제 회복입니다.

[^kafka-node-surge]: 교체 예산은 Broker 한 개분이 아니라, MNG의 AZ 수와 Update 설정에 따른 추가 Node 수로 계산합니다. [MNG Update 동작](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html)

</details>

### 14.5 V2 단일 노드에서 전환

V2의 메시지 이력을 복사하지 않고, **기존 작업을 마친 뒤 새 Cluster로 접속 대상을 바꿉니다.**

AI Redis의 잔여 작업까지 확인하려고, **Kafka Lag 해소와 기존 접수 작업의 MySQL 반영을 전환 조건으로 삼았습니다.**

<details>
<summary>V2 파이프라인을 비운 뒤 접속 대상을 바꾸는 절차</summary>

1. 새 Cluster의 Topic/사용자 권한을 준비하고 Outbox 발행을 멈춥니다. 새 작업 접수는 MySQL Outbox에 기록합니다.
2. 기존 SQS 사진 변환 대기, Kafka 요청과 AI Redis 작업을 끝까지 처리해 완료 결과를 MySQL에 반영합니다.
3. 발행/소비 프로세스를 멈추고 Broker 주소와 인증 정보를 새 Cluster로 변경합니다.
4. 새 Cluster의 발행/소비를 검증한 뒤 소비자와 Outbox 발행을 재개합니다.
5. 작업 ID로 결과 누락/중복과 미처리 DLT를 확인한 뒤 기존 Broker를 종료합니다.

</details>

## 15. MySQL 운영

MySQL에는 여행 데이터와 작업 기록, Kafka 재발행의 기준인 Outbox를 저장합니다. **A/B의 두 멤버에 반동기 복제를 적용하고, 장애 전환은 운영자가 직접 통제합니다.**

### 15.1 StatefulSet과 멤버별 저장소

**MySQL Pod 두 개를 한 StatefulSet으로 관리합니다.** 멤버별 PVC를 유지하고, Pod 재생성과 EBS 재연결에 기존 EKS/EBS CSI 절차를 재사용합니다.

| 항목 | 구성 |
| --- | --- |
| 실행/배치 | MySQL Pod 2개, A/B의 DB 전용 Node |
| 저장소 | 멤버별 독립 gp3 EBS PVC |
| 접속 | 멤버 식별용 Headless Service, Primary 접속용 Service |
| 버전 교체 | StatefulSet `OnDelete`, 운영자가 교체 순서 통제 |

쓰기 접속은 **Primary Service**로 통일하되, 역할은 Pod 이름에 고정하지 않습니다. 승격과 Service 대상 변경은 운영자가 통제합니다.

별도 EC2 복구 구성을 관리하지 않는 대신, EKS 제어부 장애 중 재배치/볼륨 연결 지연을 감수했습니다.

<details>
<summary>MySQL Probe와 Primary 접속 허용</summary>

**인증/역할 오류는 준비 실패, 프로세스 무응답은 재시작 사유로 구분합니다.**

| 검사 | 성공 조건 |
| --- | --- |
| Startup | 데이터/로그 복구 후 로컬 TCP 접속의 인증된 `SELECT 1` 성공 |
| Readiness | `SELECT 1` 성공, 승인된 역할과 `read_only`/`super_read_only` 상태 일치 |
| Liveness | 로컬 `mysqladmin ping`으로 프로세스 응답 확인 |

`mysqladmin ping`은 인증 거절에도 성공할 수 있어 Startup/Readiness에서 제외했습니다. SQL 검사는 Health 전용 계정과 Secret 파일을 사용하며, 승격은 별도로 판단합니다. [MySQL ping 동작](https://dev.mysql.com/doc/refman/8.4/en/mysqladmin.html)

Replica의 복제 지연과 다른 멤버 단절은 Liveness 실패에서 제외합니다. Primary Service에는 운영자가 승인한 쓰기 멤버만 연결하고, 재생성된 Pod는 역할 확인 전 읽기 전용으로 시작합니다.

[기동 복구와 응답 실패의 초기 시간](./v3-design-calculation-notes.md#66-저장소-probe-초기-예산)을 분리하고, Probe에서는 테스트 쓰기나 승격 명령을 실행하지 않습니다.

</details>

### 15.2 반동기 복제와 단독 쓰기

작업과 Outbox를 함께 잃지 않도록 **정상 시 다른 AZ의 Replica 로그 보존을 확인한 뒤 Commit하는 반동기 복제**를 적용합니다.

다른 AZ에도 접수 기록을 보존하는 대신, Replica ACK만큼 Commit 응답이 늦어집니다. [반동기 복제](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html)

**Replica 복구 중에는 접수를 유지하려고 단독 쓰기를 일시 허용합니다.** 이 구간의 추가 장애에는 최근 쓰기 유실을 감수합니다. 반동기 해제/복제 지연을 경보로 감시하고, 동기화와 반동기 복귀 후 복구를 완료합니다.

| 상태 | 쓰기 정책 |
| --- | --- |
| 두 멤버 정상 | Replica ACK 한 개를 확인한 뒤 Commit |
| Replica 장애/복제 단절 | 타임아웃 후 비동기 전환 감지, 단독 쓰기 일시 허용 |
| Primary 장애 후 Replica 승격 | 단독 쓰기로 접수 재개, 복제본 우선 복구 |

<details>
<summary>Replica ACK와 Commit 확인 시점</summary>

정상 상태에서는 `AFTER_SYNC`로 Replica ACK 후 Commit해 Outbox 발행기도 이 기록을 읽게 합니다. ACK는 **Relay Log의 디스크 보존**이며 SQL 적용 완료는 아닙니다. [Commit 대기 시점](https://dev.mysql.com/doc/refman/8.4/en/replication-options-source.html#sysvar_rpl_semi_sync_source_wait_point)

</details>

### 15.3 장애 전환과 교체

두 멤버가 동시에 쓰기를 받지 않도록, **기존 Primary의 쓰기 차단과 GTID 적용 완료를 확인한 뒤 Replica를 승격합니다.** 차단 여부를 확인할 수 없으면 접수 중단을 유지합니다.

| 전환 상황 | 기존 Primary 쓰기 차단 | Replica가 적용할 GTID |
| --- | --- | --- |
| 정상 접속 가능한 계획 전환 | 기존 쓰기 정리 후 `super_read_only=ON` 확인 | 쓰기 차단 후 Primary의 최종 집합 |
| 상태 확인이 불가능한 장애 전환 | EC2의 실제 `stopped`/`terminated` 확인 | Replica가 수신한 집합 |

<details>
<summary>쓰기 차단, GTID 확인과 승격 절차</summary>

파일/위치 대조 대신 트랜잭션별 적용 여부를 확인하려고, 두 멤버에 `gtid_mode=ON`과 `enforce_gtid_consistency=ON`을 적용합니다. [GTID 복제 구성](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-howto.html)

1. **기존 Primary 차단**
   - 계획 전환은 API/결과 반영 등 새 쓰기를 멈추고 기존 쓰기 트랜잭션을 정리한 뒤 `super_read_only=ON` 성공을 확인합니다. [읽기 전용 설정](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_super_read_only)
   - DB 상태를 확인할 수 없으면 해당 EC2를 정지/종료하고 실제 상태까지 확인합니다. 요청 성공이나 `stopping` 상태만으로 승격하지 않습니다. [EC2 정지 확인](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)
2. **목표 GTID 고정**
   - 계획 전환은 차단된 Primary의 `gtid_executed`를 기록하고, Replica가 그 범위까지 수신/적용하도록 기다립니다.
   - 장애 전환은 차단 확인 후 Replica의 `STOP REPLICA IO_THREAD` 완료를 확인하고 `Retrieved_Gtid_Set`을 기록합니다. SQL 적용 스레드는 계속 실행합니다. [수신 중단과 로그 적용](https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-switch.html)
3. **적용 완료 확인**
   - `WAIT_FOR_EXECUTED_GTID_SET()`에 목표 집합과 제한 시간을 전달합니다. 반환값 `0`과 복제 적용 오류가 없음을 확인한 뒤 진행합니다. 시간 초과/오류에는 승격을 보류하며 트랜잭션을 건너뛰지 않습니다. [GTID 적용 확인](https://dev.mysql.com/doc/refman/8.4/en/gtid-functions.html#function_wait-for-executed-gtid-set)
   - `Seconds_Behind_Source=0`만으로 적용 완료를 판단하지 않습니다. [지연 지표의 한계](https://dev.mysql.com/doc/refman/8.4/en/show-replica-status.html)
4. **승격과 접속 전환**
   - 기존 복제 채널을 정지하고 Replica의 쓰기를 허용합니다. Primary Service 대상을 바꾼 뒤 Backend Connection Pool을 재연결합니다.
5. **이전 Primary 재편입**
   - 새 Primary 기준으로 재동기화한 뒤 Replica로 복귀시킵니다. MNG가 대체 Node를 만들어도 재생성된 MySQL은 읽기 전용으로 시작하며, 이전 역할만으로 쓰기를 재개하지 않습니다.

Service 제외/`cordon`/Pod 강제 삭제를 기존 DB의 종료 증거로 사용하지 않습니다. 단절된 Node의 Pod는 **이전 실행 종료/쓰기 차단 후** 삭제/재생성합니다. [강제 삭제 시 데이터 보호](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)

장애 전환의 GTID 확인은 수신한 로그의 적용을 보장하는 기준입니다. 비동기/단독 쓰기 구간의 미수신 기록까지 보존했다고 판단하지 않습니다.

</details>

**계획된 교체**

`OnDelete`로 자동 연속 교체를 막고, **Replica 교체 → 복제 회복 → 위 기준으로 역할 전환 → 기존 Primary 교체** 순서로 진행합니다. [교체 전략](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#update-strategies)

잘못된 수정/삭제가 Replica에도 적용되는 상황에 대비해, **Full Backup과 Binary Log를 S3에 보존하고 별도 MySQL에서 복원을 검증합니다.** 두 멤버가 함께 손상된 경우도 이 백업으로 복구합니다.