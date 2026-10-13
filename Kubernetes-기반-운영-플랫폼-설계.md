> 선행 설계: [V1 초기 배포 아키텍처](./v1-initial-deployment-architecture.md) <br>
> 선행 설계: [V1 CI 파이프라인 설계](./v1-ci-pipeline-design.md) <br>
> 선행 설계: [V1 CD 파이프라인 설계](./v1-cd-pipeline-design.md) <br>
> 선행 설계: [V2 컨테이너 기반 서비스 확장 설계](./v2-container-scaling-architecture.md)

## 목차

1. [성장한 V3 상황: MAU 300만](#1-성장한-v3-상황-mau-300만)
2. [V3의 처리 규모](#2-v3의-처리-규모)
3. [V3에서 달라지는 처리 구조](#3-v3에서-달라지는-처리-구조)
4. [도메인과 배포 경계](#4-도메인과-배포-경계)
5. [Kubernetes 클러스터 선택](#5-kubernetes-클러스터-선택)
6. [노드와 가용 영역 배치](#6-노드와-가용-영역-배치)
7. [외부 요청의 진입 경로](#7-외부-요청의-진입-경로)
8. [요청 서버와 Worker의 실행 방식](#8-요청-서버와-worker의-실행-방식)

## 1. 성장한 V3 상황: MAU 300만

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다. 또한 MAU 500만 명은 같은 구조가 다음 성장까지 이어질 수 있는지 확인하는 확장 검증선으로 둡니다.**

V2는 [국내 20~30대 여행 경험자 약 1,187만 명](./v2-container-scaling-architecture.md#12-v2의-현재-규모) 중 MAU 1만 명을 가정했습니다.

V3는 같은 사용자 범위에서 약 4명 중 1명이 매달 여담을 이용하는 상황을 가정해 **MAU 300만 명**을 기준 규모로 잡았습니다. V2의 300배까지 커졌을 때 기존 구조가 어디까지 유지될 수 있는지 확인하기 위한 높은 성장 가정이지, 통계로 예측한 전환율은 아닙니다. 

V2의 검색, 스토리 생성과 미분류 사진 관리에 이어, V3에서는 공유 링크로 참여한 사용자가 같은 여행과 스토리를 수정하는 기능도 가정합니다. 사진을 새로 올리지 않는 이용에서도 기존 여행의 조회와 수정, 변경 알림이 발생합니다.

## 2. V3의 처리 규모

여행 생성은 전국 국내여행 횟수에서 구한 연평균 5.87회를 대체값으로 사용했습니다. 피크 일자는 평균의 2.5배, 그날 여행 생성의 30%가 한 시간에 집중되고 여행당 사진은 150~200장이라고 보았습니다. 이 기준으로 계산하면 `300만 명 × 5.87회 ÷ 12개월 ÷ 30일 × 2.5 × 30% ≈ 36,700건/시간`입니다.

| 구분 | MAU 300만 명 기준 |
| --- | ---: |
| 피크 한 시간 새 여행 | 약 36,700건 |
| 피크 Backend API 요청 | 평균 약 663~714 RPS |
| 피크 사진 유입 | 약 1,529~2,039장/초 |
| 월 신규 사진 | 약 2.20억~2.94억 장 |
| 월 신규 S3 원본 | 약 1.76~2.35PB |
| 월 신규 MySQL 사진 메타데이터 | 약 4.4~5.9TB |

Backend API 요청은 평균 DAU/MAU 20%와 [V2의 API 호출 기준](./v2-container-scaling-architecture.md#112-app-auto-scaling에-반영할-부하)으로 계산한 값이므로 공동 수정 등 V3에서 추가한 요청은 포함하지 않습니다. 저장량에는 사진 한 장당 원본 8MB, 메타데이터 20KB를 적용했으며 파생 이미지와 색인은 제외했습니다. MAU 500만 명에서는 같은 기준으로 피크 한 시간 새 여행 약 61,200건, 사진 유입 약 2,548~3,397장/초입니다.

## 3. V3에서 달라지는 처리 구조

피크 한 시간에 생성되는 여행 약 36,700건은 업로드 접수 뒤 AI 작업으로 이어지고, 사진 변환이 필요한 작업은 그 전에 변환을 거칩니다. V3에서는 사진 변환 Worker를 일반 Backend API와 분리해 복수로 운영합니다.

```text
사진 변환 필요: Backend → SQS(사진 변환 Queue) → 사진 변환 Worker → Kafka(여행 생성 요청)
사진 변환 불필요: Backend → Kafka(여행 생성 요청)
여행 생성 완료: AI → Kafka(여행 생성 완료) → Backend
```

Backend는 새 여행의 작업 기록과 Outbox Event를 MySQL의 한 트랜잭션으로 저장하고, Commit이 끝나면 접수 완료를 응답합니다. SQS 또는 Kafka로의 발행은 그다음에 진행하며, 발행에 실패한 Event는 Outbox에서 다시 가져옵니다.

Backend/AI 사이에는 하나의 Kafka를 사용하고, 여행 생성/여행 수정/스토리 생성마다 요청과 완료 Topic을 한 쌍씩 둡니다.

| 작업 | 요청 Topic을 소비한 뒤 | 완료 Topic을 소비한 뒤 |
| --- | --- | --- |
| 여행 생성 | AI 작업 조정 Worker가 사진 처리 ZSET에 등록, 임베딩 GPU Worker가 처리 | Backend 결과 반영 Worker가 여행 결과 저장 |
| AI 처리가 필요한 여행 수정 | AI 작업 조정 Worker가 사진 처리 ZSET에 등록, 임베딩 GPU Worker가 처리 | Backend 결과 반영 Worker가 수정 결과 저장 |
| 스토리 생성 | AI 작업 조정 Worker가 스토리 처리 ZSET에 등록한 뒤 선점해 RunPod VLM 호출 | Backend 결과 반영 Worker가 스토리 결과 저장 |

여행 생성의 사진 작업은 Backend 또는 사진 변환 Worker가 사진 10장당 메시지 하나를 보냅니다. AI는 한 여행의 모든 Batch 처리와 결과 취합을 마친 뒤, 사진 전체에 대한 완료 결과 한 건을 보냅니다.

AI 작업 조정 Worker는 요청을 AI Redis의 해당 ZSET에 등록한 뒤 Kafka Offset을 Commit합니다. Backend 결과 반영 Worker는 MySQL에 결과를 반영한 뒤 완료 Topic의 Offset을 Commit합니다. AI Redis의 대기 작업이 사라지면 Backend가 MySQL 작업 기록을 기준으로 재발행하며, 재전달된 작업과 결과는 작업 ID로 중복 반영을 막습니다.

진행률은 Backend가 HTTP FastAPI에 GET 폴링해 AI Redis의 작업 상태를 읽고, 검색도 Kafka를 거치지 않고 HTTP로 호출합니다.

4단계 설계에서는 AI를 외부 처리 환경으로 다뤘습니다. V3에서는 HTTP FastAPI와 AI 작업 조정 Worker, 임베딩 GPU Worker, AI Redis 및 Qdrant를 AWS에 두고, RunPod VLM은 AI 작업 조정 Worker가 호출합니다. 여행 생성에 업로드한 모든 사진은 임베딩 대상입니다.

![여담 V3 서비스와 작업 처리 흐름](assets/architecture/v3-service-flow-kafka.png)

그림은 여행 생성의 논리적 작업/결과 경로를 표시합니다. 그림의 AI API는 HTTP 요청 처리와 작업 조정을 묶어 표현했으며, 실제 배포 단위는 4.2절과 같이 분리합니다.

## 4. 도메인과 배포 경계

### 4.1 서비스를 나누는 기준

V3에서는 Backend를 회원/인증, 여행/공동 작업, 사진/업로드 서비스로 나눕니다. AI도 Kafka를 경계로 별도 서비스를 이룹니다. 각 서비스가 직접 갱신하는 상태는 다음과 같습니다.

| 영역 | 서비스 | 직접 갱신하는 상태 |
| --- | --- | --- |
| Backend | 회원/인증 | 계정, Refresh Token 회전/폐기 상태 |
| Backend | 여행/공동 작업 | 여행, 앨범, 스토리, 참여자 권한, AI 완료 결과와 작업 기록 |
| Backend | 사진/업로드 | 업로드 세션/완료 기록, 사진 메타데이터와 변환 결과 |
| AI | AI 처리 | AI Redis의 작업 상태, Qdrant 색인과 AI 처리 결과 |

사진 원본은 S3로 직접 전송되지만, 피크에 초당 약 1,529~2,039장에 대한 업로드 제어와 완료 기록이 발생합니다. 이 경로를 여행 조회/수정과 분리하고, 여행 서비스는 완료된 사진의 참조로 작업을 접수합니다.

반면 앨범, 스토리, 참여자 권한과 AI 완료 결과는 모두 같은 여행의 상태를 바꿉니다. 이들을 더 나누면 한 여행의 변경 순서와 정합성을 서비스 간에 맞춰야 하므로 여행/공동 작업 안에 둡니다.

인증 정책과 OAuth 연동은 여행 조회/사진 접수 API를 함께 교체하지 않고 변경합니다. AI도 여행 데이터를 직접 갱신하지 않고 Kafka 결과를 보내며, 여행 서비스가 최종 상태를 반영합니다. Frontend는 V2처럼 별도의 SSR 서비스입니다.

### 4.2 독립 배포 단위

서비스 안에서도 요청 처리, Queue 소비, 연결 유지의 실행 방식이 다릅니다. V3에서는 다음 **10개 단위**를 독립적으로 증설하고 교체합니다.

```text
Frontend
└─ Next.js
회원/인증
└─ 인증 API
여행/공동 작업
├─ 여행 API
├─ Kafka 결과 반영 Worker
└─ WebSocket 서버
사진/업로드
├─ 사진 API
└─ 사진 변환 Worker
AI
├─ HTTP FastAPI
├─ AI 작업 조정 Worker
└─ 임베딩 GPU Worker
```

- **사진:** 사진 API는 업로드 접수를 유지하고, 변환 Worker는 SQS 적체와 처리 중 종료에 맞춰 따로 증설/교체합니다.
- **결과 반영:** Kafka 결과를 MySQL에 기록하는 Worker는 여행 API의 요청 처리와 다른 소비/재처리 수명을 가집니다.
- **WebSocket:** 연결을 유지하는 서버를 여행 API와 함께 교체하지 않아, API 배포가 기존 연결을 끊지 않게 합니다.
- **AI 요청/작업 조정:** HTTP FastAPI는 검색과 상태 조회를 처리합니다. AI 작업 조정 Worker는 Kafka 요청을 ZSET에 등록하고, 스토리 작업을 선점해 VLM을 호출합니다. HTTP Pod 증설이 Kafka 소비자 수와 VLM 호출 수를 바꾸지 않도록 분리합니다.
- **임베딩:** GPU Worker는 사진 처리 ZSET을 소비하며 GPU Node 용량에 맞춰 증설합니다.

두 AI 단위는 같은 Image를 쓰더라도 HTTP 서버와 작업 소비 루프를 각각 실행하는 별도 Deployment로 둡니다. 각 단위의 버전과 Rollback을 독립적으로 관리하며, MySQL, Redis, Qdrant와 Kafka는 애플리케이션 배포와 수명을 묶지 않습니다.

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

V3의 Worker Node는 두 가용 영역에 배치하지만, **Control Plane은 어느 한 영역이 중단돼도 새 Pod 배치와 Node 등록을 계속할 수 있어야 합니다.** EC2에 kubeadm으로 구성해도 가능하나, Control Plane의 장애 범위는 Worker Node와 별도로 설계해야 합니다.

etcd 3개를 두 영역에 2:1로 두면 2개가 있는 영역의 장애 시 정족수 2개를 채우지 못합니다. 기존 Pod가 모두 즉시 멈추는 것은 아니지만, Kubernetes가 새 상태를 기록하지 못해 재배치와 복구가 막힙니다.

이를 피하려면 [Control Plane과 etcd를 세 영역에 하나씩 분산](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)해야 합니다. kubeadm은 여기에 API Server의 공통 진입 경로, 인증서, Upgrade와 복구를 직접 운영해야 합니다. EKS는 [API Server 2개 이상과 etcd 3개를 세 영역에서 운영하고 장애 인스턴스를 교체](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html)합니다.

**Control Plane 비용도 kubeadm이 무조건 낮지는 않습니다.** [EKS의 일반 Cluster 요금은 시간당 $0.10](https://aws.amazon.com/eks/pricing/)으로 월 730시간 기준 약 $73이며 Worker Node 비용은 별도입니다. kubeadm에는 Cluster 요금이 없지만 세 영역의 Control Plane EC2 3대, 디스크와 API Server 진입 경로가 필요합니다.

EC2 한 대가 시간당 $0.034만 넘어도 세 대의 인스턴스 요금이 EKS Cluster 요금보다 높습니다. 이는 가격 차이를 보는 기준점이며, 실제 차액은 서울 Region의 인스턴스 크기와 디스크, Load Balancer 구성을 넣어 산정해야 합니다.

여담에는 API Server나 etcd를 변경할 요구가 없습니다. 같은 세 영역의 장애 범위를 확보하면서 Control Plane 복구까지 팀이 맡을 이점이 작다고 판단해 **EKS를 선택했습니다.** 대신 Cluster 요금과 AWS 의존을 받아들이고, Kubernetes 버전이 [연장 지원 요금](https://aws.amazon.com/eks/pricing/)으로 넘어가지 않도록 Upgrade를 운영합니다.

### 5.2 Node는 Managed Node Group으로 운영

EKS의 Control Plane 선택과 Pod를 실행할 방식은 별개입니다. 여담은 두 영역의 상시 요청 서버, CPU Worker와 `g4dn.xlarge` 임베딩 Worker를 함께 운영합니다.

| 실행 방식 | 여담에 적용했을 때 |
| --- | --- |
| EKS on Fargate | CPU API는 실행할 수 있지만 [GPU와 DaemonSet을 지원하지 않아](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) 임베딩에는 EC2 Node를 따로 둬야 합니다. Cluster 요금에 Fargate 실행 요금도 더해집니다. |
| EKS Auto Mode | [`g4dn`](https://docs.aws.amazon.com/eks/latest/userguide/automode-learn-instances.html)과 [고정 크기 NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)도 지원해 배제할 수 없는 후보입니다. Node/Addon 교체를 AWS가 맡는 대신 [최대 21일 안에 Node를 교체](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)하며, [EC2 외 관리 요금](https://aws.amazon.com/eks/pricing/)이 붙습니다. GPU Node를 두 대 이하로 묶으면 교체용 Node를 미리 추가할 여유가 없어 교체 지연이나 임베딩 중단을 감수해야 합니다. |
| Managed Node Group | `system`/`api`/`worker`/`gpu`별 EC2 수와 Upgrade 시점을 팀이 정합니다. AWS가 Node 등록과 교체 시 Drain을 처리하지만, AMI/Addon Upgrade와 작업 종료 절차는 팀이 운영합니다. |

**Managed Node Group을 선택합니다.** GPU는 평소 한 대, 최대 두 대라는 상한이 있어 교체 시점을 AI 작업 적체와 맞출 필요가 있습니다.

CPU Node는 새 Node를 먼저 띄우는 기본 Upgrade로 요청 용량을 유지합니다. GPU Node는 [기존 Node를 먼저 종료하는 최소 용량 Upgrade](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html)로 두 대 상한을 지킵니다. 이때 임베딩은 일시 중단될 수 있으며, 처리 중이던 작업은 AI Redis의 상태와 대기열을 기준으로 새 Worker가 다시 수행합니다.

Pod 증설로 기존 Node에 자리가 부족해지면 Cluster Autoscaler가 Managed Node Group의 크기를 조정합니다. GPU Node Group은 최소 1대, 최대 2대로 제한하므로 Pod 확장이나 배포가 세 번째 GPU Node를 만들지는 않습니다.

## 6. 노드와 가용 영역 배치

**한 가용 영역이 중단돼도 여행 조회와 새 업로드/작업 접수는 재시도 후 이어갑니다.** 사진 변환과 AI 완료는 지연을 허용합니다. 이를 위해 요청 서버와 CPU Worker는 두 영역에 미리 배치하지만, GPU는 평소 한 대만 운영합니다.

### 6.1 Node Group과 평시 배치

10개 독립 배포 단위를 각각 다른 Node Group에 두지 않고, 필요한 자원과 확장 신호에 따라 네 그룹으로 묶습니다.

| Node Group | 실행 대상 | 평시 배치와 분리 이유 |
| --- | --- | --- |
| `system` | CoreDNS, AWS Load Balancer Controller | 두 AZ에 배치해 서비스 증설과 무관하게 Cluster 통신과 ALB 대상 등록을 유지 |
| `api` | Frontend, 인증·여행·사진 API, WebSocket, HTTP FastAPI | 두 AZ에 배치해 사용자 요청과 상태 조회의 기본 용량 확보 |
| `worker` | 사진 변환, Kafka 결과 반영, AI 작업 조정 Worker | 두 AZ에 배치해 작업 적체가 요청용 CPU를 차지하지 않도록 분리 |
| `gpu` | 임베딩 GPU Worker | 평소 한 AZ에 `g4dn.xlarge` 한 대, 적체 시 최대 두 대로 제한 |

Frontend, 각 Backend API, WebSocket과 HTTP FastAPI는 **각각 최소 두 Pod를 두 AZ에 나눠** 실행합니다. 사진 변환, 결과 반영과 AI 작업 조정 Worker도 양쪽 AZ에 배치합니다. `api`와 `worker`를 나눈 것은 배포 단위가 달라서가 아니라, 작업 적체로 CPU Worker를 늘려도 요청 서버의 Node 용량을 침범하지 않게 하기 위해서입니다.

### 6.2 한 AZ가 중단됐을 때

| 경로 | 다른 AZ에서 이어가는 동작 | 사용자에게 보이는 영향 |
| --- | --- | --- |
| 사용자 요청 | 기존 Frontend·API·WebSocket Pod가 요청을 받음 | 전환 중 일부 요청 재시도, WebSocket 재연결 |
| 사진 변환·결과 반영·AI 작업 조정 | 다른 AZ의 Worker가 작업 소비를 계속함 | 처리 중이던 작업의 재전달·재소비로 완료 지연 |
| 임베딩 | GPU가 있던 AZ가 중단되면 다른 AZ에 GPU Node를 준비 | 새 Node가 실행될 때까지 임베딩 지연 |

요청 Pod가 살아 있어도 MySQL 장애 전환에 실패하면 조회와 접수는 멈춥니다. App Redis 장애는 Token 갱신과 변경 알림에 영향을 주며, Kafka/SQS 장애 시에는 MySQL Outbox에 접수한 작업의 발행이 지연됩니다. **Pod의 AZ 분산만으로 서비스의 AZ 장애 대응이 완성되지는 않습니다.**

### 6.3 장애 시 용량과 GPU 상한

- **요청 용량:** 두 AZ에 전체 피크 용량을 각각 중복 배치하지는 않습니다. 피크 Backend API 663~714 RPS에도 공동 수정은 포함되지 않아, 한 AZ에서 실제로 처리할 수 있는 요청량은 부하 시험으로 확인해야 합니다.
- **임베딩 용량:** 월 신규 사진 2.20억~2.94억 장을 처리하려면 평균 초당 약 85~113장을 임베딩해야 합니다. GPU 최대 두 대는 비용 상한이지 처리량 보장이 아닙니다. 이 처리량에 못 미치면 AI 작업 적체가 계속 늘어납니다.

## 7. 외부 요청의 진입 경로

브라우저의 Frontend, Backend API와 WebSocket 요청은 HTTP(S)로 시작합니다. 사진 원본은 Presigned URL을 통해 S3에 직접 업로드하며, HTTP FastAPI와 MySQL, Redis, Kafka는 외부에 공개하지 않습니다.

### 7.1 ALB와 Ingress

Service `LoadBalancer`로 NLB를 만들면 Frontend와 여러 API를 한 주소에서 구분할 HTTP 라우팅 계층이 별도로 필요합니다. 여담의 외부 요청은 HTTP(S)와 WebSocket이므로 **Ingress와 공용 ALB 한 개를 선택합니다.**

[AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)가 URL 경로·Host 규칙을 ALB에 반영합니다. Socket 전용 Load Balancer나 서비스별 NLB는 두지 않습니다.

| 연결 구간 | 구성 |
| --- | --- |
| 사용자 → ALB | 두 AZ의 Public Subnet에 배치. ACM 인증서로 HTTPS 443을 제공하고 HTTP 80은 [443으로 전환](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/tasks/ssl_redirect/) |
| ALB → 요청 Pod | TLS는 ALB에서 종료. Private Subnet의 Pod IP를 [`ip` Target Type](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)으로 등록하고, ALB Security Group에서 오는 트래픽만 Target Port에 허용 |
| Cluster 내부 | 내부 호출을 받는 서비스는 `ClusterIP`로 접근. 외부용 `NodePort`는 생성하지 않음 |

### 7.2 도메인별 Namespace와 공용 라우팅

Frontend, 회원/인증, 여행/공동 작업, 사진/업로드는 각자의 Namespace를 사용합니다. Ingress가 다른 Namespace의 Service를 직접 가리키지 못하므로, [각 Namespace의 Ingress를 IngressGroup으로 묶어](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) ALB 한 개를 공유합니다.

서비스 팀은 자기 Deployment와 Service를 배포합니다. 반면 Ingress 생성·수정은 플랫폼 담당만 할 수 있게 제한합니다. IngressGroup에 참여한 한 팀의 규칙이 다른 팀의 경로 우선순위를 바꿀 수 있기 때문입니다.

### 7.3 배포와 장애 시 연결 처리

요청 서버의 교체 순서는 다음과 같습니다.

1. 새 Pod가 Readiness Probe를 통과합니다.
2. [ALB Pod Readiness Gate](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/pod_readiness_gate/)가 ALB Target의 `Healthy` 상태를 확인합니다.
3. 이전 Pod를 새 요청 대상에서 제외하고, 처리 중인 요청에 종료 유예 시간을 줍니다.

Readiness Gate 주입을 위해 대상 Namespace에 Label을 붙이고 Service·Ingress를 Pod보다 먼저 생성합니다. 이 순서로 새 Pod가 ALB에 등록되기 전에 이전 Pod가 종료되는 상황을 막습니다.

| 상황 | 요청 경로의 동작 |
| --- | --- |
| 한 AZ의 대상 중단 | ALB가 다른 AZ의 정상 대상으로 전달. 전환 중 요청 재시도와 기존 WebSocket 재연결은 필요할 수 있음 |
| Controller 또는 Kubernetes API 중단 | ALB의 기존 라우팅은 계속 작동하지만 새 Pod의 Target 등록과 Ingress 변경은 반영되지 않음 |

AWS Load Balancer Controller는 두 AZ의 `system` Node에서 실행합니다. 공용 ALB의 경로 규칙 오류는 여러 서비스에 영향을 주므로, Ingress 변경은 서비스 Pod 배포와 구분해 검증합니다.

## 8. 요청 서버와 Worker의 실행 방식

### 8.1 상시 실행하는 10개 Deployment

**4.2절의 10개 배포 단위를 각각 `Deployment`로 실행합니다.** 검색/진행률 조회가 늘어 HTTP FastAPI를 증설해도 Kafka 소비자 그룹과 VLM 호출 수는 바뀌지 않습니다. AI 작업 조정 Worker는 `worker` Node에서 요청 Topic 소비와 스토리 실행을 맡고, 임베딩 GPU Worker는 GPU Node에서 따로 실행합니다.

| 실행 대상 | Deployment 수 | 평시 Pod 수 |
| --- | ---: | ---: |
| Frontend, 인증/여행/사진 API, WebSocket, HTTP FastAPI | 6개 | 두 AZ에 각 1개씩, 총 12개 |
| 사진 변환, Kafka 결과 반영, AI 작업 조정 Worker | 3개 | 두 AZ에 각 1개씩, 총 6개 |
| 임베딩 GPU Worker | 1개 | 평시 1개, 적체 시 최대 2개 |

여행마다 Kubernetes `Job`을 만들지는 않습니다. 피크 한 시간 여행 약 36,700건에 사진 10장 단위를 적용하면 사진 작업만 약 55만~73만 건입니다. 이 단위마다 Pod를 만들면 생성/종료 대상이 작업 수만큼 늘고, GPU에서는 모델도 새 Pod마다 준비해야 합니다. [대기열 기반 `ScaledJob`](https://keda.sh/docs/latest/concepts/scaling-jobs/) 대신 준비된 Worker가 여러 작업을 이어서 소비하도록 했습니다.

### 8.2 Pod가 종료돼도 작업을 다시 처리하는 경계

Pod가 처리 중 종료되면 메시지나 작업을 다시 가져올 수 있어야 합니다. **메시지 소비 완료와 여행 처리 완료는 다릅니다.** 여행 완료 결과는 Backend가 MySQL에 저장한 뒤 Kafka Offset을 Commit합니다.

| 실행 역할 | 작업 출처 | 소비를 완료 처리하는 시점 | 처리 중 Pod가 종료되면 |
| --- | --- | --- | --- |
| 사진 변환 Worker | SQS | 변환 결과를 S3에 저장하고 Kafka 발행을 확인한 뒤 SQS 삭제 | Visibility Timeout 뒤 재전달. 중복 발행은 작업 ID로 처리 |
| AI 작업 조정 Worker | Kafka 요청 Topic | ZSET에 작업 ID 등록 후 Offset Commit | Commit 전 재소비. 작업 ID로 중복 등록 방지 |
| AI 작업 조정 Worker | 스토리 처리 ZSET | VLM 결과의 Kafka 발행 확인 후 대기 작업 제거 | Heartbeat 만료 뒤 재선점. 중복 결과는 Backend가 작업 ID로 처리 |
| 임베딩 GPU Worker | 사진 처리 ZSET | 사진 결과를 보존하고 상태를 갱신한 뒤 대기 작업 제거 | Heartbeat 만료 뒤 다른 Worker가 재선점 |
| Backend 결과 반영 Worker | Kafka 완료 Topic | MySQL 반영 후 Offset Commit | Commit 전 재소비. 작업 ID로 중복 반영 방지 |

Kafka Offset을 Commit한 뒤 AI Redis의 작업이 사라지는 경우는 Kafka 재소비로 복구되지 않습니다. 이때는 3절의 MySQL 작업 기록을 기준으로 Backend가 재발행합니다.

AI 작업 조정 Worker는 두 AZ에서 실행하지만 RunPod VLM은 한 대입니다. 스토리 ZSET 작업은 AI Redis의 단일 Lease를 획득한 Pod만 VLM에 전달합니다. 실행 중 Heartbeat로 Lease를 연장하고, Pod가 종료되면 만료 후 다른 Pod가 재선점합니다.

### 8.3 두 대 상한에서 GPU Pod 교체

`gpu` Node Group은 `g4dn.xlarge`를 평시 1대, 최대 2대 사용합니다. GPU Node에는 **AL2023 NVIDIA AMI**를 사용하고, 별도의 [NVIDIA Device Plugin](https://docs.aws.amazon.com/eks/latest/userguide/device-management-nvidia-dra-device-plugin.html)이 GPU를 `nvidia.com/gpu` 자원으로 노출하게 합니다.

GPU Node에는 전용 Label과 `NoSchedule` Taint를 지정합니다. 임베딩 Pod는 해당 `nodeSelector`와 Toleration을 함께 사용하고 `resources.limits.nvidia.com/gpu: 1`을 지정합니다. 일반 Pod가 GPU Node의 CPU/Memory 자리를 차지하지 않으며, 임베딩 Pod 한 개가 Node의 GPU 한 개를 사용합니다.

GPU Deployment의 교체 설정은 **`maxSurge: 0`, `maxUnavailable: 1`**로 둡니다.

- 평시 1개 Pod를 교체할 때는 기존 작업을 멈춘 뒤 새 Pod를 띄우므로 임베딩이 잠시 지연됩니다.
- 2개 실행 중에는 한 개씩 교체해 나머지 한 개가 작업을 계속합니다.

새 Pod를 먼저 띄우는 방식은 평시에도 두 번째 GPU Node를 추가로 준비해야 하고, 이미 2대가 실행 중이면 세 번째 GPU 자리가 없어 배포가 대기합니다. 비용 상한을 지키는 대신 작업 재선점과 처리 지연을 받아들입니다.
