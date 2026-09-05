# 여담 V1 CI 파이프라인 설계

> 상태: V1 CI 설계 초안
>
> 선행 설계: [V1 초기 배포 아키텍처](./v1-initial-deployment-architecture.md)

## 1. CI 도입 배경과 검증 목표

### 1.1 멀티레포 구조에서 발생하는 배포 위험

여담의 핵심 기능은 Frontend/Backend/S3/AI Worker를 차례로 거칩니다. 따라서 개별 저장소의 정상 동작만으로는 배포 가능한 서비스 상태를 판단하기 어렵다고 보았습니다.

```mermaid
flowchart LR
    U[사용자] --> FE[Frontend<br/>사진 업로드/결과 표시]
    FE --> BE[Backend<br/>업로드 접수/작업 등록]
    BE --> S3[(S3<br/>원본 보존)]
    BE --> JOB[(MySQL<br/>작업 상태)]
    S3 --> AI[AI Worker<br/>위치 복원/클러스터링]
    JOB --> AI
    AI --> RESULT[(처리 결과)]
    RESULT --> BE
    BE --> FE
```

이처럼 서비스 간 호환이 핵심 기능의 성공 여부를 결정하는 여담에서, 배포 전 통합 검증이 필요한 이유를 다음 세 가지로 보았습니다.

1. **저장소 간 변경 시점 차이:** FE 1명/BE 2명/AI 2명/Cloud 1명이 서로 다른 저장소에서 개발하므로, 함께 배포할 Commit 조합을 저장소별 CI만으로 확인할 수 없습니다.
2. **실행 환경의 분리:** FE/BE는 App EC2, AI Worker는 별도 Worker EC2에서 실행하므로 Image/Network/환경 변수/API/작업 Schema의 연결을 실제 배포 형태에 가깝게 확인해야 합니다.
3. **짧은 피드백 주기:** 약 3주의 초기 운영 동안 변경이 잦을 것으로 보았습니다. Build와 연결 실패를 배포 시점에 발견하면 수정/Image 재생성만큼 사용자 피드백 반영이 늦어집니다.

이에 코드 변경을 Image로 고정하고, 선택한 FE/BE/AI Image 조합의 핵심 사용자 흐름을 배포 전에 검증하기로 했습니다.

### 1.2 저장소 검증과 서비스 통합 검증

1.1에서 정한 Image 조합 검증을 하나의 Gate가 모두 맡으면, 저장소 내부 오류와 서비스 간 호환성 오류의 책임이 섞입니다. 먼저 각 저장소 변경을 검증해 실행 가능한 Image와 구성 후보를 만들고, 이후 Cloud에서 Image 조합을 검증하는 구조가 적합하다고 판단했습니다.

> **결정:** 여담의 CI를 `저장소별 PR Gate`와 `Cloud Image 조합 통합 Gate`의 두 단계로 나누기로 했습니다.

```text
1. 저장소별 PR Gate
   FE/BE/AI/Cloud의 핵심 동작과 Docker Build 확인
   → 실행할 수 없는 변경의 main 병합 차단

                         ↓ 병합 Commit을 Image로 고정

2. Cloud Image 조합 통합 Gate
   FE/BE/AI Image를 Compose로 실행
   → 사진 업로드부터 AI 처리 결과 조회까지 검증
   → API/작업 Schema/실행 환경의 비호환 차단
```

두 번째 Gate를 통과한 Image 조합만 배포 가능한 후보로 봅니다.

### 1.3 CI 범위 밖의 검증

배포 가능성 판단에 직접 필요하지 않은 검증은 CI에서 분리하기로 했습니다.

| 제외 항목 | 담당 영역 |
| --- | --- |
| AI 모델 정확도/위치 오차/클러스터 품질 | AI팀 별도 품질 평가 |
| 최대 200장 처리시간 | 별도 Benchmark |
| EC2 배포/업로드 Drain/Rollback | CD |
| 배포 후 장애 감시 | Monitoring |

CI에서는 개인정보를 제거한 작은 Fixture와 임시 자원만 사용하며, 운영 Secret/사용자 데이터/운영 AWS 자원은 연결하지 않습니다.

<br>

## 2. 브랜치 전략과 병합 정책

> **결정:** V1에서는 장기 `dev` 브랜치를 두지 않고, 보호된 `main`과 단기 작업 브랜치를 사용하기로 했습니다. 모든 변경은 PR을 통해 `main`에 반영합니다.

### 2.1 장기 dev 브랜치를 제외한 이유

각 저장소에 `dev`를 두어도 FE `dev`/BE `dev`/AI `dev`가 같은 서비스 Version을 의미하지 않습니다. 병합 시점이 서로 다르기 때문에 함께 검증할 Image 조합은 여전히 별도로 선택해야 합니다. 따라서 저장소별 `dev`가 서비스 전체 통합 문제를 해결하지는 못한다고 보았습니다.

저장소 내부만 보면 담당자는 1~2명입니다. 여러 개발자의 변경을 장기간 누적해서 통합할 가능성이 작고, 작업 브랜치→`dev`→`main`의 두 번의 PR은 짧은 V1 일정에서 병합과 리뷰 대기만 늘릴 수 있다고 판단했습니다.

이에 저장소 내부 통합은 보호된 `main`의 PR Gate가 맡고, 저장소 간 통합은 Cloud의 Image 조합 Gate가 맡도록 역할을 나누었습니다.

### 2.2 최종 브랜치 구조

```text
main
├─ feature/{issue-number}-{description}
├─ fix/{issue-number}-{description}
├─ refactor/{issue-number}-{description}
├─ docs/{issue-number}-{description}
└─ chore/{issue-number}-{description}
```

`main`은 각 저장소에서 유일하게 장기간 유지하는 기준 브랜치입니다. 모든 변경은 목적과 Issue 번호가 드러나는 단기 브랜치에서 시작하고, PR이 병합되면 해당 브랜치는 삭제합니다. 저장소 사이의 같은 기능이더라도 브랜치 이름으로 Version을 맞추지 않고, 병합 후 생성된 Image SHA를 Cloud에서 조합합니다.

### 2.3 PR과 Merge Gate

**PR 제거를 검토한 이유**

V1은 빠른 변경 반영이 중요하고 FE/Cloud는 담당자가 한 명입니다. 동료 리뷰가 없는 PR이 병합 단계만 늘릴 수 있다고 보아, 작업 브랜치를 로컬에서 `main`에 병합한 뒤 Push하는 방안도 검토했습니다.

**PR을 유지한 이유**

여담에서 PR의 주된 역할은 동료 리뷰보다 `main` 변경 전 CI Gate를 제공하는 데 있습니다. 로컬에서 병합해 Push하면 원격 `main`이 먼저 변경되므로, 이후 실행한 CI가 실패해도 해당 Commit의 반영을 사전에 막을 수 없습니다.

PR은 후보 변경을 `main`과 분리한 상태에서 검사하고, 필수 Status Check가 성공하기 전 Merge를 차단할 수 있습니다. 따라서 담당자가 한 명이어도 PR을 사전 검증 관문으로 유지하기로 했습니다.

**V1 적용 정책**

1. 모든 저장소의 `main` 직접 Push 차단
2. `main` 대상 PR과 필수 Status Check 통과 강제
3. 병합 전 최신 `main` 반영과 CI 재통과 요구

병합 흐름은 `작업 브랜치 → PR → 최신 main 기준 CI → 필수 Check/리뷰 충족 → Merge`입니다. 초기에는 동시 PR 수가 적어 Merge Queue를 제외하고, 재검증 대기가 병목이 될 때 다시 검토할 예정입니다. ([Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches))

### 2.4 저장소별 리뷰 승인

모든 저장소에서 PR은 CI Gate로 유지하되, 리뷰 승인은 저장소 인원에 따라 다르게 적용하기로 했습니다. FE/Cloud는 담당자가 한 명이어서 셀프 승인을 요구하지 않고 CI 통과만 강제합니다. BE/AI는 담당자가 두 명이므로 서로의 변경을 확인할 수 있도록 1명 승인을 추가합니다.

| 저장소 | 승인 조건 | 병합 조건 |
| --- | ---: | --- |
| FE | 0명 | `frontend-ci-gate` 통과 후 Auto-merge 가능 |
| BE | 1명 | 승인 + `backend-ci-gate` 통과 |
| AI | 1명 | 승인 + `ai-ci-gate` 통과 |
| Cloud | 0명 | `cloud-ci-gate` 통과 후 Auto-merge 가능 |

<br>

## 3. 코드 변경부터 배포 후보까지의 CI 파이프라인

> **결정:** FE/BE/AI는 `main` Commit으로 Image를 만들고, Cloud는 세 Image의 SHA/Digest 조합을 통합 검증합니다. Cloud `main` 병합은 배포 후보 확정까지만 의미하며 EC2 배포를 자동으로 시작하지 않습니다.

### 3.1 전체 파이프라인

```mermaid
flowchart TD
    A[FE/BE/AI 작업 브랜치] --> B[main 대상 PR]
    B --> C[저장소별 PR Gate]
    C -->|통과| D[main 병합]
    C -->|실패| X[병합 차단]
    D --> E[main Commit 기준 Docker Image Build]
    E --> F[SHA Tag/Digest로 GHCR Push]
    F --> G[Cloud Image Manifest 변경 PR]
    G --> H[Compose/Host 설정 검증<br/>Nginx/MySQL 포함]
    H --> I[Image 조합 통합 테스트]
    I -->|통과| J[Cloud main 병합]
    I -->|실패| Y[후보 확정 중단]
    J --> K[배포 후보 확정]
    K --> L[CI 종료]
    L -. 수동 실행 .-> M[CD에서 EC2 배포]
```

저장소 PR을 통과한 변경은 `main`에 병합되고, 실제 Merge Commit으로 SHA/Digest Image를 생성합니다. Cloud PR은 Image Manifest/Compose와 함께 Host에서 유지하는 Nginx Routing/업로드 설정 및 MySQL 연결 설정을 검증합니다. 이 PR이 통과해 Cloud `main`에 병합된 Commit을 수동 CD에서 선택할 배포 후보로 봅니다.

### 3.2 CI 종료 지점

CI의 책임은 Cloud 통합 검증을 통과한 Image 조합을 배포 후보로 확정하는 데서 끝납니다. Cloud `main` 병합만으로 EC2 배포를 시작하지 않으며, 배포 시점 선택/업로드 Drain/Container 교체/Rollback은 CD 설계에서 다루기로 했습니다.

여담의 업로드가 평균 약 8분/최대 약 20분 동안 이어지는 점을 고려해, 초기에는 Cloud 담당자가 진행 중인 업로드가 적은 시점에 CD를 수동으로 시작하는 방향만 CI의 전제로 남겼습니다.

<br>

## 4. 저장소별 PR/main CI 설계

### 4.1 공통 Trigger와 Artifact 원칙

모든 저장소는 `main` 대상 PR이 생성/수정/재오픈될 때 PR Gate를 실행합니다. 같은 PR에 새 Commit이 올라오면 이전 실행은 취소합니다. 작업 브랜치 Push Workflow를 별도로 두지 않아 PR Event와 같은 검사가 중복되지 않도록 했습니다.

FE/BE/AI는 `main` Push마다 실제 Commit의 Image를 Build/Push합니다. Commit별 Artifact를 남겨야 하므로 이 Workflow는 새 병합이 발생해도 이전 실행을 임의로 취소하지 않습니다.

Image Push만으로 Cloud 통합 테스트를 자동 실행하지는 않습니다. 배포할 변경을 골라 Cloud Image Manifest PR을 만들 때 통합 검증을 시작하며, 여러 저장소 Commit을 하나의 Image 조합으로 묶어 한 번만 검증할 수 있습니다.

Cloud PR에서는 빠른 구성/Image 검증을 먼저 통과한 뒤 통합 Job을 실행합니다. 자원 사용이 큰 통합 Job은 한 번에 하나만 실행하고, 문서만 변경한 경우에는 생략하되 최종 Gate는 항상 반환합니다.

GHCR 정리는 주 1회 또는 수동으로 실행합니다. Git Tag/Nightly/GHCR Push만으로 통합 테스트나 배포를 자동 시작하지 않기로 했습니다.

### 4.2 FE PR Gate

**막아야 할 실패**

Frontend는 사용자의 대량 사진을 처음 받아 Backend로 전달하고, 비동기 처리 결과를 끝까지 보여주는 진입점입니다. 담당자가 한 명이어서 동료 리뷰보다 다량 업로드 상태 손실/잘못된 파일 접수/Polling 중단과 배포 Build 실패를 자동으로 막는 데 Gate의 우선순위를 두었습니다.

**PR Gate 구성**

| 검증 단계 | 확인 내용 | 실행 결과 |
| --- | --- | --- |
| 핵심 사용자 동작 검증 | 10장 단위 분할/재시도/1장 15MB/최대 200장/총 3GB/지원 형식/Polling 완료·실패 상태 | 작은 Fixture 기준 동작 확인 |
| Production Build 검증 | Type 검사/Next.js Production Build/SSR 진입점/배포 설정 | Production Build 성공 |
| Docker Image 검증 | 운영 Dockerfile로 Image Build | Build 성공/Registry Push 없음 |
| 병합 조건 확인 | 앞선 필수 검증 결과 집계 | `frontend-ci-gate` 반환 |

**통과 조건과 병합 결과**

입력 사진이 한 번씩 요청에 포함되고, 잘못된 입력과 처리 실패가 정해진 상태로 종료되며, Production/Image Build가 성공해야 Gate를 통과합니다. 실제 BE/S3/AI 연결은 Cloud 통합 Gate에서 확인합니다.

PR에서는 `frontend-ci-gate` 통과 후 Merge할 수 있습니다. `main`에서는 병합 Commit으로 Frontend Image를 다시 생성해 GHCR에 저장하며, 실제 테스트 명령은 FE 구현 후 확정할 예정입니다.

### 4.3 BE PR Gate

**막아야 할 실패**

Backend는 평균 약 8분/최대 약 20분의 업로드를 접수하고, 원본과 비동기 작업을 먼저 보존해야 합니다. 담당자 두 명의 변경이 이 보존 순서/작업 상태/영구 MySQL Schema를 깨뜨리면 이후 AI 처리를 복구하기 어려워지므로 이를 Gate의 우선 대상으로 보았습니다.

**PR Gate 구성**

| 검증 단계 | 확인 내용 | 실행 결과 |
| --- | --- | --- |
| 접수와 작업 상태 검증 | 원본 저장/작업 등록 순서/업로드 제한/10장 묶음 경계/`PENDING`·`PROCESSING`·`COMPLETED` 상태 전이 | 핵심 보존/상태 규칙 충족 |
| Database Migration 검증 | 임시 MySQL의 초기 Schema 생성/기존 Schema 대상 Migration | 두 상태에서 Migration 성공 |
| Application/Image Build 검증 | Application Build/운영 Dockerfile Image Build | Build 성공/Registry Push 없음 |
| 병합 조건 확인 | 앞선 필수 검증 결과 집계 | `backend-ci-gate` 반환 |

**통과 조건과 병합 결과**

원본 저장과 작업 등록이 모두 성공한 뒤에만 접수 완료가 되고, 실패 후에도 미완료 작업을 식별할 수 있으며, Schema/Application/Image Build가 모두 성공해야 Gate를 통과합니다.

운영 MySQL/S3 대신 작은 Fixture/임시 DB/테스트 저장 구현을 사용합니다. 실제 AI 추론과 FE 화면은 Cloud 통합 Gate에서 확인합니다. PR에서는 `backend-ci-gate`와 1명 승인을 통과한 뒤 Merge하며, `main`에서는 병합 Commit으로 Backend Image를 생성합니다.

### 4.4 AI PR Gate

**막아야 할 실패**

AI Worker는 사용자 요청 경로와 분리되어 있지만, 위치 복원/시계 보정/클러스터링 결과가 없으면 앨범과 지도 동선을 완성할 수 없습니다. 담당자 두 명이 핵심 로직과 모델을 변경하므로, 무거운 품질 평가보다 사진 보존/결과 형식/Worker 실행 가능성을 빠르게 확인하는 데 Gate의 우선순위를 두었습니다.

**PR Gate 구성**

| 검증 단계 | 확인 내용 | 실행 조건/결과 |
| --- | --- | --- |
| 핵심 파이프라인 검증 | 소량 Fixture의 시계 보정/GPS 누락/시간 배치/체류·이동 경로/사진 보존/결과 형식 | 모든 AI PR에서 실행/핵심 불변 조건 유지 |
| 모델 실행 검증 | 모델 Load/소량 추론 | 모델/핵심 로직/의존성/Docker 변경 시 실행/정상 종료 |
| Docker Image 검증 | 운영 Dockerfile로 Worker Image Build | 모든 AI PR에서 실행/Registry Push 없음 |
| 병합 조건 확인 | 조건부 모델 검증을 포함한 필수 결과 집계 | `ai-ci-gate` 반환 |

**통과 조건과 병합 결과**

사진 누락/중복 없이 필수 결과 구조가 유지되고, 변경 범위에 필요한 Smoke Test와 Image Build가 성공해야 Gate를 통과합니다. 전체 200장 처리/정확도/위치 오차/클러스터 품질/처리시간은 별도 품질 평가와 Benchmark에 남깁니다.

일반 PR 3~5분/핵심 변경 PR 5~10분을 피드백 목표로 잡았습니다. PR에서는 `ai-ci-gate`와 1명 승인을 통과한 뒤 Merge하며, `main`에서는 병합 Commit으로 Worker Image를 생성합니다. AI팀은 각 Job을 실행할 표준 CI 명령을 제공해야 합니다.

### 4.5 Cloud PR Gate

**막아야 할 실패**

Cloud 저장소는 담당자가 한 명이지만, 승인된 App/Worker EC2 분리와 FE/BE/AI Image 조합을 함께 관리합니다. 동료 리뷰에 기대기 어려운 상태에서 1단계 배포 구성이 바뀌거나 실행할 수 없는 Image와 비호환 조합이 후보로 확정되는 문제를 Gate가 막아야 한다고 보았습니다.

**PR Gate 구성**

| 검증 단계 | 확인 내용 | 실행 결과 |
| --- | --- | --- |
| 배포 구성 검증 | Manifest/Compose 문법/App·Worker 배치/Host Nginx·MySQL 분리/Restart·종료 정책/Network/환경 변수/Nginx/Secret 노출 | 승인된 1단계 배포 경계 유지 |
| Image 식별과 실행 조건 검증 | Tag·Digest 일치/승인한 Package/`linux/amd64`/실제 Pull/`latest` 미사용 | 세 Image 식별과 실행 조건 충족 |
| Image 조합 통합 검증 | 임시 환경의 사진 업로드/작업 등록/AI 처리/결과 조회 | 핵심 사용자 흐름 완료 |
| 병합 조건 확인 | 구성/Image/통합 검증 결과 집계 | `cloud-ci-gate` 반환 |

**통과 조건과 병합 결과**

승인된 1단계 Compose/Host 경계를 유지하고 세 Image가 선언한 내용대로 실행되며, 핵심 사용자 흐름이 완료돼야 Gate를 통과합니다. 빠른 배포 구성/Image 검증이 실패하면 무거운 통합 검증은 시작하지 않습니다.

PR에서는 `cloud-ci-gate` 통과 후 Merge할 수 있습니다. 병합된 Cloud Commit을 배포 후보로 보지만, Merge 자체는 EC2 배포를 시작하지 않습니다.

<br>

## 5. Docker Image와 Version 조합 관리

> **결정:** FE/BE/AI의 `main` Commit만 비공개 GHCR에 저장하고, 전체 Commit SHA Tag와 Digest로 식별하기로 했습니다. Cloud Manifest가 세 Image를 하나의 배포 후보 조합으로 묶습니다.

### 5.1 Image 생성과 식별

Image는 `ghcr.io/{owner}/yeodam-frontend`, `ghcr.io/{owner}/yeodam-backend`, `ghcr.io/{owner}/yeodam-ai-worker`에 각각 저장합니다.

1단계에서 승인한 비공개 GHCR를 유지했습니다. Source/PR/권한/Image Version을 GitHub 안에서 연결하는 편이 Cloud 담당자 한 명의 Registry 운영 범위를 줄인다고 보았습니다. Cloud는 실행 애플리케이션이 아니므로 Runtime Image를 만들지 않습니다.

아래 표는 PR 검증용 Image와 실제 배포 후보 Image의 수명 주기를 구분하고, 각 Image를 Commit과 실제 내용까지 추적하기 위한 식별 정책을 정리한 것입니다.

| 구분 | 선택 | 판단 근거 |
| --- | --- | --- |
| PR Image | Build 후 폐기 | 배포 형식은 검증하되 미병합 Image는 누적하지 않음 |
| `main` Image | 실제 병합 Commit으로 다시 Build/Push | PR 가상 병합 결과와 실제 Artifact 구분 |
| Tag | `sha-{full-commit-sha}` | Source Commit 추적 |
| Digest | GHCR Push 결과 기록 | 실제 Image 내용 고정 |
| `latest`/브랜치 Tag | 사용하지 않음 | 조합 재현과 Rollback에 부적합 |
| 동일 SHA Tag | 덮어쓰기 금지 | 하나의 Commit이 다른 Image를 가리키는 상황 방지 |

EC2가 늘어나 GHCR Pull Token을 여러 실행 자원에 배포해야 하면 GitHub 연동보다 AWS IAM 인증의 이점이 커집니다. 이 시점에는 1단계 변경 조건에 따라 ECR을 다시 검토할 예정입니다.

### 5.2 Cloud Image Version Manifest

통합할 조합은 `KTB4-2nd-Cloud`의 `deploy/image-versions.env`에 기록하기로 했습니다.

```dotenv
FRONTEND_IMAGE=ghcr.io/{owner}/yeodam-frontend:sha-{full-commit-sha}
FRONTEND_DIGEST=sha256:{image-digest}

BACKEND_IMAGE=ghcr.io/{owner}/yeodam-backend:sha-{full-commit-sha}
BACKEND_DIGEST=sha256:{image-digest}

AI_WORKER_IMAGE=ghcr.io/{owner}/yeodam-ai-worker:sha-{full-commit-sha}
AI_WORKER_DIGEST=sha256:{image-digest}
```

세 서비스만 관리하는 V1에서는 Compose가 직접 읽을 수 있는 환경변수 형식으로 충분하다고 판단했습니다. Compose는 `${BACKEND_IMAGE}@${BACKEND_DIGEST}`와 같이 참조합니다.

Cloud CI는 FE/BE/AI Image와 Digest가 모두 존재하는지, 승인한 GHCR 소유자와 Package만 사용하는지 확인합니다. Tag는 전체 Commit SHA여야 하며 `latest`는 허용하지 않습니다.

이어 Tag와 Digest가 같은 Image를 가리키는지, 해당 Image가 `linux/amd64`를 지원하고 Cloud Runner에서 실제로 Pull되는지 확인합니다.

Manifest/Compose/통합 테스트 코드가 함께 고정되는 Cloud Commit을 배포 후보 식별자로 사용하기로 했습니다.

#### Image 조합 선택과 Manifest PR 책임

Image 조합은 Cloud 담당자가 임의로 정하지 않고, 배포하려는 변경의 담당자가 제안하기로 했습니다.

1. 변경 담당자는 각 저장소의 `main` Image Workflow 결과에서 SHA/Digest를 확인하고, 함께 배포해야 할 다른 저장소 Version을 관련 팀과 정합니다.
2. 배포 요청자는 Cloud 저장소의 작업 브랜치에서 `deploy/image-versions.env`를 변경해 PR을 생성합니다. 여러 변경을 함께 배포한다면 하나의 Manifest PR에 묶습니다.
3. Cloud CI가 Image와 조합을 검증하고, `cloud-ci-gate`를 통과한 PR이 병합되면 배포 후보로 확정합니다.

Cloud 담당자는 Manifest PR을 모두 대신 생성하지 않고, Manifest 형식/통합 Workflow/Compose와 Host 설정을 관리합니다. 이를 통해 배포 후보 선택 권한과 Cloud 구성 관리 책임이 한 사람에게 집중되지 않도록 했습니다.

### 5.3 배포 후보와 운영 조합

Cloud `main`에 병합됐더라도 수동 CD를 실행하지 않았거나 배포가 실패했을 수 있습니다. 따라서 최신 Cloud Manifest를 현재 운영 상태로 간주하지 않기로 했습니다.

Cloud PR의 `deploy/image-versions.env`는 통합 테스트 대상을 나타냅니다. 검증을 통과해 `main`에 병합된 Cloud Commit은 배포 후보를 나타냅니다.

실제 운영 조합과 이전 성공 조합은 CD의 성공 여부까지 반영해야 하므로 CI의 Git 이력만으로 판단하지 않습니다. 구체적인 기록 방식은 CD에서 GitHub Deployment와 함께 확정할 예정입니다.

### 5.4 Image 보관과 정리

초기 사용자 피드백으로 재배포가 잦아질 수 있고 AI Image도 크기 때문에, Image 생성량이 적다고 가정하지 않았습니다.

Rollback과 진행 중인 통합 검증에 필요한 Image는 보호하고, 어떤 후보에서도 참조하지 않는 Image만 정리하기로 했습니다. 아래 표의 상태를 삭제 전 보호 기준으로 사용합니다.

| Image 상태 | 보관 정책 |
| --- | --- |
| 현재 운영 조합 | 참조가 해제될 때까지 보호 |
| 최근 배포 성공 조합 2개 | Rollback 후보로 보호 |
| 최신 통합 검증 통과 조합 | 배포 여부 결정 전까지 보호 |
| 열려 있는 Cloud PR의 조합 | 검증 종료 전까지 보호 |
| 그 외 참조되지 않은 Image | 생성 14일 후 삭제 대상 |
| Secret이 포함된 Image | 즉시 사용 중단/삭제/인증정보 교체 |

주 1회 Cloud Registry Workflow가 Manifest와 배포 이력에서 보호 SHA/Digest를 수집하는 방식으로 정했습니다. 처음에는 삭제 대상만 출력하는 Dry Run을 수행하고, CD 배포 이력 연동까지 확인한 뒤 삭제를 활성화할 예정입니다.

GitHub Actions의 `GITHUB_TOKEN`을 이용한 Package 삭제/복원은 현재 공개 미리보기이므로 구현 시 지원 상태를 다시 확인합니다. 지원하지 않으면 장기 PAT를 추가하기보다 수동 정리를 유지할 계획입니다. ([Deleting and restoring a package](https://docs.github.com/en/packages/learn-github-packages/deleting-and-restoring-a-package))

<br>

## 6. Cloud 저장소의 서비스 통합 검증

> **결정:** 저장소 간 통합 테스트 코드/Fixture/임시 실행 구성은 Cloud 저장소에서 관리하기로 했습니다. 각 애플리케이션 Source나 내부 단위 테스트를 복사하지 않고 `main`에서 생성한 Image를 대상으로 검증합니다.

### 6.1 저장소별 테스트 책임

같은 검증을 저장소 PR과 Cloud 통합 Gate에서 반복하지 않도록, 개별 구현의 책임과 실제 서비스 연결의 책임을 다음과 같이 나누었습니다.

| 저장소 | 자체 PR에서 맡는 검증 | Cloud로 넘기는 검증 |
| --- | --- | --- |
| FE | 업로드 분할/Polling/SSR Build | 실제 BE 호출과 결과 표시 |
| BE | 원본 보존/작업 상태/Migration | 실제 AI 작업 입출력 |
| AI | 핵심 Fixture/모델 Load/소량 추론 | 실제 BE 작업 조회와 결과 저장 |
| Cloud | Compose/Nginx/Image/설정 | 전체 조합의 정상 흐름 |

Cloud가 세 Image SHA/Digest와 Compose를 함께 관리하므로 통합 검증 책임도 같은 저장소에 두는 편이 조합을 추적하기 쉽다고 판단했습니다.

### 6.2 최소 통합 시나리오

```mermaid
flowchart TD
    M[Cloud Image Manifest] --> P[FE/BE/AI Image Pull]
    P --> T[임시 MySQL/테스트 저장 환경]
    T --> A[app-compose<br/>Frontend/Backend]
    T --> W[worker-compose<br/>AI Worker]
    A --> E[소량 테스트 사진 업로드]
    E --> J[원본 저장/작업 등록]
    J --> W
    W --> R[결과 저장]
    R --> Q[상태/앨범/지도 조회]
    Q --> V{검증 결과}
    V -->|성공| C[배포 후보]
    V -->|실패| L[Container/Health 로그]
    C --> X[임시 환경 제거]
    L --> X
```

모델 품질이나 최대 처리량을 다시 검사하지 않고, 개인정보를 제거한 소량 사진으로 다음 통과 기준만 확인하기로 했습니다.

| 구간 | 통과 기준 |
| --- | --- |
| 실행 | FE/BE/AI Container와 지원 서비스가 정상 시작 |
| 업로드 | 요청 성공/작업 식별자 반환/입력 사진 누락·중복 없음 |
| 작업 | Backend 등록 작업을 Worker가 처리하고 상태 완료 |
| 결과 | 필수 식별자/시간/좌표 형식과 앨범/지도 결과 존재 |
| 종료 | 비정상 Container 종료 없음/임시 자원 제거 성공 |

### 6.3 테스트 코드와 임시 환경

```text
KTB4-2nd-Cloud
├─ app-compose.yml
├─ worker-compose.yml
├─ deploy/
│  └─ image-versions.env
└─ tests/
   └─ integration/
      ├─ fixtures/
      ├─ scripts/
      └─ assertions/
```

운영 MySQL/S3에 CI 권한을 주지 않기 위해 임시 MySQL과 호환 가능한 테스트 저장 환경을 사용하기로 했습니다. 구체적인 저장소 대체 제품은 Backend/AI의 설정 주입 방식이 확인된 뒤 결정할 예정입니다.

FE 업로드까지 포함할 브라우저 테스트 또는 HTTP Test Runner도 실제 화면/API가 확정된 뒤 선택합니다. 필요한 것은 하나의 통합 Test Harness이며 Java/Python/Frontend 애플리케이션 Source를 Cloud에 함께 관리하지 않습니다.

통합 실행 구성과 테스트 코드는 Cloud 담당자가 관리하되, API/작업 Schema의 기대값은 관련 FE/BE/AI 담당자와 함께 확인하기로 했습니다. 비호환이 반복되면 Cloud 테스트만 늘리기보다 제공자 저장소의 계약 테스트를 강화할 예정입니다.

<br>

## 7. Runner와 CI 도구 선택

> **결정:** V1 CI는 GitHub Actions와 관리형 임시 Linux x86 Runner로 실행하기로 했습니다. Runner의 정확한 Label/CPU/메모리/Disk는 실제 Image를 측정한 뒤 확정합니다.

### 7.1 저장소별 Runner 요구사항

각 Gate에서 실행할 Build/지원 서비스/Image 수를 기준으로 시작 Runner 요구사항을 정리했습니다. 운영 자원 접근이나 GPU처럼 현재 검증에 필요하지 않은 조건은 포함하지 않았습니다.

| 작업 | 시작 요구사항 | 제외한 접근 |
| --- | --- | --- |
| FE PR/Image | Linux x86/Docker/Node 의존성 Cache | 운영 AWS/GPU 불필요 |
| BE PR/Image | Linux x86/Docker/임시 MySQL/Java 의존성 Cache | 운영 MySQL/S3 미사용 |
| AI PR/Image | Linux x86/Docker/CPU/8GiB급 시작/모델 Cache | GPU/운영 AWS 미사용 |
| Cloud 구성 검증 | 기본 Linux x86/Docker/Compose | 운영 EC2 접근 없음 |
| Cloud 통합 검증 | Linux x86/Docker/Compose/16GiB급 시작/동시 실행 1개 | GPU/운영 AWS 미사용 |

AI 8GiB급은 약 2.53GB 모델과 Runtime/중간 처리 공간을 반영한 시작 요구사항입니다. Cloud 16GiB급은 FE/BE/AI/MySQL/테스트 저장 환경을 한 Runner에서 실행하기 위한 시작점이며 측정값은 아닙니다.

### 7.2 관리형 Runner를 선택한 이유

Self-hosted Runner를 선택하면 Cloud 담당자 한 명이 Runner 서버/Agent/OS/Docker/보안 패치/디스크를 함께 관리해야 합니다. 현재 CI에는 GPU/VPC 내부 서비스/특수 장비가 필요하지 않아 이 운영 범위를 추가할 실익이 작다고 보았습니다.

기존 EC2를 재사용하는 방안도 제외했습니다. App EC2에서는 CI Build가 사용자 업로드와 Host MySQL의 자원을 경쟁하고, Worker EC2에서는 실제 AI 작업과 CI가 CPU/메모리를 경쟁합니다. 두 서버의 S3/Parameter Store IAM 권한이 CI 코드에 노출되는 범위도 커집니다.

따라서 V1은 PR마다 격리된 관리형 임시 Runner를 사용하기로 했습니다. 관리형 Runner의 실행 방식은 GitHub 공식 문서에서 다시 확인했습니다. ([Choosing the runner for a job](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job))

### 7.3 GitHub Actions를 선택한 이유

CI 구조를 먼저 정한 뒤, GitHub PR/Branch Protection/GHCR/관리형 Runner/조건부 Workflow와의 연결을 기준으로 도구를 비교했습니다.

| 후보 | 여담 V1에서 얻는 것 | 현재 제외한 이유 |
| --- | --- | --- |
| GitHub Actions | 기존 Source/PR/권한/GHCR와 직접 연결/관리형 Runner | 선택 |
| Jenkins | 세부 실행 환경 통제 | Controller/Agent/Plugin/보안/Backup 운영 필요 |
| CircleCI | 외부 관리형 Runner 대안 | 별도 계정/Webhook/권한/설정에 비해 현재 고유 이점 없음 |

Jenkins는 현재 제외한 Self-hosted 운영 부담을 다시 가져온다고 보았습니다. ([Jenkins agents](https://www.jenkins.io/doc/book/using/using-agents/), [Controller isolation](https://www.jenkins.io/doc/book/security/controller-isolation/))

CircleCI는 관리형 대안이지만 GitHub 안에서 이미 해결되는 흐름에 별도 시스템을 추가할 만큼의 성능/비용 이점이 현재 확인되지 않았습니다.

실제 AI/Cloud CI에서 시간이나 메모리가 부족하면 Fixture/Cache/조건부 Job과 지원 서비스 구성을 먼저 조정한 뒤 상위 관리형 Runner를 검토할 예정입니다. 관리형 환경에서 모델 Cache가 불가능하거나 GPU/VPC 내부 서비스가 필요해질 때 Self-hosted Runner를 다시 비교합니다. 측정한 비용이 커질 경우에는 CircleCI까지 후보에 포함할 예정입니다.

<br>

## 8. CI 실패와 결과 관리

> **결정:** CI 실패는 새 변경이나 Image 조합의 진행만 차단하고 현재 운영 조합은 변경하지 않기로 했습니다. V1 알림은 GitHub PR/Actions 안에서 처리합니다.

### 8.1 실패 위치와 처리 책임

실패한 후보만 중단하고 운영 중인 조합을 유지하기 위해, 실패 위치별 중단 범위와 먼저 확인할 담당자를 다음과 같이 정했습니다.

| 실패 위치 | 처리 | 우선 확인 담당 | 운영 영향 |
| --- | --- | --- | --- |
| FE/BE/AI PR Gate | 병합 차단/코드 수정 | PR 작성자 | 없음 |
| `main` Image Build/Push | 해당 Commit 후보 미생성 | 해당 저장소 담당자 | 기존 Image 유지 |
| Cloud Compose/Nginx/권한 | Cloud PR 병합 차단 | Cloud 담당자 | 없음 |
| FE↔BE 통합 | 해당 조합 후보 중단 | FE/BE 담당자 | 기존 운영 조합 유지 |
| BE↔AI 통합 | 해당 조합 후보 중단 | BE/AI 담당자 | 기존 운영 조합 유지 |
| Registry 정리 | 삭제 중단/보호 목록 확인 | Cloud 담당자 | 보호 Image 유지 우선 |

코드/Fixture/Migration/조합 실패는 재실행만으로 우회하지 않기로 했습니다. Runner 장애/GHCR 일시 오류/외부 다운로드 실패처럼 코드와 무관한 경우에만 동일 Commit으로 수동 재실행합니다. 전체 Workflow에 일괄 자동 Retry는 적용하지 않습니다.

### 8.2 필수 Check와 결과 식별

세부 Job을 Branch Protection에 각각 등록하지 않고 저장소별 최종 Gate 하나로 모으기로 했습니다. 조건부 Job이 생략돼도 최종 Gate는 항상 실행합니다.

필수 Check 이름은 FE `frontend-ci-gate`, BE `backend-ci-gate`, AI `ai-ci-gate`, Cloud `cloud-ci-gate`로 정했습니다.

모든 Summary에는 Commit/실패 단계/Build 결과/실행시간을 남깁니다. BE는 Test/Migration 결과, AI는 Fixture/Smoke 실행 여부, Cloud는 세 Image SHA/Digest와 Health 결과를 추가로 기록합니다.

### 8.3 알림과 로그 보관

CI 실패는 운영 장애와 긴급도가 다르다고 보아 Slack/Discord/PagerDuty와 성공 알림을 추가하지 않기로 했습니다. PR 실패는 작성자가, `main` Image 실패는 해당 저장소 담당자가, Cloud 구성/통합 실패는 Cloud 담당자가 GitHub에서 확인합니다.

최근 피드백 주기의 실패를 다시 확인할 수 있도록 Workflow 로그와 테스트 Report Artifact는 14일 보관하기로 했습니다. 검증된 조합은 Cloud Git 이력에 남기고 Docker Image에는 5장의 GHCR 정책을 적용합니다.

로그에는 Token/인증 Header/운영 환경 변수/사용자 사진/실제 EXIF·GPS/DB 비밀번호를 출력하지 않습니다.

<br>

## 9. Workflow 권한과 Secret 관리

> **결정:** PR/통합 CI에는 운영 AWS 권한을 주지 않고, Source 읽기/Image Push·Pull/Image 삭제 권한을 Workflow 책임에 따라 분리하기로 했습니다.

### 9.1 Workflow별 최소 권한

모든 Workflow는 `contents: read`로 시작하고 필요한 Job에만 Package 권한을 추가합니다.

| Workflow | Source | GHCR | AWS/운영 Secret |
| --- | --- | --- | --- |
| FE/BE/AI PR | 읽기 | 없음 | 없음 |
| FE/BE/AI `main` Image | 읽기 | 자신의 Package 쓰기 | 없음 |
| Cloud 구성/통합 | 읽기 | 세 Package 읽기 | 없음 |
| Registry 정리 | 읽기 | 세 Package 조회/삭제 | 없음 |

Image Workflow에만 자신의 Package 쓰기 권한을 추가합니다. Cloud 저장소에는 FE/BE/AI Package의 `Manage Actions access`에서 읽기 권한을 부여하고, Registry 정리 Workflow에만 별도 관리 권한을 두기로 했습니다. 장기 PAT보다 실행 단위 `GITHUB_TOKEN`을 우선합니다. ([GitHub Package access control](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility))

### 9.2 테스트 환경과 운영 Secret의 경계

PR/통합 CI는 임시 MySQL/테스트 저장 환경과 개인정보를 제거한 고정 Fixture만 사용합니다. 운영 DB/OAuth/Parameter Store 값/AWS Access Key/EC2 SSH Key/EC2용 GHCR Pull PAT는 Runner에 제공하지 않기로 했습니다.

향후 비공개 AI 모델을 사용하게 되면 AI Workflow 전용 읽기 Token만 별도로 검토합니다. 해당 Token도 Docker Build Argument나 Image Layer에는 남기지 않습니다.

실제 AWS 인증은 CI에서 제외했습니다. CD에서는 장기 AWS Access Key보다 GitHub Actions OIDC와 배포 전용 IAM Role이 적합하다고 보았으며, 세부 권한은 다음 단계에서 설계할 예정입니다. ([Configuring OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws))

### 9.3 Workflow 코드와 로그 보호

외부 Action은 검토한 전체 Commit SHA로 고정하고 Version 갱신은 별도 PR로 반영하기로 했습니다. 이는 외부 Action에 실행 권한을 주면서 참조 코드가 임의로 바뀌는 범위를 줄이기 위한 판단입니다. ([GitHub Actions 보안 권고](https://docs.github.com/en/code-security/tutorials/secure-your-organization/protect-against-threats))

`.env`와 인증 파일은 Commit하지 않습니다. 환경 변수 전체 값/인증 Header/사용자 메타데이터도 로그에 출력하지 않도록 했습니다. 실제 Secret이 Commit되면 병합 여부와 관계없이 즉시 폐기하고 교체합니다.
