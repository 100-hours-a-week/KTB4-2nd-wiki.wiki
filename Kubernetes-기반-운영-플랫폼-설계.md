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

## 1. V3의 서비스 규모와 조직

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다.**

V2의 MAU 1만 명에서, [같은 사용자 범위](./v2-container-scaling-architecture.md#12-v2의-현재-규모)의 약 4명 중 1명이 매달 이용하는 규모로 성장했다고 보았습니다. 사용자 수 예측이 아닌 설계 가정입니다.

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

서비스를 소유하는 다섯 팀과 플랫폼 팀을 두고, 각 팀은 별도 Repository에서 독립적으로 배포합니다.

| 소유 팀 | 주요 변경 | 배포와 관리 경계 |
| --- | --- | --- |
| Frontend | 화면과 공유 흐름 개선 | Backend와 별도 배포 |
| 회원/인증 | 인증 정책과 OAuth | 인증 API만 교체 |
| 여행/공동 작업 | 앨범과 공동 수정 | API와 Socket 연결 수명 분리 |
| 사진/업로드 | 포맷과 변환 성능 | API와 변환 Worker 개별 교체 |
| AI | 코드와 모델의 다른 변경 주기 | HTTP/작업 조정/GPU 개별 교체 |
| 플랫폼 | 공통 기반 점검과 Upgrade | Ingress, Node Group과 Kafka 관리 |

Cluster는 공유하되, 팀별 변경 권한과 CPU/Memory 할당량을 나눕니다.

## 2. V3에서 달라지는 처리 구조

V2 설계에서 외부 처리 환경으로 다뤘던 AI를 AWS의 AI 서비스와 RunPod VLM으로 나누고, 사진 변환 Worker를 추가합니다.

![여담 V3 서비스와 작업 처리 흐름](https://github.com/user-attachments/assets/6380a6b8-68c7-4e6a-a25b-e47591419631)

그림의 AI API는 HTTP FastAPI와 AI 작업 조정 Worker를 묶어 표현합니다.

### 2.1 업로드에서 결과 반영까지

1. **업로드와 접수**  
   브라우저는 원본을 S3에 직접 업로드합니다. Backend는 작업 기록과 Outbox를 MySQL의 한 트랜잭션으로 저장한 뒤 접수에 응답합니다. 변환과 AI 완료는 기다리지 않습니다.

2. **작업 전달**  
   변환이 필요하면 SQS의 작업을 사진 변환 Worker가 처리한 뒤 Kafka로 전달합니다. 변환이 필요하지 않으면 Backend가 Kafka로 바로 전달합니다.

3. **AI 처리와 결과 반영**  
   GPU Worker가 여행의 모든 사진을 임베딩하고, AI 작업 조정 Worker가 스토리 생성에 RunPod VLM을 호출합니다. 완료 결과는 Kafka를 거쳐 Backend 결과 반영 Worker가 MySQL에 저장합니다.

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

- 사진 서비스에는 업로드 세션, 완료 기록과 사진 메타데이터를 모아 여행 조회와 별도로 확장합니다.

- 앨범/스토리 수정, 참여자 권한과 AI 결과 반영은 **여행 서비스에 함께 둡니다.** 같은 여행의 상태를 바꾸는 기능을 나눠 서비스 간 정합성 관리가 늘어나는 것을 피했습니다.

- AI는 처리 상태와 검색 색인을 관리하고, 최종 여행 데이터는 여행 서비스가 소유합니다.

### 3.2 독립 배포 단위

도메인은 유지하되, 확장 기준과 교체 시점이 다른 역할을 나누어 **10개 단위로 배포**합니다.

| 서비스 | 독립 배포 대상 |
| --- | --- |
| Frontend | Frontend(Next.js) |
| 회원/인증 | 인증 API |
| 여행/공동 작업 | 여행 API<br>Backend 결과 반영 Worker<br>WebSocket 서버 |
| 사진/업로드 | 사진 API<br>사진 변환 Worker |
| AI | HTTP FastAPI<br>AI 작업 조정 Worker<br>임베딩 GPU Worker |

- **API/Worker:** Worker는 적체에 따라 증설하고 작업을 마친 뒤 교체하므로 요청 처리와 분리합니다.
- **여행 API/WebSocket:** API 배포와 기존 연결 수명을 분리하고, 연결 수에 맞춰 증설합니다.
- **AI:** 검색/폴링 확장이 Kafka 소비자 구성을 바꾸지 않도록 HTTP와 작업 조정을 나눕니다. GPU는 모델 교체 주기에 맞춰 별도로 배포합니다.

같은 Image를 사용해도 실행 명령과 배포 버전은 분리합니다. MySQL/Redis/Qdrant/Kafka는 애플리케이션 배포에 묶어 교체하지 않습니다.

## 4. Kubernetes 도입 판단

배포는 서비스별로 나누되, 여행 팀의 API/Worker/WebSocket처럼 같은 팀이 사용하는 권한과 자원 총량은 함께 관리합니다.

### 4.1 ECS 유지와 Kubernetes 전환

독립 배포와 확장은 ECS에서도 가능합니다. V3에서는 여러 팀의 권한과 자원 정책을 관리하는 방식을 비교했습니다.

| 운영 요구 | ECS | Kubernetes |
| --- | --- | --- |
| 팀별 권한과 자원 할당량 | [IAM](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security_iam_service-with-iam.html), Service 상한과 팀 총량 검증 | Namespace/RBAC, [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| 요청/연결 수와 Queue 기반 확장[^scaling-metrics] | [CloudWatch와 Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) | HPA/KEDA |
| CPU/GPU 용량 분리 | Fargate와 [GPU용 ECS on EC2](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html) | 전용 Node와 배치 정책 |
| Kafka 설정 관리 | MSK/EC2, Topic/계정 관리 자동화 | [Strimzi 선언 리소스](https://strimzi.io/docs/operators/latest/full/overview) |

### 4.2 선택과 운영 부담

**팀이 배포 단위를 추가하거나 증설해도 같은 권한과 자원 예산을 적용하도록 Kubernetes를 선택했습니다.** 여행 API, 결과 반영 Worker와 WebSocket은 따로 확장하지만 여행 팀의 총량 안에서 운영합니다.

- **변경 권한:** 서비스 팀의 RBAC는 해당 Namespace의 애플리케이션 변경만 허용합니다. 다른 팀이나 공용 Ingress/Kafka의 변경 권한과 분리합니다.
- **자원 총량:** ResourceQuota로 Namespace의 CPU/Memory requests를 합산하고, 할당량을 넘는 새 Pod 생성을 거부합니다. 수동 배포와 HPA/KEDA 증설에 같은 제약을 적용합니다.

ECS에 별도 팀 총량 검증을 추가하는 대신, **리소스 생성 시 Cluster가 공통 정책을 적용하는 방식**을 택했습니다. 확장 정책과 Kafka Topic/계정도 KEDA/Strimzi 리소스로 선언해 같은 변경 절차로 관리합니다.

대신 Control Plane과 공통 제어 기능을 실행할 Node의 상시 비용, 확장 도구와 Operator의 유지보수를 감수합니다.

[^scaling-metrics]: ZSET 길이와 Socket 연결 수는 두 방식 모두 별도 수집이 필요합니다. 표는 지표 수집의 유무가 아닌 확장 정책의 관리 방식을 비교합니다.

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

**Control Plane은 EKS로 운영합니다.** API Server/etcd를 직접 변경할 요구가 없어, 제어부 유지와 복구보다 서비스와 Kafka 운영에 집중하기로 했습니다.

| 기준 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| AZ 장애 대응 | etcd 3대/3 AZ와 API 접속 경로 구성 | [AWS가 세 AZ에 제어부 분산](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html) |
| 유지/복구 | 인증서, etcd Backup/복원과 패치 | AWS가 제어부 유지/복구 |
| 제어부 비용 | EC2 3대/EBS/API 진입 경로 | [표준 지원 월 약 $73](https://aws.amazon.com/eks/pricing/) |

기존 Pod가 요청을 처리하더라도, 제어부가 중단되면 장애 Node의 대체 Pod 배치나 적체에 따른 증설을 진행하지 못합니다. 애플리케이션의 AZ 분산과 함께 **복구를 지시하는 제어부의 가용성**도 필요하다고 보았습니다.

Node/EBS/Load Balancer 비용은 위 요금과 별도입니다.

### 5.2 Node는 Managed Node Group으로 운영

**추가 Node 관리 요금과 계획된 교체 시점을 기준으로 Managed Node Group을 선택했습니다.**

| 실행 방식 | 관리 범위 | 여담에서의 운영 조건 |
| --- | --- | --- |
| [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) | Pod 실행 기반 관리 | GPU/EBS/DaemonSet 미지원, EC2 병행 필요 |
| [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html) | Node 확장/교체와 드라이버 관리 | EC2 외 관리 요금, Node 수명 최대 21일 |
| [Managed Node Group](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | EC2 그룹과 Update 시 교체 자동화 | 추가 Node 관리 요금 없음, 기반 구성 직접 운영 |

Auto Mode도 GPU와 [고정 용량 NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)을 지원하고, [교체 시간대와 동시 중단 수](https://docs.aws.amazon.com/eks/latest/userguide/create-node-pool.html#disruption)를 조절할 수 있습니다. V3에서는 [추가 관리 요금](https://aws.amazon.com/eks/pricing/)을 줄이고, **자동 교체 주기보다 작업 상태를 확인해 유지보수를 시작하는 방식**을 우선했습니다.

- **GPU:** 할당량 8 vCPU에서는 두 대가 실행 중일 때 세 번째를 먼저 준비할 수 없습니다. 한 대로 처리할 수 있는 시점에 교체를 시작해, 새 Worker의 모델 준비를 확인한 뒤 전환합니다.
- **Kafka:** 새 Node가 `Ready`인 것과 Broker의 복제 회복은 다릅니다. 계획된 교체 절차에 Strimzi의 복제 상태 확인을 넣어 한 Broker씩 진행합니다.

MNG에서도 보안 패치와 교체는 필요합니다. 추가 관리 요금을 지불하지 않는 대신 유지보수와 확장 도구 운영을 직접 감수합니다.

### 5.3 애플리케이션 실행 방식

**10개 배포 단위는 각각 `Deployment`로 실행합니다.**

- **요청 서버 — HPA:** API/Frontend는 CPU와 요청 수, WebSocket은 활성 연결 수로 확장
- **Worker — KEDA:** 역할별 SQS 대기량/Kafka Lag/사진 처리 ZSET 적체로 확장

Worker는 사진 묶음마다 [Job을 생성](https://keda.sh/docs/latest/concepts/scaling-jobs/)하지 않고, 한 Pod에서 여러 작업을 이어서 처리합니다. 특히 GPU는 Batch마다 프로세스를 시작하고 모델을 적재하는 비용을 피합니다.

Kafka는 고정된 Broker ID와 디스크를 유지해야 하므로, 애플리케이션 Deployment 대신 Strimzi의 `KafkaNodePool`로 관리합니다.

## 6. 노드와 가용 영역 배치

사진 변환과 AI 적체가 조회/업로드 용량을 잠식하지 않도록 **Node를 역할별로 분리**합니다.

### 6.1 Node Group 분리

Namespace와 ResourceQuota로 권한/예약량을 나눠도, 같은 Node의 Pod는 CPU/Memory를 공유합니다. **사진 변환의 자원 압박을 요청 서버와 격리하기 위해 Node도 나누되**, 서비스별이 아니라 자원 특성이 비슷한 역할끼리 묶습니다.

| Node Group | 실행 대상 | 분리 이유 |
| --- | --- | --- |
| `system` | DNS/Controller/Operator | 작업 적체 중에도 제어 기능 유지 |
| `api` | Frontend/API/WebSocket | 조회와 업로드 접수 용량 확보 |
| `worker` | 사진 변환/결과 반영/AI 작업 조정 | 요청 처리와 CPU 경쟁 방지 |
| `gpu-a` / `gpu-b` | 임베딩 GPU Worker | GPU 전용 자원 사용 |
| `kafka` | Broker/KRaft Controller | Broker 자원과 디스크 I/O 격리 |

요청용 Node에 여유가 있어도 Worker 증설에는 별도 용량이 필요합니다. **유휴 자원 공유보다 요청 처리 격리를 우선했습니다.**

### 6.2 역할별 AZ 배치

**요청/CPU 작업은 두 AZ, Kafka는 세 AZ에 배치합니다.** GPU를 AZ별로 나눠 전체 Managed Node Group은 여섯 개입니다.

- **요청 서버/CPU Worker:** 배포 단위별로 A/B에 Pod 한 개씩 둡니다. 한 AZ 장애 시 다른 AZ의 기존 Pod로 요청과 작업 소비를 이어가기 위한 최소 배치입니다.
- **Kafka:** 정족수는 Controller 3대 중 2대로 구성합니다. Broker/Controller를 A/B/C에 한 대씩 두어, 정상 복제 중 한 AZ 장애가 나도 한 대만 잃고 정족수와 최소 ISR 2를 유지하도록 합니다.
- **GPU:** A에 한 대, B에 0~1대를 둡니다. 두 번째 Node를 B에 고정하려고 AZ별 Group을 나눴습니다. 평시 대기 Node는 두지 않아 A 장애 시 B의 준비 시간만큼 지연을 허용합니다.

```mermaid
flowchart LR
  subgraph A[AZ A]
    direction TB
    AS[system]
    AA[api]
    AW[worker]
    AG["gpu-a: 1 Node"]
    AK[Kafka Broker/Controller]
    AS ~~~ AA ~~~ AW ~~~ AG ~~~ AK
  end
  subgraph B[AZ B]
    direction TB
    BS[system]
    BA[api]
    BW[worker]
    BG["gpu-b: 0 → 1 Node"]
    BK[Kafka Broker/Controller]
    BS ~~~ BA ~~~ BW ~~~ BG ~~~ BK
  end
  subgraph C[AZ C]
    CK[Kafka Broker/Controller]
  end
  AK <-->|복제와 정족수| BK
  BK <-->|복제와 정족수| CK
  AK <--> CK
```

### 6.3 Node 용량 산정

**Pod requests와 배포 추가 용량을 기준으로 잡은 초기 예산**이며, V3 처리량을 검증한 사양은 아닙니다. 합계뿐 아니라 가장 큰 Pod가 Node 한 대에 들어가는지도 함께 봤습니다.

| Node Group | 인스턴스 | 평시 배치 |
| --- | --- | --- |
| `system` | `m6i.large` | A/B에 각 1대, 총 2대 |
| `api` | `m6i.large` | A/B에 각 2대, 총 4대 |
| `worker` | `m6i.large` | A/B에 각 2대, 총 4대 |
| `kafka` | `m6i.large` | A/B/C에 각 1대, 총 3대 |
| `gpu-a` / `gpu-b` | `g4dn.xlarge` | 평시 1대, 최대 2대 |

`api`와 `worker`는 AZ당 CPU requests 합계가 Node 한 대의 애플리케이션 예산을 넘으므로 각각 두 대를 둡니다. 요청 서버 한 단위의 교체 여유는 포함하지만, 여러 팀의 동시 배포까지 보장하지는 않습니다. [Pod별 예산과 Node 수 산정](./v3-design-calculation-notes.md#2-자원-예산과-node-수)

### 6.4 AZ 장애 시 유지 범위와 용량 한계

**여행 조회와 새 업로드/작업 접수는 재시도 후 이어가고, 사진 변환과 AI 완료는 지연을 허용합니다.**

| 경로 | 정상 AZ에서 이어갈 동작 | 허용할 영향 |
| --- | --- | --- |
| 사용자 요청 | Frontend/API/WebSocket Pod로 처리 | 요청 재시도와 Socket 재연결 |
| CPU Worker | 다른 AZ에서 작업 소비 | 작업 재전달과 완료 지연 |
| Kafka | 두 AZ 복제본으로 리더 전환/소비 | 전환 중 발행 재시도 |
| 임베딩(AZ A 장애) | B의 Node와 모델 준비 후 재개 | GPU 준비 시간만큼 지연 |

평시 전체 Pod를 한 AZ에 다시 배치할 예비 용량까지 중복 확보하지는 않았습니다. **생존한 Pod로 접수를 이어가되, 전체 복제 수 복구에는 Node 증설을 기다립니다.** 장애 중 피크 처리량까지 보장하는 구성은 아닙니다.

조회/접수에는 MySQL 장애 전환도 필요합니다. App Redis 장애는 Token 갱신/알림에 영향을 주고, SQS/Kafka 전체 장애 시 Outbox 작업의 발행이 지연됩니다.