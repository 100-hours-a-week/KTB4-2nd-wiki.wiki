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

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다. MAU 500만 명까지 늘었을 때도 같은 구조로 대응할 수 있는지 확인합니다.**

V2는 [국내 20~30대 여행 경험자 약 1,187만 명](./v2-container-scaling-architecture.md#12-v2의-현재-규모) 중 MAU 1만 명을 가정했습니다.

V3의 **MAU 300만 명**은 같은 사용자 범위에서 약 4명 중 1명이 매달 여담을 이용하는 규모입니다. 통계로 예측한 전환율보다는, 여담이 여행사진 정리의 대표 서비스로 성장했을 때를 기준으로 잡았습니다.

V2의 검색, 스토리 생성과 미분류 사진 관리에 이어, V3에서는 공유 링크로 참여한 사용자가 같은 여행과 스토리를 수정하는 기능이 추가됩니다. 새 사진 업로드뿐 아니라 기존 여행을 함께 조회하고 수정하는 이용도 늘어납니다.

### 1.1 처리 규모

여행 생성 빈도는 전국 국내여행 횟수에서 구한 연평균 5.87회를 적용했습니다. 피크 일자는 평균의 2.5배, 그날 여행 생성의 30%가 한 시간에 집중되고 여행당 사진은 150~200장이라고 보았습니다. 연평균 여행 횟수는 여담 사용자의 실측값이 아닌 대체값입니다.

이 기준으로 계산하면 `300만 명 × 5.87회 ÷ 12개월 ÷ 30일 × 2.5 × 30% ≈ 36,700건/시간`입니다.

| 구분 | MAU 300만 명 기준 |
| --- | ---: |
| 피크 한 시간 새 여행 | 약 36,700건 |
| 피크 Backend API 요청 | 평균 약 663~714 RPS |
| 피크 사진 유입 | 약 1,529~2,039장/초 |
| 월 신규 사진 | 약 2.20억~2.94억 장 |
| 월 신규 S3 원본 | 약 1.76~2.35PB |
| 월 신규 MySQL 사진 메타데이터 | 약 4.4~5.9TB |

Backend API 요청은 평균 DAU/MAU 20%와 [V2의 API 호출 기준](./v2-container-scaling-architecture.md#112-app-auto-scaling에-반영할-부하)으로 계산했습니다. 공동 수정 등 V3에서 추가한 요청은 포함하지 않습니다.

저장량에는 사진 한 장당 원본 8MB, 메타데이터 20KB를 적용했고 파생 이미지와 색인은 제외했습니다. MAU 500만 명에서는 같은 기준으로 피크 한 시간 새 여행 약 61,200건, 사진 유입 약 2,548~3,397장/초입니다.

### 1.2 서비스 소유와 변경 주기

V3는 **서비스를 소유하는 다섯 팀과 공통 기반을 운영하는 플랫폼 팀**으로 나뉜 조직을 가정합니다. 각 팀은 별도 코드 Repository를 사용하고, 담당 기능의 변경에 맞춰 배포합니다.

| 소유 팀 | Repository | 주요 변경 | 배포와 관리 경계 |
| --- | --- | --- | --- |
| Frontend | FE | 화면과 공유 흐름의 수시 개선 | Backend와 별도 배포 |
| 회원/인증 | Auth | 인증 정책과 OAuth 연동 | 인증 API만 교체 |
| 여행/공동 작업 | Trip | 앨범과 공동 수정 기능 출시 | API 배포와 Socket 연결 유지 분리 |
| 사진/업로드 | Photo | 지원 포맷과 변환 성능 | API와 변환 Worker 개별 교체 |
| AI | AI | 처리 코드와 모델의 서로 다른 출시 주기 | HTTP/작업 조정/GPU 개별 교체 |
| 플랫폼 | Platform | 공통 기반 점검과 Upgrade | Ingress, Node Group과 Kafka 관리 |

여섯 팀이 한 Cluster를 공유하므로, 한 팀의 배포나 증설이 다른 팀의 자원을 모두 사용하지 않도록 **팀별 변경 권한과 CPU/Memory 할당량**을 나눕니다.

## 2. V3에서 달라지는 처리 구조

V2 설계에서는 Frontend와 Backend를 ECS에 배치하고, AI는 외부 처리 환경으로 다뤘습니다. **V3에서는 사진 변환 Worker와 AWS의 AI 처리 구성을 추가하고, VLM은 RunPod에서 운영합니다.**

![여담 V3 서비스와 작업 처리 흐름](https://github.com/user-attachments/assets/6380a6b8-68c7-4e6a-a25b-e47591419631)

그림의 AI API는 HTTP FastAPI와 AI 작업 조정 Worker를 묶어 표현합니다.

### 2.1 업로드에서 결과 반영까지

1. **업로드와 접수**  
   브라우저는 사진 원본을 S3에 직접 업로드합니다. Backend는 작업 기록과 Outbox를 MySQL의 한 트랜잭션으로 저장한 뒤 접수에 응답하며, 사진 변환과 AI 완료까지 기다리지 않습니다.

2. **작업 전달**  
   사진 변환이 필요하면 SQS를 거쳐 사진 변환 Worker가 처리한 뒤 Kafka로 AI 작업을 전달합니다. 변환이 필요하지 않은 작업은 Backend가 Kafka로 바로 전달합니다.

3. **AI 처리와 결과 반영**  
   여행 생성의 모든 사진은 AWS의 GPU Worker가 임베딩하고, 스토리 생성은 AI 작업 조정 Worker가 RunPod VLM을 호출합니다. 완료 결과는 Kafka를 거쳐 Backend 결과 반영 Worker가 MySQL에 저장합니다.

Kafka는 여행 생성/여행 수정/스토리 생성에 요청과 완료 Topic을 각각 둡니다. 여행 생성은 사진 10장당 요청 메시지 하나를 보내고, 전체 사진의 처리와 결과 취합이 끝나면 완료 결과 한 건을 보냅니다.

### 2.2 검색, 진행률과 변경 알림

- **검색:** Backend가 HTTP FastAPI를 호출합니다.
- **진행률:** Backend가 HTTP FastAPI에 GET 폴링하고, HTTP FastAPI는 AI Redis의 작업 상태를 읽습니다.
- **공동 수정 알림:** WebSocket 서버가 같은 여행에 참여한 사용자에게 변경을 알립니다.

## 3. 도메인과 배포 경계

### 3.1 서비스를 나누는 기준

사진 유입에 따라 늘릴 기능과 한 여행의 상태를 함께 바꾸는 기능을 구분했습니다. 인증 정책과 AI 처리 코드도 여행 기능과 다른 주기로 바뀌므로 별도 서비스로 두었습니다.

| 영역 | 서비스 | 경계를 정한 기준 |
| --- | --- | --- |
| Backend | 회원/인증 | 인증 정책과 OAuth 연동의 독립 변경 |
| Backend | 여행/공동 작업 | 한 여행의 변경 순서와 정합성 |
| Backend | 사진/업로드 | 사진 유입에 따른 처리량 증가 |
| AI | AI 처리 | 연산 상태와 최종 여행 데이터의 구분 |

**사진/업로드**에는 업로드 세션, 완료 기록과 사진 메타데이터 처리를 모았습니다. 사진 유입이 늘어도 여행 조회/공동 수정 서버까지 함께 증설하지 않기 위해서입니다.

반대로 **여행/공동 작업**은 더 잘게 나누지 않았습니다. 앨범과 스토리 수정, 참여자 권한과 AI 결과 반영은 모두 같은 여행의 상태를 바꿉니다. 이를 별도 서비스로 나누면 한 여행의 변경 순서와 정합성을 서비스 사이에서 맞춰야 합니다.

AI는 처리 중인 작업 상태와 검색 색인을 관리합니다. 사용자에게 제공할 최종 여행 데이터는 여행 서비스가 소유하고, AI 결과도 여행 서비스에서 반영합니다.

### 3.2 독립 배포 단위

여행 서비스 하나를 배포할 때마다 API, 결과 소비와 Socket 연결을 모두 교체할 필요는 없습니다. 담당 서비스는 그대로 두고, 증설 기준과 교체 시점이 다른 역할을 나누어 **총 10개 단위**로 배포합니다.

| 서비스 | 독립 배포 대상 |
| --- | --- |
| Frontend | Frontend(Next.js) |
| 회원/인증 | 인증 API |
| 여행/공동 작업 | 여행 API<br>Backend 결과 반영 Worker<br>WebSocket 서버 |
| 사진/업로드 | 사진 API<br>사진 변환 Worker |
| AI | HTTP FastAPI<br>AI 작업 조정 Worker<br>임베딩 GPU Worker |

- **API와 Worker:** 사진 변환과 결과 반영은 대기 작업에 맞춰 증설하고, 처리 중인 작업을 마친 뒤 교체해야 합니다. API와 분리해 작업 적체나 Worker 교체가 요청 처리 용량에 영향을 주지 않도록 합니다.
- **여행 API와 WebSocket:** API 배포가 기존 연결을 끊지 않도록 나눕니다. WebSocket은 활성 연결 수에 맞춰 별도로 증설합니다.
- **AI의 세 역할:** 검색/폴링 때문에 HTTP 서버를 늘릴 때 Kafka 소비자 구성까지 바뀌지 않도록 작업 조정을 분리합니다. 임베딩은 GPU 용량과 모델 교체 주기에 맞춰 별도로 운영합니다.

HTTP FastAPI와 AI 작업 조정 Worker는 같은 Image를 사용하더라도 실행 명령과 배포 버전을 따로 관리합니다. MySQL, Redis, Qdrant와 Kafka도 이 10개 애플리케이션의 배포에 묶어 함께 교체하지 않습니다.

## 4. Kubernetes 도입 판단

서비스별 배포는 나눴지만, 변경 권한과 자원 할당량은 팀 단위로 관리해야 합니다. 여행 팀의 API, 결과 반영 Worker와 WebSocket을 따로 증설하더라도, 세 역할이 사용할 자원의 총량은 함께 제한하는 식입니다.

### 4.1 ECS 유지와 Kubernetes 전환

V2의 ECS를 유지해도 Service별 독립 배포와 지표 기반 확장은 가능합니다. 전환 여부는 기능의 유무보다, 여러 팀의 권한과 자원 정책을 어떻게 관리할지에 두고 비교했습니다.

| 운영 요구 | ECS | Kubernetes |
| --- | --- | --- |
| 팀별 권한과 자원 할당량 | [IAM](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security_iam_service-with-iam.html), Service별 상한과 팀 총량 검증 | Namespace/RBAC, [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| 요청/연결 수와 Queue 적체에 따른 확장 | [CloudWatch 지표와 Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) | HPA/KEDA |
| CPU/GPU 실행 용량 분리 | Fargate와 [GPU용 ECS on EC2](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html) | 전용 Node와 배치 정책 |
| Kafka 설정의 공통 관리 | MSK/EC2, Topic/계정 관리 자동화 | [Strimzi의 선언 리소스](https://strimzi.io/docs/operators/latest/full/overview) |

ZSET 길이와 WebSocket 연결 수의 수집기는 어느 방식에서도 직접 운영합니다. 이 지표를 사용하는 확장 정책의 관리 방식이 달라집니다.

### 4.2 선택과 운영 부담

ECS에 공통 템플릿과 별도 정책 검증을 추가할 수도 있지만, V3에서는 **Cluster 안에서 팀별 권한과 자원 예산을 제한하는 방식**을 택했습니다. Kubernetes의 RBAC과 ResourceQuota로 변경 범위와 CPU/Memory requests 합계를 제한합니다.

서비스별 확장 정책과 Kafka의 Topic/계정도 Kubernetes 리소스로 선언해 같은 변경 절차로 관리합니다. 대신 Control Plane과 공통 제어 기능을 실행할 Node의 상시 비용을 부담합니다.

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

**Control Plane은 EKS로 운영합니다.** 여담에는 API Server나 etcd의 동작을 직접 변경할 요구가 없어, 제어부 복구보다 서비스 배포와 CPU/GPU, Kafka 운영에 집중하기로 했습니다.

| 기준 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| AZ 장애 대응 | etcd 3대/3 AZ와 API Server 접속 경로 직접 구성 | [AWS가 세 AZ에 제어부 분산](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html) |
| 제어부 유지/복구 | 인증서, etcd Backup/복원과 패치 직접 운영 | AWS가 제어부 유지/복구 |
| 제어부 비용 | EC2 3대, EBS와 API Server 진입 경로 | [표준 지원 $0.10/시간](https://aws.amazon.com/eks/pricing/) |

제어부 중단 시 기존 Pod가 요청을 받더라도 배포와 재배치는 멈춥니다. kubeadm도 [세 AZ의 etcd 정족수](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)를 구성할 수 있지만, 접속 경로와 복원까지 직접 책임져야 합니다.

EKS 제어부는 표준 지원 기준 **월 약 $73**(730시간)이며, Node/EBS/Load Balancer는 별도입니다. 연장 지원 요금이 적용되기 전에 버전을 올립니다.

### 5.2 Node는 Managed Node Group으로 운영

**추가 Node 관리 요금과 계획된 교체 시점을 기준으로 Managed Node Group을 선택했습니다.** GPU는 최대 두 대, Kafka는 EBS를 사용하는 조건으로 비교했습니다.

| 실행 방식 | 관리 범위 | 여담에서의 운영 조건 |
| --- | --- | --- |
| [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) | AWS가 Pod 실행 기반 관리 | GPU/EBS/DaemonSet 미지원, EC2 병행 필요 |
| [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html) | Node 확장/교체와 주요 드라이버 관리 | EC2 외 관리 요금, Node 수명 최대 21일 |
| [Managed Node Group](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | EC2 그룹 생성과 Update 시 교체 자동화 | 추가 Node 관리 요금 없음, 기반 구성 직접 운영 |

요청 Pod만 Fargate에 두는 혼합 구성도 가능합니다. Auto Mode도 GPU와 [고정 용량 NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)을 지원하며, Node 확장과 드라이버 관리 부담을 줄여줍니다.

V3에서는 자동화에 대한 [추가 관리 요금](https://aws.amazon.com/eks/pricing/)을 내는 대신 기반 구성을 직접 운영하고, **GPU 사용량과 Kafka 복제 상태를 확인해 계획된 교체를 시작하는 방식**을 택했습니다. Auto Mode의 최대 21일 수명에 따른 교체보다, 처리 여유에 맞춰 유지보수 시점을 정하는 쪽을 우선했습니다.

MNG도 보안 패치와 Node 교체는 필요합니다. 추가 관리 요금을 지불하지 않는 대신, 유지보수와 확장 도구 운영 부담을 직접 감수하는 선택입니다.

- **GPU:** 평시 한 대에 새 Node 한 대를 더해, 모델 적재와 처리 준비 후 전환합니다. 짧은 추가 과금보다 임베딩 처리 유지를 우선합니다.
- **Kafka:** 같은 AZ의 Broker/EBS 관계를 유지하며 한 대씩 교체합니다. 각 Broker의 복제 상태를 확인한 뒤 다음 Node로 진행합니다.

<details>
<summary>GPU 교체 시 8 vCPU 할당량을 지키는 방법</summary>

- 교체용 Group에 `g4dn.xlarge` 한 대만 추가하고, 기존 Worker의 작업 종료 후 기존 Group을 축소/제거합니다.
- 교체 중 GPU 자동 확장을 고정합니다. 이미 두 대가 처리 중이면 계획된 교체를 미룹니다.
- 단일 AZ에서도 추가 Node 두 대를 만들 수 있는 [MNG 기본 Update](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html)는 그대로 사용하지 않습니다.

</details>

### 5.3 애플리케이션 실행 방식

**3.2절의 10개 배포 단위는 각각 `Deployment`로 실행합니다.** 요청 서버와 Worker는 부하가 쌓이는 지점이 달라, 확장 방식도 나눕니다.

- **요청 서버 — HPA:** Frontend와 API는 CPU와 요청 수, WebSocket은 활성 연결 수에 따라 Pod 수를 조절합니다.
- **Worker — KEDA:** 사진 변환, 결과 반영, AI 작업 조정과 임베딩 Worker는 작업 적체에 따라 Deployment의 Pod 수를 조절합니다.

Worker는 실행 중인 Pod가 여러 작업을 이어서 처리합니다. 사진 10장마다 `Job`을 만들면 피크 시간에만 약 55만~73만 번 생성/종료해야 하므로, [KEDA의 `ScaledJob`](https://keda.sh/docs/latest/concepts/scaling-jobs/) 대신 Deployment 확장을 택해 프로세스와 GPU에 적재한 모델을 재사용합니다.

Kafka의 Broker ID와 디스크는 애플리케이션 Deployment와 별도로 Strimzi의 `KafkaNodePool`로 관리합니다.

## 6. 노드와 가용 영역 배치

사진 변환과 AI 작업의 적체가 조회/업로드 용량을 잠식하지 않도록, **Node를 역할별로 나누고 AZ별 평시 용량을 확보합니다.**

### 6.1 Node Group 분리

서비스마다 Node를 따로 두지는 않고, 자원 특성과 장애 영향을 기준으로 다섯 역할로 묶습니다.

| Node Group | 실행 대상 | 분리 이유 |
| --- | --- | --- |
| `system` | DNS/Controller/Operator | 작업 적체 중에도 제어 기능 유지 |
| `api` | Frontend/API/WebSocket | 조회와 업로드 접수 용량 확보 |
| `worker` | 사진 변환/결과 반영/AI 작업 조정 | CPU 작업과 요청 처리의 자원 경쟁 방지 |
| `gpu-a` / `gpu-b` | 임베딩 GPU Worker | GPU 전용 자원 사용 |
| `kafka` | Broker/KRaft Controller | Broker 자원과 디스크 I/O 격리 |

요청용 Node가 비어 있어도 Worker 증설에는 별도 용량이 필요합니다. **유휴 자원 공유보다 요청 처리 용량의 격리를 우선했습니다.**

### 6.2 역할별 AZ 배치

**요청/CPU 작업은 두 AZ, Kafka는 세 AZ에 배치합니다.** GPU를 AZ별 두 Group으로 나눠 전체 Managed Node Group은 여섯 개입니다.

- **요청 서버/CPU Worker:** 배포 단위별로 A/B에 Pod 한 개씩 두어 한 AZ 장애 후에도 처리를 이어갑니다.
- **Kafka:** Broker/Controller 세 대를 A/B/C에 한 대씩 둡니다. 한 AZ 장애 후에도 Controller 정족수와 최소 ISR 2를 확보하기 위한 배치입니다.
- **GPU:** A에 한 대, B에 0~1대를 둡니다. 두 번째 Node를 다른 AZ에 두되, 평시 대기 Node 비용은 쓰지 않습니다.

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

**Pod의 requests를 기준으로 계산한 초기 배치 예산**이며, V3 처리량을 검증한 사양은 아닙니다.

| Node Group | 인스턴스 | 평시 배치 |
| --- | --- | --- |
| `system` | `m6i.large` | A/B에 각 1대, 총 2대 |
| `api` | `m6i.large` | A/B에 각 2대, 총 4대 |
| `worker` | `m6i.large` | A/B에 각 2대, 총 4대 |
| `kafka` | `m6i.large` | A/B/C에 각 1대, 총 3대 |
| `gpu-a` / `gpu-b` | `g4dn.xlarge` | 평시 1대, 최대 2대 |

`m6i.large` 한 대의 애플리케이션 예산을 **1.8 vCPU/6Gi**로 잡았습니다. AZ당 `api`는 2.5 vCPU/5Gi, `worker`는 2 vCPU/4Gi를 요청하므로, 두 Group 모두 CPU 기준으로 두 대가 필요합니다.

- **배포 여유:** `api`의 AZ당 용량은 3.6 vCPU/12Gi입니다. 한 서비스 교체에 필요한 추가 Pod(최대 0.5 vCPU/1Gi)를 수용하되, 여러 팀의 동시 배포까지 보장하지는 않습니다.
- **공통 기능/Kafka:** `system`은 Controller/Operator requests 합계와 대조할 예산입니다. Kafka는 Broker당 1 vCPU/4Gi로, 사진 원본이 아닌 작업 참조/결과를 전달하는 조건입니다.

<details>
<summary>Pod별 자원 예산과 Node 수 산정</summary>

**평시 Pod 수와 requests**

| 배포 대상 | 평시 Pod 수 | Pod당 CPU request | Pod당 Memory request |
| --- | ---: | ---: | ---: |
| Frontend, 여행/사진 API, HTTP FastAPI | 각 2개 | 500m | 1Gi |
| 인증 API, WebSocket | 각 2개 | 250m | 512Mi |
| 사진 변환 Worker | 2개 | 1000m | 2Gi |
| Backend 결과 반영, AI 작업 조정 Worker | 각 2개 | 500m | 1Gi |
| 임베딩 GPU Worker | 1개, 최대 2개 | 2 vCPU | 8Gi |

합계는 요청 Pod 12개, CPU Worker 6개와 GPU Pod 1개입니다. GPU Pod는 GPU 한 개도 요청합니다.

- **Memory limit:** request의 1.5배. JVM Heap과 모델/런타임 메모리를 포함합니다.
- **요청 서버 CPU:** 일괄 limit 없이 짧은 Burst를 허용하되, Memory 압박과 컨테이너 OOM을 관측합니다.

**Node 수 산정**

```text
AZ별 Node 수 = ceil(max(합산 CPU requests ÷ 1.8 vCPU, 합산 Memory requests ÷ 6Gi))
```

실제 배치에서는 [Node Allocatable](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/)에서 DaemonSet requests를 뺀 용량과 Pod IP 상한을 확인합니다. 가장 큰 CPU Worker(1 vCPU/2Gi)도 Node 한 대에 들어가야 합니다.

</details>

### 6.4 AZ 장애 시 유지 범위와 용량 한계

**한 AZ 장애 시 여행 조회와 새 업로드/작업 접수를 재시도 후 이어가는 것이 목표입니다.**

| 경로 | 정상 AZ에서 이어갈 동작 | 허용할 영향 |
| --- | --- | --- |
| 사용자 요청 | 정상 AZ의 Frontend/API/WebSocket Pod로 처리 | 일부 요청 재시도, Socket 재연결 |
| CPU Worker | 다른 AZ에서 작업 소비 | 처리 중 작업의 재전달과 완료 지연 |
| Kafka | 두 AZ의 복제본으로 리더 전환/소비 | 전환 중 발행 재시도 |
| 임베딩(AZ A 장애) | `gpu-b`의 Node와 모델 준비 후 재개 | GPU 준비 시간만큼 지연 |

**용량 한계:** 정상 AZ의 요청 Pod 6개로 처리를 이어갑니다. 해당 `api` Node 용량은 3.6 vCPU지만 전체 12개 Pod 복구에는 5 vCPU가 필요하므로, 추가 Node 없이는 평시 복제 수나 피크 처리량을 보장하지 않습니다.

**공통 의존성:** 조회/접수에는 MySQL 장애 전환도 필요합니다. App Redis 장애 시 Token 갱신/알림이 영향을 받고, SQS/Kafka 전체 장애 시 Outbox에 접수한 작업의 발행이 지연됩니다.