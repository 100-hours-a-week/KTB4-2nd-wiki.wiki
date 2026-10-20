> 선행 설계: [V1 초기 배포 아키텍처](./v1-initial-deployment-architecture.md) <br>
> 선행 설계: [V1 CI 파이프라인 설계](./v1-ci-pipeline-design.md) <br>
> 선행 설계: [V1 CD 파이프라인 설계](./v1-cd-pipeline-design.md) <br>
> 선행 설계: [V2 컨테이너 기반 서비스 확장 설계](./v2-container-scaling-architecture.md)

## 목차

1. [V3의 서비스 규모와 조직](#1-v3의-서비스-규모와-조직)
2. [V3에서 달라지는 처리 구조](#2-v3에서-달라지는-처리-구조)
3. [도메인과 배포 경계](#3-도메인과-배포-경계)
4. [Kubernetes 도입과 실행 방식](#4-kubernetes-도입과-실행-방식)
5. [Kubernetes 클러스터 선택](#5-kubernetes-클러스터-선택)
6. [노드와 가용 영역 배치](#6-노드와-가용-영역-배치)
7. [스케줄링과 가용성](#7-스케줄링과-가용성)
8. [자동 확장](#8-자동-확장)
9. [외부 요청의 진입 경로](#9-외부-요청의-진입-경로)
10. [GPU 임베딩 Worker 운영](#10-gpu-임베딩-worker-운영)
11. [Kafka 운영](#11-kafka-운영)
12. [권한과 네트워크](#12-권한과-네트워크)
13. [설계 검증](#13-설계-검증)

## 1. V3의 서비스 규모와 조직

> **V3는 MAU 300만 명이 여행사진을 정리하는 국민 서비스급 상황으로 가정합니다. 또한 MAU 500만 명은 같은 구조가 다음 성장까지 이어질 수 있는지 확인하는 확장 검증선으로 둡니다.**

V2는 [국내 20~30대 여행 경험자 약 1,187만 명](./v2-container-scaling-architecture.md#12-v2의-현재-규모) 중 MAU 1만 명을 가정했습니다.

V3는 같은 사용자 범위에서 약 4명 중 1명이 매달 여담을 이용하는 상황을 가정해 **MAU 300만 명**을 기준 규모로 잡았습니다. V2의 300배까지 커졌을 때 기존 구조가 어디까지 유지될 수 있는지 확인하기 위한 높은 성장 가정이지, 통계로 예측한 전환율은 아닙니다. 

V2의 검색, 스토리 생성과 미분류 사진 관리에 이어, V3에서는 공유 링크로 참여한 사용자가 같은 여행과 스토리를 수정하는 기능도 가정합니다. 사진을 새로 올리지 않는 이용에서도 기존 여행의 조회와 수정, 변경 알림이 발생합니다.

### 1.1 처리 규모

여행 생성은 전국 국내여행 횟수에서 구한 연평균 5.87회를 대체값으로 사용했습니다. 피크 일자는 평균의 2.5배, 그날 여행 생성의 30%가 한 시간에 집중되고 여행당 사진은 150~200장이라고 보았습니다. 이 기준으로 계산하면 `300만 명 × 5.87회 ÷ 12개월 ÷ 30일 × 2.5 × 30% ≈ 36,700건/시간`입니다.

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

| 소유 팀 | Repository | 주요 변경과 배포 시점 | 배포와 관리 경계 |
| --- | --- | --- | --- |
| Frontend | FE | 화면과 공유 사용 흐름을 수시로 개선 | 화면 배포를 Backend 배포와 분리 |
| 회원/인증 | Auth | 인증 정책과 OAuth 연동 변경 | 인증 API만 교체하고 여행/사진 API는 유지 |
| 여행/공동 작업 | Trip | 앨범과 공동 수정 기능 출시 | 여행 API 배포가 기존 연결을 끊지 않도록 WebSocket 분리 |
| 사진/업로드 | Photo | 지원 포맷과 변환 성능 개선 | 사진 API와 변환 Worker를 개별 교체해 변환 배포 중에도 접수 유지 |
| AI | AI | 검색/작업 처리 코드와 임베딩 모델을 서로 다른 주기로 변경 | HTTP/작업 조정/GPU를 분리해 코드와 모델을 독립적으로 교체 |
| 플랫폼 | Platform | 공통 기반 점검과 Upgrade | 공용 Ingress, Node Group과 Kafka의 변경 권한을 서비스 팀과 분리 |

서비스 팀은 담당 서비스의 배포와 기능 장애 대응을 맡습니다. 플랫폼 팀은 공용 네트워크, 실행 자원과 운영 도구를 관리하고, 여러 팀이 함께 사용할 권한과 자원 예산을 정합니다.

여섯 팀이 한 Cluster를 공유하므로, 팀마다 변경할 수 있는 리소스와 여러 배포 단위가 함께 사용할 CPU/Memory 할당량을 나눕니다.

## 2. V3에서 달라지는 처리 구조

피크 한 시간에 생성되는 여행 약 36,700건은 업로드 접수 뒤 AI 작업으로 이어지고, 사진 변환이 필요한 작업은 그 전에 변환을 거칩니다. V3에서는 사진 변환 Worker를 일반 Backend API와 분리해 복수로 운영합니다.

```text
사진 변환 필요: Backend → SQS(사진 변환 Queue) → 사진 변환 Worker → Kafka(여행 생성 요청)
사진 변환 불필요: Backend → Kafka(여행 생성 요청)
여행 생성 완료: AI → Kafka(여행 생성 완료) → Backend
```

Backend는 새 여행의 작업 기록과 Outbox Event를 MySQL의 한 트랜잭션으로 저장하고, Commit이 끝나면 접수 완료를 응답합니다. SQS 또는 Kafka로의 발행은 그다음에 진행하며, 발행에 실패한 Event는 Outbox에서 다시 가져옵니다.

Backend/AI 사이에는 하나의 Kafka를 사용하고, 여행 생성/여행 수정/스토리 생성마다 요청과 완료 Topic을 한 쌍씩 둡니다. Kafka는 EKS의 전용 `kafka` Node Group에서 Strimzi로 운영합니다. 브로커 배치와 장애 대응은 [11절](#11-kafka-운영)에 정리했습니다.

| 작업 | 요청 Topic을 소비한 뒤 | 완료 Topic을 소비한 뒤 |
| --- | --- | --- |
| 여행 생성 | AI 작업 조정 Worker가 사진 처리 ZSET에 등록, 임베딩 GPU Worker가 처리 | Backend 결과 반영 Worker가 여행 결과 저장 |
| AI 처리가 필요한 여행 수정 | AI 작업 조정 Worker가 사진 처리 ZSET에 등록, 임베딩 GPU Worker가 처리 | Backend 결과 반영 Worker가 수정 결과 저장 |
| 스토리 생성 | AI 작업 조정 Worker가 스토리 처리 ZSET에 등록한 뒤 선점해 RunPod VLM 호출 | Backend 결과 반영 Worker가 스토리 결과 저장 |

여행 생성의 사진 작업은 Backend 또는 사진 변환 Worker가 사진 10장당 메시지 하나를 보냅니다. AI는 한 여행의 모든 Batch 처리와 결과 취합을 마친 뒤, 사진 전체에 대한 완료 결과 한 건을 보냅니다.

진행률은 Backend가 HTTP FastAPI에 GET 폴링해 AI Redis의 작업 상태를 읽습니다. 공동 수정의 변경 알림은 별도 WebSocket 서버가 전달하며, 검색은 Kafka를 거치지 않고 HTTP로 호출합니다.

V2 설계에서는 AI를 외부 처리 환경으로 다뤘습니다. V3에서는 HTTP FastAPI와 AI 작업 조정 Worker, 임베딩 GPU Worker, AI Redis 및 Qdrant를 AWS에 두고, RunPod VLM은 AI 작업 조정 Worker가 호출합니다. 여행 생성에 업로드한 모든 사진은 임베딩 대상입니다.

![여담 V3 서비스와 작업 처리 흐름](https://github.com/user-attachments/assets/6380a6b8-68c7-4e6a-a25b-e47591419631)

그림은 여행 생성의 논리적 작업/결과 경로를 표시합니다. 그림의 AI API는 HTTP 요청 처리와 작업 조정을 묶어 표현했으며, 실제 배포 단위는 3.2절과 같이 분리합니다.

## 3. 도메인과 배포 경계

### 3.1 서비스를 나누는 기준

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

### 3.2 독립 배포 단위

서비스 안에서도 요청 처리, Queue 소비, 연결 유지의 실행 방식이 다릅니다. V3에서는 다음 **10개 단위**를 독립적으로 증설하고 교체합니다.

```text
Frontend
└─ Next.js
회원/인증
└─ 인증 API
여행/공동 작업
├─ 여행 API
├─ Backend 결과 반영 Worker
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

두 AI 단위는 같은 Image를 쓰더라도 HTTP 서버와 작업 소비 루프를 각각 실행하는 별도 Deployment로 둡니다. 각 단위의 버전과 Rollback을 독립적으로 관리합니다.

MySQL, Redis와 Qdrant는 애플리케이션 배포와 수명을 묶지 않습니다. Kafka도 애플리케이션 배포 대상에는 포함하지 않고 Strimzi로 따로 관리하지만, EKS의 Node와 장애 영역은 공유합니다.

## 4. Kubernetes 도입과 실행 방식

### 4.1 Kubernetes 도입 판단

**V3에서는 팀별 배포 권한과 자원 예산, 작업별 배치/확장 정책을 공통으로 관리하기 위해 Kubernetes를 선택합니다.**

V2의 ECS에서도 Service별 독립 배포와 확장은 가능합니다. V3에서는 개별 서비스의 확장 상한뿐 아니라 **한 팀에 속한 여러 배포 단위의 권한과 자원 할당량을 함께 제한**합니다.

| V3의 운영 요구 | ECS에서 구성할 방법 | Kubernetes에서 선택한 방법 |
| --- | --- | --- |
| 팀별 변경 권한과 자원 할당량 | [IAM](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security_iam_service-with-iam.html)으로 Service별 변경 권한 분리. 팀 전체의 CPU/Memory 할당량은 별도 정책 검증으로 제한 | Namespace/RBAC로 권한을 나누고 [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/)로 팀별 CPU/Memory requests 합계 제한 |
| 요청 수, 연결 수와 Queue 적체에 따른 확장 | [CloudWatch 지표와 Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)으로 배포 단위별 확장 정책 구성 | HPA/KEDA 리소스로 배포 단위별 지표와 상한을 같은 형식으로 선언 |
| 요청 처리, CPU 작업과 GPU 임베딩의 배치 | 요청/CPU는 Fargate, [GPU는 ECS on EC2](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)의 실행 용량과 배치 규칙 구성 | Node Group과 requests, Node 선택/Taint로 CPU/GPU의 실행 용량과 배치 위치 선언 |
| 애플리케이션과 Kafka 설정의 공통 관리 | Kafka는 MSK/EC2로 운영하고 Topic/계정 관리 자동화를 별도로 구성 | [Strimzi](#111-eks-안에서-strimzi로-운영)의 `KafkaNodePool`/`KafkaTopic`/`KafkaUser`로 Broker/Topic/계정을 선언하고 서비스 설정과 같은 방식으로 검토 |

ZSET 길이와 WebSocket 연결 수는 Kubernetes에서도 별도 지표 수집 경로를 운영합니다. V3에서는 권한, 자원과 확장 설정을 Kubernetes 리소스로 관리하고, 팀별 Namespace에 공통 검증 기준을 적용합니다.

애플리케이션과 Kafka는 선언/검토 방식을 통일하되 배포 수명은 묶지 않습니다.

플랫폼 팀은 Node와 Addon의 호환성, 확장/배치 정책의 장애 대응에 더해 Operator와 Kafka의 저장소/교체/복구도 맡습니다. 공통 제어 기능을 실행할 상시 Node 비용도 함께 부담합니다.

### 4.2 상시 실행하는 10개 Deployment

**3.2절의 10개 배포 단위를 각각 `Deployment`로 실행합니다.** 검색/진행률 조회가 늘어 HTTP FastAPI를 증설해도 Kafka 소비자 그룹과 VLM 호출 수는 바뀌지 않습니다. AI 작업 조정 Worker는 `worker` Node에서 요청 Topic 소비와 스토리 실행을 맡고, 임베딩 GPU Worker는 GPU Node에서 따로 실행합니다.

| 실행 대상 | Deployment 수 | 평시 Pod 수 |
| --- | ---: | ---: |
| Frontend, 인증/여행/사진 API, WebSocket, HTTP FastAPI | 6개 | 두 AZ에 각 1개씩, 총 12개 |
| 사진 변환, Backend 결과 반영, AI 작업 조정 Worker | 3개 | 두 AZ에 각 1개씩, 총 6개 |
| 임베딩 GPU Worker | 1개 | 평시 1개, 적체 시 최대 2개 |

Kafka Broker는 이 10개 Deployment에 포함하지 않습니다. 고정된 Broker ID와 디스크는 Strimzi의 `KafkaNodePool`로 관리합니다.

여행마다 Kubernetes `Job`을 만들지는 않습니다. 피크 한 시간 여행 약 36,700건에 사진 10장 단위를 적용하면 사진 작업만 약 55만~73만 건입니다.

이 단위마다 Pod를 만들면 생성/종료 대상이 작업 수만큼 늘고, GPU에서는 모델도 새 Pod마다 준비해야 합니다. [대기열 기반 `ScaledJob`](https://keda.sh/docs/latest/concepts/scaling-jobs/) 대신 준비된 Worker가 여러 작업을 이어서 소비하도록 했습니다.

### 4.3 Pod 종료와 작업 재처리

**Pod가 작업 중 종료돼도 완료 처리 전의 작업은 다시 가져옵니다.** 여행 결과는 Backend가 MySQL에 저장한 뒤 Kafka Offset을 Commit합니다.

| 실행 역할 | 작업 출처 | 완료 처리 시점 | 처리 중 Pod가 종료되면 |
| --- | --- | --- | --- |
| 사진 변환 Worker | SQS | 변환 결과를 S3에 저장하고 Kafka 발행을 확인한 뒤 SQS 삭제 | Visibility Timeout 뒤 재전달. 작업 ID로 중복 발행 식별 |
| AI 작업 조정 Worker | Kafka 요청 Topic | ZSET에 작업 ID 등록 후 Offset Commit | Commit 전 재소비. 작업 ID로 중복 등록 방지 |
| AI 작업 조정 Worker | 스토리 처리 ZSET | VLM 결과의 Kafka 발행 확인 후 대기 작업 제거 | Heartbeat 만료 뒤 재선점. 중복 결과는 Backend가 작업 ID로 처리 |
| 임베딩 GPU Worker | 사진 처리 ZSET | 사진 결과를 보존하고 상태를 갱신한 뒤 대기 작업 제거 | Heartbeat 만료 뒤 다른 Worker가 재선점 |
| Backend 결과 반영 Worker | Kafka 완료 Topic | MySQL 반영 후 Offset Commit | Commit 전 재소비. 작업 ID로 중복 반영 방지 |

AI 작업 조정 Worker는 두 AZ에서 실행하지만 RunPod VLM은 한 대입니다. 스토리 ZSET 작업은 AI Redis의 단일 Lease를 획득한 Pod만 VLM에 전달합니다. 실행 중 Heartbeat로 Lease를 연장하고, Pod가 종료되면 만료 후 다른 Pod가 재선점합니다.

Lease 만료가 이미 RunPod에서 실행 중인 호출을 취소하지는 않습니다. 호출이 접수된 뒤 Worker와 연결이 끊기면 재선점한 호출이 겹칠 수 있어, 작업 ID별 결과를 한 번만 반영하고 외부 호출의 완료/실패를 확인한 뒤 재시도합니다.

Kafka Offset Commit 뒤 AI Redis의 작업이 사라지는 경우는 Kafka 재소비로 복구되지 않습니다. Backend의 주기적 재접수 `CronJob`이 MySQL 작업 기록을 확인합니다.

완료되지 않은 작업이 접수 시각 대비 작업별 처리 상한을 넘고 Redis에 실행 중인 Lease도 없으면, 같은 작업 ID로 재발행합니다. 중복 결과는 MySQL 반영 시 걸러냅니다. 이 `CronJob`은 상시 10개 Deployment에 포함하지 않습니다.

### 4.4 Worker 배포 중 소비를 멈추는 순서

Worker는 종료 신호를 받으면 **새 작업 가져오기를 먼저 중단하고**, 이미 가져온 작업만 4.3절의 완료 경계까지 처리합니다. CPU Worker는 `maxSurge: 0`, `maxUnavailable: 1`로 한 Pod씩 교체해 배포 때문에 소비자 수가 일시적으로 늘어나는 것을 피합니다.

| 역할 | 종료 전 처리 | 종료 유예를 넘으면 |
| --- | --- | --- |
| 사진 변환 Worker | 새 SQS 수신 중단, 처리 중 메시지의 Visibility 연장, S3 저장/Kafka 발행 확인 후 삭제 | 메시지를 삭제하지 않고 재전달. 유예 시간은 변환 한 단위의 처리 상한보다 길게 설정 |
| Backend 결과 반영 Worker | 새 레코드 처리 중단, 진행 중 MySQL 트랜잭션 완료, 완료한 파티션 Offset만 Commit 후 Consumer 종료 | Commit하지 못한 레코드는 다음 소비자가 다시 처리 |
| AI 작업 조정 Worker | Kafka 신규 수신과 ZSET 신규 선점 중단, Redis 등록을 끝낸 Offset만 Commit, 진행 중 VLM 결과 발행 확인 | 미완료 Offset은 재소비, VLM 작업은 Lease 만료 뒤 재선점 |

Kafka Consumer는 자동 Commit을 끕니다. 파티션 안에서 뒤 레코드만 먼저 끝났더라도 앞 레코드가 미완료면 그 뒤까지 Commit하지 않습니다. 배포 종료와 파티션 회수 Callback에 같은 완료 규칙을 적용합니다.

Backend Java Consumer는 `CooperativeStickyAssignor`로 불필요한 파티션 회수를 줄입니다. `group.instance.id`는 사용하지 않습니다. Deployment Pod 이름은 교체 때 바뀌므로 안정적인 ID를 별도로 할당하지 않으면 정적 멤버십의 재시작 효과를 얻기 어렵기 때문입니다. [Kafka Consumer 설정](https://kafka.apache.org/40/configuration/consumer-configs/)

AI Consumer는 사용 클라이언트의 파티션 회수 Callback에서 등록 완료/Commit을 끝냅니다. VLM 호출 루프는 Kafka 수신 루프와 분리해, 긴 외부 호출이 Kafka 소비와 Heartbeat를 막지 않게 합니다. [AI Consumer의 수동 Commit과 리밸런스](https://aiokafka.readthedocs.io/en/stable/consumer.html)

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

**Control Plane은 EKS로 운영합니다.** 일반 요청 서버와 Worker는 두 가용 영역(AZ)을 사용하지만, Kafka와 Control Plane의 정족수는 세 AZ에 걸쳐 유지합니다.

| 기준 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| 한 AZ 장애 | etcd 3개를 세 AZ에 분산하고 API Server 진입 경로를 직접 구성 | [API Server와 etcd를 세 AZ에 운영](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html) |
| 팀의 변경/복구 책임 | 인증서, etcd Backup/복구, API Server, 버전 Upgrade | Kubernetes 버전 선택, Addon과 Node Upgrade, Workload 복구 |
| Control Plane 비용 | 세 AZ의 EC2 3대, 디스크, 진입 경로 | [일반 지원 Cluster 시간당 $0.10](https://aws.amazon.com/eks/pricing/), Worker Node 별도 |

etcd를 두 AZ에 2:1로 놓으면 두 대가 있는 AZ가 중단될 때 정족수를 잃어 새 Pod 배치와 Node 등록이 막힙니다. [kubeadm으로도 세 AZ 구성이 가능](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)하지만, 여담은 API Server나 etcd를 직접 변경할 요구가 없습니다.

월 730시간의 EKS Cluster 요금은 약 $73입니다. kubeadm Control Plane EC2 세 대의 시간당 인스턴스 요금이 **대당 $0.034를 넘으면 EC2 요금만으로도** 이 금액을 넘습니다.

디스크와 Load Balancer까지 포함한 정확한 차액은 별도 산정 대상이지만, 운영 범위까지 고려해 EKS를 택했습니다. 대신 Cluster 요금과 AWS 의존을 받아들이고 [연장 지원 요금](https://aws.amazon.com/eks/pricing/) 전에 버전을 올립니다.

### 5.2 Node는 Managed Node Group으로 운영

EKS의 Control Plane 선택과 Pod를 실행할 방식은 별개입니다. 여담은 두 AZ의 상시 요청 서버, CPU Worker와 `g4dn.xlarge` 임베딩 Worker를 함께 운영합니다.

| 실행 방식 | 여담에 적용했을 때 |
| --- | --- |
| EKS on Fargate | CPU API는 실행할 수 있지만 [GPU와 DaemonSet을 지원하지 않아](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) 임베딩에는 EC2 Node를 따로 둬야 합니다. Cluster 요금에 Fargate 실행 요금도 더해집니다. |
| EKS Auto Mode | GPU를 지원하지만 [Node 교체 주기](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)와 최대 두 대의 GPU 상한을 함께 운영해야 합니다. [EC2 외 관리 요금](https://aws.amazon.com/eks/pricing/)도 붙습니다. |
| Managed Node Group | `system`/`api`/`worker`/`gpu-a`/`gpu-b`/`kafka`별 EC2 수와 Upgrade 시점을 팀이 정합니다. AWS가 Node 등록과 교체 시 Drain을 처리하지만, AMI/Addon Upgrade와 작업 종료 절차는 팀이 운영합니다. |

**Managed Node Group을 선택합니다.** `g4dn.xlarge`의 한두 대 상한에서 Upgrade 시점을 작업 적체에 맞출 수 있고, Kafka는 고정된 세 AZ Node와 EBS를 유지할 수 있기 때문입니다. Auto Mode의 [`g4dn` 지원과 고정 NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)을 부정하는 선택은 아닙니다.

Cluster Upgrade는 사용 중단 예정 API와 Addon 호환성을 확인한 뒤 **Control Plane → VPC CNI/CoreDNS/kube-proxy 및 Load Balancer Controller → `system`/`api`/`worker` Node → `gpu` → `kafka`** 순서로 진행합니다. CPU Node는 새 Node를 먼저 확보하고, GPU 교체는 10절, Kafka 교체는 11.4절의 작업 중단 규칙을 따릅니다.

Pod가 Node 용량을 넘으면 Cluster Autoscaler가 `api`, `worker`, 두 GPU Group을 증설합니다. GPU는 합계 최대 두 대, `kafka`는 Autoscaler 대상에서 제외합니다. [Node Group 크기와 Pod 확장의 관계](#63-node-용량-산정)는 6.3절과 8절에서 다룹니다.

## 6. 노드와 가용 영역 배치

**MySQL 등 상태 저장 계층의 장애 전환이 동작한다는 전제에서**, 한 AZ가 중단돼도 여행 조회와 새 업로드/작업 접수는 재시도 후 이어갑니다. 사진 변환과 AI 완료는 지연을 허용합니다. 요청 서버와 CPU Worker는 두 AZ에, Kafka는 세 AZ에 배치합니다.

### 6.1 Node Group과 평시 배치

10개 애플리케이션 배포 단위와 Kafka를 여섯 Managed Node Group에 배치합니다. GPU를 AZ별 두 Group으로 나눈 것은 두 번째 Node를 다른 AZ에 준비하기 위해서입니다.

| Node Group | 실행 대상 | 평시 배치와 분리 이유 |
| --- | --- | --- |
| `system` | CoreDNS, AWS Load Balancer Controller, Strimzi/KEDA/External Secrets Operator, Cluster Autoscaler, EBS CSI Controller | 두 AZ에 배치해 서비스 증설과 무관하게 공통 제어 기능을 유지 |
| `api` | Frontend, 인증/여행/사진 API, WebSocket, HTTP FastAPI | 두 AZ에 배치해 사용자 요청과 상태 조회의 기본 용량 확보 |
| `worker` | 사진 변환, Backend 결과 반영, AI 작업 조정 Worker | 두 AZ에 배치해 작업 적체가 요청용 CPU를 차지하지 않도록 분리 |
| `gpu-a` | 임베딩 GPU Worker | AZ A에 `g4dn.xlarge` 한 대 상시 실행 |
| `gpu-b` | 임베딩 GPU Worker | AZ B에 평시 0대, 적체나 AZ A 장애 시 최대 한 대 |
| `kafka` | Broker와 Controller를 겸하는 Kafka Node 3대 | 세 AZ에 한 대씩 고정하고 전용 Taint로 다른 Pod와 분리 |

평시 Node 배치는 아래와 같습니다. 요청 Pod 여섯 종류와 CPU Worker 세 종류는 각각 A/B에 나눠 두고, GPU의 두 번째 Node만 필요할 때 생성합니다.

```mermaid
flowchart LR
  subgraph A[AZ A]
    direction TB
    AS[system: 1 Node]
    AA[api: 2 Nodes]
    AW[worker: 2 Nodes]
    AG[gpu-a: 1 Node]
    AK[Kafka Broker/Controller: 1 Node]
    AS ~~~ AA ~~~ AW ~~~ AG ~~~ AK
  end
  subgraph B[AZ B]
    direction TB
    BS[system: 1 Node]
    BA[api: 2 Nodes]
    BW[worker: 2 Nodes]
    BG[gpu-b: 0 → 1 Node]
    BK[Kafka Broker/Controller: 1 Node]
    BS ~~~ BA ~~~ BW ~~~ BG ~~~ BK
  end
  subgraph C[AZ C]
    CK[Kafka Broker/Controller: 1 Node]
  end
  AK <-->|복제와 정족수| BK
  BK <-->|복제와 정족수| CK
  AK <--> CK
```

`api`와 `worker`를 나눈 것은 배포 단위가 달라서가 아니라, 작업 적체로 CPU Worker를 늘려도 요청 서버의 Node 용량을 침범하지 않게 하기 위해서입니다.

### 6.2 한 AZ가 중단됐을 때

| 경로 | 다른 AZ에서 이어가는 동작 | 사용자에게 보이는 영향 |
| --- | --- | --- |
| 사용자 요청 | 기존 Frontend/API/WebSocket Pod가 요청을 받음 | 전환 중 일부 요청 재시도, WebSocket 재연결 |
| 사진 변환/결과 반영/AI 작업 조정 | 다른 AZ의 Worker가 작업 소비를 계속함 | 처리 중이던 작업의 재전달/재소비로 완료 지연 |
| Kafka | 다른 두 AZ의 복제본 중 새 리더를 선출. 중단된 AZ의 EBS는 다른 AZ로 옮기지 않음 | 리더 전환 동안 발행 재시도, 이미 확인된 메시지는 복제본에서 소비 재개 |
| 임베딩 | AZ A의 GPU가 중단되면 `gpu-b`를 0→1대로 증설 | 새 Node와 모델이 준비될 때까지 임베딩 지연 |

요청 Pod가 살아 있어도 MySQL 장애 전환에 실패하면 조회와 접수는 멈춥니다. App Redis 장애는 Token 갱신과 변경 알림에 영향을 주며, SQS 또는 Kafka 클러스터 전체 장애 시에는 MySQL Outbox에 접수한 작업의 발행이 지연됩니다. **Pod의 AZ 분산만으로 서비스의 AZ 장애 대응이 완성되지는 않습니다.**

### 6.3 Node 용량 산정

**Node 수는 Pod 수가 아니라 `requests` 합계와 Node의 Allocatable 용량으로 계산합니다.** 아래 값은 실측이 아닌 초기 배치 예산입니다. CPU 부하 시험과 JVM Heap/AI 모델 메모리를 확인하면 Pod별 값을 교체합니다.

| Pod 한 개의 초기 예산 | CPU request | Memory request |
| --- | ---: | ---: |
| Frontend, 여행 API, 사진 API, HTTP FastAPI | 각 500m | 각 1Gi |
| 인증 API, WebSocket | 각 250m | 각 512Mi |
| 사진 변환 Worker | 1000m | 2Gi |
| Backend 결과 반영, AI 작업 조정 Worker | 각 500m | 각 1Gi |

평시 한 AZ의 `api` Pod 여섯 개는 **2.5 vCPU/5Gi**, `worker` Pod 세 개는 **2 vCPU/4Gi**를 요청합니다. 두 Group은 각각 `m6i.large` 2대/AZ에서 시작합니다.

Node 한 대당 보수적으로 1.8 vCPU/6Gi만 Pod에 배정해도 한 AZ마다 각 Group은 3.6 vCPU/12Gi를 확보합니다. 평시 Pod와 Rolling 중 추가 Pod 한 개를 수용하며, 실제 Allocatable/DaemonSet 사용량/Pod IP 상한은 생성된 Node에서 확인합니다.

이 여유는 같은 AZ에서 **한 서비스가 Rolling 중인 경우**를 기준으로 합니다. 여러 팀이 동시에 배포하면 추가 Pod가 `Pending`일 수 있으므로 Cluster Autoscaler의 Node 추가 용량과 배포 시간도 함께 확인합니다.

Memory limit은 초기에는 request의 1.5배로 두고, JVM Heap과 AI 모델 메모리는 그 안에 들어가게 설정합니다. CPU는 request를 지정하되 요청 서버에는 일괄 CPU limit을 걸지 않아 짧은 Burst를 허용합니다. 따라서 이 Pod들은 `Guaranteed`가 아닌 `Burstable` QoS이며, Node의 Memory 압박과 OOM을 별도로 관측합니다.

```text
Node 필요량 = max(Σ Pod CPU requests ÷ Node CPU Allocatable,
                 Σ Pod Memory requests ÷ Node Memory Allocatable)
             + AZ 분산과 Rolling 추가 Pod 여유
```

`system`은 `m6i.large` 한 대/AZ에서 시작합니다. `kafka`도 초기에는 `m6i.large` 한 대/AZ에 Broker Pod `requests: 1 vCPU/4Gi`를 둡니다. Kafka 메시지는 원본 사진 Byte가 아니라 작업 참조/결과를 전달하지만, 이 초기 Node 크기가 피크 Byte 처리량을 보장하는 것은 아닙니다.

gp3 용량은 `Σ(Topic별 초당 유입 Byte × 보존 초 × 복제 수 3) ÷ Broker 3대`에 DLT와 복구 여유를 더해 잡습니다. **Broker가 세 대라는 것과 디스크/IOPS가 충분하다는 것은 별개**이므로 실제 메시지 크기와 보존 기간으로 다시 계산합니다.

한 AZ 장애 시 남은 `api` Node 두 대의 초기 Allocatable CPU 약 3.6 vCPU는 전체 요청 Pod의 평시 request 5 vCPU보다 작습니다. 즉 **재시도 후 기능 유지**를 목표로 하되, 피크 처리량까지 무중단 보장하지는 않습니다. Pod 확장과 새 Node 준비 시간, MySQL Connection 상한을 포함한 기준은 8절에서 정합니다.

## 7. 스케줄링과 가용성

### 7.1 Node 분리와 AZ 분산을 강제하는 규칙

`api`와 `worker`를 별도 Node Group으로 만들기만 하면 Pod 분리가 보장되지 않습니다. Node에 `workload=api`, `workload=worker`처럼 역할별 Label을 붙이고, Pod의 `nodeSelector`로 실행 대상을 고정합니다.

`gpu`와 `kafka`에는 `NoSchedule` Taint도 두고 해당 Pod에만 Toleration을 줍니다. **Toleration만으로 배치 위치가 정해지지 않으므로** 두 조건을 함께 사용합니다.

| 대상 | AZ 배치 규칙 | 선택 이유 |
| --- | --- | --- |
| 요청 Pod, CPU Worker | 배포 단위별 Pod Label을 `labelSelector`로 선택하고 `topology.kubernetes.io/zone`, `maxSkew: 1`, `DoNotSchedule` 적용 | 평시 같은 Deployment의 두 Pod가 한 AZ에 몰리는 배치를 막음 |
| Kafka Broker | 세 AZ 기준 같은 제약과 Rack 인식 | Broker와 데이터 복제본을 AZ별로 분산. 상세 설정은 11.2절 |
| GPU Worker | `gpu-a`/`gpu-b` Node 선택, Pod 두 개일 때 AZ별 한 개씩 배치 | 평시 한 대의 단일 AZ 위험을 인정하고 적체 때만 분산 |

요청/CPU Worker에는 `minDomains: 2`를 강제하지 않습니다. AZ 하나가 사라졌을 때 이를 유지하면 남은 AZ의 추가 Pod가 `Pending`에 묶일 수 있기 때문입니다.

분산 규칙은 정상 시 한 AZ당 최소 한 Pod를 유지하기 위한 것입니다. 장애 시 추가 Pod가 실제 배치되는지는 13절의 AZ 훈련으로 확인합니다. [Pod 분산 규칙](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

### 7.2 자발적 중단과 자원 부족

요청 Deployment는 `maxSurge: 1`, `maxUnavailable: 0`으로 교체하고, `PodDisruptionBudget`은 `minAvailable: 1`로 두어 Node Drain이 같은 서비스의 두 Pod를 한꺼번에 내리지 못하게 합니다. PDB는 AZ 자체의 장애를 막지 못하므로 6.2절의 남은 AZ 용량과 별도로 봅니다.

CPU Worker도 PDB `minAvailable: 1`로 계획된 Node Drain 중 소비를 이어갑니다. GPU 평시 한 Pod에는 같은 규칙을 적용하지 않아, 10.1절에서 허용한 중단 후 교체가 막히지 않게 합니다.

`system` Pod는 요청 Pod보다, 요청 Pod는 CPU Worker보다 높은 `PriorityClass`를 사용합니다. 자원이 모자랄 때 Kafka와 GPU는 전용 Node/Taint로 이미 격리하고, `api`/`worker` 사이에는 우선순위보다 Node 분리를 먼저 적용합니다. CoreDNS와 Operator를 작업 Pod가 밀어내는 상황을 피하되, 우선순위가 Node 용량을 새로 만들지는 않습니다.

사진 변환과 Kafka 소비 Worker에는 일괄적인 `safe-to-evict: "false"`를 붙이지 않습니다. 그러면 작업이 없을 때도 Cluster Autoscaler의 축소가 막힙니다. 종료 신호를 받으면 새 작업 선점을 멈추고 4.3절의 완료 경계까지 처리합니다. 종료 유예 안에 못 끝난 작업은 SQS/Lease/Offset 규칙으로 재전달합니다.

## 8. 자동 확장

### 8.1 요청 Pod와 작업 Pod의 확장 신호

**CPU 사용률 하나로 열 개 Deployment를 함께 늘리지 않습니다.** 사용자 요청, Queue 소비, GPU 처리의 적체 지점이 다르기 때문입니다.

| 배포 단위 | Pod 확장 | 늘어나는 기준 |
| --- | --- | --- |
| Frontend, 인증/여행/사진 API | HPA | CPU와 요청 처리량 중 먼저 한계에 닿는 지표 |
| WebSocket | HPA의 사용자 지정 지표 | Pod당 활성 연결 수. 기존 연결은 증설된 Pod로 이동하지 않음 |
| HTTP FastAPI | HPA | CPU와 상태 폴링/검색 요청 수 |
| 사진 변환 Worker | KEDA SQS Scaler | 대기 메시지 수로 확장. 가장 오래된 메시지의 대기 시간은 별도 경보 |
| Backend 결과 반영, AI 작업 조정 Worker | KEDA Kafka Scaler | 각각 완료/요청 Topic의 소비자 그룹 Lag |
| 임베딩 GPU Worker | KEDA Prometheus Scaler | 사진 처리 ZSET의 대기 수와 대기 시간. 평시 1개, 최대 2개 |

진행률 폴링은 요청 수를 예측할 수 있습니다. `동시 진행 여행 수 ÷ 폴링 간격`이 HTTP FastAPI의 초당 폴링 요청이며, 검색 트래픽은 여기에 더합니다. HPA는 CPU가 낮아도 폴링 요청이 늘 때 반응해야 합니다.

CPU는 Metrics Server로, HTTP 요청 수와 Socket 연결 수는 Prometheus Adapter의 사용자 지정 지표로 HPA에 전달합니다. 여러 지표를 쓰면 더 많은 Pod를 요구하는 값을 적용하고, 축소 안정화 시간을 둬 순간적인 지표 하락마다 소비자/연결 수가 흔들리지 않게 합니다.

Kafka 요청의 Offset은 AI 작업 조정 Worker가 Redis ZSET 등록 뒤 Commit합니다. 따라서 **Kafka Lag이 낮아도 임베딩 ZSET에는 적체가 쌓일 수 있습니다.** GPU Worker는 Kafka Lag이 아닌 ZSET 길이와 대기 시간으로 늘립니다.

KEDA에는 ZSET 전용 Scaler가 없으므로 Exporter가 AI Redis의 `ZCARD`와 가장 오래된 작업의 대기 시간을 노출하고 [Prometheus Scaler](https://keda.sh/docs/latest/scalers/prometheus/)로 읽습니다. [KEDA Scaler 목록](https://keda.sh/docs/latest/scalers/)

스토리 ZSET 적체는 AI 작업 조정 Worker의 Pod 수가 아니라 RunPod VLM 한 대의 동시 처리 상한에 걸립니다. Lease가 VLM 호출을 한 건으로 제한하므로 AI 작업 조정 Worker를 더 늘리는 신호로 사용하지 않고, VLM 응답 시간과 대기 시간을 따로 확인합니다.

### 8.2 Pod 상한과 Node 상한

HPA/KEDA가 Pod를 늘려도 Node의 Allocatable CPU/Memory에 자리가 없으면 Pod는 `Pending`입니다. Cluster Autoscaler는 이를 보고 `api`, `worker`, `gpu-b`를 늘립니다. `kafka`는 고정 세 대이며, GPU는 두 번째 `g4dn.xlarge`까지만 생성합니다.

`gpu-b`는 0대에서 시작하므로 Auto Scaling Group에 Node Template의 Label/Taint Tag를 넣어 GPU Pod의 Pending 상태에 맞춰 확장합니다. [EKS Cluster Autoscaler의 Scale-from-zero](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html)

요청 Pod의 최대값은 각 서비스의 처리량뿐 아니라 **MySQL 연결 총량**으로 제한합니다.

```text
Σ(서비스별 최대 Pod 수 × Pod당 DB Connection Pool 상한)
  ≤ MySQL max_connections − 운영/배치 작업용 여유
```

Kafka 소비 Worker의 상한은 소비자 그룹에 할당할 수 있는 파티션 수로 제한합니다. 한 Topic만 읽는 그룹은 그 Topic의 파티션 수, 여러 Topic을 읽는 그룹은 전체 파티션 수와 실제 할당 결과가 기준입니다. HPA/KEDA 최대 Pod 수, Node Group 최대 Node 수와 DB 연결 총량을 함께 대조합니다.

CPU Worker의 축소는 작업 완료/재전달 경계를 지켜야 하고, GPU는 새 Node 준비와 모델 적재가 끝난 뒤에야 처리량이 증가합니다. 확장 임계값은 Queue 길이만 고정 숫자로 정하지 않고 **유입률, Worker 한 개의 처리율, 허용 대기 시간**으로 계산합니다. 이 세 값이 바뀌면 설정값과 GPU 두 대 상한이 충분한지도 함께 바뀝니다.

## 9. 외부 요청의 진입 경로

브라우저의 Frontend, Backend API와 WebSocket 요청은 HTTP(S)로 시작합니다. 사진 원본은 Presigned URL을 통해 S3에 직접 업로드하며, HTTP FastAPI와 MySQL, Redis, Kafka는 외부에 공개하지 않습니다.

### 9.1 ALB와 Ingress

Service `LoadBalancer`로 NLB를 만들면 Frontend와 여러 API를 한 주소에서 구분할 HTTP 라우팅 계층이 별도로 필요합니다. 여담의 외부 요청은 HTTP(S)와 WebSocket이므로 **Ingress와 공용 ALB 한 개를 선택합니다.**

[AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)가 URL 경로와 Host 규칙을 ALB에 반영합니다. Socket 전용 Load Balancer나 서비스별 NLB는 두지 않습니다.

각 `Service`의 Selector는 해당 배포 단위의 Pod Label만 선택합니다. 이는 7.1절의 Node 배치 Label과 다른 경계여서, 인증 API 증설이 여행 API의 요청 대상으로 섞이지 않게 합니다.

```text
브라우저 → 공용 ALB → Namespace별 Ingress 규칙 → Service → 요청 Pod
              └─ IngressGroup이 여러 Namespace의 규칙을 한 ALB에 반영
사진 원본: 브라우저 → Presigned URL → S3
```

| 연결 구간 | 구성 |
| --- | --- |
| 사용자 → ALB | 두 AZ의 Public Subnet에 배치. ACM 인증서로 HTTPS 443을 제공하고 HTTP 80은 [443으로 전환](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/tasks/ssl_redirect/) |
| ALB → 요청 Pod | TLS는 ALB에서 종료. Private Subnet의 Pod IP를 [`ip` Target Type](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)으로 등록하고, ALB Security Group에서 오는 트래픽만 Target Port에 허용 |
| Cluster 내부 | 내부 호출을 받는 서비스는 `ClusterIP`로 접근. 외부용 `NodePort`는 생성하지 않음 |

### 9.2 도메인별 Namespace와 공용 라우팅

Frontend, 회원/인증, 여행/공동 작업, 사진/업로드는 각자의 Namespace를 사용합니다. Ingress가 다른 Namespace의 Service를 직접 가리키지 못하므로, [각 Namespace의 Ingress를 IngressGroup으로 묶어](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) ALB 한 개를 공유합니다.

서비스 팀은 자기 Deployment와 Service를 배포합니다. Ingress 생성/수정은 플랫폼 담당만 할 수 있게 제한합니다. IngressGroup에 참여한 한 팀의 규칙이 다른 팀의 경로 우선순위를 바꿀 수 있기 때문입니다.

### 9.3 배포와 장애 시 연결 처리

요청 서버의 교체는 새 Pod가 **외부 요청을 실제로 받을 수 있는 상태**가 된 뒤 이전 Pod를 종료하는 순서로 진행합니다.

1. 새 Pod가 Readiness Probe를 통과합니다.
2. [ALB Pod Readiness Gate](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/pod_readiness_gate/)가 ALB Target의 `Healthy` 상태를 확인합니다.
3. 이전 Pod의 Readiness를 내리고 ALB Target 등록 해제를 시작합니다.
4. `preStop`에서 새 요청 유입이 멎을 시간을 기다린 뒤, 처리 중인 요청을 마무리하고 종료합니다.

Readiness Gate 주입을 위해 대상 Namespace에 Label을 붙이고 Service와 Ingress를 Pod보다 먼저 생성합니다. 이 순서로 새 Pod가 ALB에 등록되기 전에 이전 Pod가 종료되는 상황을 막습니다.

API와 Frontend의 초기 종료 예산은 **`preStop` 20초, ALB Target Deregistration Delay 60초, `terminationGracePeriodSeconds` 90초**로 둡니다. Grace Period는 `preStop` 시작 전부터 흐르므로, 긴 요청이 90초를 넘으면 강제 종료될 수 있습니다.

이 값은 부하 시험에서 요청 종료 시간과 5xx를 보고 조정합니다. [Kubernetes `preStop`](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/), [ALB Target 설정](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)

Liveness는 프로세스가 복구 불가능하게 멈췄는지만 보고, 공용 MySQL/Kafka 장애를 이유로 모든 Pod를 재시작하지 않습니다. Readiness는 새 요청을 받을 준비를, 시작 시간이 긴 JVM과 FastAPI에는 Startup Probe가 준비 전 재시작을 막도록 구분합니다.

| 상황 | 요청 경로의 동작 |
| --- | --- |
| 한 AZ의 대상 중단 | ALB가 다른 AZ의 정상 대상으로 전달. 전환 중 요청 재시도와 기존 WebSocket 재연결은 필요할 수 있음 |
| Controller 또는 Kubernetes API 중단 | ALB의 기존 라우팅은 계속 작동하지만 새 Pod의 Target 등록과 Ingress 변경은 반영되지 않음 |

AWS Load Balancer Controller는 두 AZ의 `system` Node에서 실행합니다. 공용 ALB의 경로 규칙 오류는 여러 서비스에 영향을 주므로, Ingress 변경은 서비스 Pod 배포와 구분해 검증합니다.

WebSocket 연결은 Pod 교체 때 다른 Pod로 옮겨지지 않습니다. Socket 서버는 종료 전에 새 연결 수락을 멈추고 재연결 안내 후 기존 연결을 닫습니다. 클라이언트는 지터를 둬 재접속합니다.

변경 알림은 App Redis Pub/Sub을 통해 새 Socket Pod에서도 받습니다. ALB 유휴 시간은 120초, Socket Ping은 30초 간격으로 두어 유휴 연결 종료를 피합니다. [ALB 유휴 시간](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)

## 10. GPU 임베딩 Worker 운영

### 10.1 GPU 배치와 교체

`gpu-a`는 AZ A에서 `g4dn.xlarge` 한 대를 유지하고, `gpu-b`는 AZ B에서 0→1대로 늘립니다. 평시 한 대, 최대 두 대라는 비용 상한을 유지하면서 두 번째 Pod의 AZ를 분리합니다.

GPU Node에는 **AL2023 NVIDIA AMI**와 [NVIDIA Device Plugin](https://docs.aws.amazon.com/eks/latest/userguide/device-management-nvidia-dra-device-plugin.html)을 사용합니다. 공통 `workload=gpu` Label과 `NoSchedule` Taint도 붙입니다.

임베딩 Pod는 해당 `nodeSelector`/Toleration과 `resources.limits.nvidia.com/gpu: 1`을 지정합니다. CPU/Memory 시작 예산은 `requests: 2 vCPU/8Gi`, Memory limit 12Gi로 두고 모델 적재량과 전처리 CPU 사용량으로 조정합니다.

GPU Deployment의 교체 설정은 **`maxSurge: 0`, `maxUnavailable: 1`**로 둡니다.

- 평시 1개 Pod를 교체할 때는 기존 작업을 멈춘 뒤 새 Pod를 띄우므로 임베딩이 잠시 지연됩니다.
- 2개 실행 중에는 한 개씩 교체해 나머지 한 개가 작업을 계속합니다.

새 Pod를 먼저 띄우는 방식은 평시에도 두 번째 GPU Node를 추가로 준비해야 하고, 이미 2대가 실행 중이면 세 번째 GPU 자리가 없어 배포가 대기합니다. 비용 상한을 지키는 대신 작업 재선점과 처리 지연을 받아들입니다.

GPU Node Group의 AMI Upgrade도 [기존 Node를 먼저 내리는 최소 용량 방식](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html)을 사용하고 AZ별 Group을 순차 교체합니다. Pod Rolling 설정만으로는 Node Upgrade의 일시적인 추가 EC2를 제한할 수 없기 때문입니다.

### 10.2 두 대로 처리할 수 있는 양

월 신규 사진 2.20억~2.94억 장을 모두 임베딩하려면 한 달 내내 평균 **초당 약 85~113장**을 처리해야 합니다. GPU 한 대에서 측정한 처리율을 `r`장/초라 할 때, 두 대의 월간 처리 용량은 최대 `2r`장/초입니다.

```text
월간 적체가 줄어드는 최소 조건: 2r > 평균 유입량(85~113장/초)
피크 뒤 적체 해소 시간: 대기 사진 수 ÷ (가동 GPU 처리율 합계 − 평시 유입률)
```

예를 들어 한 대가 초당 50장을 처리하면 두 대를 계속 돌려도 100장/초입니다. 월간 유입이 상단 값인 113장/초에 가까우면 적체가 줄지 않습니다. **두 대는 비용 상한이지 처리량 보장이 아닙니다.** GPU 사용률보다 ZSET의 가장 오래된 대기 시간과 월간 순증가량을 먼저 봅니다.

### 10.3 AZ 장애와 확장 실패

AZ A가 중단되면 기존 GPU Pod는 사라지고 `gpu-b`의 Node 생성, 이미지 Pull, 모델 적재가 끝난 뒤 작업을 다시 선점합니다. `gpu-b`의 Scale-from-zero에 필요한 Node Label/Taint 정보와 AZ B의 `g4dn.xlarge` 가용 용량이 없으면 Pod는 `Pending`으로 머뭅니다.

이 경우 접수와 일반 조회는 유지하지만 AI 완료는 지연됩니다. GPU 할당량이 두 대를 허용하는지와 AZ B의 인스턴스 확보 가능성은 배포 전 확인하고, 예약 용량을 사면 두 대 상한의 절감 효과가 줄어든다는 점을 비용에 반영합니다. GPU 사용률은 낮은데 CPU 전처리가 포화되면 전처리를 CPU Worker로 옮길 근거가 됩니다.

## 11. Kafka 운영

### 11.1 EKS 안에서 Strimzi로 운영

**Backend와 AI의 요청/완료 Topic을 같은 EKS의 전용 `kafka` Node Group에서 Strimzi로 운영합니다.** 생산자와 소비자의 배포 경계는 유지하고, Broker 설정과 Topic/계정은 플랫폼 팀이 Kubernetes 리소스로 관리합니다.

| 방식 | 여담에서 얻는 것 | 팀이 운영할 범위 |
| --- | --- | --- |
| MSK | Broker 교체와 저장소 운영을 AWS에 맡기고 EKS 장애 영역과 분리 | Topic/권한을 별도 관리하며 MSK 요금과 EKS 연결을 운영 |
| EKS 밖 EC2 | Broker와 디스크를 클러스터와 분리하고 Kafka 설정을 직접 제어 | Controller 정족수, Broker 배포/복구, Topic/계정 자동화까지 직접 구성 |
| EKS 안 Strimzi | `KafkaNodePool`, `KafkaTopic`, `KafkaUser`로 Broker와 접근 권한을 선언 관리 | EKS 장애 영역을 공유하고 Operator, EBS, Broker Upgrade와 복구를 팀이 운영 |

MSK가 불가능해서 바꾸는 것은 아닙니다. V3에서는 애플리케이션과 메시징 구성을 같은 배포 체계에서 검토할 수 있는 Strimzi를 택하고, Kafka의 상태 저장 운영까지 팀이 맡습니다. EKS Control Plane에 문제가 생겨도 기존 Broker Pod가 즉시 멈추는 것은 아니지만, Node 복구와 설정 변경은 지연될 수 있습니다.

### 11.2 세 AZ의 Broker와 데이터 보존

`KafkaNodePool`에 **Broker와 KRaft Controller를 겸하는 Node 3대**를 두고, 각각 다른 AZ의 `kafka` Node에 배치합니다. Controller/Broker를 분리하지 않아 세 대로 시작하지만, Broker 부하가 Controller의 상태 기록을 방해하지 않도록 CPU/Memory와 지연을 관측합니다. [Strimzi Node Pool](https://strimzi.io/docs/operators/latest/full/overview)

| 구성 | V3 설정 | 한 AZ가 중단되면 |
| --- | --- | --- |
| Controller | KRaft 투표자 3대, AZ별 1대 | 남은 2대로 정족수 유지 |
| Broker 배치 | AZ별 1대, `rack`에 `topology.kubernetes.io/zone` 적용 | 다른 AZ 복제본에서 파티션 리더 선출 |
| 업무 Topic | 복제 수 3, `min.insync.replicas: 2`, Producer `acks=all` | 동기화된 복제본 2대가 쓰기를 승인. 전환 중에는 발행 재시도 |
| 디스크 | Broker별 gp3 EBS PVC, StorageClass의 `WaitForFirstConsumer`, PV 회수 정책 `Retain` | Pod가 배치된 AZ에 Volume을 만들고, 해당 EBS는 다른 AZ로 이동하지 않음. 스냅샷으로 별도 복구 경로 확보 |

`rack` 지정만으로 Pod가 AZ별로 배치되지는 않으므로, Kafka Pod에는 `kafka` Node 선택 조건과 AZ 기준 `topologySpreadConstraints`(`maxSkew: 1`, `DoNotSchedule`)를 함께 적용합니다. 한 AZ 중단 뒤에는 새 Broker를 다른 AZ에 억지로 재배치하지 않고, 남은 두 복제본으로 발행을 이어갑니다.

복제 수와 `acks=all`은 **Kafka가 발행을 확인한 메시지**의 한 AZ 장애를 견디기 위한 설정입니다. ISR이 두 대보다 줄면 쓰기를 실패시켜 복제되지 않은 메시지를 성공으로 응답하지 않습니다.

이때 Producer가 재시도하고, Backend 요청은 MySQL Outbox에서 다시 발행합니다. [Strimzi AZ 배치](https://strimzi.io/docs/operators/latest/full/deploying.html), [Kafka Broker 설정](https://kafka.apache.org/40/configuration/broker-configs/)

### 11.3 Topic과 접근 권한

여행 생성, 여행 수정, 스토리 생성에 요청/완료 Topic을 각각 하나씩 둡니다. Strimzi의 `KafkaTopic`으로 복제 수와 보존 정책을 선언하고, `KafkaUser`의 SCRAM 인증과 ACL로 서비스별 읽기/쓰기를 제한합니다.

요청 Topic 세 개는 AI 요청 소비 그룹이, 완료 Topic 세 개는 Backend 결과 소비 그룹이 읽습니다. 두 그룹의 Offset과 Lag은 별도로 관리하며 KEDA도 해당 그룹을 기준으로 증설합니다.

파티션 수는 소비자 그룹에 실제로 할당할 수 있는 병렬도와 맞춥니다. 여러 Topic을 읽는 그룹에서는 Topic 하나의 파티션 수만 보고 최대 Pod 수를 정하지 않고, 전체 파티션과 할당 전략을 함께 확인합니다.

파티션을 늘리는 것만으로 AI Redis나 MySQL의 처리량이 증가하지는 않으므로, 소비 Lag과 후단 적체를 함께 봅니다.

| 접속 주체 | 발행 | 소비 |
| --- | --- | --- |
| Backend의 Outbox 발행 주체 | 요청 Topic 3개 | — |
| 사진 변환 Worker | 여행 생성 요청 Topic | — |
| Backend 결과 반영 Worker | 실패 메시지의 DLT | 완료 Topic 3개 |
| AI 작업 조정 Worker | 완료 Topic 3개, 실패 메시지의 DLT | 요청 Topic 3개 |

반복 실패한 메시지는 원래 Topic별 DLT로 격리해 업무 소비를 막지 않게 합니다. DLT 발행/조사/재처리는 각 소비 서비스를 소유한 팀이 맡고, Kafka 계정에는 필요한 Topic과 소비자 그룹만 허용합니다. [Strimzi 사용자 관리](https://strimzi.io/docs/operators/latest/full/overview)

운영에서는 소비자 그룹 Lag만 보지 않습니다. 요청 Topic의 Lag이 낮아도 Offset Commit 뒤 AI Redis ZSET에 작업이 쌓일 수 있기 때문입니다.

| 확인할 값 | 판단할 상황 |
| --- | --- |
| 요청/완료 Topic의 소비자 그룹 Lag | AI 작업 조정 Worker와 Backend 결과 반영 Worker의 소비 지연 |
| 사진 처리/스토리 처리 ZSET의 대기 수와 가장 오래된 작업의 대기 시간 | Kafka 소비 뒤 AI 내부에서 쌓인 적체 |
| Under-replicated Partition, ISR 수, Controller 정족수 | AZ 장애 또는 Broker 복제 지연 시 발행 가능 여부 |
| Broker 디스크 사용률과 DLT 발행량 | 보존 기간 대비 저장소 부족과 반복 실패 작업 |

### 11.4 Broker 교체와 복구

평시 `kafka` Node는 세 대로 고정하고 Cluster Autoscaler의 축소 대상에서 제외합니다. Node Group Upgrade 때는 교체 대상 AZ에 새 Node를 먼저 확보한 뒤 한 Broker씩 옮깁니다. 이때만 네 번째 Node 비용을 잠시 감수합니다.

Strimzi Drain Cleaner는 직접 Eviction을 막고 Broker Pod에 재시작 표시를 남겨, Cluster Operator가 순차 교체하도록 합니다. PodDisruptionBudget도 자발적 중단이 겹치지 않게 둡니다.

각 Broker 교체 후 동기화되지 않은 파티션 수가 해소되고 Controller 정족수가 유지되는 것을 확인한 다음 다음 Node를 교체합니다. [`Drain Cleaner`](https://strimzi.io/docs/operators/latest/full/deploying.html)

복구 시에는 `system` Node의 Strimzi Operator와 EBS CSI부터 확인하고, Kafka Broker와 PVC의 AZ 결합을 복원합니다. 애플리케이션은 그동안 조회 경로와 Kafka 의존 작업 경로를 구분합니다. Broker가 복구되면 Outbox 재발행과 각 소비자 그룹 Lag을 확인하고 Worker 소비를 재개합니다.

### 11.5 V2 단일 노드에서 전환

V2에서 운영할 단일 노드 Kafka를 V3 Strimzi Cluster로 옮길 때, 새 Topic과 사용자 권한을 먼저 준비합니다. Backend가 Kafka 발행을 멈추는 동안에도 새 작업 접수는 MySQL Outbox에 기록합니다.

1. 기존 Kafka에 발행된 요청뿐 아니라 AI Redis에서 처리 중인 작업의 완료 결과까지 MySQL에 반영됐는지 확인합니다.
2. Backend와 AI의 Broker 주소, 인증 정보를 Strimzi Cluster로 바꿔 배포합니다.
3. 새 Cluster에서 발행/소비를 검증한 뒤 Outbox 발행과 AI 작업 소비를 재개합니다.
4. 작업 ID 기준 결과 누락과 중복 반영을 확인한 뒤 기존 Broker를 종료합니다.

이 절차는 기존 작업을 끝까지 비우는 전환입니다. AI Redis는 Kafka와 달리 영속 결과 저장소가 아니므로, 결과를 잠시 보관하는 것만으로 무손실 전환을 보장하지 않습니다. 기존 Cluster를 바로 폐기하지 않고 완료 결과의 MySQL 반영과 재발행 경로를 확인합니다.

## 12. 권한과 네트워크

### 12.1 팀 배포 권한과 Pod의 AWS 권한

서비스 팀은 `frontend`, `auth`, `trip`, `photo`, `ai` 중 자신이 소유한 Namespace의 Deployment, Service와 ConfigMap만 변경합니다.

공용 ALB의 Ingress, Node Group, `kafka` Namespace의 `KafkaNodePool`/`KafkaTopic`/`KafkaUser`와 Cluster 수준의 RBAC는 플랫폼 팀이 관리합니다. 한 팀의 IngressGroup 규칙 변경이 다른 팀 경로를 바꾸는 위험을 배포 권한으로 차단합니다.

각 배포 단위는 별도 ServiceAccount를 사용하고, S3/SQS 접근은 [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)로 해당 ServiceAccount의 IAM Role에만 부여합니다. Node의 공통 IAM Role에 S3 원본 읽기나 SQS 삭제 권한을 넣지 않습니다. Kafka 접근은 IAM Role이 아니라 11.3절의 `KafkaUser` 계정과 ACL로 제한합니다.

Namespace마다 `ResourceQuota`는 그 팀의 HPA/KEDA 최대 requests 합계와 각 Deployment의 Rolling 추가 Pod를 수용하도록 잡습니다. `LimitRange`에는 기본 CPU/Memory requests와 Memory limit 범위를 두며, 요청 서버의 CPU limit은 자동으로 추가하지 않습니다.

비밀값은 Git의 ConfigMap에 넣지 않고 [External Secrets Operator](https://external-secrets.io/latest/)가 Secrets Manager에서 Kubernetes Secret으로 동기화합니다. Secret 갱신 뒤 애플리케이션이 재시작 또는 재읽기를 해야 실제 연결 정보가 바뀌므로, Kafka 접속 정보 교체 때 이 순서를 배포 절차에 넣습니다.

### 12.2 Pod 통신과 외부 연결

ALB는 두 AZ의 Public Subnet, 애플리케이션과 Kafka는 Private Subnet에 둡니다. Kafka의 세 번째 Node를 위해 AZ C에도 Private Subnet과 EBS 배치 경로를 만듭니다.

[VPC CNI는 Pod마다 VPC IP를 사용](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)하므로, 서브넷의 여유 IP는 **평시 Pod + HPA/KEDA 최대 Pod + Rolling 추가 Pod + DaemonSet/시스템 Pod** 합계보다 커야 합니다. Node CPU가 남아도 IP가 없으면 Pod 증설은 실패합니다.

| 통신 | 허용 범위 |
| --- | --- |
| ALB → Frontend/Backend/WebSocket | ALB Security Group에서 해당 Target Port만 |
| Backend API → HTTP FastAPI/App Redis/MySQL/S3/SQS/Kafka | 서비스별로 실제 사용하는 목적지와 Port만 |
| 사진 변환 Worker → SQS/S3/Kafka | 변환 입력/결과와 작업 발행 경로만 |
| AI 작업 조정 Worker → Kafka/AI Redis/RunPod | 요청 소비, 내부 대기열과 VLM 호출 경로만 |
| Backend 결과 반영 Worker → Kafka/MySQL/App Redis | 완료 결과 반영과 변경 알림 경로만 |

Namespace만 나눈다고 Pod 간 통신이 막히지는 않습니다. [VPC CNI NetworkPolicy](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html)를 활성화하고 기본 Deny 뒤 필요한 경로와 CoreDNS를 허용합니다. 시작 직후 정책 적용 전의 허용 구간을 피하려고 Strict 모드로 두되, DNS와 Addon 통신 허용 규칙을 먼저 배포합니다.

NAT Gateway는 세 AZ에 하나씩 두어 AZ C의 Kafka Node가 이미지 Pull과 외부 AWS API 호출을 A/B의 NAT 장애에 의존하지 않게 합니다.

Private Pod가 S3 원본을 읽거나 변환 결과를 쓸 때는 [S3 Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)를 사용합니다. 브라우저의 S3 직접 업로드는 이 Endpoint를 거치지 않습니다. 세 번째 NAT의 고정 비용은 Kafka를 세 AZ에 직접 운영하는 비용에 포함합니다.
