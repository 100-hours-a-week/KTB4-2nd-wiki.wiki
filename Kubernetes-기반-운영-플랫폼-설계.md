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
16. [App Redis 운영](#16-app-redis-운영)
17. [AI Redis 운영](#17-ai-redis-운영)
18. [Qdrant 운영](#18-qdrant-운영)
19. [권한과 네트워크](#19-권한과-네트워크)
20. [서비스별 Image 발행과 배포 전 검증](#20-서비스별-image-발행과-배포-전-검증)
21. [Helm과 Argo CD 배포 구성](#21-helm과-argo-cd-배포-구성)
22. [배포와 작업 재처리, 안전한 종료](#22-배포와-작업-재처리-안전한-종료)
23. [Cluster Upgrade](#23-cluster-upgrade)
24. [지표와 로그, 분산 추적](#24-지표와-로그-분산-추적)
25. [최종 아키텍처](#25-최종-아키텍처)

## 1. V3의 서비스 규모와 조직

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다.**

V2의 MAU 1만 명에서, [같은 사용자 범위](./v2-container-scaling-architecture.md#12-v2의-현재-규모)의 약 25%가 매달 이용하는 규모를 가정했습니다.

V3에서는 공유 링크로 참여한 사용자가 같은 여행과 스토리를 함께 수정하는 기능도 추가됩니다.

### 1.1 처리 규모

| 구분 | MAU 300만 명 기준 |
| --- | ---: |
| 피크 Backend API 요청 | 약 700 RPS |
| 피크 사진 유입 | 약 1,500~2,000장/초 |
| 월 신규 사진 | 약 2.2억~2.9억 장 |
| 월 신규 S3 원본 | 약 1.8~2.4PB |

여행 빈도와 피크 집중률을 적용한 추정치입니다. API는 V2 호출 기준이며 공동 수정 등 추가 요청은 제외했습니다. [계산 가정과 원값](./v3-design-calculation-notes.md#1-부하-산정)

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
   AI 작업 조정 Worker가 요청을 사진/스토리 ZSET에 등록합니다. 사진은 GPU Worker가, 스토리는 조정 Worker가 RunPod VLM을 호출해 처리합니다.

   조정 Worker가 여행 전체 결과를 Kafka로 발행하면, Backend 결과 반영 Worker가 MySQL에 저장합니다.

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

- **사진:** 업로드 세션/완료 기록/메타데이터를 모아 사진 유입에 맞춰 확장합니다.
- **여행:** 앨범/스토리 수정, 참여자 권한과 AI 결과 반영을 모아 변경 순서를 관리합니다.
- **AI:** 처리 상태/검색 색인을 관리하며, 최종 여행 데이터는 여행 서비스에 둡니다.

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

- **팀별 운영 경계:** Namespace/RBAC로 변경 권한을 나누고 ResourceQuota로 예약 자원 총량을 제한합니다. ECS에서 별도 구성할 팀 총량 검증을 Cluster의 생성/변경 시점에 적용합니다.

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

API Server/etcd는 별도 변경 요구가 없어 유지/복구를 AWS에 맡겼습니다. 플랫폼 팀은 데이터 정합성과 미완료 작업 복구에 집중합니다.

비용 비교는 Control Plane만을 대상으로 했고, Node/EBS/Load Balancer는 별도로 산정합니다.

### 5.2 고정 기반은 MNG, 자동 확장은 Karpenter

**고정 용량은 MNG, 부하에 따라 바뀌는 용량은 Karpenter로 관리합니다.**

| 영역 | 선택 | 선택 근거 |
| --- | --- | --- |
| Karpenter/DNS/Operator | [MNG](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | 동적 Node 증감과 무관한 상시 용량 확보 |
| Kafka/MySQL/Redis/Qdrant와 관측 저장소 | MNG | 복제 멤버 수와 PVC의 AZ에 맞춘 용량 확보 |
| 요청 서버/CPU Worker/GPU Worker | [Karpenter](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html) | 서로 다른 자원 요구와 부하 변화에 대응 |

저장소는 부하가 줄어도 복제 멤버 수를 유지해야 하므로 **Target Tracking/Step Scaling은 제외했습니다.** 교체는 복제/승격 절차에 맞춰 진행합니다. [ASG 확장 정책](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)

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
| `monitoring` | MNG | Prometheus, Loki/Tempo, Grafana | 지표 저장/조회 부하를 Controller와 업무 저장소에서 분리 |
| `api` | Karpenter NodePool | Frontend/API/WebSocket | 요청과 연결 수에 따른 용량 확보 |
| `worker` | Karpenter NodePool | 사진 변환/결과 반영/AI 작업 조정 | 적체에 따른 CPU 용량 확보 |
| `gpu` | Karpenter NodePool | 임베딩 GPU Worker | GPU 전용 자원, 최대 두 대 |

저장소별 Pod/PVC는 분리하며, `api`와 `worker`는 서로의 Node를 사용하지 않습니다.

### 6.2 역할별 AZ 배치

**요청 서버와 CPU Worker는 A/B, Kafka와 Sentinel은 A/B/C로 나눴습니다.** MySQL과 App Redis도 한 AZ에서 두 멤버를 함께 잃지 않도록 A/B에 분산했습니다.

| 배치 역할 | AZ A | AZ B | AZ C |
| --- | --- | --- | --- |
| `system` | 공통 기능 / Sentinel | 공통 기능 / Sentinel | — |
| `monitoring` | Prometheus 복제본 | Prometheus 복제본 | — |
| `api` | 요청 Pod | 요청 Pod | — |
| `worker` | CPU Worker | CPU Worker | — |
| `mysql` | MySQL 멤버 1개 | MySQL 멤버 1개 | — |
| `data` | App Redis 멤버 1개 | App Redis 멤버 1개 | — |
| `kafka` | Broker/Controller | Broker/Controller | Broker/Controller<br>Sentinel |
| `gpu` | GPU 배치 후보 | GPU 배치 후보 | — |

- **단일 저장소:** AI Redis/Qdrant는 A/B의 `data`, Loki/Tempo/Grafana는 `monitoring`에 배치합니다. 단일 Pod의 AZ는 고정하지 않았습니다.
- **PVC 재연결:** `data`/`mysql`/`kafka`/`monitoring` MNG는 AZ별로 나눠 같은 AZ의 EBS 연결 용량을 확보합니다.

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

요청/Worker의 추가 용량은 Karpenter로 확보합니다. 저장소는 새 Node 확보와 별도로 역할 전환/복원을 진행합니다.

### 6.4 MNG Node 장애 복구

Node가 응답하지 않아도 기존 데이터 프로세스는 실행 중일 수 있습니다. **MySQL/Kafka는 데이터 상태를 확인한 뒤 교체하고, 공통 기반과 PVC 재기동은 자동 복구합니다.**

| MNG 역할 | Node Auto Repair | 선택 근거 |
| --- | --- | --- |
| `system` / `monitoring` | 사용 | Controller와 지표 수집 용량의 복구를 운영자 대응까지 미루지 않음 |
| `data` | 사용 | App Redis는 Sentinel 전환, AI Redis/Qdrant는 기존 PVC에서 재기동 |
| `mysql` | 사용 안 함 | 기존 Primary 차단과 GTID 적용 확인 후 교체/승격 |
| `kafka` | 사용 안 함 | ISR과 Controller 정족수 회복을 확인하며 순차 교체 |

`mysql`/`kafka`에서도 EC2 자체 장애에 대한 ASG 대체는 유지합니다. **새 Node 확보만으로 승격이나 데이터 복구를 완료 처리하지 않습니다.** [EKS Node Auto Repair](https://docs.aws.amazon.com/eks/latest/userguide/node-repair.html)

<details>
<summary>자동 복구의 범위와 수동 복구로 넘길 상태</summary>

- **적용:** 위 MNG별로 `nodeRepairConfig.enabled`를 지정합니다. Karpenter NodePool의 복구 설정과 구분합니다.
- **PVC 재연결:** 기존 Node의 종료와 볼륨 분리를 확인한 뒤 같은 AZ에서 연결합니다. 확인할 수 없거나 Pod 종료/볼륨 연결이 막히면 운영자가 복구하며, 강제 Pod 삭제/볼륨 분리로 진행시키지 않습니다.
- **데이터 확인:** App Redis는 현재 Primary와 클라이언트 재연결, AI Redis는 AOF/작업 상태, Qdrant는 Collection과 복원 상태를 확인합니다. 데이터 손상/PVC 유실은 저장소별 복구 절차로 전환합니다.
- **PDB 한계:** MNG 자동 복구는 PDB를 고려한 Drain을 최대 15분간 시도한 뒤 강제 복구할 수 있습니다. MySQL 승격이나 Kafka 복제 회복의 확인을 PDB에 맡기지 않았습니다. [AWS 복구 동작](https://aws.amazon.com/blogs/containers/amazon-eks-introduces-node-monitoring-and-auto-repair-capabilities/)

</details>

## 7. 애플리케이션 실행 구성

### 7.1 Namespace 구성

| Namespace | 실행 대상 | 구분 근거 |
| --- | --- | --- |
| `frontend` | Frontend | 화면/SSR 설정을 Backend와 분리 |
| `auth` | 회원/인증 API | 인증 정책/OAuth의 변경 권한 분리 |
| `trip` | 여행 API, 결과 반영 Worker, WebSocket | 여행 데이터 변경과 알림 설정을 함께 관리 |
| `photo` | 사진 API, 사진 변환 Worker | 업로드/변환 설정을 함께 관리 |
| `ai` | HTTP FastAPI, AI 작업 조정 Worker, 임베딩 GPU Worker | 검색/추론 파이프라인 설정을 함께 관리 |

같은 서비스의 권한을 여러 Namespace에서 반복 관리하지 않도록 **서비스 단위로 묶고, API/Worker 배포는 분리했습니다.**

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

| Label | 값 |
| --- | --- |
| `app.kubernetes.io/name` | `frontend` / `auth` / `trip` / `photo` / `ai` |
| `app.kubernetes.io/component` | 실행 역할 |

여행 API는 `trip + api`, 결과 반영 Worker는 `trip + result-worker`로 선택해 요청 대상을 분리합니다.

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

- **Frontend:** 브라우저 API 호출은 같은 Origin의 상대 경로, SSR의 Backend 주소는 ConfigMap을 사용합니다. 동일 Image를 환경 간 승격하려고 환경별 API 주소를 `NEXT_PUBLIC_` 빌드값에서 제외했습니다. [Next.js 빌드 시 고정값](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser)
- **Secret:** DB 비밀번호, JWT 서명키, OAuth Client Secret, Kafka/내부 API 인증 정보, TLS 인증서/개인키와 RunPod API Key는 표의 접속 주소와 분리합니다.

</details>

<details>
<summary>ConfigMap 변경, 적용 확인과 이전 버전 복원</summary>

1. **설정 생성:** 필수값/형식/범위를 검증한 새 버전의 ConfigMap을 만들고 `immutable: true`를 적용합니다. 복잡한 YAML/JSON이 필요한 경우 읽기 전용 파일로 전달하되 기동 시 읽는 정책은 유지합니다.
2. **참조 변경:** 해당 Deployment의 Pod Template이 새 ConfigMap을 참조하도록 변경하고, Image Digest와 설정 버전을 함께 기록합니다.
3. **교체와 검증:** 해당 역할의 [교체/종료 정책](#22-배포와-작업-재처리-안전한-종료)을 적용하고, Probe와 실제 접수/결과 반영을 확인합니다.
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

- **환경변수:** 동기화 확인 → [역할별 Pod 교체](#22-배포와-작업-재처리-안전한-종료) → 새 자격 증명의 연결 성공 확인 → 기존 값 폐기
- **파일:** TLS 인증서/개인키는 읽기 전용으로 전달합니다. 재읽기를 지원하면 Reload하고, 미지원 대상은 역할별로 교체해 새 값의 적용을 확인합니다.

</details>

### 7.4 작업 파일과 모델 전달

사진 변환/GPU Worker의 **임시 파일은 디스크 `emptyDir`에 둡니다.** S3에서 재생성할 수 있어 PVC를 제외했고, 디코딩 Memory를 확보하려고 메모리 Volume도 쓰지 않았습니다.

모델은 코드와 따로 교체하려고 **S3 고정 버전 → initContainer → 모델 전용 `emptyDir`**로 전달하고 읽기 전용으로 사용합니다.

약 3.98GiB의 모델을 새 Pod마다 다운로드합니다. PVC 캐시 관리 대신 **다운로드에 따른 기동 지연을 감수했습니다.**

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

**애플리케이션 10개 Deployment에 적용합니다.** 저장소/공통 Controller는 별도 설정을 사용합니다.

- **CPU는 request만 지정:** SSR/API와 사진 전처리의 순간 부하에 여유 CPU를 사용하려고 limit을 제외했습니다. [CPU 제한](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits)
- **Memory는 request와 limit 지정:** JVM Heap/Native Memory, 사진 디코딩과 모델 적재를 포함해 컨테이너별 사용량을 제한합니다.

최대 사용량을 모두 예약하지 않도록 **Memory request를 limit보다 낮게 잡았습니다.** 상시 Node 용량을 줄이는 대신 동시 피크의 Node 압박 퇴출 위험을 감수했습니다. QoS는 `Burstable`입니다. [퇴출 조건](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction), [QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)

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
| Prometheus, Loki/Tempo, Grafana | `mng` | `monitoring` |

GPU/Kafka/MySQL/`data`/`monitoring`에는 전용 Taint도 적용해 일반 Pod의 진입을 막습니다. **Sentinel은 Node Affinity로 A/B의 `system` 또는 C의 `kafka`만 허용합니다.**

<details>
<summary>전용 Node의 Toleration과 공통 DaemonSet</summary>

GPU/Kafka/MySQL/Redis/Qdrant와 관측 Pod에는 배치 대상 Taint의 Toleration을 지정합니다. Sentinel은 Kafka Taint의 Toleration도 부여합니다.

| DaemonSet | 실행 대상 |
| --- | --- |
| VPC CNI / kube-proxy / EBS CSI Node 구성요소 | 필요한 모든 Node |
| NVIDIA Device Plugin | GPU Node |
| Alloy | GPU를 포함한 로그/OTLP 수집 Node |

각 DaemonSet에 대상 Taint의 Toleration을 지정합니다.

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
- **TLS 적용:** 요청 서버의 Probe는 실제 수신 포트에 `scheme: HTTPS`를 사용합니다. Kubelet의 HTTPS Probe는 인증서를 검증하지 않으므로, 신뢰 체인/이름 검증은 배포 Gate의 클라이언트 호출에서 확인합니다. Worker의 비공개 Health 포트는 업무 호출용 TLS와 구분합니다. [HTTPS Probe 동작](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#http-probes)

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

**Liveness는 로컬 HTTP 실행부, WebSocket은 알림 전송 실행부까지 검사합니다.** MySQL/Redis 장애에는 재시작하지 않고 요청별 오류를 반환합니다.

**Readiness 실패 조건**

| 요청 서버 | 새 요청 대상에서 제외할 상태 |
| --- | --- |
| Frontend | Next.js Health 응답 실패. Backend 호출은 검사에서 제외 |
| 회원/여행 API | 로컬 요청 수신 중단 또는 종료 중 |
| 사진 API | 요청 수신 불가 또는 URL 서명용 AWS 인증 정보 사용 불가 |
| WebSocket | 세션 조회, 채널 구독 또는 알림 전송 불가 |
| HTTP FastAPI | 로컬 초기화 미완료 또는 요청 수신 중단 |

회원/여행 API는 공유 저장소 장애로 모든 Pod를 제외하지 않습니다. HTTP FastAPI도 AI Redis/Qdrant 장애를 조회별로 처리해 가능한 기능을 유지합니다.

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
| AI 작업 조정 | Qdrant/RunPod 접근 불가 | 판정 제외 | 해당 후처리/스토리 호출만 중단 |
| AI 작업 조정 | Backend 호출 기록 API 접근 불가 | 판정 제외 | 신규 VLM 호출 중단 |
| 임베딩 GPU | AI Redis/S3/Qdrant 접근 불가 | 실패 | ZSET 신규 선점 중단 |

Qdrant/RunPod와 Backend 호출 기록 API는 Kafka → ZSET 등록에 필요하지 않아, 장애가 나도 **Kafka 요청 접수는 유지합니다.** VLM 호출은 Backend의 승인/기록이 가능할 때만 재개합니다.

- **GPU Startup:** 모델 적재와 워밍업 성공 후 완료합니다.
- **GPU Liveness:** 복구 불가능한 CUDA 오류나 단계 제한/정리 유예를 넘긴 실행부 정지를 실패로 봅니다. 정상 추론과 외부 저장소 장애는 제외합니다.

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

API 호출과 MySQL/Kafka 복제가 여러 Node에 걸쳐 이어집니다. **Pod에 ENI의 VPC IP를 할당해, Node 간 터널 없이 같은 VPC 경로로 연결하는 방식**을 선택했습니다.

| 연결 방식 | 확장 시 이점과 제약 | 여담에서의 판단 |
| --- | --- | --- |
| **VPC IP 직접 연결** | Pod별 VPC IP 확보 필요 | Node 간 터널 없이 요청/복제 경로 구성 |
| Overlay | Pod 주소를 VPC 주소 소비와 분리 | 복제 장애 조사에 터널/MTU 확인, 외부 진입 경로 추가 |

별도 Pod 대역을 확보하는 대신 **VPC 주소를 Pod 수만큼 사용하는 제약**을 감수했습니다. AZ별 주소 수요에는 배포 교체분과 장애 재배치를 포함하고, Karpenter의 서버 후보도 **ENI/IP 한도와 Pod 수용량**으로 제한합니다.

<details>
<summary>연결 방식 비교: 여섯 구성 / Overlay / BGP</summary>

| 구성 | Pod IP와 기본 연결 | 정책 집행 |
| --- | --- | --- |
| VPC CNI + AWS NetworkPolicy | AWS VPC CNI / VPC IP | AWS 정책 기능 |
| VPC CNI + Calico | AWS VPC CNI / VPC IP | Calico |
| VPC CNI + Cilium chaining | AWS VPC CNI / VPC IP | Cilium |
| Cilium ENI | Cilium / VPC IP | Cilium |
| Cilium Overlay | Cilium / 별도 Pod 대역과 터널 | Cilium |
| Calico VXLAN | Calico / 별도 Pod 대역과 터널 | Calico |

Calico 단독 구성은 [EKS 설치 가이드의 VXLAN 구성](https://docs.tigera.io/calico/latest/getting-started/kubernetes/managed-public-cloud/eks)을 비교 대상으로 삼았습니다.

**Overlay의 주소 분리와 추가 운영**

Pod가 많고 VPC 주소 확장이 어려울 때 유리합니다.

여담은 작업별 단기 Pod 대신 상주 Worker를 사용하므로, 사진 유입량을 주소 부족의 근거로 삼지 않았습니다.

MySQL/Kafka 복제 장애 조사에 터널 연결과 MTU 확인을 추가하고, 외부/제어부에서 Pod로 들어오는 경로도 구성해야 해 제외했습니다. [터널 조건](https://docs.cilium.io/en/stable/network/concepts/routing/#encapsulation), [EKS 제어부 연결](https://docs.tigera.io/calico/latest/getting-started/kubernetes/managed-public-cloud/eks)

**BGP 경로 교환**

현재 Pod 주소는 VPC가 ENI에 연결된 주소로 전달합니다. 별도 Pod 대역의 경로를 Node/외부 라우터와 교환할 필요가 없어 BGP Peer를 추가하지 않았습니다. [Calico의 BGP 경로 교환](https://docs.tigera.io/calico/latest/networking/configuring/bgp)

</details>

**정책 구현: VPC CNI + AWS NetworkPolicy**

플랫폼이 Namespace/Pod Label과 Port 기준으로 정책을 관리합니다. 직접 연결 후보는 정책 위임, 장애 조사와 IP 관리 범위로 비교했습니다.

| 구성 | 비교한 차이 | 여담에서의 판단 |
| --- | --- | --- |
| **VPC CNI + AWS NetworkPolicy** | VPC IP 할당 / Node의 eBPF 정책 집행 | 역할별 허용 경로와 정책 로그로 운영 |
| VPC CNI + Calico | Tier별 정책 위임 | 서비스 팀에 정책 작성 권한을 위임하지 않아 이점이 작음 |
| VPC CNI + Cilium chaining | Hubble 연결 흐름 관측 | 연결 차단 조사에 AWS 정책 로그를 활용해 추가 구성 제외 |
| Cilium ENI | IP/정책 관리 통합, chaining 제약 해소 | IP 관리까지 대체할 기능 요구가 없음 |

**VPC CNI + AWS NetworkPolicy를 선택했습니다.** 차단은 AWS 정책 로그의 IP/Pod 대조로, 작업 지연은 작업 ID별 앱 로그로 조사합니다. [AWS 정책 로그](https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html#network-policy-logs)

<details>
<summary>정책 구현 후보의 IP 관리 / 위임 / 장애 조사</summary>

**Cilium ENI: IP 관리 주체**

Operator가 EC2 API로 ENI/IP를 확보하고 Node Agent가 Pod에 할당합니다.

Operator 장애 중에도 확보한 주소는 사용할 수 있지만, 새 Node나 추가 주소 확보는 지연될 수 있습니다. VPC 주소 제약은 그대로여서, 현재는 이 IP 관리 체계까지 운영할 이점이 작다고 판단했습니다. [ENI 관리](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/)

**Calico: 정책 위임**

플랫폼 공통 제한 아래 서비스 팀이 규칙을 작성하는 Tier 운영에 적합합니다. AWS도 관리자 정책을 제공하고, 여담은 플랫폼이 정책 변경을 전담하므로 별도 위임 체계를 추가하지 않았습니다. [Calico Tier](https://docs.tigera.io/calico/latest/network-policy/policy-tiers/tiered-policy), [AWS 관리자 정책](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)

**Cilium chaining: 연결 흐름 조사**

Hubble은 Pod/서비스 사이의 연결을 따라가며 조사하는 데 유리합니다. AWS 정책 로그로도 차단 위치를 조사할 수 있지만, IP와 Pod를 직접 대조해야 합니다.

여담은 이 조사 비용을 감수하고 AWS IP 할당과 Cilium 정책의 연동을 추가하지 않았습니다. 일부 L7 정책/IPsec 기능에는 chaining 제약도 있습니다. [Hubble](https://docs.cilium.io/en/stable/overview/intro/), [chaining 제약](https://docs.cilium.io/en/stable/installation/cni-chaining-aws-cni/)

**관측 도구의 운영 비용**

Calico도 Goldmane/Whisker로 Flow를 관측할 수 있어 관측 유무만으로 후보를 나누지 않았습니다.

선택한 AWS 정책 로그도 별도 활성화와 Agent CPU/수집 용량이 필요합니다. [Calico Flow](https://docs.tigera.io/calico/latest/observability/view-flow-logs), [AWS 로그 운영](https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html#network-policy-logs)

</details>

**IP 할당: Secondary IP**

현재 자원 요청량과 낮은 Pod 밀도에서는 Node당 IP 수용량 확대의 이점이 작아, **`/28` Prefix Delegation 대신 개별 Secondary IP를 선택했습니다.** [AWS IP 할당 방식 비교](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html)

<details>
<summary>Secondary IP의 주소 수요 산정</summary>

실행 중 Pod 외에 Node/ENI 주소와 Warm Pool, 배포/교체 중 중복 할당을 포함해 AZ별 Subnet 용량을 산정합니다. [VPC CNI 주소 관리](https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html)

</details>

### 10.2 배포 단위별 Service

Pod 교체/증설에도 같은 주소로 호출하려고 **요청 서버 여섯 개에 ClusterIP Service를 하나씩 뒀습니다.** 개별 Pod 선택은 필요 없어 Headless는 제외했고, 외부 공개에는 공용 ALB를 사용합니다.

Frontend SSR은 Backend Service, 검색/진행률은 `ai-http.ai:8000`으로 호출합니다. **Worker 네 개는 SQS/Kafka/Redis에서 작업을 가져오므로 수신용 Service를 두지 않습니다.**

<details>
<summary>API / MySQL / Kafka의 호출 대상 선택</summary>

| 호출 | 접속 주소 | 연결할 대상 |
| --- | --- | --- |
| Frontend SSR → 여행 API | `https://trip-api.trip:8080` | Ready인 API Pod 중 선택 |
| 여행 API → HTTP FastAPI | `https://ai-http.ai:8000` | Ready인 HTTP FastAPI Pod 중 선택 |
| 여행 API → MySQL | Primary Service | 승격 절차에서 승인한 쓰기 멤버 한 개 |
| Kafka 클라이언트 → Broker | Bootstrap 후 Broker별 주소 | 메타데이터가 안내한 Leader/Coordinator |

- **MySQL:** 여러 멤버를 임의 분산하지 않도록 Primary Service를 분리했습니다. 역할 전환은 [MySQL 승격 절차](#153-장애-전환과-교체)와 함께 수행합니다.

- **Kafka:** Bootstrap 연결 뒤 개별 Broker에도 도달해야 하므로, Broker별 식별 주소를 유지합니다. Headless Service와 Pod별 DNS는 Strimzi가 관리하며, [통신 정책](#193-pod-통신과-외부-연결)도 Bootstrap과 Broker Listener를 모두 허용합니다.

</details>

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

Service `port`/Pod `containerPort`는 표의 번호를 유지하고 HTTPS로 수신합니다. 포트 이름과 `targetPort`는 `https`로 통일해 VPC CNI NetworkPolicy의 포트/이름 일치 조건에 맞췄습니다. [AWS 적용 조건](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)

</details>

### 10.3 공용 ALB와 Ingress

**공용 ALB 한 개와 AWS Load Balancer Controller를 사용하고, WAF를 연결합니다.** 독립 배포와 장기 WebSocket을 운영하면서 공통 진입점의 TLS/연결 용량과 Proxy 자체 교체까지 관리하지 않으려는 선택입니다.

대신 Target 등록/상태 검사 시간을 배포에 반영하며, 경로별 요청/연결 제어의 자유도는 Proxy보다 줄어듭니다. [Target 동기화와 API 제한](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/scaling/)

**요청 연결 구성**

```mermaid
flowchart LR
  B[브라우저] -->|HTTPS / WebSocket| A[공용 ALB + WAF]
  A -->|HTTPS / 서비스별 Target Group| P[Frontend / API / WebSocket Pod IP]
  B -->|Presigned URL 업로드| S[S3]
  I[Namespace별 Ingress / Service] -.->|설정 참조| C[AWS Load Balancer Controller]
  C -.->|경로 규칙 / Target 동기화| A
```

| 연결 구간 | 구성 |
| --- | --- |
| 사용자 → ALB | A/B Public Subnet, ACM HTTPS 443, WAF Web ACL 연결, [80 → 443 전환](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/tasks/ssl_redirect/) |
| ALB → 요청 Pod | HTTPS로 재암호화, Service별 Target Group 5개, [`ip` Target](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#traffic-routing) |
| Cluster 내부 호출 | Service DNS/ClusterIP의 HTTPS, HTTP FastAPI는 내부 전용 |

**Backend/Health Check Protocol은 `HTTPS`**로 지정합니다. ALB는 Target 인증서를 검증하지 않으므로 이 구간은 전송 암호화와 ALB Security Group 접근 제한을 적용합니다. 내부 호출은 Namespace/Pod 정책과 클라이언트 인증서 검증을 사용합니다. [ALB의 Target TLS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)

<details>
<summary>ALB 직접 연결 / NLB + Proxy / ALB + Proxy 비교</summary>

**비교한 구성**

- **ALB 직접 연결:** 사용자 → ALB → 애플리케이션 Pod
- **NLB + Proxy:** 사용자 → NLB → Proxy → 애플리케이션 Pod
- **ALB + Proxy:** ALB의 외부 연결 처리 뒤 공통 정책을 집행. 두 계층을 함께 운영합니다.

**연결과 요청 보호**

| 요구 | ALB 직접 연결 | Proxy 구성 |
| --- | --- | --- |
| TCP/TLS 연결 폭증 | AWS가 외부 연결 수용/보호 | NLB 리스너에 따라 Proxy의 부담이 달라짐 |
| 같은 IP의 여러 계정 | API 초기 필터와 공유 카운터로 제한 가능 | 검증된 사용자별 제한을 API 이전에 집행 가능 |
| 폴링/검색의 과부하 | WAF 유입 제한 + API 처리 상한 | 진입점의 동시 요청/연결/대기 제어 추가 |
| WebSocket | ALB와 Socket 서버의 연결 수명 관리 | Proxy 연결/교체 관리도 추가 |

**배포와 운영**

| 요구 | ALB 직접 연결 | Proxy 구성 |
| --- | --- | --- |
| 독립/점진 배포 | Target 등록/상태 검사와 트래픽 분배 | Backend 목록 갱신과 트래픽 분배, Proxy 자체 교체 |
| Timeout/재시도 | API/클라이언트와 ALB 설정 조합 | 경로별 공통 정책 구성 |
| 팀별 경로 변경 | Ingress 또는 Gateway API | 구현체별 Ingress/Gateway API와 확장 리소스 |
| 장애 추적 | AWS 로그/지표와 앱 로그 연결 | Proxy 로그/지표와 앱 로그 연결 |

**배포 시 대상 갱신**

Proxy는 API 증감을 AWS 등록과 분리하지만, Proxy 자체의 증감에는 NLB Target 반영이 필요합니다. ALB/Proxy 모두 점진 배포를 구성할 수 있어 기능 유무로 후보를 나누지 않았습니다.

</details>

<details>
<summary>Proxy 후보별 정책 / Backend 갱신 / 운영 부담</summary>

| 후보 | 주요 구성 | 함께 관리할 부분 |
| --- | --- | --- |
| Envoy Gateway | JWT/공유 제한/동시 요청 정책 | Controller와 Envoy 별도 배포 |
| Contour | Envoy + HTTPProxy/Gateway API | 경로 위임/배포 구성 |
| HAProxy KIC | Pod별 연결/대기/능동 HTTP 검사 | JWT와 계정별 공유 제한 |
| Traefik | 동적 Backend / Middleware / Redis 제한 | JWT 검증 방식 |
| F5 NGINX OSS | V1 njs 경험 / Pod 직접 연결 | Reload와 이전 Worker 종료 |
| Kong | 인증/제한 플러그인 / DB-less | 필요한 기능의 라이선스 |
| Apache APISIX | 인증/제한 플러그인 | etcd 또는 Standalone 검증 |

**Backend 목록 갱신**

Envoy는 xDS, Traefik은 동적 설정으로 Backend 변경을 반영합니다.

HAProxy KIC도 3.4부터 Runtime API로 서버를 추가/제거해 이전 서버 슬롯 제약을 적용하지 않았습니다. [HAProxy 변경 조건](https://www.haproxy.com/documentation/kubernetes-ingress/community/configuration-reference/service/#scale-server-slots)

**NGINX의 장기 연결과 Reload**

F5 NGINX OSS의 Reload는 Pod 교체가 아닙니다. 이전 Worker가 기존 연결을 마무리하지만, 여러 서비스의 변경과 장기 WebSocket이 겹치면 Worker 세대와 Memory를 관리해야 합니다.

**NGINX 보완 구성**

ClusterIP 연결은 개별 Pod 분산 제어를 줄이고, Plus의 동적 API는 별도 제품 조건을 추가합니다. [Reload 동작](https://docs.nginx.com/nginx-ingress-controller/overview/design/), [ClusterIP 보완](https://docs.nginx.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-annotations/)

**여러 Proxy의 요청 제한 공유**

Envoy Gateway는 SecurityPolicy와 BackendTrafficPolicy로 JWT/요청 제한을 연결하며, 전역 제한에는 Rate Limit Service와 Redis 운영이 추가됩니다.

Traefik도 Redis 기반 분산 제한이 가능하므로 단일 Pod 제한만 가능한 후보로 제외하지 않았습니다. [Envoy 전역 제한](https://gateway.envoyproxy.io/docs/tasks/traffic/global-rate-limit/), [Traefik 분산 제한](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/ratelimit/)

**실제 송신 경로의 상태 검사**

Traefik의 일반 Kubernetes Service는 Ready/Endpoint 갱신 기반이며, 해당 CRD의 능동 `healthCheck`는 ExternalName에 한정됩니다.

ALB/Envoy/HAProxy는 실제 송신 경로의 상태 검사를 구성할 수 있어, 이 차이는 Traefik과 비교하되 HAProxy만의 장점으로 계산하지 않았습니다. [Traefik 적용 범위](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/crd/http/service/), [ALB 상태 검사](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html), [Envoy 정책](https://gateway.envoyproxy.io/docs/api/extension_types/), [HAProxy HTTP 검사](https://www.haproxy.com/documentation/kubernetes-ingress/community/configuration-reference/service/#check-http)

**Kong/APISIX의 설정 저장과 플러그인**

Kong/APISIX의 공통 인증과 계정별 제한도 여담에 적용할 수 있습니다.

Kong DB-less는 별도 설정 DB를 요구하지 않습니다. APISIX도 etcd 없는 구성이 있지만, 확인한 Ingress Controller 문서의 Standalone은 Experimental이므로 운영 구성을 구분했습니다. [Kong DB-less](https://developer.konghq.com/gateway/db-less-mode/), [APISIX 배포 방식](https://apisix.apache.org/docs/ingress-controller/concepts/deployment-architecture/)

**Envoy Gateway와 Contour의 경로 위임**

Envoy Gateway와 Contour는 같은 Proxy를 쓰므로 성능 우열로 나누지 않았습니다. 현재 공개 경로는 플랫폼 소유여서, Contour의 HTTPProxy 위임만으로 추가 이점을 얻지는 않습니다. [Envoy 운영 구성](https://gateway.envoyproxy.io/docs/tasks/operations/deployment-mode/), [Contour 경로 위임](https://projectcontour.io/docs/main/config/inclusion-delegation/)

</details>

**외부 공격과 과다 요청 방어**

V1에서는 연결 슬롯 고갈과 IP별 제한에 따른 정상 계정 차단을 겪었습니다. **ALB/WAF로 외부 유입을 줄이고, 계정별 제한은 Backend에서 집행합니다.** [V1 방어 기록](./nginx-defense-end-to-end-case-study.md#공유-ip-예산을-nginx-앞단에서-실제로-분리했다--468)

| 방어 위치 | 적용 범위 |
| --- | --- |
| ALB | 외부 TCP/TLS 연결 수용, SYN Flood 등 인프라 공격 완화 |
| AWS WAF | 공격 패턴/악성 IP 필터링, 경로별 과도한 HTTP 유입 제한 |
| Backend | 검증된 사용자별 공유 제한, 동시 처리/대기량 제한 |

공유 IP의 정상 사용자를 보호하려고 낮은 IP 한도를 전체 API에 적용하지 않았습니다. WAF는 대량 유입을 줄이고, 계정별 허용량은 [Backend 공유 제한](#194-인증과-요청-제한)으로 관리합니다. [ALB 방어 범위](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/elastic-load-balancing-bp6.html), [WAF 제한 특성](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-caveats.html)

<details>
<summary>Proxy를 추가하지 않은 이유와 WAF 적용 범위</summary>

**Proxy 도입 판단**

Proxy는 인증/제한 용량을 업무 서버와 분리하지만 자체 과부하도 관리해야 합니다. 여담은 S3 직접 업로드와 Kafka 비동기 처리로 대용량 본문/추론 대기를 분리했고, 사용자별 제한도 Backend에서 공유하므로 공통 Proxy를 추가하지 않았습니다.

**WAF 적용**

- 로그인/OAuth 등 공개 경로와 보호 API를 구분해 규칙을 적용합니다. Cookie 존재만으로 검사에서 제외하지 않습니다.
- Header/Cookie 원문은 위조할 수 있으므로, 이를 집계하는 규칙을 인증된 사용자별 제한으로 사용하지 않습니다. [WAF 집계 키](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)
- WebSocket은 HTTP Handshake에 WAF 검사를 적용하고, 연결 후 메시지 제한은 WebSocket 서버에서 처리합니다. [Handshake와 데이터 전송 구분](https://www.rfc-editor.org/rfc/rfc6455.html#section-1.2)

</details>

**ALB 공유와 변경 권한**

서비스별 ALB의 기본 비용을 줄이려고 한 개를 공유했습니다.

<details>
<summary>공용 진입점의 비용 비교 조건</summary>

| 구성 | 합산할 비용 |
| --- | --- |
| ALB 직접 연결 | ALB 시간 요금 + LCU |
| NLB + Proxy | NLB 시간 요금 + NLCU + Proxy 실행 용량 |

- **TLS 종료 위치:** NLB에서 TLS를 종료하면 ACM을 사용할 수 있고, TCP로 전달해 Proxy에서 TLS를 종료하면 연결 과금과 Proxy CPU/인증서 운영 조건이 달라집니다.
- **집계할 부하:** 활성/신규 연결 수와 요청/응답 Byte를 함께 비교하며, S3 직접 업로드 원본은 제외합니다. [NLB TLS 종료](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-listeners.html), [과금 기준](https://aws.amazon.com/elasticloadbalancing/pricing/)

전체 비용은 산정하지 않았으므로 ALB의 가격 우위는 선택 근거에서 제외했습니다.

</details>

공용 ALB의 경로 변경은 다른 서비스에도 영향을 주므로 **IngressGroup 변경은 플랫폼만 수행합니다.**

- **Ingress:** Frontend/인증/여행/사진 Namespace에 하나씩 두고 같은 [IngressGroup](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#ingressgroup)에 연결합니다. `trip`은 여행 API와 WebSocket 경로를 나눕니다.
- **Controller:** Target 동기화 중단을 줄이려고 A/B의 `system` Node에 분산합니다.

<details>
<summary>경로 관리: Ingress와 Gateway API</summary>

현재 공개 경로는 플랫폼이 관리하므로 Ingress를 유지했습니다. Gateway API의 팀별 경로 위임은 ALB에서도 지원하므로, Envoy만의 선택 근거로 사용하지 않았습니다. [AWS Gateway API](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/gateway/)

</details>

| 상황 | 요청 경로에 미치는 영향 |
| --- | --- |
| 한 AZ의 Pod 중단 | 다른 AZ의 정상 Target으로 전달. 전환 중 요청 재시도/Socket 재연결 필요 |
| Controller 또는 Kubernetes API 중단 | 기존 ALB 경로는 작동하지만 새 Target 등록/경로 변경은 지연 |

### 10.4 WebSocket 연결 유지와 재연결

수정 내용은 여행 데이터에 저장하므로, **배포 중 Socket 종료를 허용하고 재접속/재조회로 복구합니다.**

ALB 유휴 만료보다 짧은 간격으로 Socket Ping을 보내 연결을 유지합니다. 배포 시에는 새 연결을 멈추고 재접속을 안내하며, 클라이언트의 동시 재접속은 지터로 분산합니다.

<details>
<summary>Socket 연결 유지 시간</summary>

- ALB Idle Timeout **120초**, Socket Ping **30초**로 유휴 만료를 방지합니다. [ALB 유휴 시간](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html#connection-idle-timeout)

</details>

App Redis Pub/Sub의 실제 구독 상태를 신규 연결의 준비 조건에 포함했습니다.

- **구독 단절:** 신규 Handshake를 거부하고 Redis에 재연결합니다. 기존 연결에는 기능 저하를 알리고, ALB 제외 중 끊긴 연결은 재접속합니다.
- **구독 복구:** 유지된 연결에도 재조회를 안내합니다.

**과거 알림의 저장/재전달은 구성하지 않았습니다.** Redis 접근 불가 상태에서 신규 연결의 인증을 우회하지 않습니다. [Pub/Sub 전달 특성](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics)

## 11. Pod와 Node 자동 확장

**폴링과 Socket 연결, 작업 적체에 맞춰 Pod를 늘리고, 배치할 자원이 부족하면 Node를 추가합니다.**

![Pod와 Node 자동 확장](./assets/architecture/integrated-v3/02-yeodam-v3-autoscaling.png)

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

- **사진 ZSET → GPU 확장:** ZSET 등록 후 Kafka를 Commit하므로 Lag에는 GPU 적체가 나타나지 않습니다. 상태/Lease로 실행 중 항목을 뺀 대기 수/최장 대기 시간을 Exporter와 [Prometheus Scaler](https://keda.sh/docs/latest/scalers/prometheus/)로 읽습니다. `ZCARD` 전체 값은 쓰지 않습니다.
- **스토리 ZSET → 확장 제외:** VLM 한 대의 동시 호출을 Lease 하나로 제한하므로, 조정 Worker 증설로 처리율이 늘지 않습니다.

지표 누락을 적체 0으로 처리하지 않습니다. GPU Scaler의 지표 오류가 이어지면 **Fallback 2 Pod**를 적용하고, 정상 측정이 회복된 뒤 다시 적체에 따라 조절합니다. [지표 장애 처리](#243-관측-장애와-보존)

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

CPU request 변경이 HPA 사용률 기준까지 바꾸지 않도록, **10개 Deployment의 VPA는 `updateMode: Off`로 권고만 수집합니다.** [HPA 병행 조건](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/faq.md#how-can-i-configure-vpa-to-manage-only-specific-resources)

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

최장 대기 시간과 월간 적체 증가량으로 두 대 상한을 검증합니다. CPU 전처리가 포화된 경우에는 GPU 증설보다 전처리 분리를 검토합니다.

## 13. 영속 볼륨 공통 구성

Kafka 로그와 MySQL/Qdrant의 쓰기/색인 부하를 용량 증설과 별도로 조정하려고, **영속 디스크는 gp2 대신 암호화 gp3 EBS를 선택했습니다.** [EBS 유형과 성능](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)

**Pod 배치 AZ에 볼륨을 만들고 PVC 삭제 후에도 EBS를 보존합니다.** 삭제 실수를 줄이는 대신 보존 볼륨의 재연결/삭제와 비용은 직접 관리합니다.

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

**전용 `kafka` MNG에서 Strimzi를 사용합니다.** Broker/Topic/계정을 `KafkaNodePool`/`KafkaTopic`/`KafkaUser`로 선언해 서비스와 같은 변경 절차를 적용합니다. [Strimzi 구성 관리](https://strimzi.io/docs/operators/latest/full/overview)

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

**기존 작업을 마친 뒤 새 Cluster로 전환하며 메시지 이력은 복사하지 않습니다.** AI Redis의 잔여 작업까지 확인하려고 Kafka Lag 해소와 MySQL 결과 반영을 함께 검사합니다.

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

멤버별 PVC를 유지하고 EKS/EBS CSI의 재생성/재연결 절차를 사용하려고 **MySQL Pod 두 개를 StatefulSet으로 관리합니다.**

| 항목 | 구성 |
| --- | --- |
| 실행/배치 | MySQL Pod 2개, A/B의 DB 전용 Node |
| 저장소 | 멤버별 독립 gp3 EBS PVC |
| 접속 | 멤버 식별용 Headless Service, Primary 접속용 Service |
| 버전 교체 | StatefulSet `OnDelete`, 운영자가 교체 순서 통제 |

**Primary Service의 쓰기 대상은 운영자가 승격한 멤버로 변경합니다.** 역할을 Pod 이름에 고정하지 않습니다.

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

작업/Outbox를 다른 AZ에도 보존하려고 **Replica의 로그 보존 ACK 후 Commit하는 반동기 복제**를 적용했습니다. ACK 대기만큼 응답 지연을 감수합니다. [반동기 복제](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html)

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

복제본에도 전파되는 잘못된 수정/삭제와 두 멤버의 동시 손상에 대비해, **Full Backup/Binary Log를 S3에 보존하고 별도 MySQL에서 복원을 검증합니다.**

## 16. App Redis 운영

App Redis는 로그인 세션/Refresh Token, WebSocket 알림과 사용자별 요청 제한 상태를 담당합니다. Access Token 검증도 세션을 조회하므로 **장애 시 조회/업로드 인증까지 중단됩니다.**

인증을 자동 복구하려고 **Redis Primary/Replica 2 Pod와 Sentinel 3 Pod**를 구성했습니다.

### 16.1 StatefulSet과 AZ 배치

Redis와 Sentinel의 교체를 분리하려고 **StatefulSet과 Pod를 나눴습니다.**

**Sentinel은 세 AZ에 한 개씩 둡니다.** A/B의 2+1 배치와 달리 어느 AZ를 잃어도 과반수 두 개를 유지합니다.

C의 Sentinel은 전용 Node 비용을 줄이려고 Kafka Node를 공유하며, Broker 자원 외에 Sentinel 자원을 추가 예약합니다.

<details>
<summary>Redis/Sentinel 배치와 상태 보존 설정</summary>

| 구성 | Pod 수 | 정상 배치 |
| --- | ---: | --- |
| App Redis | 2 | A/B의 `data` MNG Node에 각각 1개 |
| Sentinel | 3 | A/B의 `system`, C의 `kafka` Node에 각각 1개 |

Redis는 멤버별 데이터 PVC와 Headless Service를 사용하고, Pod 이름에 Primary 역할을 고정하지 않습니다.

Primary/선출 정보를 재시작 후에도 보존하려고 **멤버별 설정 PVC**를 둡니다. Sentinel이 갱신할 수 있는 파일로 저장합니다. [Sentinel 설정 보존](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/#running-sentinel)

</details>

<details>
<summary>App Redis와 Sentinel의 Probe</summary>

Redis의 로컬 복구와 Sentinel의 장애 판단을 분리했습니다. **정족수나 복제 링크 단절을 Liveness에 넣어 정상 감시자와 복제본까지 재시작하지 않습니다.**

| 검사 | App Redis | Sentinel |
| --- | --- | --- |
| Startup | 저장 파일 로딩 후 인증된 `PING` 성공 | 인증된 `PING`, 감시 이름 등록 |
| Readiness | 로딩/역할/쓰기 상태 정상 | `PING`, 해당 감시 정보 조회 성공 |
| Liveness | 로컬 명령 처리 응답 | 로컬 명령 처리 응답 |

- **Redis 준비 조건:** `ROLE`과 구성된 역할이 일치하고, 영속화 오류로 쓰기를 거부하지 않아야 합니다.
- **Sentinel 준비 조건:** `SENTINEL MASTER`로 감시 정보를 조회합니다. `CKQUORUM` 실패는 자동 전환 경보이며 재시작 조건이 아닙니다. [Sentinel 운영 조건](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)

Health 계정은 조회 명령만 허용합니다. `NOAUTH` 등 인증 오류는 준비 실패/설정 복원으로, 무응답은 [Liveness 시간 예산](./v3-design-calculation-notes.md#66-저장소-probe-초기-예산) 초과 시 재시작으로 처리합니다.

</details>

### 16.2 장애 전환과 클라이언트 연결

**조회/업로드 인증의 중단 시간을 줄이려고 Sentinel 자동 승격을 사용합니다.** 클라이언트는 승격된 Primary에 재연결합니다.

- **인증:** 현재 Primary로만 조회하고, 전환 중 접근 실패에는 인증을 우회하지 않습니다.
- **WebSocket:** 새 Primary에 재연결해 구독을 복구합니다.

<details>
<summary>Sentinel 승격과 클라이언트 재연결 설정</summary>

1. Sentinel의 장애 판단 정족수를 `2`로 두고, 과반수의 승인을 받아 Replica를 승격합니다.
2. Backend와 WebSocket의 Redis 클라이언트는 Sentinel 세 주소와 감시 이름으로 현재 Primary를 찾습니다.
3. 전환 후 연결을 새 Primary로 갱신하고, WebSocket의 Pub/Sub 구독도 복구합니다. Redis Pod 재시작 시에는 현재 Primary를 확인해 역할을 복원합니다.

Primary/Replica를 함께 선택하는 일반 Service는 사용하지 않습니다. [Sentinel 클라이언트의 재연결](https://redis.io/docs/latest/develop/reference/sentinel-clients/#handle-reconnections)

</details>

### 16.3 유지보수와 보장 범위

**Redis는 Replica의 복제 회복을 확인한 뒤 Primary를 전환하고, Sentinel은 과반수를 유지하며 한 개씩 교체합니다.** 다음 Node 교체도 복제와 감시 과반수가 회복된 뒤 진행합니다.

비동기 복제의 최근 변경 유실은 감수합니다. **로그인뿐 아니라 로그아웃/Token 폐기도 유실될 수 있어**, 승격 후 인증 상태를 점검합니다. [복제 한계](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/#fundamental-things-to-know-about-sentinel-before-deploying)

<details>
<summary>StatefulSet 교체와 PDB 설정</summary>

- **계획된 교체:** StatefulSet은 `OnDelete`로 두고, Redis의 현재 Replica부터 교체해 복제 회복 후 Primary 전환을 진행합니다. Sentinel도 한 개씩 교체합니다.
- **Node Drain:** Redis PDB는 `minAvailable: 1`, Sentinel은 `minAvailable: 2`로 동시 퇴거를 제한합니다. 다음 Node는 복제와 과반수 회복을 확인한 뒤 교체합니다.
- **승격 후 복구:** 이전 Primary는 새 Primary의 Replica로 재편입하고, 복제 회복과 Sentinel의 Primary 인식 일치를 확인합니다.

</details>

## 17. AI Redis 운영

사진/스토리 ZSET, 진행률/Lease와 취합 상태는 **AI Redis StatefulSet 1 Pod + PVC/AOF**에 저장합니다. 소실 작업은 Backend가 재발행합니다.

### 17.1 App Redis와 다른 가용성 기준

| 구분 | 장애 영향 | 선택 |
| --- | --- | --- |
| App Redis | 인증이 필요한 조회/업로드 접수 중단 | Replica와 Sentinel 자동 전환 |
| AI Redis | AI 처리와 진행률 지연 | 단일 Pod, 상태 복원과 작업 재접수 |

MySQL/S3로 재처리할 수 있어 **복제본 대신 AI 지연과 재계산을 허용했습니다.** 재구축이 인증에 영향을 주지 않도록 App Redis와 Pod/PVC를 분리했습니다.

### 17.2 단일 Pod와 AOF 복원

**AOF 복원으로 재시작 후 재계산을 줄입니다.** 미기록 변경이나 PVC를 잃으면 Backend가 재발행합니다. [Redis AOF](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

**AZ 복구나 수동 재구축까지 AI 처리/진행률 지연을 허용합니다.** 복제본이 없고 EBS도 AZ에 묶여 있어 자동 AZ 전환은 하지 않습니다. [EBS AZ 제약](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)

<details>
<summary>단일 Redis 실행 설정과 PVC 재연결</summary>

| 항목 | 구성 |
| --- | --- |
| 실행/배치 | StatefulSet 1 Pod, A/B 중 한 `data` MNG Node |
| 저장소 | gp3 EBS PVC 1개, AOF 데이터 디렉터리 저장 |
| 접속 | 단일 Redis를 대상으로 하는 내부 Service |
| 버전 교체 | `OnDelete`, 재시작 중 AI 처리 지연 허용 |

Node 장애 시 이전 실행의 종료와 볼륨 분리를 확인한 뒤 같은 AZ의 Node에 연결합니다.

</details>

<details>
<summary>AI Redis의 AOF 복구와 Probe</summary>

| 검사 | 성공 조건 |
| --- | --- |
| Startup | AOF 로딩 완료 후 인증된 `PING`의 `PONG` |
| Readiness | 로딩 완료, 쓰기 역할, `aof_last_write_status` 정상 |
| Liveness | 로컬 Redis 명령 처리 응답 |

AOF 쓰기 실패 시 신규 작업 등록/선점을 멈추고 디스크와 영속화 오류를 복구합니다. AOF 로딩에는 [별도의 Startup 예산](./v3-design-calculation-notes.md#66-저장소-probe-초기-예산)을 배정해 복구 중 재시작을 줄였습니다. [Redis 영속화 상태](https://redis.io/docs/latest/commands/info/)

</details>

### 17.3 상태 복원과 작업 재발행

Redis 등록 전 실패한 요청은 Offset을 Commit하지 않아 Kafka에서 다시 받습니다. **ZSET 등록 뒤 Commit한 작업이 사라지면, Backend가 MySQL 기록으로 찾아 재접수합니다.**

- **재접수 대상:** 처리 상한을 넘겼고 대기/실행/취합/발행 대기 상태와 유효 Lease가 모두 없는 미완료 작업. 같은 작업/Batch ID를 유지합니다.
- **접근 장애:** 조회 실패를 소실로 보지 않고 신규 선점/호출을 중단합니다. 실행 불명인 RunPod 호출은 확인 전 재호출하지 않습니다.

<details>
<summary>상태 복원, 소실 확인과 재접수 절차</summary>

1. **Redis 복원:** 보존된 PVC/AOF로 재시작하고, 저장소를 잃었다면 Redis를 재구축합니다. 클라이언트 연결과 대기/실행 상태를 확인합니다.
2. **미완료 작업 확인:** Backend의 재접수 `CronJob`이 MySQL에서 작업별 처리 상한을 넘긴 미완료 작업을 찾습니다.
3. **소실 판정:** HTTP FastAPI로 대기/실행/결과 취합/발행 대기 상태와 유효한 Lease가 모두 없는지 확인합니다.
4. **재접수:** 소실이 확인된 작업만 같은 `jobId`/`batchId`로 Outbox에 등록해 재발행합니다. 스토리는 [MySQL의 VLM 호출 기록](#224-vlm-작업-선점과-중복-호출)도 확인해 결과 불명 호출을 보류하며, Backend의 결과 반영은 작업 ID로 중복을 막습니다.

`concurrencyPolicy: Forbid`로 CronJob 중첩 실행을 막고, 재실행 중복은 작업 ID로 제한합니다. [CronJob 실행 정책](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#concurrency-policy)

</details>

## 18. Qdrant 운영

Qdrant는 검색과 스토리용 사진 선별에 필요한 벡터를 저장합니다. **단일 Pod + PVC로 운영하며 Snapshot은 S3에 보관합니다.**

### 18.1 검색 중단을 허용한 단일 구성

복제본 비용 대신 **검색/스토리의 일시 중단과 벡터 재계산을 감수했습니다.** PVC/Snapshot으로 복구합니다.

- **사용자 요청:** 로그인, 기존 앨범 조회와 업로드 접수는 유지합니다.
- **진행 작업:** 신규 벡터 저장 성공 전에는 Batch를 완료 처리하지 않습니다.
- **완료된 여행:** 미완료 작업 재발행으로 복구되지 않아 별도 재색인합니다.

### 18.2 PVC와 S3 Snapshot

Pod/PVC 동시 유실에 대비해 **Snapshot의 S3 업로드 확인까지 백업 완료 조건으로 삼았습니다.**

<details>
<summary>Qdrant 실행/저장 설정과 Snapshot 보존 정보</summary>

| 항목 | 구성 |
| --- | --- |
| 실행 | `data` MNG의 StatefulSet 1 Pod, 내부 Service로 접속 |
| 저장소 | gp3 EBS PVC에 Qdrant 데이터 디렉터리 보존 |
| 백업 | 정기 `CronJob`으로 Collection Snapshot 생성 후 S3 전송 |
| 버전 교체 | `OnDelete`, 교체 전 백업 확인 후 일시 중단 |

Pod 교체 시 기존 PVC를 재사용합니다. Node 장애에는 이전 실행의 종료와 볼륨 분리를 확인한 뒤 같은 AZ에서 연결하고, AZ 간 자동 전환은 구성하지 않습니다.

복원/색인 보정을 위해 Collection/모델/Qdrant 버전과 백업 시점을 기록합니다. [Qdrant Snapshot](https://qdrant.tech/documentation/operations/snapshots/)

</details>

<details>
<summary>Qdrant Probe와 복원 중 접속 차단</summary>

| 검사 | 성공 조건 |
| --- | --- |
| Startup | 로컬 `/readyz` 성공으로 데이터/WAL 로딩 후 요청 수신 가능 확인 |
| Readiness | `/readyz` 성공, 필수 Collection/벡터 설정 확인, 복원 중단 상태 해제 |
| Liveness | 로컬 `/livez` 응답 |

검색/Collection 오류만으로 재시작하지 않습니다. Index 최적화는 Readiness 실패에서, S3 접근은 Probe에서 제외했습니다. [Qdrant Readiness](https://api.qdrant.tech/api-reference/service/readyz), [Liveness](https://api.qdrant.tech/api-reference/service/livez)

복원 전 유지보수 상태로 검색/쓰기를 막습니다. **이 상태는 PVC에 보존하고 새 PVC도 차단 상태로 시작해, 재생성만으로 접속이 열리지 않게 합니다.**

</details>

### 18.3 재시작과 색인 복구

- **PVC 정상:** 기존 데이터로 재시작해 Collection/모델 버전, 벡터 조회와 검색을 검사합니다.
- **PVC 유실/손상:** 쓰기 중단 → Snapshot 복원 → 백업 이후 변경 보정 → 검증 후 재개

누락된 검색 결과를 제공하지 않도록 **백업 이후 변경의 재계산이 끝날 때까지 검색 재개를 늦춥니다.**

<details>
<summary>완료된 여행까지 포함한 색인 복구 절차</summary>

1. **쓰기 중단:** 일반 벡터 쓰기를 멈추고, 정상 S3 백업과 복원에 호환되는 Qdrant 버전을 선택합니다.
2. **Snapshot 복원:** 새 PVC와 Qdrant에 Collection을 복원하고 모델 버전과 벡터 조회를 확인합니다.
3. **백업 이후 보정:** 현재 MySQL 사진 정보와 대조해 누락/변경 벡터를 재색인하고, 삭제된 사진의 벡터를 제거합니다. 필요한 벡터는 S3 원본과 해당 모델 버전으로 재임베딩합니다.
4. **서비스 재개:** 완료된 여행도 포함해 사진 ID/모델 버전과 검색 결과를 검증한 뒤 일반 쓰기와 검색/스토리 생성을 재개합니다.

</details>

## 19. 권한과 네트워크

### 19.1 팀 배포 권한

GitOps와 수동 변경의 충돌을 막으려고 **평시 직접 수정은 제한하고 배포 PR로 변경합니다.**

- **서비스 팀:** 자기 서비스의 배포 PR, 소유 Namespace의 상태/로그 조회
- **플랫폼:** 공용 진입 경로, Node/저장소/확장 도구, Namespace/권한 정책과 긴급 조작

다른 실행 계정이나 Node를 선택하는 우회는 **Admission 정책으로 ServiceAccount/Secret 참조와 배치 조건을 검사해 차단합니다.**

<details>
<summary>서비스 팀의 리소스/동작별 RBAC</summary>

`frontend`/`auth`/`trip`/`photo`/`ai`에 각각 `service-viewer` Role을 만들고 해당 팀 그룹만 RoleBinding으로 연결합니다. Namespace 전체 관리자 권한이나 와일드카드 권한은 부여하지 않습니다.

| 대상 | 허용 동작 | 제한 |
| --- | --- | --- |
| Deployment/Service | `get`, `list`, `watch` | 소유 Namespace 안에서 조회 |
| ConfigMap | `get`, `list`, `watch` | 소유 Namespace의 비밀이 아닌 설정 조회 |
| Pod/ReplicaSet/Event | `get`, `list`, `watch` | 장애/교체 상태 조회 |
| `pods/log` | `get` | 소유 Namespace의 로그 조회 |

리소스 생성/수정/삭제와 `exec`/`attach`/`portforward`는 평시 팀 Role에서 제외합니다. 장애 대응에는 플랫폼이 대상과 동작을 제한한 임시 권한을 부여하고, 작업 기록을 남긴 뒤 회수합니다.

Secret/ServiceAccount, Role/RoleBinding, Quota/LimitRange, HPA/ScaledObject, PVC/StatefulSet과 공용 Ingress는 플랫폼만 변경합니다. `bind`/`escalate`/`impersonate`도 팀에 부여하지 않습니다. [RBAC의 이름 제한과 권한 상승 방지](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

</details>

<details>
<summary>Deployment 수정으로 우회할 수 없는 실행 조건</summary>

`ValidatingAdmissionPolicy`/Binding으로 Deployment Template과 생성되는 Pod를 검사하며, 위반 요청은 거절합니다. 정책은 플랫폼이 관리합니다.

- **실행 계정/비밀값:** 승인된 ServiceAccount/Secret만 허용하며, 미승인 API 토큰 투영도 차단합니다.
- **배치:** 역할별 Node Selector/Affinity/Toleration/PriorityClass를 유지합니다. `nodeName` 직접 지정과 통신 정책용 Label 변경도 금지합니다.
- **실행 환경:** 애플리케이션 Namespace에는 고정한 Kubernetes 버전의 Pod Security `restricted` 정책을 적용합니다. Host Network/HostPath와 Privileged 실행은 허용하지 않습니다. 드라이버/Controller는 플랫폼 Namespace에서 별도 관리합니다.
- **공개 경로/설정:** Service는 승인된 Selector/Port와 `ClusterIP`를 유지하고, ConfigMap은 `immutable: true`를 요구합니다. 공용 ALB를 우회하는 Service 공개는 허용하지 않습니다.
- **Replica:** 자동 확장 대상의 Git 선언에서는 `replicas`를 제외하고, HPA/KEDA와 플랫폼의 승인된 조작으로 관리합니다. 자원값은 LimitRange/Quota를 함께 통과해야 합니다.

정상 배포 허용과 다른 팀 Secret/ServiceAccount/Node로의 변경 거절을 함께 시험합니다. [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)

</details>

### 19.2 Pod의 AWS 권한

**[EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)로 AWS 권한을 배포 단위별로 분리합니다.** Node 권한을 공유하지 않고 Namespace/ServiceAccount에 IAM Role을 연결합니다.

- **Kubernetes API:** 앱 계정에 권한을 주지 않고 `automountServiceAccountToken: false`를 적용합니다. Pod Identity 전용 토큰은 별도로 사용합니다.
- **Node 권한:** S3 원본 읽기/SQS 삭제를 제외하고 앱의 IMDS 접근을 제한합니다. AWS 접근이 없는 앱에는 IAM Role을 연결하지 않습니다.
- **저장소:** Kafka는 `KafkaUser`/ACL, MySQL/Redis/Qdrant는 전용 계정으로 인증합니다.

업무용 AWS 권한은 세 역할에만 부여합니다.

- **사진 API:** 업로드 URL 발급/객체 확인, 변환 SQS 발행
- **사진 변환 Worker:** SQS 수신/삭제/Visibility 연장, S3 입력 읽기/변환 결과 저장
- **GPU Worker와 모델 initContainer:** 원본/변환/고정 모델 읽기, AI 산출물 저장

<details>
<summary>10개 배포 단위의 ServiceAccount와 AWS 권한</summary>

| Namespace / ServiceAccount | 실행 역할 | AWS 권한 |
| --- | --- | --- |
| `frontend / frontend-web` | Frontend | 없음 |
| `auth / auth-api` | 회원/인증 API | 없음 |
| `trip / trip-api` | 여행 API | 없음 |
| `trip / trip-result-worker` | Backend 결과 반영 Worker | 없음 |
| `trip / trip-ws` | WebSocket | 없음 |
| `photo / photo-api` | 사진 API와 사진 Outbox 발행 | 원본 경로 `s3:GetObject`/`PutObject`, 변환 Queue `sqs:SendMessage` |
| `photo / photo-converter` | 사진 변환 Worker | 원본 `GetObject`, 변환 결과 `PutObject`, 변환 Queue 수신/삭제/Visibility 연장/속성 조회 |
| `ai / ai-http` | HTTP FastAPI | 없음 |
| `ai / ai-coordinator` | AI 작업 조정 Worker | 없음 |
| `ai / ai-embedding` | GPU Worker와 모델 initContainer | 원본/변환/고정 모델 `GetObject`, AI 산출물 경로 `PutObject` |

S3는 역할별 Bucket/Prefix, SQS는 변환 Queue ARN으로 제한합니다. GPU 모델 읽기는 배포/복원 버전만 허용하고, 삭제와 Bucket 전체 쓰기는 금지합니다. 사진 API는 객체 확인/URL 발급에 필요한 작업만 허용합니다.

`default` 계정은 사용하지 않습니다. 플랫폼이 계정/Pod Identity 연결을 관리하고, 팀은 승인된 계정만 사용합니다. 지원 SDK의 기본 자격 증명 체인을 쓰며 장기 AWS Key는 저장하지 않습니다. [전용 ServiceAccount](https://docs.aws.amazon.com/eks/latest/best-practices/identity-and-access-management.html), [Pod Identity 토큰](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.html)

</details>

<details>
<summary>정기 작업과 공통 Controller의 권한</summary>

| 실행 역할 | 별도 계정/허용 범위 |
| --- | --- |
| Backend 재접수 CronJob | `trip-reconciler`, Kubernetes/AWS 권한 없음. MySQL 작업/Outbox와 AI HTTP 조회만 허용 |
| MySQL Backup | `mysql-backup`, 백업 Prefix 쓰기/업로드 확인. DB Backup 계정은 별도 |
| Qdrant Snapshot 백업 | `qdrant-backup`, 백업 Prefix 쓰기/업로드 확인. Qdrant Snapshot API 계정은 별도 |
| 수동 복원 Job | `storage-restore`, 선택한 백업 Prefix 읽기. 작업 종료 후 임시 권한 회수 |
| KEDA SQS 인증 | `keda-operator` 계정, 변환 Queue의 `GetQueueAttributes`. 메시지 수신/삭제는 불허 |
| Karpenter Controller | 해당 Cluster의 EC2 생성/종료. `iam:PassRole`은 승인된 Node Role만 |
| EBS CSI / VPC CNI | 각 Add-on 전용 계정에 볼륨/ENI 관리 권한. Node 공용 Role과 분리 |
| AWS Load Balancer Controller | 전용 계정, 해당 Cluster의 ALB/Target Group 관리 |
| External Secrets Operator | 전용 계정, 허용한 Secret ARN의 `GetSecretValue`/`DescribeSecret` |
| Loki / Tempo | 각각 전용 계정, 해당 관측 Prefix의 S3 읽기/쓰기/보존 정책에 필요한 삭제만 허용 |
| Prometheus / Alloy | 업무용 AWS 권한 없음. Kubernetes 대상 발견은 읽기 전용, 업무 저장소 접속은 Exporter 계정으로 분리 |
| Strimzi | 전용 계정과 제공 RBAC. Kafka Namespace의 Broker/Topic/User 관리, 업무용 S3/SQS 권한 없음 |

S3 업로드 확인의 `GetObject`도 해당 백업 Prefix로 제한합니다. 복원 계정에 운영 데이터 삭제 권한은 주지 않습니다.

EC2/ELB 변경은 Cluster 태그/리소스 조건으로 제한합니다. 조회에 필요한 `Resource: *` 때문에 변경 권한까지 넓히지 않습니다. Controller 전용 RBAC/API 토큰은 애플리케이션에 부여하지 않습니다.

</details>

### 19.3 Pod 통신과 외부 연결

**애플리케이션 허용 경로**

**Ingress/Egress 기본 차단 후 역할별 연결만 허용합니다.** 출발/목적지의 Namespace/역할 Label과 수신 Port를 양쪽 정책에 지정합니다.

| 출발 | 내부 허용 대상 | AWS/외부 허용 대상 |
| --- | --- | --- |
| Frontend | 회원/인증, 여행, 사진 API | — |
| 회원/인증 API | MySQL, App Redis/Sentinel | OAuth 제공자 API |
| 여행 API | MySQL, App Redis/Sentinel, HTTP FastAPI | — |
| 사진 API | MySQL, App Redis/Sentinel | S3, 변환 SQS |
| WebSocket | App Redis/Sentinel | — |
| HTTP FastAPI | AI Redis, Qdrant | — |
| 사진 변환 Worker | Kafka | SQS, S3 |
| Backend 결과 반영 Worker | Kafka, MySQL, App Redis/Sentinel | — |
| AI 작업 조정 Worker | Kafka, AI Redis, Qdrant, 여행 API의 내부 호출 기록 경로 | RunPod |
| 임베딩 GPU Worker | AI Redis, Qdrant | S3 |

- **Kafka 발행:** Backend에서는 Outbox 발행 주체에만 추가 허용합니다.
- **Kafka 접속:** Bootstrap과 모든 Broker의 Client Listener를 허용하고, 복제/Controller Port는 업무 Pod에 열지 않습니다.

<details>
<summary>저장소 복제와 복구 작업의 허용 경로</summary>

| 출발 | 허용할 대상/Port |
| --- | --- |
| MySQL 멤버 | 다른 MySQL 멤버의 복제 Listener |
| App Redis 멤버 | 다른 App Redis 멤버의 TCP 6379 |
| Sentinel | App Redis 두 멤버의 TCP 6379, 다른 Sentinel의 TCP 26379 |
| Kafka Broker/Controller | 같은 Kafka Cluster의 복제/정족수 Listener |
| MySQL Backup | MySQL, S3 백업 경로 |
| Qdrant Snapshot 백업 | Qdrant Snapshot API, S3 백업 경로 |
| 수동 복원 Job | 선택한 S3 백업 경로 |
| Backend 재접수 CronJob | MySQL, HTTP FastAPI |

MySQL/App Redis는 승격 후에도 연결되도록 **두 멤버를 모두 허용 대상**에 포함합니다. 현재 Primary의 Pod IP만 고정하지 않습니다.

</details>

공개 수신은 **ALB → Frontend/API/WebSocket의 Target Port**만 허용합니다. ALB용 Security Group 규칙은 ALB Security Group을 소스로 두고, 내부 호출용 규칙과 구분합니다. Pod 정책에도 ALB 소스 주소 범위와 내부 호출 역할을 각각 반영합니다.

**정책 적용과 변경**

- **기동 전 차단:** VPC CNI Add-on의 `enableNetworkPolicy=true`와 `NETWORK_POLICY_ENFORCING_MODE=strict`를 함께 적용합니다. 기본 차단/역할별 허용 정책과 DNS/인증 경로를 Pod보다 먼저 준비합니다. [AWS 적용 설정](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html)
- **내부 허용 규칙:** 각 Peer의 `namespaceSelector`와 `podSelector`를 같은 항목에 묶고, 호출 측 Egress와 수신 측 Ingress에 수신 Port를 지정합니다. Namespace 전체나 같은 역할의 다른 서비스까지 열지 않습니다. [Selector 구성](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors)
- **Kafka 정책:** Listener의 `networkPolicyPeers`에 허용한 클라이언트만 지정합니다. Strimzi가 생성하는 정책에도 같은 범위를 적용해 전체 허용 규칙이 추가되지 않게 합니다. [Strimzi Listener 정책](https://strimzi.io/docs/operators/latest/full/configuring.html)
- **변경 검증:** 신규 Pod의 DNS/인증, 허용한 호출/복제, 미허용 Namespace/Port의 차단을 함께 확인합니다. Strict 모드에서 CoreDNS와 Webhook 재기동도 시험합니다.

<details>
<summary>DNS/인증과 공통 운영 경로</summary>

| 용도 | 허용할 연결 |
| --- | --- |
| 이름 해석 | 업무/저장소 Pod → CoreDNS의 TCP/UDP 53, CoreDNS → Kubernetes API/VPC DNS |
| AWS 자격 증명 | AWS 권한이 있는 Pod → Pod Identity Agent, Agent → EKS Auth API |
| Controller/Operator | Kubernetes API, 역할별 AWS API, Strimzi의 Kafka 관리 Listener |
| 자동 확장 지표 | KEDA → SQS/Kafka/Prometheus, Prometheus Adapter → Prometheus |
| 지표 수집 | Metrics Server → Kubelet, Prometheus → 역할별 Metrics Endpoint/Exporter와 Node/Kubelet |
| 로그 수집 | Alloy → Loki. Node 로그 파일은 읽기 전용 마운트 |
| 분산 추적 | 계측한 애플리케이션 → Alloy의 OTLP 수신 Port → Tempo |
| 관측 조회/보관 | Grafana → Prometheus/Loki/Tempo, Loki/Tempo → 각 S3 Prefix |
| Admission Webhook | EKS 제어부 → 등록한 Controller Webhook의 수신 Port |
| 배포 제어 | Argo CD → Kubernetes API / GitHub/GHCR HTTPS. 저장소 권한은 AppProject/인증으로 제한 |
| 배포 검증 | 승인된 PostSync Job → 검증 대상 서비스 경로. 외부 Runner는 공개 ALB로 접속 |

관측 Namespace에도 기본 차단과 위 경로별 허용을 적용합니다. 수집 Endpoint는 공개 Ingress에 추가하지 않습니다.

Controller의 AWS 목적지는 Karpenter의 EC2, LB Controller의 ELB, ESO의 Secrets Manager, EBS CSI의 EC2 API 등 **담당 기능별로 나눕니다.** 애플리케이션 전체에 공통 HTTPS 허용 규칙을 추가하지 않습니다.

</details>

Host Network Pod와 Node의 Image Pull 경로는 NetworkPolicy가 아닌 Subnet Route/Security Group/IAM으로 제한합니다.[^network-policy-scope]

**전송 암호화와 호출자 인증**

내부의 사용자 토큰과 여행/작업 데이터를 보호하려고 **TLS와 기존 사용자/서비스 인증을 적용했습니다.** 별도 서비스 메시나 애플리케이션 mTLS는 추가하지 않았습니다.

| 구간 | 암호화/인증 |
| --- | --- |
| Frontend SSR → Backend | HTTPS, 사용자 Token/활성 세션/권한 검사 |
| Backend/재접수 CronJob → HTTP FastAPI | HTTPS, 호출자별 서비스 자격 증명 |
| AI 작업 조정 Worker → Backend 호출 기록 API | HTTPS, AI 서비스 자격 증명, 호출 기록 등록/결과 갱신만 허용 |
| 애플리케이션 → Kafka | TLS + SCRAM/Topic ACL |
| 애플리케이션 → MySQL/Redis/Sentinel/Qdrant | 제품별 TLS + 계정/ACL/API Key |
| 저장소 간 복제/감시 | MySQL 복제, Redis 복제/Sentinel과 Kafka 내부 연결도 TLS 적용 |

내부 클라이언트는 CA와 접속 DNS 이름을 검증하며, 실패 시 평문으로 재연결하거나 인증서 검증을 끄지 않습니다. ALB → Pod는 [Target TLS의 검증 범위](#103-공용-alb와-ingress)를 따릅니다.

<details>
<summary>TLS와 애플리케이션 인증을 선택한 이유</summary>

| 선택 | 여담에 적용할 때의 차이 |
| --- | --- |
| HTTP + NetworkPolicy | 허용된 경로의 Token/업무 데이터는 평문 |
| **TLS + 애플리케이션 인증** | 전송 보호와 기존 사용자/서비스 권한 검사, 서버 인증서 운영 |
| mTLS 직접 구성 또는 서비스 메시 | 서비스 인증서를 통한 호출자 확인, 신원별 인증서/정책 운영 추가 |

호출 관계는 역할별로 제한돼 있고 저장소는 자체 계정/ACL을 사용하므로, 호출자별 인증서 대신 기존 애플리케이션 인증으로 권한을 검사합니다. Kafka의 Operator 관리 인증은 유지하되 별도 메시를 추가하지 않았습니다. [EKS 네트워크 보호](https://docs.aws.amazon.com/eks/latest/best-practices/network-security.html), [Istio의 신원/통신 정책](https://istio.io/latest/about/service-mesh/)

</details>

<details>
<summary>접속 이름 검증과 인증서 교체 조건</summary>

- **인증서:** 플랫폼이 서비스 DNS/멤버 DNS에 맞춰 발급/갱신합니다. MySQL 승격과 Sentinel의 멤버 주소 전환 후에도 실제 접속 이름이 인증서에 포함돼야 합니다.
- **Kafka 예외:** Strimzi의 내부 인증서는 Operator의 CA/갱신 절차를 사용합니다. 직접 관리 인증서는 [Secret 파일 전달/반영 정책](#73-실행-설정과-비밀값-전달)을 적용합니다.
- **CA 교체:** 새 신뢰 체인을 클라이언트에 먼저 배포하고 서버 인증서를 교체합니다. 모든 대상의 전환 확인 뒤 이전 CA를 제거합니다.
- **검증:** 정상 연결과 함께 미신뢰 CA/이름 불일치/만료 인증서의 거절을 확인합니다. 승격된 MySQL/Redis와 개별 Kafka Broker도 검사하며, 인증 실패를 재시작으로 해결하지 않습니다.
- **저장소:** MySQL은 `VERIFY_IDENTITY`에 해당하는 검증, Kafka는 `SASL_SSL`, Redis/Sentinel과 Qdrant는 CA/이름 검증을 적용합니다. Redis의 클라이언트 인증서 필수 옵션은 해제하고 계정/ACL로 인증합니다. [MySQL TLS](https://dev.mysql.com/doc/refman/8.4/en/using-encrypted-connections.html), [Redis TLS](https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/), [Qdrant TLS](https://qdrant.tech/documentation/security/)

</details>

**AWS/외부 전송 경로**

- **Pod → S3:** S3 Gateway Endpoint로 연결해 사진 전송의 NAT 비용을 줄입니다. 브라우저의 원본 직접 업로드는 EKS를 거치지 않습니다. [S3 연결](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- **인터넷/외부 API:** A/B/C의 Private Subnet을 같은 AZ의 NAT Gateway에 연결합니다. 비용 절감보다 AZ 간 장애 격리를 우선해 AZ별 NAT를 유지했습니다. [AZ별 NAT 경로](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)

외부에 Pod IP별 검사 장비가 없어 **기본 Node SNAT를 유지했습니다.** 호출자는 Trace/작업 ID로 추적하고, Node → NAT 구간에서는 출발지가 Node IP로 묶이는 제약을 감수합니다.

<details>
<summary>Node SNAT 유지와 해제 비교</summary>

| 선택 | 인터넷 호출의 출발지 변환 |
| --- | --- |
| **기본값 유지** | Pod IP → Node의 기본 사설 IP → NAT Gateway의 공인 IP |
| Node SNAT 해제 | Pod IP → NAT Gateway의 공인 IP |

`AWS_VPC_K8S_CNI_EXTERNALSNAT=false`를 유지합니다. `true`는 Node 밖까지 Pod IP를 보존할 때의 대안이며, 두 방식 모두 RunPod에는 NAT Gateway의 공인 IP가 보입니다. S3는 위 Gateway Endpoint 경로를 사용해 NAT Gateway를 거치지 않습니다. [VPC CNI의 외부 SNAT](https://docs.aws.amazon.com/eks/latest/userguide/external-snat.html)

</details>

[^network-policy-scope]: Node/Host Network 경로와 Pod Identity Agent의 도달 조건은 Pod 정책과 별도로 검증합니다. [AWS 적용 범위](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html), [Pod Identity Agent](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-agent-setup.html)

### 19.4 인증과 요청 제한

같은 IP의 정상 계정과 과다 요청 계정을 구분하려고, **Backend에서 JWT를 먼저 검증하고 사용자별 한도를 App Redis로 공유합니다.** Cookie/HS256은 유지하며, ALB의 RS256/JWKS 검증으로 전환하지 않았습니다. [ALB JWT 지원 조건](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-verify-jwt.html)

**JWT 사전 검증 → 사용자별 공유 제한 → 활성 세션/권한 확인 → 업무 처리**

JWT의 서명/발급자/대상/만료를 검증한 ID로 한도를 확인합니다. 로그아웃/권한 변경은 세션/권한 검사에 반영합니다.

**공유 제한: Redis GCRA**

화면 진입 시 병렬 요청을 허용하면서 지속적인 과다 요청을 제한하려고, **평균 요청률과 Burst를 구분하는 GCRA를 선택했습니다.** Token Bucket도 가능하지만, 기존 BE의 GCRA 정책을 바꿀 이점이 작아 상태를 App Redis로 옮깁니다.

<details>
<summary>알고리즘 비교와 Redis의 공유 판정</summary>

| 후보 | 선택을 가른 차이 |
| --- | --- |
| Fixed Window | 시간 구간 경계에서 요청이 몰릴 수 있음 |
| Sliding Window Log | 요청별 시각을 저장하는 관리 부담 |
| Token Bucket | 평균 요청률/Burst 제어 가능, 기존 정책을 바꿀 이점은 작음 |
| **GCRA** | 기존 제한 동작을 유지하며 사용자/요청 유형별 시각 상태만 공유 |

- **판정:** 현재 Primary에서 Redis Lua로 읽기/판정/갱신/만료 설정을 원자적으로 수행합니다. Pod별 시계 차이는 [Redis `TIME`](https://redis.io/docs/latest/commands/time/)으로 피합니다. [Lua 실행](https://redis.io/docs/latest/develop/programmability/eval-intro/)
- **만료:** 한도가 완전히 회복된 뒤 키가 만료되도록 계산해, 조기 삭제로 Burst가 다시 허용되지 않게 합니다.
- **초기 한도:** 평균 요청률/Burst는 정상 화면의 병렬 호출과 부하 시험으로 정합니다.
- **승격:** 비동기 복제에서 최근 제한 상태가 유실되면 일시적으로 추가 요청이 허용될 수 있습니다.

</details>

**거절과 의존성 장애**

| 상황 | 응답과 처리 |
| --- | --- |
| JWT 검증 실패 | 세션/DB 조회 전 `401` |
| 사용자 한도 초과 | 대기시키지 않고 `429`, 계산한 `Retry-After` 반환 |
| 제한 상태 조회 오류/Timeout | 업무 처리 전 `503`, 제한 우회 금지 |
| 활성 세션 조회 실패 | 인증 우회 없이 요청 거절 |
| 서버 처리 여력 부족 | `503`, 신규 작업은 작업/Outbox 확정 전에 거절 |

카운터 오류 때 제한을 풀면 DB/작업 접수로 요청이 몰리므로 **정상 사용자의 일시 재시도를 감수했습니다.** App Redis 전체 장애에서는 세션 인증도 불가능합니다.

<details>
<summary>공유 키, 적용 경로와 오류 복구</summary>

- **공유 키:** 사용자 ID와 요청 유형으로 구분합니다. Token/세션 ID나 클라이언트가 보낸 사용자 ID Header는 사용하지 않습니다.
- **요청 유형:** 조회/진행률 폴링, 검색, 작업 생성의 한도를 나눠 폴링이 작업 접수 한도를 소모하지 않게 합니다.
- **SSR:** 내부 Service 호출에도 Backend 필터를 적용해 ALB 우회 경로에서도 같은 한도를 사용합니다.
- **공개 경로:** 로그인/OAuth는 JWT 필수 검사에서 제외하되 공개 경로별 남용 제한을 적용합니다.
- **WebSocket:** Handshake 인증과 계정별 연결/재접속 제한, 연결 후 메시지 제한을 적용합니다.
- **Redis:** 세션/Pub/Sub과 Key Prefix/ACL을 나누고 연결 풀을 사용합니다.
- **오류 복구:** 카운터 오류에는 Pod 재시작 대신 Redis 재연결을 수행합니다. 승격/재연결 중에도 제한을 우회하지 않으며, 클라이언트 재시도는 횟수와 지터로 제한합니다.

</details>

**서버와 작업 접수의 과부하 제어**

유효한 계정의 요청도 DB와 GPU 처리량을 초과할 수 있어, 사용자별 횟수 외에 **동시 처리/대기량과 미완료 작업량을 제한**합니다.

| 대상 | 제한할 부하 |
| --- | --- |
| 조회/검색 API | 동시 요청, 대기열과 DB Connection 사용 |
| 업로드/AI 작업 접수 | 사용자별 사진 수/Byte와 미완료 작업 수, 전체 적체 |
| WebSocket | 활성 연결과 연결 후 메시지 처리량 |

이미 접수한 작업은 보존합니다. 자동 확장 상한 안에서 수용량을 늘리되, 증설을 기다리며 요청을 무제한 적재하지 않습니다. [과부하 시 조기 거절](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)

## 20. 서비스별 Image 발행과 배포 전 검증

코드 PR에서 변경을 검증하고, **main CI에서 실제 Image를 검사해 발행합니다.** 배포 전에는 설정과 서비스 간 조합을 별도로 검증합니다.

### 20.1 코드 Repository와 Image 구성

**코드 Repository 5개에서 Image 7종을 생성해 Deployment 10개에 사용합니다.** 같은 도메인/런타임은 공유하고 실행 환경이 다른 역할은 분리했습니다.

| 코드 Repository | 생성할 Image | 배포 대상 |
| --- | --- | --- |
| Frontend | `frontend` | Frontend |
| 회원/인증 | `auth-api` | 인증 API |
| 여행/공동 작업 | `trip-app` | 여행 API / 결과 반영 Worker / WebSocket |
| 사진/업로드 | `photo-api`<br>`photo-converter` | 사진 API<br>사진 변환 Worker |
| AI | `ai-app`<br>`ai-embedding` | HTTP FastAPI / AI 작업 조정 Worker<br>임베딩 GPU Worker |

변환/GPU는 의존성과 교체 주기가 달라 별도 Image로 뒀습니다. **공유 Image도 배포별 Digest/실행 명령을 지정해 API/Worker/Socket을 독립 교체합니다.**

<details>
<summary>Image 공유의 대안과 역할별 버전 선택</summary>

- **실행 역할마다 Image 분리:** 패키징 경계는 명확하지만 같은 런타임도 별도 빌드 대상으로 관리합니다.
- **팀별 Image 하나로 통합:** 사진 변환/GPU 의존성까지 공통 패키징에 포함됩니다.
- **선택한 구성:** 같은 도메인/런타임은 공유하고 변환/GPU는 분리합니다.

새 Image 발행과 운영 적용은 분리합니다. [배포별 버전 지정](#211-배포-repository와-버전-관리)으로 신/구 Image를 선택하고 DB/메시지 호환성을 검사합니다. 모델은 [S3 고정 버전](#74-작업-파일과-모델-전달)으로 전달하며, 모델만 바뀌면 Image 재빌드 없이 모델 참조/호환성을 검증합니다.

</details>

### 20.2 코드 PR 검증

보호된 `main`에 병합하기 전 정적 검사/빌드, 처리 계약과 Image 실행을 확인합니다. **저장 실패를 넣었을 때 DB 반영/Commit/메시지 삭제가 어디서 멈추는지**를 통과 기준으로 삼았습니다.

| 변경 범위 | 필수 검사 |
| --- | --- |
| 특정 역할의 코드 | 해당 기능 + 공유 Image의 모든 실행 모드 기동 |
| 공통 코드/의존성/Dockerfile | 해당 Image를 사용하는 역할 전체 |
| DB/메시지 계약 | 이전 스키마/메시지와의 호환성 |
| 영향 판별 불가 | 해당 Repository 전체 |

<details>
<summary>요청 서버 6개의 필수 시나리오</summary>

정적 검사와 프로덕션 빌드에 더해 아래 동작을 검사합니다. 운영 데이터 대신 작은 고정 입력과 임시 의존성을 사용합니다.

| 역할 | 입력/실패 | 통과 기준 |
| --- | --- | --- |
| Frontend | 사진 일부 업로드 실패 / 처리 완료/실패 응답 | 재시도 대상 정확 / 종료 상태에서 폴링 중단 |
| 회원/인증 API | 정상/만료/위조 토큰 / 폐기 SID / Redis 장애 | 정상 인증 성공 / JWT 실패는 세션 조회 전 거절 / 인증 우회 없음 |
| 여행 API | 작업 기록 저장 후 Outbox 저장 실패 | 두 기록 함께 Rollback |
| 사진 API | S3 객체 없음 / 업로드 미완료 | 미완료 사진을 변환/AI 처리에 전달하지 않음 |
| WebSocket | 여러 서버의 같은 여행 참여자 / 다른 여행 사용자 | 해당 여행 참여자에게만 알림 |
| HTTP FastAPI | 진행률 조회 / AI Redis/Qdrant 장애 | 저장 상태와 응답 일치 / 가능한 기능 유지 |

**Backend 공유 제한**

- 같은 사용자/다른 세션은 한도를 공유하고, 같은 IP의 다른 사용자는 분리합니다.
- Lua의 동시 판정, Burst 허용과 회복 시각/키 만료, `429`의 재시도 시간을 검사합니다. Redis 오류에는 업무 처리 없이 `503`을 반환해야 합니다.

</details>

<details>
<summary>Worker 4개의 완료/재전달/중복 처리 검사</summary>

| 역할 | 입력/실패 | 통과 기준 |
| --- | --- | --- |
| 결과 반영 Worker | 완료 `jobId` 재전달 / MySQL 저장 실패 | 중복 반영 없음 / 실패 시 Offset Commit 없음 |
| 사진 변환 Worker | S3 결과 저장 실패 / Kafka 발행 실패 | 완료 조건 전 SQS 메시지 삭제 없음 |
| AI 작업 조정 Worker | Kafka 요청 중복 / ZSET 등록 실패 | 중복 등록 없음 / 등록 실패 시 Commit 없음 |
| GPU Worker의 CPU 검증 | 결과 저장 실패 / Batch 재처리 | 완료 기록/ZSET 제거 없음 / 사진/Batch ID 유지 |

**Batch 취합 경계**

- 사진 11장을 10장과 1장으로 나눕니다. 앞 Batch 완료를 중복 수신해도 완료 수가 중복 증가하지 않아야 합니다.
- 모든 Batch가 끝나기 전에는 여행 완료로 처리하지 않습니다. 완료 메시지는 재발행될 수 있으므로 `jobId`의 DB 중복 반영 여부를 검사합니다.

**VLM 호출 승인과 결과 불명**

| 입력/실패 | 통과 기준 |
| --- | --- |
| 승인 저장 실패 / 승인 응답 불명 | RunPod 미호출 |
| 같은 `callId` 재요청 / 동시 승인 | 기록 멱등성 유지 / 같은 VLM의 중복 승인 없음 |
| 호출 뒤 Timeout/Worker 종료, Redis 상태 소실 | MySQL의 미해결 기록으로 재호출 보류 |
| 응답 보존 후 완료 발행 실패 | 보존한 응답 재사용, 재추론 없음 |

이 표의 GPU 검사는 모델 실행을 대체한 처리 로직 검사입니다. 실제 추론은 [GPU 실행 Gate](#206-gpu-image와-모델-실행-검증)로 구분합니다.

</details>

<details>
<summary>DB 마이그레이션과 이전 Image 호환성</summary>

1. 빈 MySQL에 전체 스키마를 생성합니다.
2. 이전 버전 스키마와 대표 데이터에 새 마이그레이션을 적용합니다.
3. 변경된 DB에서도 마지막 정상 Image의 핵심 조회/쓰기가 가능한지 검사합니다.

마이그레이션 명령이 성공해도 이전 Image가 실패하면 통과시키지 않습니다. 독립 배포와 Rolling 중 이전/신규 버전이 함께 실행되는 조건을 반영했습니다.

</details>

새 PR Commit은 이전 검증을 취소합니다. **최종 Gate는 항상 실행해 실패/취소/허용되지 않은 생략을 차단합니다.** [필수 검사와 생략 처리](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

### 20.3 main Image 검사와 GHCR 발행

**실제 main Commit으로 해당 Repository의 Image를 모두 생성합니다.** 저장소마다 한두 종류이므로 발행까지 경로 판별에 의존하기보다 Commit별 산출물을 확보했습니다. 실행은 Commit별로 분리해 새 병합 때문에 이전 발행을 취소하지 않습니다.

1. **빌드:** 실제 main Commit과 고정한 의존성으로 Image 생성
2. **검사:** 생성한 Image로 실행 역할과 최소 기능 확인
3. **발행:** 검사한 Image를 GHCR에 발행하고 SHA/Digest와 결과 기록

PR에서는 같은 Image 검사를 하되 Registry에 발행하지 않습니다. 배포 대상 변경은 배포 설정 PR로 분리했습니다. [Image 발행 전 실행 검사](https://docs.docker.com/build/ci/github-actions/test-before-push/)

<details>
<summary>Image 검사 항목과 공유 Image의 모드 분리</summary>

| 검사 | 통과 기준 |
| --- | --- |
| 실행 환경 | `linux/amd64`와 지정한 실행 사용자로 기동 |
| 필수 파일/설정 | 실행 파일/명령 존재 / 필수 설정 오류 탐지 |
| 모드 분리 | 선택한 역할만 실행 / 다른 역할의 소비/처리 루프 미실행 |
| 최소 기능 | API 대표 요청 / Worker 작은 작업의 접수/결과 반영 |
| 식별 | 발행 Digest와 소스 Commit/검증 결과 연결 |

`trip-app`은 API/결과 반영/WebSocket 모드를 각각 검사합니다. API 모드에서 Kafka 소비가 실행되지 않는지도 확인합니다. GPU Image 생성과 실제 추론 검증 결과는 분리해 기록합니다.

</details>

<details>
<summary>취약점 차단 기준과 산출물 기록</summary>

**이번 변경으로 새로 유입된 수정 가능한 High/Critical은 차단**하고, 예외는 승인 근거를 남깁니다. 패키지/CVE/수정 버전과 예외를 기록해 검사 성공만으로 결과를 요약하지 않습니다.

Image별로 다음을 보존합니다.

- 소스 Repository와 실제 Commit SHA
- Image 이름과 Registry Digest
- CI 실행 결과와 통과한 검증 범위
- 공유 Image에서 확인한 실행 역할

실패한 Image는 사용 가능한 후보에서 제외합니다. 같은 Repository의 다른 Image가 성공해도 실패한 Image를 포함한 조합을 통과시키지 않습니다.

</details>

**GHCR 선택과 인증**

**GHCR Private을 유지했습니다.** Digest 지정과 독립 배포는 기존 Registry로 충족하며, ECR 전환으로 얻는 Node IAM 인증의 편의보다 기존 발행 흐름을 활용하는 이점이 크다고 보았습니다.

<details>
<summary>GHCR 발행/Pull 인증과 Token 교체</summary>

- **소유/발행:** 여담 Organization이 Image를 소유하고, 코드 Repository별 `GITHUB_TOKEN`으로 발행
- **Pull:** 플랫폼 관리 자동화 계정 하나에 Image 7종과 Chart 3종의 Read 권한, `read:packages` PAT classic 부여
- **전달:** Secrets Manager → ESO → 애플리케이션 Namespace별 `imagePullSecret`
- **교체:** 새 Token 동기화 → 새 Token으로 Pull 성공 확인 → 기존 Token 폐기

Pull Token에는 발행/삭제 권한을 주지 않습니다. **계정과 Token을 공통으로 관리하는 대신, 만료/폐기 시 여러 서비스의 신규 Pull이 함께 실패할 수 있음을 감수했습니다.** [GHCR 인증](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)

</details>

<details>
<summary>ECR 전환과 계정 분리를 선택하지 않은 이유</summary>

| 후보 | 이점 | 여담의 판단 |
| --- | --- | --- |
| GHCR 유지 | 기존 Actions 발행 흐름 활용 | Namespace별 Pull Secret과 Token 교체 관리 추가 |
| ECR 전환 | Node IAM Role로 인증 | Registry/발행 인증 전환까지 필요한 이점은 작음 |

GHCR도 Deployment가 같은 Namespace의 Pull Secret을 참조하면 새 Node에서 인증할 수 있습니다. **Karpenter 증설 자체를 ECR 전환 근거로 사용하지 않았습니다.** [Pull Secret 참조](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/), [ECR Node 권한](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html)

- **계정 선택:** 개인 계정은 탈퇴/권한 변경 위험으로 제외했습니다. 도메인별 계정의 격리 대신 플랫폼 계정 하나를 관리합니다.
- **권한 범위:** 같은 계정의 PAT만 나눠도 Package 접근은 분리되지 않습니다. 계정의 Package Read와 Token의 `read:packages`를 함께 제한합니다. [Package 권한](https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages)

</details>

### 20.4 배포 설정과 변경 범위 검증

**사용할 Image/설정을 선택한 뒤 실제 변경 대상을 검사합니다.** 여행 API만 변경한 PR이 공유 Image의 Worker/WebSocket까지 함께 교체하지 않아야 합니다.

<details>
<summary>배포 선언과 변경 범위의 통과 기준</summary>

| 검사 | 통과 기준 |
| --- | --- |
| Image 참조 | 허용한 GHCR Package/Digest / 실제 Pull 성공 |
| 생성 Manifest | Helm 렌더링 / 대상 Kubernetes/CRD 스키마 / 필수 설정 충족 |
| 실행 역할 | Command / Service Selector/Port / ConfigMap/Secret 참조 일치 |
| TLS 선언 | HTTPS Listener/Health Check, 인증서/신뢰 CA의 Secret 참조 일치 |
| 배치 기준 | 승인한 Node 선택/Toleration/자원 요청 유지 |
| 변경 범위 | 선택한 Deployment만 갱신 |

스키마 검사로 ALB 등록과 실제 통신까지 검증했다고 판단하지 않습니다. CI Runner의 Pull 성공과 EKS Node의 Pull 인증도 구분합니다.

</details>

### 20.5 Image 조합과 처리 흐름 검증

**변경할 Image와 유지할 Image를 배포 조합대로 연결합니다.** 개별 서비스 검사를 반복하기보다 접수/결과 반영의 연결과 이전 버전 호환성을 확인합니다.

<details>
<summary>필수 통합 시나리오와 성공 조건</summary>

| 시나리오 | 성공 조건 |
| --- | --- |
| 접수 | 원본 완료 확인 → 작업/Outbox 저장 → 접수 응답 |
| 변환 분기 | 변환 필요/불필요 작업이 각각 올바른 Queue/Topic으로 전달 |
| 결과 반영 | Batch 취합 → 여행 완료 메시지 → MySQL 반영 → 조회/알림 |
| 재전달 | 동일 작업을 다시 전달해도 사진/여행 결과 중복 생성 없음 |
| 이전 버전 혼합 | 유지한 Image가 새 API/이벤트/DB와 함께 동작 |
| 공유 제한 | Backend 두 프로세스가 같은 Redis 한도를 적용, 조회 실패 시 업무 처리 차단 |
| 내부 TLS | 정상 CA/이름은 연결, 미신뢰 CA/이름 불일치/만료는 거절, 평문 전환 없음 |
| VLM 기록 | AI → BE 승인 저장 → 모델 대체 응답 → 복구용 응답 보존 → Kafka 완료/업무 반영 |

- **실행 환경:** 선택한 CPU Image와 임시 MySQL/Redis/Kafka를 사용합니다. S3/SQS/RunPod/GPU는 대체 환경/고정 응답으로 계약을 검사합니다.
- **검증 범위:** 실제 AWS 권한, ALB/CNI와 GPU 실행은 이 검사에 포함하지 않습니다.

</details>

### 20.6 GPU Image와 모델 실행 검증

**GPU Image 또는 모델 Revision을 교체할 때 운영 적용 전에 실제 GPU에서 확인합니다.** 일반 CI의 빌드/정적 검사만 통과한 조합은 GPU 검증 완료로 표시하지 않습니다.

- **실행:** 설계한 GPU 환경에서 모델 로딩/워밍업/소량 Batch 추론 성공
- **출력:** 벡터 차원/유한값과 입력 사진 ID 대응 확인
- **연결:** 결과 저장/Batch 완료 기록과 Qdrant Collection 호환성 확인

<details>
<summary>GPU 검증 기록과 모델만 바뀌는 경우</summary>

검증한 Image Digest, 모델 Revision, 설정 버전과 Qdrant Collection을 함께 기록합니다. 새 조합이 실패하면 검증된 이전 조합을 유지합니다.

모델만 바뀌면 S3 모델 참조를 변경해 같은 기준으로 확인합니다. Image 재빌드를 필수로 두지 않습니다. 위치 정확도와 검색 품질 전체는 별도 품질 평가로 구분합니다.

</details>

## 21. Helm과 Argo CD 배포 구성

**서비스별 Image Digest와 Helm Chart 버전을 배포 Repository에 기록하고, Argo CD로 적용합니다.** 공통 Chart를 사용해도 버전과 적용 시점은 배포 단위별로 나눴습니다.

![서비스별 CI와 GitOps 배포](./assets/architecture/integrated-v3/03-yeodam-v3-cicd.png)

### 21.1 배포 Repository와 버전 관리

**코드 Repository 5개와 별도로 배포 Repository 하나를 둡니다.** 변경할 Image와 유지할 Image를 한 PR에서 비교하고, 검증한 조합을 기록하려는 선택입니다.

서비스 팀은 Image/설정을, 플랫폼은 공통 Chart/Cluster 구성을 관리합니다.

**Image/Chart 버전 고정과 Chart 발행**

공통 Chart 수정이 전체 서비스에 즉시 적용되지 않도록 **GHCR OCI로 발행한 버전을 배포별로 고정합니다.** 기존 Registry를 사용해 별도 Chart 서버는 두지 않았습니다. [Helm OCI 배포](https://helm.sh/docs/topics/registries/)

**Chart 버전과 Image Digest는 독립적으로 선택**하고, 복원은 호환되는 Chart/Image/설정 조합으로 진행합니다.

<details>
<summary>버전 지정 예와 Chart 변경 검증</summary>

여행 API만 새 Chart와 Image를 적용하는 경우입니다.

| 배포 단위 | Chart | Image |
| --- | --- | --- |
| 여행 API | 신규 요청 서버 Chart 버전 | 신규 `trip-app` Digest |
| WebSocket | 기존 요청 서버 Chart 버전 | 기존 `trip-app` Digest |
| 결과 반영 Worker | 기존 CPU Worker Chart 버전 | 기존 `trip-app` Digest |

배포 참조는 발행 버전으로 고정합니다. 공통 `main` 경로나 가변 버전 범위는 사용하지 않습니다.

플랫폼 검토를 거친 배포 Repository의 main CI가 `GITHUB_TOKEN`으로 발행합니다. 동일 버전의 패키지가 있으면 CI를 실패시켜 덮어쓰기를 막습니다.

Argo CD에는 Pull 전용 계정의 읽기 Token을 OCI Repository 자격 증명으로 등록합니다. Pod의 `imagePullSecret`과 별도로 ESO로 전달하며, Git 읽기 인증에는 이 Token을 사용하지 않습니다. [Private OCI Chart 인증](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/#helm)

1. **Chart PR:** 사용하는 모든 배포 단위의 values로 렌더링하고, 스키마/정책과 기존 Manifest 대비 변경을 검사합니다.
2. **적용 PR:** 선택한 배포 단위의 Chart 버전을 바꾸고 [배포 설정 및 조합 Gate](#204-배포-설정과-변경-범위-검증)를 통과합니다.
3. **실패 시:** 검증된 이전 Chart/Image/설정 조합을 복원합니다.

공통 Chart는 모든 사용 구성을 검사하되, 실제 적용은 배포 단위별로 진행합니다. [Helm Chart 버전](https://helm.sh/docs/topics/charts/#charts-and-versioning)

</details>

### 21.2 실행 유형별 Helm Chart와 values

Chart를 배포 단위마다 복제하면 같은 Deployment 설정을 반복 관리하고, 하나로 통합하면 HTTP/소비/GPU 조건이 섞입니다. **실행 유형별 Chart 3종과 배포 단위별 values 10개로 나눴습니다.**

| Chart | 적용 대상 | 공통 구성 |
| --- | --- | --- |
| 요청 서버 | Frontend, 인증/여행/사진 API, WebSocket, HTTP FastAPI | Deployment / Service |
| CPU Worker | 결과 반영 / 사진 변환 / AI 작업 조정 | Deployment / 소비/종료 설정 |
| GPU Worker | 임베딩 Worker | 모델 준비 / GPU 요청 / 전용 배치/교체 |

WebSocket은 Probe/종료값을 구분하고, GPU는 모델 준비와 전용 배치/교체 설정이 달라 Chart도 분리했습니다.

<details>
<summary>Chart 공유 범위의 대안과 여행 서비스 적용 예</summary>

| 후보 | 이점 | 부담 |
| --- | --- | --- |
| 배포별 Chart 10개 | 역할별 변경이 명확 | 비슷한 Template 반복 관리 |
| 범용 Chart 하나 | 공통 수정 집중 | 실행 유형별 조건 증가 |
| 실행 유형별 Chart 3종 | 유사 구성 공유 / GPU 조건 분리 | 유형 간 일부 Template 중복 |

여행 API/WebSocket은 요청 서버 Chart, 결과 반영 Worker는 CPU Worker Chart에 각각의 values를 사용합니다. 저장소/Strimzi는 앱 교체에 포함되지 않도록 플랫폼 구성으로 분리합니다.

</details>

**values 변경 권한**

일반 기능 설정은 서비스 팀이 변경합니다. **Probe/종료/자원 설정은 잘못 바꾸면 재시작과 작업 중단, Node 용량에 영향을 주므로 플랫폼도 검토합니다.**

| 설정 | 변경 기준 |
| --- | --- |
| Image Digest / 일반 앱 설정 | 서비스 팀 변경 |
| Probe / 종료 유예 / CPU/Memory | 서비스 팀 변경 + 플랫폼 검토 |
| 모델 Revision / 관련 설정 | AI 팀 변경 + GPU 실행 Gate |
| ServiceAccount/Secret 참조 / Node 배치 / Service Selector | 플랫폼 관리 |
| HPA/KEDA / PDB / Namespace 정책 | 플랫폼 관리 |

<details>
<summary>values 검증과 자동 확장 설정의 분리</summary>

- **비밀값:** 원문은 Git에 넣지 않고 승인된 Secret 이름만 참조합니다.
- **Replica:** 자동 확장 대상의 Deployment에는 `replicas`를 출력하지 않아 배포가 HPA/KEDA의 현재 수를 덮어쓰지 않게 합니다.
- **입력 검사:** `values.schema.json`으로 필수 항목/자료형/허용 범위를 검사합니다.
- **권한 검사:** 변경 경로별 PR 승인과 생성 Manifest 검사를 적용하고, Cluster에서는 [기존 Admission 정책](#191-팀-배포-권한)을 통과해야 합니다.

권한은 values 스키마가 아닌 PR 승인/생성 Manifest/Admission으로 제한합니다. [Helm values 스키마](https://helm.sh/docs/topics/charts/#schema-files)

</details>

### 21.3 Argo CD 배포 단위와 권한

**환경별로 Application 10개와 서비스 AppProject 5개를 둡니다.** Application은 독립 배포 기준, AppProject는 서비스 소유와 배포 권한 기준으로 나눴습니다.

| AppProject | 소속 Application | 운영 Namespace |
| --- | --- | --- |
| Frontend | Frontend | `frontend` |
| 회원/인증 | 인증 API | `auth` |
| 여행/공동 작업 | 여행 API / 결과 반영 Worker / WebSocket | `trip` |
| 사진/업로드 | 사진 API / 사진 변환 Worker | `photo` |
| AI | HTTP FastAPI / AI 작업 조정 Worker / GPU Worker | `ai` |

서비스별 Application 하나로 묶으면 API/Worker/Socket의 적용 범위가 겹칩니다. **같은 Chart나 Image를 공유해도 동기화는 실행 역할별로 분리**했습니다.

<details>
<summary>Application에 포함할 리소스와 Project 제한</summary>

- **요청 서버:** 해당 Deployment/Service/버전별 ConfigMap과 배포 검증 Job
- **Worker:** 해당 Deployment/버전별 ConfigMap과 배포 검증 Job
- **소스:** 승인한 배포 Repository와 GHCR Chart Package
- **목적지:** 해당 환경의 Cluster/서비스 Namespace
- **허용 종류:** Deployment/Service/ConfigMap/검증용 Job. Namespace/RBAC/저장소/공통 Controller는 플랫폼 배포로 분리

Application/AppProject 정의는 플랫폼이 관리하고, 서비스별 파일 변경은 PR 승인 규칙으로 제한합니다. Project의 저장소 허용만으로 같은 Repository 안의 경로 권한까지 나누지는 않습니다. [Application](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#applications), [Project 제한](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)

</details>

**Argo CD 배치와 장애 허용 범위**

- **배치:** Argo CD는 `argocd` Namespace에서 A/B의 system MNG에 비 HA로 배치하고, 주요 구성요소는 각각 단일 Replica로 둡니다.
- **선택 근거:** 기존 요청 처리와 Pod 복구/확장은 유지되므로, 추가 HA 구성 대신 신규 배포/Self-Heal의 일시 중단을 허용했습니다.

<details>
<summary>HA 비교, 관리 접근과 복구</summary>

| 선택 | 이점 | 감수할 부분 |
| --- | --- | --- |
| HA | 장애/교체 중 배포 제어 연속성 | 추가 Replica와 Redis HA 운영 |
| 비 HA | 상시 구성과 자원 사용 단순화 | 복구 중 배포/설정 복원 지연 |

**접근과 인증**

- **관리 UI:** 사용자용 공용 ALB에 추가하지 않고 SSM 관리 경로로 접근
- **서비스 팀:** 자기 Application의 상태/로그 조회와 배포 PR
- **플랫폼:** 수동 Sync, 동기화 중지/재개, 복원과 Application/AppProject 관리
- **Git 인증:** 배포 Repository에만 설치한 GitHub App의 `Contents: Read-only`. App Key는 Secrets Manager/ESO로 전달
- **Chart 인증:** GHCR 읽기 Token을 별도 Repository Secret으로 전달

GitHub App의 Git 읽기 인증과 GHCR의 Package 인증은 구분했습니다. [GitHub App 연결](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/#github-app-credential)

**복구**

- 설치 버전/Application/AppProject는 Git, 인증 원본은 Secrets Manager에 보관합니다.
- Argo CD Redis는 App/AI Redis와 분리한 전용 캐시입니다.
- Node 장애에는 다른 system Node에서 재생성하고, 설치 유실에는 고정 버전과 Git 정의/인증을 다시 적용합니다. [Argo CD의 상태 저장과 HA](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)

</details>

### 21.4 동기화 정책과 운영 승격

요청 서버/CPU Worker는 교체와 소비 종료 규칙을 정했으므로, **검증과 승인을 통과한 배포 PR의 병합을 운영 적용 승인으로 사용합니다.**

GPU는 평시 한 Pod 교체 중 처리가 멈추고, 저장소는 복제/교체 상태 확인이 필요해 적용 시점을 수동으로 통제했습니다.

| 대상 | 적용 시작 | Self-Heal | 자동 Prune |
| --- | --- | --- | --- |
| 요청 서버 6개 / CPU Worker 3개 | 배포 PR 병합 후 자동 Sync | 켬 | 끔 |
| GPU Worker | 플랫폼 수동 Sync | 끔 | 끔 |
| 저장소/공통 Controller | 플랫폼 수동 Sync | 끔 | 끔 |

일반 배포는 Deployment 변경과 새 ConfigMap 생성이 중심입니다. **이전 설정 보존을 위해 자동 삭제를 끄고, 불필요한 리소스 정리는 플랫폼이 맡았습니다.** [자동 동기화 정책](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

<details>
<summary>Self-Heal과 자동 확장, 긴급 수정</summary>

검증한 Git 선언과 달라진 Image/자원 설정은 Self-Heal로 복원합니다. HPA/KEDA의 정상 변경은 되돌리지 않도록 **해당 Deployment의 `/spec/replicas`를 `ignoreDifferences`에 지정하고 `RespectIgnoreDifferences=true`를 적용**합니다.

긴급 수정은 플랫폼이 자동 동기화를 중지하고 진행 중 Sync를 확인한 뒤 수행합니다. 변경을 Git에 반영하거나 원상 복구한 후 자동 동기화를 재개합니다. [Sync 중 차이 제외](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#respect-ignore-differences-configs)

</details>

<details>
<summary>이전 ConfigMap 보존과 정리</summary>

버전별 ConfigMap에는 `Prune=false`와 `IgnoreExtraneous`를 적용합니다. 수동 Sync에서의 삭제를 막고, 현재 선언에서 빠진 이전 버전 때문에 전체 Application이 OutOfSync로 표시되지 않게 했습니다.

이 예외는 버전 보존용 ConfigMap에만 적용합니다. 플랫폼은 현재 Pod와 복원 대상의 참조가 모두 해제된 버전을 확인해 정리합니다. [보존 객체의 비교 제외](https://argo-cd.readthedocs.io/en/stable/user-guide/compare-options/)

</details>

**검증 환경에서 운영으로 승격**

**검증한 Image Digest/Chart 버전/모델 Revision을 재빌드 없이 운영에 적용합니다.** 환경별 설정은 같은 배포 Repository에서 분리하고, 각 환경의 Application/AppProject를 사용합니다.

```text
main CI에서 Image/Chart 발행
 → 검증 환경 적용과 배포 후 검사
 → 운영 설정 PR에서 검증한 버전 선택
 → Gate/승인 후 운영 적용과 배포 후 검사
```

운영 PR에서 검증 성공 기록과 환경별 주소/Secret 참조를 확인합니다. Frontend도 [환경 주소를 빌드에서 분리](#73-실행-설정과-비밀값-전달)해 같은 Image를 승격합니다.

<details>
<summary>승격 PR에서 확인할 항목</summary>

| 대상 | 확인 기준 |
| --- | --- |
| Image/Chart/모델 | 검증 성공 기록과 동일한 Digest/버전/Revision |
| 일반 설정 | 환경 주소와 허용한 환경별 값의 차이 |
| 비밀값 | 운영용 Secret 참조와 접근 권한 |
| 연동 | 유지할 다른 서비스 버전 및 DB/메시지와의 호환성 |
| 적용 범위 | 선택한 Application만 변경 |

장기 환경 브랜치 없이 보호된 `main`의 환경별 설정을 사용합니다. GPU는 가동/적체를 확인해 수동 적용하고, 운영에서도 [배포 후 검사](#221-요청-서비스-교체와-배포-실패)를 수행합니다.

</details>

## 22. 배포와 작업 재처리, 안전한 종료

**Node 교체 중 최소 가동 수**

Node 교체 중 요청/소비를 유지하려고, **요청 서버와 CPU Worker에 배포 단위별 PDB `minAvailable: 1`을 적용합니다.** [PDB 적용 범위](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets)

GPU/AI Redis/Qdrant는 단일 Pod의 일시 중단을 허용했으므로, 같은 PDB로 교체를 막지 않았습니다.

### 22.1 요청 서비스 교체와 배포 실패

ALB 등록 전 기존 Pod가 줄지 않도록, **새 Pod의 Readiness와 공개 대상의 Target Healthy를 확인한 뒤 교체합니다.** 배포 성공은 목표 Revision의 적용/교체와 실제 기능 검사까지 통과했을 때 기록합니다.

| 검사 | 성공 기준 |
| --- | --- |
| 선언/교체 | 목표 Revision 반영, 새 Deployment 준비, 공개 대상의 ALB Healthy |
| 내부 기능 | PostSync Job에서 변경 역할의 실제 처리 경로 통과 |
| 외부 경로 | 외부 Runner에서 공개 도메인의 HTTPS/ALB/대표 요청 통과 |

PostSync 검사 중에는 새 버전이 운영 요청을 처리할 수 있습니다. **기능 오류 발견 전의 영향을 감수하되, 실패하면 플랫폼이 해당 Application의 추가 적용을 중지하고 승인 후 복원합니다.**

<details>
<summary>배포 후 검사와 성공 기록</summary>

| 변경 대상 | 검사할 기능 |
| --- | --- |
| Frontend/API | 해당 화면/인증/조회/작업 접수 중 대표 기능 |
| WebSocket | 연결과 여행 변경 알림 수신 |
| CPU Worker | 검증 작업이 해당 단계의 산출물/완료 기록까지 도달 |
| GPU Worker | 준비된 새 모델로 소량 Batch 완료 |

- **검사 경로:** PostSync Job은 내부 처리, 외부 Runner는 공개 경로를 확인합니다. 검증용 계정/여행/작업 ID와 플랫폼이 승인한 Job 계정/Secret/통신 경로를 사용합니다.
- **실행 조건:** Healthy 이후 PostSync를 실행하며 실패는 Sync 실패로 처리합니다. 전체 Application을 Sync해 선택 Sync의 Hook 생략을 막습니다. [PostSync와 선택 Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)

배포 후에는 실제 환경의 정상 처리를 검사합니다. 외부 검사가 실패하면 Argo CD가 Healthy여도 성공으로 기록하지 않습니다. [Argo CD Health 범위](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/)

목표 Commit, Chart 버전, Image Digest, 설정/모델 버전과 내부/외부 검사 결과를 하나의 배포 기록으로 보존합니다. 마지막 성공 조합도 이 기록에서 선택합니다.

</details>

<details>
<summary>요청 서비스 Rolling과 ALB 등록/종료 설정</summary>

| 상황 | 설정 | 선택 이유 |
| --- | --- | --- |
| 요청 서비스 Image 배포 | `maxSurge: 1`, `maxUnavailable: 0` | 새 Pod가 Ready가 된 뒤 기존 Pod 교체 |

ALB 대상 Pod에는 [Pod Readiness Gate](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/pod_readiness_gate/)를 적용합니다. Namespace 주입 Label과 Service/Ingress/TargetGroupBinding은 Pod보다 먼저 준비합니다.

종료 시 `preStop` 동안 Target 제외 전파를 기다리고, 종료 신호 후 처리 중 요청을 마칩니다.

| Frontend/API 종료 설정 | 초기값 | 확보할 시간 |
| --- | --- | --- |
| `preStop` | 20초 | Target 제외가 전파되는 동안 응답 유지 |
| ALB Deregistration Delay | 60초 | 등록 해제 중 기존 요청 완료 대기 |
| `terminationGracePeriodSeconds` | 90초 | `preStop`을 포함한 Pod 전체 종료 유예 |

**Graceful Shutdown도 `preStop`을 포함한 90초 안에 완료합니다.** ALB Drain 시간은 별도로 더하지 않습니다.[^request-drain-timers]

위 값은 초기 예산이며, 요청 종료 시간과 배포 중 5xx로 적정성을 검증합니다.

[^request-drain-timers]: [Pod 종료 흐름](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination-flow), [ALB 등록 해제](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay)

</details>

DB 변경과 이미 처리한 메시지는 Image 복원으로 되돌리지 않습니다. 이전 데이터/메시지와 호환되는 버전만 복원하고, Replica 수는 HPA/KEDA가 계속 관리합니다.

<details>
<summary>배포 실패 판정과 마지막 성공 버전 복원</summary>

Image Pull/기동 실패, `progressDeadlineSeconds` 초과, 내부/외부 기능 검사 실패를 배포 실패로 기록합니다. Deployment의 실패 상태를 감지한 뒤 동기화 중지와 복원은 플랫폼이 수행합니다. [Deployment 실패 판정](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#failed-deployment)

| 원인 | 복원 판단 |
| --- | --- |
| 새 Image/설정의 기동/기능 오류 | 마지막 성공 조합의 호환성 확인 후 복원 |
| MySQL/Redis 등 공통 의존성 장애 | 의존성 복구 우선, 불필요한 Image 교체 보류 |
| 이전 버전과 호환되지 않는 DB/메시지 | 단순 복원 대신 호환성 복구/수정 배포 |

1. **중지:** 플랫폼이 해당 Application의 자동 동기화를 중지하고 진행 중 Sync와 실패 원인을 확인합니다.
2. **선택:** 현재 데이터/메시지와 호환되는 마지막 성공 Chart/Image/설정/모델 조합을 선택합니다. ReplicaSet 이력은 배포 성공 기록과 함께 확인합니다.
3. **Git 복원:** 해당 배포 단위만 되돌리는 새 PR을 승인/병합합니다. 공용 Repository의 과거 Commit 전체로 복원하지 않습니다.
4. **적용/검사:** 복원 Revision을 수동 Sync하고, 실패 버전 Pod 정리와 준비 상태/내부/외부 검사를 확인합니다.
5. **재개:** 원래 자동 적용 대상인 Application만 자동 동기화를 재개합니다.

자동 Rollback은 사용하지 않습니다. Git의 목표 상태까지 복원해 새 버전의 재적용을 막습니다. [자동 Sync와 Rollback](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automated-sync-semantics)

</details>

### 22.2 Pod 종료와 작업 재처리

**결과 저장/다음 단계 인계를 확인하기 전에는 삭제/Commit하지 않습니다.**

| 실행 역할 | 작업 출처 | 완료 처리 조건 |
| --- | --- | --- |
| 사진 변환 Worker | SQS | S3 저장/Kafka 발행 확인 → SQS 삭제 |
| AI 작업 조정 Worker | Kafka 요청 Topic | ZSET 등록 확인 → Offset Commit |
| AI 작업 조정 Worker | 사진 Batch 완료 상태 | 여행 전체 결과의 Kafka 발행 확인 → 발행 완료 기록 |
| AI 작업 조정 Worker | 스토리 처리 ZSET | 결과의 Kafka 발행 확인 → ZSET 항목 제거 |
| 임베딩 GPU Worker | 사진 처리 ZSET | Batch 결과 저장/완료 기록 → ZSET 항목 제거 |
| Backend 결과 반영 Worker | Kafka 완료 Topic | MySQL 결과 반영 → Offset Commit |

- **SQS:** 삭제하지 않은 메시지는 Visibility Timeout 뒤 재전달됩니다. [SQS 재전달](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- **Kafka:** Commit하지 못한 구간은 파티션을 넘겨받은 소비자가 다시 읽습니다.
- **Redis ZSET:** 유효한 Lease가 없는 사진 작업은 다른 Worker가 재선점합니다. VLM 호출 결과 불명 작업은 자동 재호출하지 않습니다.

저장/발행 후 삭제/Commit 전에 종료되면 재전달될 수 있습니다. 작업/Batch ID로 중복을 막고, Backend는 중복 판정과 결과/완료 기록을 **한 MySQL 트랜잭션**에서 처리합니다.

### 22.3 Batch 식별과 여행 완료

새 요청을 재시도와 구분하려고 **여행/작업/Batch ID를 나눴습니다.** Batch 완료와 여행 전체 완료도 별도로 기록합니다.

| 식별자 | 구분할 대상 | 재시도 시 처리 |
| --- | --- | --- |
| `tripId` | 사진과 결과가 속한 여행 | 같은 여행 유지 |
| `jobId` | 생성/수정/스토리 요청 한 회 | 재시도는 유지, 새 요청은 새 ID |
| `batchId` | `jobId`와 Batch 번호로 구분한 사진 묶음 | 사진 목록/번호와 ID 유지 |

요청에 `jobId`/`batchId`/전체 Batch 수를 전달하고, 재접수에도 같은 구성을 쓰도록 Backend에 보존합니다. ZSET 등록과 Batch 결과는 `batchId`로 중복을 막습니다.

1. **GPU Worker:** Batch 결과를 저장한 뒤 AI Redis에 결과 참조와 Batch 완료를 기록합니다. 완료 수는 단순 증가가 아닌 완료한 `batchId` 집합으로 계산합니다.
2. **AI 작업 조정 Worker:** 별도 취합 루프에서 전체 Batch 완료를 확인하고, 작업별 Lease로 여행 단위 후처리와 결과 취합을 수행합니다. 마지막 Batch 처리 중 Pod가 종료되어도 이 루프가 미발행 작업을 다시 찾습니다.
3. **완료 발행:** 여행 전체 결과를 Kafka 완료 Topic에 발행하고 성공 응답 뒤 발행 완료를 기록합니다. 이 과정은 Kafka 요청 수신 루프와 분리합니다.

발행 후 기록 전에 종료되면 완료 메시지가 재발행될 수 있습니다. **논리적으로 작업당 한 건**이며 `jobId`로 중복 반영을 막습니다. 취합/발행 상태까지 소실되면 Backend가 MySQL 기록으로 재접수합니다.

### 22.4 VLM 작업 선점과 중복 호출

AI Redis의 상태가 사라져도 재호출 여부를 판단하려고, **VLM 호출 기록은 Backend의 MySQL에 보존합니다.** AI는 여행 API의 내부 기록 경로를 사용하며 DB에 직접 연결하지 않습니다.

**호출 기록은 승인/응답 복구용**, 최종 여행/스토리 결과는 Kafka 완료 Topic을 통해 Backend 결과 반영 Worker가 저장합니다.

<details>
<summary>AI Redis의 AOF 대신 MySQL에 호출 이력을 둔 이유</summary>

[AI Redis의 복구 정책](#17-ai-redis-운영)은 단일 Redis/PVC 소실 후 MySQL 기록으로 작업을 재접수하는 방식입니다. 재호출을 막아야 할 이력까지 같은 Redis에만 두면 상태 소실 후 판단할 근거가 사라집니다.

AOF의 fsync 강화나 복제본 추가도 가능하지만, AI Redis의 복구 정책을 바꾸는 대신 기존 MySQL 작업 기록과 함께 보존했습니다. [AOF의 보존 조건](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

</details>

| 순서 | 처리 |
| --- | --- |
| 선점 | AI 작업 조정 Worker가 Redis의 단일 VLM Lease 획득 |
| 호출 승인 | Backend가 `jobId`/`callId`와 호출 예정 상태를 저장하고 승인 응답 |
| RunPod 호출 | 승인 응답을 확인한 Worker만 호출, Lease/Heartbeat 갱신 |
| 응답 확보 | Backend에 복구용 응답/호출 상태를 보존한 뒤 Kafka 완료 발행 |
| 결과 불명 | 기존 실행/결과를 확인할 때까지 신규 호출 보류 |

Backend는 같은 VLM에 미해결 호출이 있으면 신규 승인을 거절합니다. **승인 저장 실패나 승인 응답 불명에는 RunPod를 호출하지 않으며, Redis Lease 만료로 보류를 해제하지 않습니다.**

<details>
<summary>호출 식별과 기록 유실 시 승인 조건</summary>

- **동시 승인:** `jobId` 아래 모델 호출별 `callId`를 두고, 승인 여부는 MySQL 트랜잭션 안에서 판정합니다. 같은 `callId`의 기록 요청은 멱등 처리합니다.
- **전송 전 종료:** 호출 예정 기록 뒤 실제 HTTP 전송 전에 Worker가 종료될 수 있습니다. 기록만으로 실행 여부를 확정할 수 없어 이 경우도 보류합니다.
- **MySQL 복구:** 단독 쓰기 중 추가 장애나 과거 백업 복원으로 기록이 유실됐을 가능성이 있으면, 기록 부재만으로 승인하지 않고 운영 확인까지 보류합니다.
- **Lease 관리:** 소유자 확인/갱신/해제는 원자적으로 처리합니다. [이전 소유자의 Lease 해제 방지](https://redis.io/docs/latest/commands/set/#patterns)

기록 API의 재시도는 같은 `callId`로 수행하며, RunPod 호출을 반복하지 않습니다.

</details>

**결과 불명 시 수동 복구**

| 확인한 상태 | 재개 방식 |
| --- | --- |
| 결과 확보 | 보존한 응답으로 Kafka 완료 발행 재개, 재추론 없음 |
| 기존 실행 종료, 결과 없음 | 운영자가 같은 `jobId`에 새 `callId`의 재시도 승인 |
| 실행 여부 확인 불가 | 호출 Worker와 모델 서버의 실제 종료를 확인한 뒤 재시도 승인 |

별도 실행 조회 API 대신 **운영자 개입과 모델 재기동 중 스토리 생성 지연을 감수했습니다.**

<details>
<summary>호출 중단, 보류 해제와 재개 순서</summary>

1. **신규 호출 차단:** Backend의 보류를 유지하고 이전 승인으로 호출할 수 있는 Worker를 중단합니다. Deployment 수정 요청만으로 종료를 판단하지 않습니다.
2. **기존 실행 종료:** 결과/실행 상태를 확인할 수 없으면 RunPod 모델 서버를 정지하고 실제 종료를 확인합니다. 확인하지 못하면 보류를 유지합니다.
3. **기록 갱신:** 이전 `callId`의 종료 확인, 결과 미확보와 운영자 처리 사유를 MySQL에 보존합니다. 업무 성공으로 기록하지 않습니다.
4. **재개:** 모델 서버의 준비 상태를 확인한 뒤 같은 `jobId`에 새 `callId`를 승인합니다.

재접수 CronJob이나 Worker 재시작으로 수동 보류를 해제하지 않습니다. 최종 업무 결과의 중복 반영은 `jobId`로 차단합니다.

</details>

### 22.5 Worker 배포 중 소비를 멈추는 순서

소비자 추가 없이 **`maxSurge: 0`, `maxUnavailable: 1`로 CPU Worker를 한 개씩 교체합니다.** 그동안 한 Pod의 처리 용량 감소를 감수합니다.

종료 신호를 받으면 다음 순서로 처리합니다.

1. **새 작업 중단:** SQS 신규 수신, Kafka 신규 업무 처리, ZSET과 결과 취합의 신규 선점을 멈춥니다.
2. **진행 중 작업 유지:** 처리 중인 SQS 메시지의 Visibility와 Redis Lease/Heartbeat는 계속 연장합니다.
3. **완료 확인 후 종료:** 결과 저장/발행과 삭제/Commit을 마친 뒤 Kafka Consumer와 프로세스를 종료합니다.

종료 유예 안에 완료를 확인하지 못하면 삭제/Commit하지 않습니다. VLM 호출 결과 불명은 [재호출 보류 조건](#224-vlm-작업-선점과-중복-호출)을 적용합니다.

<details>
<summary>Worker 종료 유예 산정</summary>

`terminationGracePeriodSeconds`에는 남은 작업 처리, 결과 저장/발행/Commit과 정리 시간을 포함합니다. `preStop`도 같은 예산에 포함하며, [단계별 상한](./v3-design-calculation-notes.md#6-probe와-작업-제한-시간)을 전체 처리 예산에 중복 합산하지 않습니다. [Pod 종료 흐름](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination-flow)

</details>

### 22.6 Kafka 소비자의 종료 설정

미완료 레코드를 건너뛰지 않게 **자동 Commit을 끄고, 파티션별 연속 완료 구간의 다음 Offset만 Commit합니다.** 종료/파티션 회수 Callback에도 같은 규칙을 적용합니다.

- **Backend Java Consumer:** `CooperativeStickyAssignor`로 불필요한 파티션 회수를 줄입니다. 교체 후 유지할 고유 ID가 없는 Deployment이므로 `group.instance.id`는 사용하지 않습니다. [Kafka Consumer 설정](https://kafka.apache.org/40/configuration/consumer-configs/)
- **AI Consumer:** 파티션 회수 시 ZSET 등록을 마친 구간만 Commit합니다. VLM 호출 루프를 Kafka 수신 루프와 분리해 긴 추론 대기가 소비/Heartbeat를 막지 않게 합니다. [AI Consumer의 수동 Commit과 리밸런스](https://aiokafka.readthedocs.io/en/stable/consumer.html)

할당을 잃어 Commit이 실패한 경우도 소비 완료로 처리하지 않습니다.

## 23. Cluster Upgrade

**Pod 통신과 볼륨 연결에 필요한 공통 기능부터 검증합니다.** 시작 전 아래 두 항목을 확인합니다.

- **API/버전:** 폐기 API와 현재/목표 Kubernetes의 Karpenter/CRD/VPA/Addon 호환성
- **Controller:** 목표 버전을 지원하는 Controller 준비

| 순서 | 교체 대상 | 다음 대상으로 진행할 조건 |
| --- | --- | --- |
| 1 | EKS Control Plane | API와 Controller 정상 동작 |
| 2 | VPC CNI/CoreDNS/kube-proxy, EBS CSI, LB Controller | DNS/Pod 통신, 볼륨 연결과 Target 동기화 정상 |
| 3 | `system` MNG | 공통 기능과 Sentinel 과반수 회복 |
| 4 | `api`/`worker`, GPU Node | 요청/소비 재개, GPU 모델 준비 확인 |
| 5 | Kafka Node | Broker 복제와 Controller 정족수, Sentinel 과반수 회복 |
| 6 | MySQL Node | Replica 복제 회복 후 역할 전환, 두 멤버 정상화 |
| 7 | `data` MNG | Redis 복제/클라이언트 연결, AI Redis AOF와 Qdrant 검색 검증 |
| 8 | `monitoring` MNG | Prometheus 한 복제본을 유지하며 순차 교체, 수집/조회와 S3 저장 재개 |

**Node Drain은 한 대씩 진행합니다.** [EKS Upgrade 절차](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)

<details>
<summary>계획된 AMI 교체에만 허용하는 Karpenter 설정</summary>

CPU NodePool은 검증한 AMI로 고정값을 변경하고, Drift 중단 예산을 `"0"`에서 `"1"`로 일시 변경해 한 Node씩 교체합니다. 교체 후 Pod 배치/DNS/Target 등록을 확인하고, 끝나면 중단 예산을 다시 0으로 복원합니다.

</details>


## 24. 지표와 로그, 분산 추적

API 지연만으로는 사진 변환, GPU 적체와 결과 반영 지연을 구분하기 어렵습니다. **Prometheus로 구간별 상태를 보고, Loki의 작업 기록과 Tempo의 Trace를 연결해 원인을 좁힙니다.**

![지표와 로그, 분산 추적](./assets/architecture/integrated-v3/04-yeodam-v3-observability.png)

### 24.1 수집과 저장 구성

자동 확장에 쓰는 지표는 한 Node 장애에도 조회할 수 있어야 합니다. **Prometheus는 A/B에 한 개씩 두고, 로그/Trace 조회의 일시 중단은 허용했습니다.** TSDB 압축과 로그 조회가 Controller나 Redis/Qdrant와 경쟁하지 않도록 `monitoring` MNG를 분리했습니다.

| 구성 | 배치/저장 | 선택 이유 |
| --- | --- | --- |
| Prometheus | A/B 두 복제본, 각각 PVC | HPA/Adapter와 GPU 확장의 지표 조회 유지 |
| Loki | Single Binary 한 개, PVC + S3 | 로그 수집/검색을 한 구성으로 시작 |
| Grafana | 한 개, Dashboard/Data Source는 Git | UI보다 수집/확장 경로의 가용성을 우선 |
| Alloy | Node별 DaemonSet | Container 로그와 OTLP 수집 통합 |
| [Tempo](https://grafana.com/docs/tempo/latest/introduction/) | Trace Backend, S3 | Grafana에서 지표/로그와 같은 작업의 Trace 연결 |

- **Prometheus:** 같은 대상을 수집하므로 정상 복제본 하나에 질의하고 합산하지 않습니다.
- **Grafana:** Dashboard/Data Source는 Git, 인증 정보는 ESO로 복원합니다.
- **Loki:** 단일 구성은 가용성 선택이며 실제 로그량의 처리 용량은 검증해야 합니다. [Prometheus 저장](https://prometheus.io/docs/prometheus/latest/storage/), [Loki 실행 방식](https://grafana.com/docs/loki/latest/get-started/deployment-modes/)

<details>
<summary>수집 대상과 Dashboard 구성</summary>

| 대상 | 확인할 상태 |
| --- | --- |
| API/WebSocket | 경로별 요청 수/지연/오류, 활성 연결/재연결 |
| 사진 변환/AI | SQS 미완료, Kafka Lag, ZSET 실행 대기 수/최장 대기 |
| GPU | Batch 처리 시간/처리율, GPU/VRAM 사용, 모델 준비 시간 |
| 저장소 | MySQL 복제/연결, Redis Memory/Eviction, Qdrant 검색/저장 상태 |
| Kubernetes | Pending/재시작/OOM/퇴출, Node CPU/Memory/디스크 |
| 배포 | 목표/실제 Revision, Gate/PostSync/외부 검사 결과와 복원 기록 |

Grafana는 요청, 작업 Pipeline, 저장소, Cluster, 배포 Dashboard로 나눕니다. 배포 시각과 Revision을 겹쳐 변경 직후의 오류/적체를 확인합니다.

수집기/Exporter가 필요한 GPU/저장소 지표는 실제 Endpoint와 계정 권한을 함께 검증합니다. Prometheus의 Kubernetes 조회 권한과 저장소 Exporter의 읽기 계정은 분리합니다.

</details>

### 24.2 작업 ID와 분산 추적

검색은 동기 호출이지만 여행 생성은 Kafka와 ZSET을 거칩니다. **HTTP 응답 시간과 여행 전체 처리 시간을 나눠 계측하고, 비동기 경계에는 Trace Context를 전달합니다.**

| 흐름 | 추적할 경계 |
| --- | --- |
| 여행 조회/검색 | 조회: 여행 API → MySQL<br>검색: 여행 API → HTTP FastAPI → Qdrant |
| 여행 생성 | 접수/Outbox → Kafka → AI 조정 → ZSET → GPU → 결과 취합/반영 |
| 스토리 생성 | ZSET 선점 → BE 호출 승인 → RunPod → 호출 결과 기록 → Kafka/업무 반영 |

BE/FastAPI/Worker에 OpenTelemetry를 적용하고 **Alloy → Tempo → Grafana**로 조회합니다. 먼저 여행 조회/검색/생성을 계측하며, 반복 진행률 GET 전체를 무조건 저장하지는 않습니다. RunPod는 호출 측 지연/오류까지만 수집합니다.

<details>
<summary>비동기 Context, 로그 필드와 수집 책임</summary>

- **전달:** Outbox, Kafka Header와 ZSET 작업 Metadata에 Trace Context를 보존합니다. 접수 HTTP Span은 응답 시 끝내고, 소비/추론/결과 반영은 각각 별도 Span으로 기록합니다.
- **Batch/재시도:** 여러 Batch의 취합과 재시도는 Span Link 및 `jobId`/`batchId`로 연결합니다. 동일 작업을 하나의 장시간 HTTP 요청으로 표현하지 않습니다. [메시지 Span 연결](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)
- **로그:** `requestId`, `jobId`, `batchId`, VLM의 `callId`, `traceId`, `spanId`를 구조화 필드로 기록합니다. 접수/Batch 완료/재시도/실패와 VLM 승인/응답 보존/보류를 추적합니다.
- **Label:** 환경/Namespace/서비스/역할/수준처럼 범위가 제한된 값만 Index/Metric Label로 사용합니다. ID는 검색 필드로 두고 HTTP 경로는 Template으로 집계합니다.
- **보호:** Token, Presigned URL과 개인정보는 내보내기 전에 제거합니다. Grafana는 공용 ALB에 추가하지 않고 SSM 기반 관리 경로로 접근합니다.

Cloud는 수집/저장/조회, BE/AI는 Context 전달과 업무 계측을 맡습니다. 샘플링/저장량은 실제 Trace 발생량으로 산정합니다. [Alloy OTLP 수집](https://grafana.com/docs/alloy/latest/collect/opentelemetry-data/)

</details>

### 24.3 관측 장애와 보존

**측정 실패 때문에 GPU를 축소하거나, 로그 전송 때문에 사용자 요청을 지연시키지 않도록 했습니다.**

| 장애 | 처리 |
| --- | --- |
| Prometheus 한 복제본 중단 | 다른 복제본으로 질의, 중단된 PVC를 복원 |
| GPU 확장 지표 오류 | 오류 누적 후 Fallback 2 Pod, 측정 회복 시 정상 확장 재개 |
| Loki/Alloy 전송 실패 | 제한된 재시도, 초과/Node 교체에 따른 일부 로그 손실 허용 |
| Tempo 수집/저장 실패 | Trace 누락 허용, 업무 작업의 성공/실패와 분리 |
| Grafana 중단 | 수집/확장은 유지, Git 설정으로 UI 복원 |

<details>
<summary>빈 지표와 0 구분, 보존 설정</summary>

**GPU 확장**

Exporter는 AI Redis 조회 실패를 0으로 내보내지 않습니다. 조회 성공 시에만 실제 대기 0을 반환하고, Scaler 질의는 Scrape 성공/데이터 최신성을 함께 확인합니다.

Prometheus Scaler는 `ignoreNullValues: "false"`로 빈 결과를 오류 처리하고, `fallback.replicas: 2`를 사용합니다. 연속 오류 횟수는 측정 주기에 맞춰 정하며 임의의 초 단위 초기값은 넣지 않았습니다. [빈 결과 처리](https://keda.sh/docs/latest/scalers/prometheus/), [KEDA Fallback](https://keda.sh/docs/latest/reference/scaledobject-spec/#fallback)

**데이터 보존**

- Prometheus는 기간/용량 한도를 함께 설정해 PVC에 여유를 확보합니다. 두 PVC는 서로의 이력을 복제하지 않습니다.
- Loki는 Compactor로 보존을 관리합니다. S3 전체 만료 규칙으로 Index/상태를 함께 삭제하지 않습니다. [Loki 보존](https://grafana.com/docs/loki/latest/operations/storage/retention/)
- Alloy의 버퍼/재시도는 관측 데이터 손실을 줄이는 용도이며, 업무 작업 Queue의 영속 보존을 대신하지 않습니다.
- 보존 일수, PVC/Node 사양, Tempo 실행 규모와 샘플링은 발생량/조회량 검증 대상으로 두었습니다. 사용자 피해 기준의 경보/SLO는 6단계 범위입니다.

</details>

## 25. 최종 아키텍처

**전체 실행 구조, 자동 확장, 배포와 관측을 네 그림으로 나눴습니다.**

![Kubernetes 기반 V3 전체 아키텍처](https://github.com/user-attachments/assets/7277cfa4-f7d5-4d23-9a43-43524c333745)

| 그림 | 확인할 내용 |
| --- | --- |
| [전체 아키텍처](https://github.com/user-attachments/assets/397a72f0-fc8e-4a57-b695-40296862896c) | 처리 흐름, Node/AZ와 Service/Deployment |
| [자동 확장](https://github.com/user-attachments/assets/7fb9fa37-d47f-445c-a6b5-01eb741dd2c0) | HPA/KEDA와 Karpenter의 제어 관계 |
| [CI/CD](https://github.com/user-attachments/assets/33700a32-5e13-49c8-8356-7985a8a16c25) | Gate, GHCR, GitOps 승격과 대상별 복원 |
| [관측/APM](https://github.com/user-attachments/assets/14263ef8-fa59-40db-835d-94f232eb88e3) | 지표/로그/Trace의 수집, 저장과 조회 |

[그림 모음](https://github.com/user-attachments/files/34315399/index.html) / [SVG와 PNG 묶음](https://github.com/user-attachments/files/34315421/yeodam-v3-integrated-set.zip)
