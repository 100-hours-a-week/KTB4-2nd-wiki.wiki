> 선행 설계: [V1 초기 배포 아키텍처](./v1-initial-deployment-architecture.md) <br>
> 선행 설계: [V1 CI 파이프라인 설계](./v1-ci-pipeline-design.md)

## 1. CD 도입 배경과 적용 범위

### 1.1 두 EC2에 같은 배포 절차가 필요한 이유

여담은 초기 사용자 피드백을 짧은 주기로 반영할 예정이며, Frontend와 Backend는 App EC2, AI Worker는 Worker EC2에서 실행됩니다. Cloud 담당자가 서버마다 직접 명령을 실행하면 검증된 조합과 다른 Image를 선택하거나 App과 Worker의 적용 순서를 빠뜨릴 수 있습니다.

사진 업로드는 평균 약 8분, 최대 약 20분 동안 이어집니다. 따라서 Container 교체만 자동화하기보다 신규 업로드 차단, 진행 중인 요청 확인, 실행 상태 검증과 실패 복구를 하나의 배포 절차로 묶어야 한다고 보았습니다.

> **CD 목표:** 선택한 Cloud Commit의 FE/BE/AI 조합을 두 EC2에 같은 절차로 반영하고, 실패하면 마지막 성공 조합으로 복구

### 1.2 Continuous Delivery

Cloud 통합 CI를 통과한 후보를 즉시 배포하면 진행 중인 사진 업로드와 겹칠 수 있습니다. 반대로 전체 배포를 Cloud 담당자의 수작업으로 남기면 초기 피드백 반영이 느려집니다.

두 위험을 함께 줄이기 위해 운영 배포 시점만 사람이 선택하고, 이후 준비, 교체, 검증과 복구는 Workflow가 수행하도록 했습니다. Cloud `main` 병합과 Image 생성은 운영 배포를 자동으로 시작하지 않습니다.

```text
Cloud 통합 CI 통과 → 배포 후보 확정 → 배포 시점 선택
                      → CD 수동 실행 → 준비 → 교체 → 검증 또는 복구
```

### 1.3 V1 CD 적용 범위

V1의 팀 규모와 비용에서는 상시 Staging 서버를 추가할 실익이 작다고 판단했습니다. 서비스 간 호환성은 Cloud CI의 임시 통합 환경에서 확인하고, CD는 검증된 후보를 운영 EC2에 반영하는 과정에 집중하기로 했습니다.

| 포함 | 제외 |
| --- | --- |
| FE/BE/AI Worker Image 배포 | EC2, VPC, EBS, S3 자원 생성 |
| Cloud Commit의 Compose와 Nginx 설정 반영 | 상시 Staging 환경 운영 |
| 업로드 Drain과 Worker의 현재 작업 종료 | AI 모델 품질과 처리 성능 평가 |
| 운영 기동 확인과 이전 조합 복구 | 전체 사용자 시나리오 재실행 |

MySQL Schema Migration은 CD에 포함하되 MySQL Engine, Host 설정과 EBS 변경은 별도 유지보수 작업으로 분리하기로 했습니다.

<br>

## 2. CI 배포 후보가 운영에 반영되는 전체 흐름

### 2.1 배포 후보와 운영 조합

Cloud `main`에는 검증된 후보가 계속 추가되지만 모든 후보가 운영에 배포되는 것은 아닙니다. 배포 후보와 실제 운영 상태가 섞이지 않도록 다음 네 상태를 구분하기로 했습니다.

| 상태 | 기준 |
| --- | --- |
| 배포 후보 | Cloud CI를 통과한 Commit |
| 배포 진행 중 | 운영 EC2에 적용하고 기본 상태를 확인하는 Commit |
| 운영 조합 | 기본 검증 후 업로드를 다시 받는 Commit |
| 이전 성공 조합 | 신규 배포 실패 시 복구할 Commit |

Cloud `main`의 최신 Commit이 아니라 마지막으로 CD에 성공한 Commit을 운영 조합으로 보기로 했습니다.

새 Container 실행 후 Image Digest, App Health, Nginx 경로와 Worker Runtime Check가 모두 성공해야 운영 조합 기록을 변경하고 신규 업로드를 재개합니다. 검증이 실패하면 이전 운영 Commit을 유지하고 해당 조합으로 복구합니다.

### 2.2 전체 CI/CD 파이프라인

```mermaid
flowchart TD
    A[FE/BE/AI PR] --> B[저장소별 CI Gate]
    B --> C[main 병합과 SHA/Digest Image 생성]
    C --> D[Cloud Image Manifest PR]
    D --> E[구성, Image, 통합 검증]
    E --> F[Cloud main 배포 후보]

    F -. 수동 배포 요청 .-> G[후보 확인]
    G --> H[운영 배포 승인]
    H --> I[설정과 App Image 사전 준비]
    I --> J[업로드와 Worker Drain]
    J --> K[Worker Image 준비]
    K --> L[App 배포와 기본 검증]
    L --> M[Worker 배포와 기본 검증]
    M -->|성공| N[운영 조합 기록 변경]
    M -->|실패| O[이전 성공 조합 복구]
    N --> P[신규 업로드 재개]
    O --> Q[복구 확인 후 신규 업로드 재개]
```

저장소별 코드 검증과 서비스 통합 시나리오는 CI에서 끝내고, CD에서는 같은 테스트를 반복하지 않기로 했습니다. 운영에서는 선택한 Image가 실제 설정으로 기동되는지만 확인합니다.

<br>

## 3. 배포 후보 선택, 실행과 승인

### 3.1 Cloud Commit을 배포 단위로 선택

FE/BE/AI의 변경 시점이 다르기 때문에 배포 단계에서 세 Image의 SHA와 Digest를 다시 입력하면 CI에서 검증한 조합과 달라질 수 있습니다. 이를 막기 위해 Image 매니페스트, Compose, Nginx와 배포 스크립트가 함께 고정된 Cloud Commit을 배포 단위로 선택하기로 했습니다.

배포 요청자는 GitHub Actions에서 Cloud `main`의 Commit SHA와 배포 사유만 입력합니다. Workflow는 다음 세 항목만 확인합니다.

1. 선택한 Commit이 보호된 `main`에 포함되어 있는지
2. 해당 Commit의 `cloud-ci-gate`가 성공했는지
3. 다른 운영 배포가 진행 중이지 않은지

Image 존재 여부와 Digest는 CI에서 다시 검사하지 않습니다. 실제 `docker compose pull`이 실패하면 운영 Container를 변경하기 전에 배포를 종료합니다. Cloud Commit이 후보 식별자이므로 별도 Git Tag는 만들지 않습니다.

### 3.2 배포 요청과 운영 배포 승인

Cloud 담당자만 배포를 요청할 수 있게 하면 담당자 부재가 배포 지연으로 이어집니다. 반대로 Cloud 저장소 쓰기 권한만으로 운영 EC2까지 변경하게 두기는 어렵습니다.

| 단계 | 담당과 역할 |
| --- | --- |
| 배포 요청 | 쓰기 권한이 있는 팀원이 `workflow_dispatch`로 후보와 시점 선택 |
| 운영 승인 | `production` 승인자 한 명이 실제 EC2 변경 허용 |
| 배포 실행 | 승인된 Job이 AWS 권한을 받아 Workflow 수행 |

배포 권한이 Cloud 담당자 한 명에게 집중되지 않도록 `production` 승인자는 Cloud 담당자와 대체 담당자 한 명으로 구성하기로 했습니다. 자기 승인은 허용하여 승인자가 직접 요청한 배포는 기다리지 않고, 다른 팀원이 요청하면 두 승인자 중 한 명이 확인합니다.

배포 Workflow와 `production` Environment의 Deployment Branch는 보호된 `main`으로 제한합니다. 작업 Branch의 Workflow는 운영 권한을 얻지 못합니다. ([수동 Workflow 실행](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow), [Deployment Environment](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments))

### 3.3 중복 배포 차단

운영 배포가 서로 겹치지 않도록 하나의 Concurrency Group을 적용하고 `cancel-in-progress`는 사용하지 않기로 했습니다. 진행 중인 배포가 있으면 다음 요청은 대기합니다.

새 요청으로 기존 배포를 취소하면 Container 교체나 복구가 중간 상태로 남을 수 있기 때문입니다. 현재 배포의 성공 또는 복구가 끝난 뒤 다음 후보를 적용합니다. ([GitHub Actions 배포 제어](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments))

<br>

## 4. 단일 App EC2의 배포 전략

### 4.1 장시간 업로드와 단일 App EC2의 제약

App EC2에는 Frontend와 Backend Container, Host Nginx와 MySQL이 함께 배치됩니다. 시작 사양은 2 vCPU와 4GiB이며 예상 메모리 사용량은 약 2.2에서 3.3GiB입니다. 신구 애플리케이션을 동시에 실행할 여유가 크지 않습니다.

사진 업로드가 최대 약 20분 동안 이어지므로 Container를 바로 교체하면 사용자가 사진을 다시 보내야 할 수 있습니다. Worker는 사용자 요청과 분리되어 있지만 처리 중인 작업을 종료한 뒤 교체해야 작업 재수행을 줄일 수 있습니다.

### 4.2 업로드 Drain 후 Recreate 선택

| 전략 | V1 판단 |
| --- | --- |
| 단순 Recreate | 진행 중인 업로드 중단 가능 |
| Rolling Update | 단일 App EC2에는 전환할 대체 App이 없음 |
| Blue-Green | 신구 FE/BE를 함께 실행할 메모리 또는 별도 EC2 필요 |
| Nginx Traffic Switching | 신구 App을 함께 준비해야 하므로 같은 자원 문제 발생 |
| Drain 후 Recreate | 추가 서버 없이 기존 업로드를 마친 뒤 교체 가능 |

V1에서는 신규 업로드 세션을 먼저 막고 기존 업로드와 Worker의 현재 작업이 끝난 뒤 Recreate하기로 했습니다. Nginx와 MySQL은 유지하고 FE/BE/AI Container만 교체합니다.

### 4.3 신규 업로드 제한 시간과 App 중단 목표

사용자가 실제로 서비스를 이용하지 못하는 시간을 명확히 보기 위해 신규 업로드 제한과 전체 App 중단을 구분했습니다.

- 신규 업로드 제한: 기존 업로드가 끝날 때까지 최대 20분
- Worker Drain: 현재 작업 종료까지 최대 7분, 업로드 대기와 동시에 진행
- 전체 App 중단: FE/BE 교체와 기본 검증을 포함해 5분 이내 목표

업로드 대기 중에는 기존 업로드와 조회를 계속 처리합니다. 화면과 API가 중단되는 구간은 FE/BE Container를 교체하는 시간입니다.

<br>

## 5. App EC2와 Worker EC2의 배포 순서

### 5.1 중단 전 설정과 Image 준비

App과 Worker Root Volume은 각각 30GiB이며, 가장 큰 구성요소인 AI 모델은 약 2.53GB입니다. 각 EC2에는 현재 운영 조합과 신규 후보 두 버전만 유지하므로 V1 Image를 사전 Pull하기에 충분한 범위로 보았습니다.

배포는 업로드 차단 전에 다음 항목을 확인합니다.

1. 선택한 Cloud Release 설정 준비
2. App Image 사전 Pull
3. Worker가 정지 상태라면 잠시 시작한 뒤 Worker Image Pull
4. 현재 운영 Commit과 Worker 전원 상태 기록

배포가 성공하면 신규 후보를 현재 조합으로, 기존 현재 조합을 Rollback 조합으로 유지하고 그보다 오래된 로컬 Image는 정리합니다. Pull이 실패하더라도 업로드 차단 전에 종료되므로 운영 중인 서비스에는 영향을 주지 않습니다.

### 5.2 기존 업로드와 Worker 작업 마무리

새로운 업로드 세션 생성만 차단하고 이미 시작한 세션의 후속 사진 전송은 허용합니다. Backend가 제공하는 활성 업로드 세션 수가 0이 될 때까지 기다립니다.

Worker는 종료 신호를 받은 뒤 새 작업을 가져오지 않고 현재 작업만 마칩니다. 두 대기는 동시에 진행합니다.

| 확인 대상 | 교체 조건 |
| --- | --- |
| 진행 중인 업로드 세션 | 0건 |
| Worker가 처리 중인 작업 | 0건 |
| MySQL의 대기 작업 | 남아 있어도 됨 |

기존 업로드가 등록한 작업은 MySQL에 `PENDING`으로 남고 새 Worker가 이어서 처리합니다. 20분 안에 업로드가 끝나지 않으면 Container를 교체하지 않고 차단을 해제합니다.

### 5.3 DB Schema와 App Container 반영

Schema 변경이 있으면 App Container 교체 전에 Backend Image가 제공하는 표준 Migration 명령을 실행합니다. Rollback 시 이전 Backend도 같은 Schema를 사용할 수 있도록 일반 CD에는 하위 호환 변경만 포함합니다.

- **일반 CD에 포함:** 기존 Column을 유지하는 Column 추가, DB 비밀번호와 연결 값의 Parameter Store 반영
- **별도 유지보수로 분리:** Column 삭제/이름 변경/타입 축소, MySQL Engine Version/`mysqld.cnf`/EBS 변경

DB Schema는 Image처럼 자동으로 이전 상태로 돌아가지 않으므로 기존 Backend의 실행을 막는 변경은 신규 Image와 동시에 적용하지 않습니다.

```text
Migration 성공 → 기존 FE/BE 중지 → 신규 Backend 시작
               → Backend Health 확인 → Frontend 시작
```

### 5.4 Nginx 설정 반영

Nginx는 Host에서 계속 실행하며 선택한 Cloud Commit에서 설정이 변경된 경우에만 반영합니다. `nginx -t`를 통과한 뒤 Reload하고, 경로 확인이 실패하면 이전 설정으로 복구합니다. 업로드 차단 규칙은 공통 Nginx 설정으로 유지합니다.

### 5.5 Worker Image 반영과 대기 작업 재개

App 상태가 정상이면 Worker Image를 교체하고 Runtime Check를 실행합니다. 검증 후에는 배포 전 Worker EC2의 전원 상태를 복원합니다. 실행 중이었다면 새 Worker로 작업을 재개하고, 꺼져 있었다면 다시 종료합니다.

새 Worker는 이전 Backend가 등록한 `PENDING` 작업도 읽을 수 있어야 합니다. BE와 AI의 작업 Schema는 이전 형식과 하위 호환되게 변경하거나 Schema Version을 관리합니다. 이를 지킬 수 없는 변경에만 대기 작업을 모두 처리한 뒤 배포합니다.

### 5.6 저장소별 배포 인터페이스

실제 Endpoint 이름과 명령은 각 저장소 구현이 확인된 뒤 확정합니다.

| 담당 | 제공 항목 |
| --- | --- |
| FE | 가벼운 Health Endpoint |
| BE | Health Endpoint, 활성 업로드 세션 수, Migration 명령 |
| AI | 현재 작업 완료 후 종료, Runtime Check 명령 |
| Cloud | 업로드 차단, 배포 스크립트, Compose와 Nginx 설정 |

<br>

## 6. 배포 성공 조건과 Rollback

### 6.1 운영 환경의 기본 검증

운영에서 사진 업로드부터 AI 결과 생성까지 다시 실행하면 중단 시간이 길어지고 테스트 데이터가 남습니다. 이 검증은 CI에서 이미 수행했으므로 CD에서는 실행 Image와 운영 연결만 확인하기로 했습니다.

> **성공 조건:** Image Digest, App Health, Nginx 경로와 Worker Runtime Check가 모두 정상

| 대상 | 확인 내용 |
| --- | --- |
| Image | 실행 중인 FE/BE/AI Digest가 매니페스트와 일치 |
| Frontend | Container Health와 기본 HTTP 응답 |
| Backend | Container Health와 MySQL 연결 |
| Nginx | Frontend와 Backend Health 경로 응답 |
| Worker | 모델 파일과 설정 로드, MySQL과 S3 접근, 진입점 실행 |

GitHub Actions가 SSM으로 각 EC2에 점검 명령을 보내고 종료 코드를 받습니다. App은 Compose Health Check를 최대 2분, Worker Runtime Check는 최대 1분 수행합니다. 전체 기본 검증은 3분 이내를 목표로 합니다.

Worker Runtime Check에는 모델 추론과 실제 작업 처리를 넣지 않습니다.

### 6.2 마지막 성공 조합으로 복구

FE/BE/AI는 하나의 조합으로 통합 검증했으므로 Worker만 실패해도 세 Image를 마지막 성공 조합으로 되돌리기로 했습니다.

```text
1. 신규 업로드 차단 유지
2. Parameter Store의 currentCloudCommit 확인
3. 해당 Release의 FE/BE/AI Digest와 설정 선택
4. 이전 Backend와 Frontend 실행
5. 변경된 경우 이전 Nginx 설정 복원과 Reload
6. 이전 Worker Image 적용
7. App Health, Nginx 경로와 Worker Runtime Check
8. 복구 성공 시 신규 업로드 재개
```

이전 Image가 EC2에 남아 있으면 그대로 사용하고, 없으면 동일한 Digest를 GHCR에서 다시 받습니다. 운영 조합 기록은 신규 배포가 성공하기 전까지 바꾸지 않으므로 Rollback 후에도 이전 Commit을 유지합니다.

Image 준비나 Drain처럼 Container 교체 전 실패한 경우에는 Rollback하지 않습니다. 업로드를 차단했다면 차단만 해제합니다. 이전 조합의 기본 검증도 실패하면 업로드 차단을 유지하고 담당자에게 알립니다.

### 6.3 DB Migration 실패 처리

자동 Rollback은 Image와 Nginx 설정을 대상으로 하며 운영 DB를 Backup 시점으로 복원하지 않습니다. 하위 호환 Migration이 성공한 뒤 App 검증이 실패하면 이전 Backend를 그대로 실행할 수 있습니다.

Migration 자체가 실패하거나 DB 상태를 확인할 수 없으면 App 교체와 업로드 재개를 중단합니다. BE와 Cloud 담당자가 Schema를 확인한 뒤 기존 App을 유지할지 복구할지 결정합니다.

<br>

## 7. AWS 접근과 배포 Secret 관리

### 7.1 GitHub Actions의 AWS 인증

GitHub-hosted Runner에 운영 DB 비밀번호와 장기 AWS Access Key를 전달하지 않습니다. `production` 승인을 통과한 Job만 GitHub OIDC로 배포 전용 IAM Role을 일시적으로 사용합니다.

Role의 Trust Policy는 `KTB4-2nd-Cloud` 저장소와 `production` Environment로 제한합니다. ([GitHub Actions의 AWS OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws), [AWS OIDC Role 제한](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html))

### 7.2 배포 Role과 EC2 Role

1단계에서 정한 Systems Manager 운영 경로를 유지하고 CD에서도 SSH를 추가하지 않기로 했습니다.

| 주체 | 허용 범위 |
| --- | --- |
| GitHub 배포 Role | EC2 상태 조회, Worker 시작과 종료, SSM 명령과 결과, 배포 상태 갱신 |
| App EC2 Role | App Parameter와 필요한 S3 경로 |
| Worker EC2 Role | Worker Parameter와 처리 대상 및 결과 S3 경로 |

배포 Role은 여담 운영 Tag가 지정된 App과 Worker, 승인한 SSM 문서만 대상으로 사용합니다. 애플리케이션 Secret은 읽지 않습니다. ([SSM Run Command 권한 설정](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command-setting-up.html))

### 7.3 EC2의 Secret 조회

각 EC2는 Instance Role로 Parameter Store에서 필요한 값을 직접 읽습니다. DB 비밀번호, OAuth Secret과 GHCR PAT는 `SecureString`, 일반 설정은 `String`으로 유지합니다. ([AWS Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html))

- 임시 환경 파일은 `/run` 아래에 생성하고 권한을 `600`으로 제한
- Workflow와 SSM 출력에 Secret 기록 금지
- GHCR PAT는 `docker login --password-stdin`으로 전달
- Image Pull 후 임시 Docker 인증 설정 제거
- Git과 Compose 파일에 실제 Secret 저장 금지

GHCR PAT에는 비공개 Image Pull을 위한 `read:packages`만 부여하고 GitHub Runner에는 전달하지 않습니다.

### 7.4 Cloud Release 전달

현재 Cloud 저장소는 공개 상태이므로 EC2가 별도 Git 인증정보 없이 검증된 Commit을 받을 수 있습니다. 다음 경로에 Commit별 Release를 두고 Compose, Nginx와 배포 스크립트를 실행합니다.

```text
/opt/yeodam/releases/{cloud-commit-sha}
```

Secret은 Release에 포함하지 않고 실행 시 Parameter Store에서 주입합니다. 이전 성공 Release도 남겨 동일한 설정과 Image 조합으로 복구합니다.

<br>

## 8. 운영 배포 기록과 알림

### 8.1 운영 조합과 배포 이력 기록

Cloud `main`의 최신 Commit과 실제 운영 조합은 다를 수 있으므로 Parameter Store에 현재와 이전 성공 Commit을 기록합니다. 각 EC2에도 두 Commit의 Release를 남겨 Rollback에 사용합니다.

App과 Worker의 기본 검증이 모두 성공한 뒤 운영 조합을 갱신합니다. GitHub에는 대상 Commit, FE/BE/AI Digest, 실행자와 배포 결과를 남기며 Secret과 사용자 데이터는 기록하지 않습니다.

### 8.2 실패 알림과 배포 직후 확인

수동 배포를 시작한 실행자는 성공 또는 복구 완료까지 Workflow를 확인합니다.

| 결과 | 조치 |
| --- | --- |
| 배포 성공 | 새 운영 조합 기록 |
| 교체 전 실패 | 기존 운영 유지, 실행자에게 GitHub 알림 |
| 배포 실패와 Rollback 성공 | 실패 단계와 복구 조합을 실행자와 승인자에게 표시 |
| Rollback 실패 | 업로드 차단 유지, Cloud와 관련 서비스 담당자에게 즉시 공유 |

운영 재개 뒤에는 Container 비정상 재시작, Nginx와 Backend 오류, AI 작업 실패를 확인합니다. 운영 확정을 기다리는 추가 Gate는 아니며 문제가 확인되면 이전 성공 조합을 대상으로 Rollback Workflow를 실행합니다.

V1에는 별도 당직 체계를 추가하지 않습니다. GitHub 알림을 놓치는 상황이 반복되면 팀 공용 메신저 Webhook을 연결합니다.

<br>

## 9. 현재 CD 구조의 한계

### 9.1 업로드가 계속되면 배포를 시작할 수 없음

V1은 신규 세션을 막은 뒤 기존 업로드가 끝나기를 기다립니다. 사용자가 늘어 항상 업로드가 진행되면 20분 안에 Drain되지 않아 배포가 반복해서 취소될 수 있습니다.

이 상황에서는 신구 App을 함께 실행하고 기존 세션은 이전 버전, 신규 세션은 새 버전으로 보내는 Rolling 또는 Blue-Green 구조가 필요합니다.

### 9.2 단일 App 교체 중 화면과 API 중단

FE/BE를 교체하는 동안 화면과 API가 잠시 중단됩니다. 교체와 기본 검증이 5분을 반복해서 넘으면 배포 시간 선택만으로 사용자 영향을 제한하기 어렵습니다.

### 9.3 DB Schema는 Image처럼 되돌릴 수 없음

현재 Rollback은 Image와 설정을 이전 조합으로 복구하지만 운영 DB를 자동 복원하지 않습니다. 하위 호환 변경만으로 기능을 출시하기 어려워지면 Migration 실행과 검증을 애플리케이션 배포에서 분리하고 Staging 환경을 추가해야 합니다.
