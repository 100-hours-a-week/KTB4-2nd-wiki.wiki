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

서비스 팀은 담당 서비스의 배포와 기능 장애 대응을 맡습니다. 플랫폼 팀은 공용 네트워크와 실행 자원을 관리합니다. 여섯 팀이 한 Cluster를 공유하므로, 한 팀의 배포나 증설이 다른 팀의 자원을 모두 사용하지 않도록 **팀별 변경 권한과 CPU/Memory 할당량**을 나눕니다.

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

서비스별 확장 정책과 Kafka의 Topic/계정도 Kubernetes 리소스로 선언해 같은 변경 절차로 관리합니다. 관리 방식은 통일되지만, 확장 도구와 Operator까지 플랫폼 팀의 운영 대상이 됩니다.

- **운영 책임:** 플랫폼 팀이 Node/Addon 호환성, 확장 도구와 Operator의 장애 대응, Kafka의 저장소/교체/복구를 맡습니다.
- **상시 비용:** Control Plane과 공통 제어 기능을 실행할 Node 비용을 부담합니다.

## 5. Kubernetes 클러스터 선택

### 5.1 Control Plane은 EKS로 운영

Control Plane 장애 중에는 기존 여행 API가 요청을 받더라도, 새 버전 배포나 장애 Pod의 재배치는 진행되지 못합니다. 사용자 요청을 처리하는 Pod뿐 아니라 **배포와 복구를 제어하는 쪽도 AZ 장애에 대비**해야 합니다.

| 기준 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| AZ 장애 대응 | etcd 3대/3 AZ와 API Server 접속 경로 직접 구성 | [AWS가 세 AZ에 제어부 분산](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html) |
| 제어부 유지/복구 | 인증서, etcd Backup/복원과 패치 직접 운영 | AWS가 제어부 유지/복구, 팀은 버전 선택 |
| 제어부 비용 | EC2 3대, EBS와 API Server 진입 경로 | [표준 지원 $0.10/시간](https://aws.amazon.com/eks/pricing/) |

직접 운영한다면 [etcd 3대를 세 AZ에 한 대씩 배치](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)해야 합니다. 두 AZ에 2:1로 놓으면 두 대가 있는 AZ를 잃었을 때 과반수인 두 대를 확보하지 못해 상태 변경을 확정할 수 없습니다. 세 AZ 배치에 더해 API Server 접속 경로와 etcd 복원 절차까지 팀이 관리해야 합니다.

여담에는 API Server나 etcd의 동작을 직접 변경할 요구가 없습니다. 직접 운영해 얻을 제어권보다 인증서, 패치와 etcd 복구를 맡아야 하는 부담이 크다고 보아 **EKS를 선택했습니다.** 플랫폼 팀의 운영 범위는 서비스 배포, CPU/GPU 실행 용량과 Kafka에 집중합니다.

제어부의 표준 지원 요금은 월 730시간 기준 **약 $73**입니다. CPU/GPU Node와 EBS, Load Balancer 요금은 별도이며, [연장 지원 요금](https://aws.amazon.com/eks/pricing/)이 적용되기 전에 Kubernetes 버전을 올립니다.

### 5.2 Node는 Managed Node Group으로 운영

실행 기반은 요청 서버만을 기준으로 고르기 어렵습니다. 여담에는 최대 두 대로 제한한 GPU와 EBS를 사용하는 Kafka가 함께 있어, 지원 자원과 Node 교체 방식을 기준으로 비교했습니다.

| 실행 방식 | 관리 범위 | 여담에서의 운영 조건 |
| --- | --- | --- |
| [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) | AWS가 Pod 실행 기반 관리 | GPU/EBS/DaemonSet 미지원, EC2 병행 필요 |
| [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html) | Node 확장/교체와 주요 드라이버 관리 | 자동 교체와 GPU 용량 상한 조율 |
| [Managed Node Group](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) | EC2 그룹 생성과 Update 시 교체 자동화 | AMI/Addon과 Autoscaler는 팀이 운영 |

Fargate만으로는 GPU와 Kafka를 실행할 수 없어 EC2를 병행해야 합니다.

Auto Mode는 GPU와 [고정 용량 NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)을 지원하지만, 고정 용량에서도 AMI 변경과 만료에 따른 교체가 발생합니다. 최대 21일의 Node 수명, 교체 중 추가 용량과 EC2 외 [관리 요금](https://aws.amazon.com/eks/pricing/)까지 고려해야 합니다.

GPU 상한을 지키면서 Kafka 복제 상태에 맞춰 교체를 진행하려면, 플랫폼 팀이 유지보수 시점과 방식을 조정하는 편이 낫다고 보았습니다. **Managed Node Group**을 사용하고 두 역할의 교체 방식을 다르게 잡았습니다.

- **GPU:** 평시 한 대에서 계획된 AMI 교체를 시작하고, 새 AMI의 Node 한 대를 먼저 준비합니다. GPU 계열 할당량 8 vCPU 안에서 `g4dn.xlarge` 두 대를 함께 실행하며, 새 Worker의 모델 적재와 처리 준비를 확인한 뒤 기존 Worker를 종료합니다. 짧은 추가 과금보다 임베딩 처리 유지를 우선했습니다.
- **Kafka:** Broker와 EBS의 배치 관계를 유지하면서 한 Broker씩 교체합니다. 복제 상태를 확인한 뒤 다음 교체를 진행하도록 Node Upgrade와 Strimzi의 순차 재시작을 맞춥니다.

GPU는 교체용 Managed Node Group을 한 대 규모로 추가해 전환하고, 기존 Group은 작업 종료 후 축소/제거합니다. 교체 중에는 GPU 자동 확장을 고정하고, 이미 두 대가 처리 중이면 평시 한 대로 돌아온 뒤 계획된 교체를 시작합니다. [MNG 기본 Update](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html)는 단일 AZ에서도 추가 Node 두 대까지 생성할 수 있으므로, 8 vCPU 안의 한 대씩 전환과 구분합니다.

대신 패치된 AMI를 적용할 시점과 Addon 호환성은 플랫폼 팀이 관리합니다. Pod를 배치할 자원이 부족할 때 Node를 늘리는 Cluster Autoscaler도 직접 운영합니다.

### 5.3 애플리케이션 실행 방식

**3.2절의 10개 배포 단위는 각각 `Deployment`로 실행합니다.** Worker도 작업마다 새 Pod를 만드는 대신, 실행 중인 Pod가 여러 작업을 이어서 처리하도록 했습니다.

피크 한 시간 여행 약 36,700건에 사진 10장 단위를 적용하면 사진 작업만 약 55만~73만 건입니다. 묶음마다 `Job`을 만들면 그만큼 Pod 생성과 종료가 반복됩니다.

- **모델과 프로세스 재사용:** GPU는 한 번 적재한 모델로 여러 Batch를 처리합니다. 작업마다 프로세스를 초기화하고 모델을 다시 적재하는 비용을 피합니다.
- **적체에 따른 증설:** [KEDA의 `ScaledJob`](https://keda.sh/docs/latest/concepts/scaling-jobs/) 대신, Worker Deployment의 복제 수를 조절합니다.

Kafka Broker는 이 10개 Deployment에 포함하지 않습니다. 고정된 Broker ID와 디스크는 Strimzi의 `KafkaNodePool`로 관리합니다.

## 6. 노드와 가용 영역 배치

Deployment를 나눠도 같은 Node에 배치하면 사진 변환과 사용자 API가 CPU/Memory를 나눠 씁니다. 작업이 밀릴 때 요청 처리 용량까지 줄어들지 않도록 **Node도 역할별로 분리**하고, AZ별로 필요한 평시 용량을 계산했습니다.

### 6.1 Node Group 분리

10개 배포 단위는 유지하되 Node는 **요청 처리, CPU 작업, GPU, 공통 제어 기능과 Kafka**의 다섯 역할로 묶습니다.

| Node Group | 실행 대상 |
| --- | --- |
| `system` | DNS/Controller/Operator |
| `api` | Frontend/API/WebSocket |
| `worker` | 사진 변환/결과 반영/AI 작업 조정 |
| `gpu-a` / `gpu-b` | 임베딩 GPU Worker |
| `kafka` | Broker/KRaft Controller |

**`api`와 `worker`를 분리하면 요청 처리 용량은 지킬 수 있지만, 자원 활용에는 제약이 생깁니다.** 요청용 Node에 여유가 있어도 Worker를 늘리려면 Worker용 용량을 확보해야 합니다. 여담에서는 이 여유를 공유하는 것보다 업로드와 조회에 쓸 용량을 확보하는 쪽을 택했습니다.

`system`에는 CoreDNS, Load Balancer/EBS CSI Controller, KEDA/Strimzi/External Secrets Operator와 Cluster Autoscaler를 둡니다. 작업이 몰려 증설이 필요한 순간에 확장 도구까지 자원 부족을 겪지 않도록 작업용 Node와 분리했습니다.

Kafka도 전용 Node에 두어 Broker의 CPU/Memory와 디스크 I/O가 사진 변환이나 API 부하와 겹치지 않게 합니다.

### 6.2 역할별 AZ 배치

요청과 작업 처리는 두 AZ에 분산하고, Kafka는 세 AZ에 배치합니다. GPU는 AZ별 Group 두 개로 나누므로 **다섯 역할을 여섯 Managed Node Group**으로 운영합니다.

- **요청 서버와 CPU Worker:** 배포 단위마다 AZ A/B에 Pod 한 개씩 둡니다. 한 AZ가 중단돼도 다른 AZ에서 요청과 작업을 받을 수 있도록 합니다.
- **Kafka:** Broker와 Controller를 겸하는 세 대를 A/B/C에 한 대씩 둡니다. 한 AZ의 장애로 두 대를 동시에 잃지 않아 Controller 정족수와 최소 ISR 2를 유지할 수 있습니다.
- **GPU:** `gpu-a`는 A에 한 대, `gpu-b`는 B에 0~1대를 둡니다. 두 번째 Node가 다른 AZ에 생성되도록 배치 범위를 Group별로 고정합니다.

GPU는 평시 한 대의 비용만 부담하는 대신, AZ A 장애 때 `gpu-b`의 Node 생성과 모델 적재가 끝날 때까지 임베딩 지연을 허용합니다.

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

10개 배포 단위에 Node를 하나씩 대응시키지 않고, **Pod의 requests 합계가 들어갈 용량**으로 계산했습니다. 아래 수치는 실측 처리량을 보장하는 사양이 아닌 초기 배치 예산입니다.

#### 6.3.1 평시 Pod 수와 자원 요청량

| 배포 대상 | 평시 Pod 수 | Pod당 CPU request | Pod당 Memory request |
| --- | ---: | ---: | ---: |
| Frontend, 여행/사진 API, HTTP FastAPI | 각 2개 | 500m | 1Gi |
| 인증 API, WebSocket | 각 2개 | 250m | 512Mi |
| 사진 변환 Worker | 2개 | 1000m | 2Gi |
| Backend 결과 반영, AI 작업 조정 Worker | 각 2개 | 500m | 1Gi |
| 임베딩 GPU Worker | 1개, 최대 2개 | 2 vCPU | 8Gi |

요청 서버는 총 12개, CPU Worker는 총 6개 Pod입니다. GPU는 평시 한 대에서 시작하며, 추가 Node와 함께 두 번째 Pod를 실행합니다.

GPU 한 Pod에는 CPU/Memory [requests](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) 외에 GPU 한 개도 요청합니다. 위 예산은 실제 JVM Heap, 모델/런타임 메모리와 부하 시험 결과에 맞춰 조정합니다.

Memory limit은 request의 1.5배로 시작하고, JVM Heap과 모델/런타임 메모리를 그 안에 포함합니다. 요청 서버에는 일괄 CPU limit을 걸지 않아 짧은 Burst를 허용하되, `Burstable` QoS에서 발생할 수 있는 Node Memory 압박과 컨테이너 OOM은 별도로 관측합니다.

#### 6.3.2 요청 서버와 CPU Worker의 Node 수

계산에는 `m6i.large` 한 대당 애플리케이션에 배정할 용량을 **1.8 vCPU/6Gi**로 가정합니다. 실제 배포에서는 [Node Allocatable](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/)에서 DaemonSet의 requests를 뺀 용량, Pod IP 상한과 대조합니다.

| Node Group | 한 AZ의 평시 requests 합계 | 한 AZ의 초기 Node 수 |
| --- | --- | --- |
| `api` | 2.5 vCPU / 5Gi | `m6i.large` 2대 |
| `worker` | 2 vCPU / 4Gi | `m6i.large` 2대 |

```text
AZ별 기본 Node 수
  = ceil(max(Σ CPU requests ÷ 1.8 vCPU,
             Σ Memory requests ÷ 6Gi))
```

두 Group 모두 CPU 기준으로 한 AZ에 두 대가 필요하며, 각각 **3.6 vCPU/12Gi**의 애플리케이션 용량을 확보합니다. `api`/`worker`에서 가장 큰 사진 변환 Worker의 1 vCPU/2Gi도 Node 한 대의 예산 안에 들어갑니다.

요청 서버를 한 배포 단위씩 교체할 때 추가 Pod에 필요한 자원은 최대 0.5 vCPU/1Gi입니다. 한 AZ의 `api` 요구량에 더해도 3 vCPU/6Gi이므로 두 Node 안에서 교체할 여유가 있습니다. 다만 여러 팀이 동시에 배포하면 이 여유를 넘겨 추가 Pod가 `Pending`일 수 있습니다.

#### 6.3.3 공통 제어 기능과 Kafka의 초기 용량

`system`은 `m6i.large` 한 대/AZ, 총 두 대를 초기 예산으로 잡았습니다. 배포할 Controller와 Operator의 requests를 합산해 이 용량과 대조합니다.

`kafka`는 `m6i.large` 한 대/AZ, 총 세 대에 Broker Pod당 `requests: 1 vCPU/4Gi`를 둡니다. 사진 원본 대신 작업 참조와 결과를 전달하는 조건으로 잡은 초기 사양이며, 피크 메시지 처리량을 검증한 값은 아닙니다.

### 6.4 AZ 장애 시 유지 범위와 용량 한계

한 AZ 장애 시 목표는 **여행 조회와 새 업로드/작업 접수를 재시도 후 이어가는 것**입니다. 사진 변환과 AI 완료는 지연을 허용합니다.

| 경로 | 정상 AZ에서 이어갈 동작 | 허용할 영향 |
| --- | --- | --- |
| 사용자 요청 | 기존 Frontend/API/WebSocket Pod로 처리 | 일부 요청 재시도, Socket 재연결 |
| CPU Worker | 다른 AZ에서 작업 소비 | 처리 중 작업의 재전달과 완료 지연 |
| Kafka | 두 AZ의 복제본으로 리더 전환/소비 | 전환 중 발행 재시도 |
| 임베딩(AZ A 장애) | `gpu-b`의 Node와 모델 준비 후 재개 | GPU 준비 시간만큼 지연 |

AZ A/B 중 하나가 중단되면 정상 AZ의 요청 Pod 6개로 요청을 받습니다. 해당 AZ의 `api` Node 두 대는 초기 예산 기준 3.6 vCPU인 반면, 평시 요청 Pod 12개를 모두 복구하려면 5 vCPU가 필요합니다.

**접수는 이어가되 전체 복제 수를 복구하려면 Node를 더 확보해야 합니다.** 이 구성이 장애 중 피크 처리량까지 보장하는 것은 아닙니다.

조회와 접수에는 MySQL 장애 전환도 필요합니다. App Redis 장애는 Token 갱신과 변경 알림에 영향을 주고, SQS/Kafka 전체 장애 때는 MySQL Outbox에 접수한 작업의 발행이 지연됩니다.