## 1. CD가 필요한 이유와 적용 범위

### 1.1 반복 가능한 운영 배포가 필요한 이유

여담은 초기 사용자 피드백을 짧은 주기로 반영할 예정이며, Frontend/Backend와 AI Worker가 서로 다른 EC2에서 실행됩니다. 배포할 때마다 Cloud 담당자가 각 서버에 접속해 명령을 직접 실행하면, 검증된 이미지와 다른 버전을 선택하거나 App과 Worker의 배포·검증 순서를 빠뜨릴 수 있습니다.

사진 업로드가 평균 약 8분, 최대 약 20분 동안 이어진다는 점도 고려했습니다. 단순히 Container를 교체하는 것이 아니라 신규 업로드 차단, 진행 중인 업로드 확인, 상태 검증과 실패 복구가 하나의 절차로 반복되어야 합니다.

따라서 여담의 CD는 명령어 입력을 줄이는 것보다 **누가 실행하더라도 CI에서 검증한 동일한 후보를 동일한 절차로 배포하고 복구할 수 있게 만드는 것**을 목표로 합니다.

### 1.2 배포 시점을 선택하는 Continuous Delivery

Cloud 통합 CI를 통과한 변경을 즉시 운영에 배포하면 진행 중인 사진 업로드와 겹칠 수 있습니다. 반면 초기 운영에서는 사용자 피드백을 빠르게 반영해야 하므로, 배포 전체를 Cloud 담당자의 수작업으로 남기는 것도 적절하지 않다고 판단했습니다.

이에 운영 배포 시점만 사람이 선택하고, 실행 이후의 절차는 자동화하는 Continuous Delivery 방식을 사용하기로 했습니다.

```text
Cloud 통합 CI 통과 → 배포 후보 확정 → 배포 시점 선택
                      → CD 수동 실행 → 배포·검증·실패 복구 자동화
```

수동 실행은 EC2에 접속해 배포 명령을 하나씩 입력한다는 의미가 아닙니다. 배포할 Cloud 커밋과 시작 시점을 선택하는 지점만 수동으로 두며, Cloud `main` 병합이나 Image 생성만으로 운영 배포를 시작하지 않습니다.

### 1.3 V1 CD 적용 범위

V1에는 상시 실행되는 별도 Staging 서버를 추가하지 않습니다. 서비스 간 호환성은 Cloud CI의 임시 통합 환경에서 먼저 검증하므로, CD는 검증된 후보를 App EC2와 Worker EC2에 일관되게 반영하는 과정에 집중합니다.

| CD에 포함하는 범위 | 이번 단계에서 제외하는 범위 |
| --- | --- |
| Frontend/Backend/AI Worker Image 배포 | EC2/VPC/EBS/S3 등 인프라 자원 생성 |
| Cloud 커밋에 고정된 Compose·배포 설정 반영 | 별도 상시 Staging 환경 운영 |
| 신규 업로드 차단과 진행 중 업로드 확인 | AI 모델 품질·처리 성능 평가 |
| 배포 후 상태 검증과 이전 조합 복구 | 사용자 기능의 전체 회귀 테스트 |

CI가 확정한 배포 후보와 운영 중인 조합은 구분합니다. Cloud `main`의 후보가 실제 운영 조합이 되는 시점은 CD 실행과 배포 검증이 모두 성공한 이후입니다.

<br>

## 2. 배포 후보 선택과 수동 실행·승인 정책

### 2.1 Cloud 커밋으로 배포 후보 선택

여담은 FE/BE/AI의 변경 시점이 서로 다르므로, 배포할 때 세 Image의 SHA와 Digest를 다시 입력하면 CI에서 검증한 조합과 달라질 수 있습니다. Cloud 통합 CI를 통과한 커밋에는 Image 매니페스트와 Compose·배포 설정이 함께 고정되므로, 이를 하나의 배포 후보로 사용하는 편이 실수를 줄인다고 판단했습니다.

배포 요청자는 GitHub Actions의 수동 실행 화면에서 Cloud `main`의 Commit SHA와 배포 사유만 입력합니다. Workflow는 해당 커밋이 `main`에 포함되어 있고 `cloud-ci-gate`를 통과했는지 확인한 뒤, 매니페스트에서 FE/BE/AI Image Tag와 Digest를 읽습니다.

| 실행 입력 | 사용 목적 |
| --- | --- |
| Cloud Commit SHA | 검증된 Image 조합과 배포 설정 식별 |
| 배포 사유 | 사용자 피드백·기능·긴급 수정 등 실행 목적 기록 |

Cloud 커밋 자체가 변경 불가능한 후보 식별자이므로 별도의 Git Tag는 만들지 않습니다. Cloud `main` Push나 GHCR Image 생성도 운영 배포를 자동으로 시작하지 않습니다.

### 2.2 배포 요청과 운영 배포 승인

Cloud 담당자 한 명만 배포를 시작할 수 있게 하면 담당자 부재가 배포 지연으로 이어집니다. 반대로 Cloud 저장소에 쓰기 권한이 있다는 이유만으로 누구나 운영 EC2를 변경할 수 있게 하는 것도 적절하지 않다고 보았습니다.

이에 배포 요청과 실제 운영 환경 변경 권한을 다음과 같이 나누기로 했습니다.

1. **배포 요청:** 쓰기 권한이 있는 팀원이 `workflow_dispatch`로 후보와 배포 시점을 선택합니다.
2. **운영 배포 승인:** GitHub `production` Environment의 승인자가 실제 EC2 배포를 허용합니다.
3. **운영 권한 사용:** 승인된 Job만 AWS 인증과 운영 환경 설정에 접근하여 배포를 시작합니다.

`production` 승인자는 Cloud 담당자와 사전에 지정한 대체 담당자 한 명으로 구성하고, 둘 중 한 명의 승인으로 진행합니다. 자기 승인은 허용하여 승인자가 직접 요청한 배포는 지연하지 않되, 승인자가 아닌 팀원이 요청한 경우에는 두 담당자 중 한 명의 확인을 거치게 합니다. 이를 통해 빠른 V1 배포 흐름을 유지하면서 Cloud 담당자 한 명에게 권한과 가용성 책임이 모두 집중되는 상황을 피합니다.

배포 Workflow 자체는 보호된 `main`에서만 실행하고, 입력받은 배포 후보 Commit을 별도로 확인합니다. `production` Environment의 Deployment Branch도 보호된 `main`으로 제한하여 작업 Branch의 Workflow가 운영 권한을 얻지 못하게 합니다.

GitHub Actions의 `workflow_dispatch`는 GitHub UI·CLI·API에서 실행할 수 있으며 저장소 쓰기 권한을 요구합니다. `production` Environment는 승인 전 운영 Job의 실행과 Environment Secret 접근을 막습니다. ([수동 Workflow 실행](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow), [Deployment Environment](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments))

### 2.3 중복 배포 방지

초기 피드백을 연속으로 반영하더라도 App과 Worker에 서로 다른 배포가 동시에 실행되어서는 안 됩니다. 운영 배포 전체에 하나의 Concurrency Group을 적용하고 `cancel-in-progress`는 사용하지 않기로 했습니다.

진행 중인 배포가 있으면 새 요청은 대기합니다. 새 요청이 기존 배포를 취소해 Container 교체나 검증이 중간 상태로 남는 것보다, 현재 배포의 성공 또는 복구가 끝난 뒤 다음 후보를 적용하는 편이 안전하다고 판단했습니다. ([GitHub Actions 배포 제어](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments))

<br>

## 3. 업로드를 보호하는 V1 배포 전략

### 3.1 즉시 교체가 어려운 이유

App EC2에는 Frontend/Backend Container와 Host MySQL이 함께 배치됩니다. 시작 사양의 메모리 여유가 크지 않아 신·구 애플리케이션을 동시에 실행하면 사진 업로드와 MySQL이 사용할 자원을 압박할 수 있습니다.

사진 업로드가 평균 약 8분, 최대 약 20분 동안 이어진다는 점도 고려했습니다. Container를 즉시 교체하는 Recreate 방식은 진행 중인 업로드를 끊어 사용자가 사진을 다시 보내게 만들 수 있습니다.

AI Worker는 사용자 요청 경로와 분리되어 있고 원본과 작업 상태가 S3·MySQL에 보존됩니다. Worker 교체 중 처리가 잠시 늦어지는 것은 허용할 수 있지만, 처리 중인 작업을 불필요하게 중단하지 않는 편이 적절하다고 판단했습니다.

### 3.2 업로드 Drain 후 Recreate

| 검토한 전략 | V1에서의 판단 |
| --- | --- |
| 단순 Recreate | 추가 자원은 필요 없지만 진행 중인 업로드를 바로 끊을 수 있음 |
| Rolling Update | 단일 App EC2에는 순차 전환할 대체 App이 없음 |
| Blue-Green | 신·구 FE/BE를 동시에 실행할 메모리 또는 별도 EC2 필요 |
| Nginx Traffic Switching | 신·구 App을 함께 준비해야 하므로 같은 자원 문제 발생 |
| 업로드 Drain 후 Recreate | 추가 서버 없이 진행 중인 업로드를 보호하고 짧은 중단만 감수 |

V1의 낮은 사용자 수와 짧은 운영 기간을 위해 App 서버를 추가하기보다, **신규 업로드를 먼저 막고 진행 중인 요청을 비운 뒤 검증된 조합으로 교체하는 Recreate 방식**을 선택했습니다.

```text
Image와 배포 설정 사전 준비
    → 신규 업로드 차단
    → 진행 중인 업로드와 Worker의 현재 작업 완료 대기
    → 기존 AI Worker 중지
    → Frontend·Backend 조합 교체
    → App 상태 검증
    → AI Worker 교체와 상태 검증
    → 신규 업로드 재개
```

업로드를 차단한 뒤에도 이미 시작한 업로드와 기존 조회는 App 교체 전까지 계속 처리합니다. Worker는 새 작업을 가져오지 않게 한 뒤 현재 작업의 종료를 기다립니다. 미처리 작업은 MySQL에 남기고 새 Worker가 이어서 처리합니다.

### 3.3 배포 중단 범위

신규 업로드 대기와 실제 App 중단을 구분합니다. 최대 20분의 대기 전체가 서비스 중단 시간은 아닙니다.

- **신규 업로드 제한:** 진행 중인 업로드가 끝날 때까지 최대 20분
- **AI 작업 종료 대기:** 최대 처리시간 약 373초이며 업로드 대기와 동시에 진행
- **전체 App 중단:** Container 교체와 기본 검증을 포함해 5분 이내 목표

Frontend와 Backend를 교체하는 동안에는 화면과 API가 잠시 중단됩니다. 사용자가 늘어 업로드가 계속 이어지거나 5분 이내 교체가 반복해서 어려워지면 App 실행 자원을 추가한 Rolling 또는 Blue-Green 방식을 다시 검토할 예정입니다.

<br>

## 4. CI 후보부터 운영 배포까지의 전체 흐름

### 4.1 배포 후보와 운영 조합의 구분

Cloud 통합 CI를 통과한 커밋이 모두 운영에 배포되는 것은 아닙니다. 수동 실행 전의 배포 후보, 현재 적용 중인 후보, 실제 운영 중인 조합과 실패 시 돌아갈 이전 조합을 구분해야 배포 실패 후에도 서버 상태를 명확하게 확인할 수 있습니다.

| 상태 | 의미 |
| --- | --- |
| 배포 후보 | Cloud CI를 통과했지만 EC2에는 반영되지 않은 조합 |
| 배포 진행 중 | 새 Container를 적용하고 기본 상태를 확인하는 조합 |
| 운영 조합 | 기본 검증을 통과하고 신규 업로드를 다시 받는 조합 |
| 이전 성공 조합 | 신규 배포 실패 시 복구할 대상으로 보존한 조합 |

Cloud `main`의 최신 커밋과 실제 운영 조합은 다를 수 있습니다. 운영 조합은 Git의 최신 상태가 아니라 마지막으로 CD에 성공한 Cloud Commit을 기준으로 판단합니다.

### 4.2 전체 CI/CD 파이프라인

```mermaid
flowchart TD
    A[FE/BE/AI PR] --> B[저장소별 CI Gate]
    B --> C[main 병합과 SHA/Digest Image 생성]
    C --> D[Cloud Image Manifest PR]
    D --> E[구성·Image·통합 검증]
    E --> F[Cloud main 배포 후보]

    F -. 수동 배포 요청 .-> G[후보 사전 확인]
    G --> H[운영 배포 승인]
    H --> I[Image와 배포 설정 사전 준비]
    I --> J[업로드 차단과 Drain]
    J --> K[Worker 중지]
    K --> L[App 조합 배포와 기본 검증]
    L --> M[Worker 배포와 기본 검증]
    M -->|성공| N[운영 조합 기록 변경]
    M -->|실패| O[이전 성공 조합 복구]
    N --> P[신규 업로드 재개]
    O --> Q[복구 확인 후 신규 업로드 재개]
```

저장소별 코드 검증과 Cloud 통합 시나리오는 CI에서 끝냅니다. CD에서는 동일한 테스트를 반복하지 않고, 검증한 Image가 운영 환경에서 실제로 기동되는지만 확인합니다.

### 4.3 운영 변경 전 최소 확인

배포 요청이 잘못됐다는 이유로 사용자 업로드를 막지 않도록, 운영 권한을 사용하기 전에 다음 세 가지만 확인합니다.

1. 선택한 Cloud Commit이 보호된 `main`에 포함되어 있는지
2. 해당 Commit의 `cloud-ci-gate`가 성공했는지
3. 다른 운영 배포가 진행 중이지 않은지

Image의 존재와 Digest는 CI에서 이미 검증했으므로 별도 사전 검사를 반복하지 않습니다. 실제 `docker compose pull`에서 선택한 Image를 받지 못하면 Container 교체 전에 배포를 중단합니다.

### 4.4 운영 조합 변경 시점

새 Container가 실행된 시점에는 아직 운영 조합 기록을 변경하지 않습니다. 신규 업로드를 차단한 상태에서 실행 Image의 Digest, Frontend/Backend Health와 Nginx 경로, Worker의 가벼운 Runtime 상태를 확인합니다.

모든 기본 검증이 성공하면 운영 조합 기록을 새 Cloud Commit으로 변경한 뒤 신규 업로드를 재개합니다. 실패하면 기록을 유지한 채 이전 성공 조합으로 복구합니다. 사진 업로드와 AI 처리 전체를 다시 실행하는 검증은 운영 환경에서 반복하지 않습니다.

<br>

## 5. App EC2와 Worker EC2의 배포 절차

### 5.1 사용자 요청을 유지한 상태에서 배포 준비

App EC2는 사용자 요청을 계속 받고 Worker EC2는 작업이 있을 때만 실행되므로, 두 서버에 같은 교체 명령을 일괄 적용하기 어렵습니다. 특히 큰 AI Image의 다운로드가 사용자 중단 시간에 포함되지 않도록 운영 Container를 변경하기 전에 준비 작업을 마치기로 했습니다.

CD는 선택한 Cloud 커밋의 배포 설정을 준비하고 Parameter Store의 환경 설정을 읽은 뒤, 두 EC2에 신규 Image를 Digest 기준으로 미리 받습니다. 현재 운영 조합과 Worker EC2의 실행 상태도 이때 기록합니다.

Image Pull이나 설정 준비가 실패하면 업로드와 기존 Container를 변경하지 않고 종료합니다. Worker EC2가 꺼져 있다면 배포를 위해 잠시 시작하여 Image를 받고 검증한 뒤, 배포 전의 전원 상태로 되돌립니다.

### 5.2 업로드 세션과 Worker Drain

새 Image 준비가 끝나면 신규 업로드 세션 생성을 차단합니다. 모든 업로드 요청을 막는 것이 아니라 이미 시작한 세션의 후속 사진 전송은 허용해야 하므로, Backend는 배포 스크립트가 확인할 수 있는 활성 업로드 세션 수를 제공해야 합니다.

Worker에는 더 이상 새 작업을 가져오지 않도록 종료 신호를 전달하고, 현재 처리 중인 작업 하나를 마칠 시간을 최대 7분 제공합니다. 이 두 대기는 동시에 진행합니다.

| 확인 대상 | 교체 전 조건 |
| --- | --- |
| 진행 중인 업로드 세션 | 0건 |
| Worker가 현재 처리 중인 작업 | 0건 |
| MySQL의 대기 작업 | 남아 있어도 됨 |

업로드가 끝나면서 만들어진 AI 작업은 MySQL에 `PENDING` 상태로 남습니다. 새 Worker가 이를 이어서 처리하므로 배포를 위해 전체 작업 Queue가 빌 때까지 기다리지 않습니다.

20분 안에 업로드 세션이 끝나지 않으면 Container를 교체하지 않고 신규 업로드 차단을 해제합니다. Worker가 비정상 종료되더라도 원본과 미완료 상태는 S3·MySQL에 남기고 다음 실행에서 다시 처리합니다.

### 5.3 App EC2 교체

업로드 세션과 처리 중인 AI 작업이 모두 정리되면 App을 다음 순서로 교체합니다.

```text
배포 설정 반영 → 필요한 DB Migration 수행
    → 기존 FE/BE 중지 → 신규 Backend 시작·확인
    → 신규 Frontend 시작·확인 → Nginx 경로 확인
```

Backend가 정상 상태가 된 뒤 Frontend를 시작합니다. Nginx와 MySQL은 Host에서 계속 실행하며 Container 교체 대상에 포함하지 않습니다. Nginx 설정이 변경됐다면 `nginx -t`를 통과한 경우에만 Reload합니다.

일반 CD에 포함하는 DB 변경은 이전 Backend도 사용할 수 있는 하위 호환 Migration으로 제한합니다. Column 삭제나 이름 변경처럼 이전 Image의 실행을 막는 변경은 즉시 Rollback할 수 없으므로 한 번의 배포에서 적용하지 않습니다. Migration 도구와 표준 실행 명령은 BE 구현이 확정된 뒤 연결합니다.

### 5.4 Worker EC2 교체와 작업 재개

App의 기본 상태가 확인되면 Worker Image를 교체하고 가벼운 Runtime Check를 실행합니다. 검증이 끝난 뒤에는 배포 전 Worker EC2의 실행 상태를 복원합니다. 실행 중이었다면 새 Worker로 대기 작업 처리를 재개하고, 꺼져 있었다면 다시 종료합니다.

새 Worker는 배포 전에 등록된 `PENDING` 작업도 읽을 수 있어야 합니다. 따라서 BE와 AI의 작업 Schema는 적어도 이전 배포에서 만들어진 작업과 하위 호환되게 변경하거나 Schema Version을 함께 관리해야 합니다. 이를 지킬 수 없는 변경에 한해서만 대기 작업을 모두 처리한 후 배포합니다.

### 5.5 서비스 저장소에서 제공할 배포 인터페이스

CD가 각 애플리케이션 내부 구현에 의존하지 않도록 다음 역할만 공통 인터페이스로 요구합니다. 실제 Endpoint 이름과 명령은 각 저장소 구현이 확인된 뒤 확정합니다.

| 담당 | CD에 제공할 항목 |
| --- | --- |
| FE | 가벼운 Health Endpoint |
| BE | Health Endpoint·활성 업로드 세션 수·Migration 명령 |
| AI | 현재 작업 완료 후 종료하는 처리·Runtime Check 명령 |
| Cloud | 업로드 차단·배포 스크립트·Compose와 Nginx 설정 |

<br>

## 6. 배포 성공 판정과 실패 복구

### 6.1 운영 조합 확정 조건

단일 App EC2에서 Container를 교체하므로 새 프로세스가 실행됐다는 사실만으로 업로드를 바로 재개하기 어렵습니다. 반면 사진 업로드부터 AI 결과 생성까지 운영에서 다시 시험하면 중단 시간이 길어지고 테스트 데이터도 남습니다.

> **운영 조합 확정:** 실행 Image 일치, App 기본 상태, Worker Runtime 상태가 모두 정상일 때만 운영 조합 기록을 변경하고 신규 업로드를 재개합니다.

| 확인 대상 | 성공 기준 |
| --- | --- |
| 실행 Image | FE/BE/AI Container의 Digest가 매니페스트와 일치 |
| Frontend | Container Health와 기본 HTTP 응답 정상 |
| Backend | Container Health와 MySQL 연결 정상 |
| Nginx | Frontend와 Backend Health 경로 응답 정상 |
| AI Worker | 설정 로드·DB/S3 접근·진입점 실행 가능 |

실제 사진 처리, 모델 성능 평가와 전체 사용자 시나리오는 실행하지 않습니다. 같은 Image 조합의 기능 호환성은 Cloud CI에서 이미 검증했으므로, CD에서는 운영 설정으로 기동할 수 있는지만 확인합니다.

### 6.2 EC2 내부의 기본 검증

GitHub Actions는 SSM으로 각 EC2에 점검 명령을 전달하고 종료 코드를 받습니다. App은 Compose Health Check를 이용해 최대 2분 동안 기동을 기다리고, 이후 Nginx를 거친 기본 경로를 확인합니다.

```bash
docker compose -f app-compose.yml up -d --wait --wait-timeout 120
```

Worker는 HTTP 서버가 아니므로 전용 Runtime Check를 최대 1분 동안 실행합니다. 이 명령은 모델 추론을 수행하지 않고 모델 파일·환경 설정을 읽을 수 있는지와 MySQL·S3 연결만 확인합니다.

기본 검증 전체는 최대 3분을 목표로 하여 App 교체와 검증을 합친 5분 이내에 운영을 재개합니다. 실제 기동 시간을 측정한 뒤 세부 Timeout은 조정하되 전체 중단 목표는 유지합니다. Docker Compose의 `--wait`는 서비스가 실행 또는 Health 상태가 될 때까지 기다릴 수 있습니다. ([Docker Compose `up`](https://docs.docker.com/reference/cli/docker/compose/up/))

### 6.3 실패 범위에 따른 복구

Frontend/Backend/Worker는 하나의 조합으로 통합 검증했으므로 일부만 성공해도 운영 후보로 확정하지 않습니다. Worker 검증만 실패하더라도 FE/BE/AI 전체를 마지막 성공 조합으로 되돌려 검증하지 않은 신·구 조합이 운영되는 것을 막습니다.

```text
기본 검증 실패
    → 신규 업로드 차단 유지
    → 마지막 성공 Cloud Commit의 설정과 Image 복구
    → 동일한 기본 검증
        ├─ 성공: 기존 운영 조합 유지·업로드 재개
        └─ 실패: 업로드 차단 유지·담당자 알림
```

운영 조합 기록은 신규 배포가 성공하기 전까지 변경하지 않으므로, Rollback 대상은 항상 마지막 성공 Cloud Commit입니다. Image Pull·설정 준비·Drain 단계처럼 Container 교체 전 실패한 경우에는 Rollback하지 않고, 적용한 차단만 해제합니다.

### 6.4 DB Migration의 복구 경계

자동 Rollback은 Image와 배포 설정을 대상으로 하며 운영 DB를 Backup 시점으로 자동 복원하지 않습니다. 따라서 일반 CD에는 이전 Backend도 사용할 수 있는 하위 호환 Migration만 포함합니다.

Migration이 실패하거나 DB 상태를 확신할 수 없으면 Container 교체와 업로드 재개를 중단하고 BE·Cloud 담당자가 상태를 확인합니다. 운영 조합 확정 후의 로그와 오류 관찰은 배포 성공을 기다리는 추가 Gate가 아니라 운영 모니터링으로 다룹니다.

<br>

## 7. AWS 접근과 배포 시크릿 관리

### 7.1 장기 AWS Key 없이 배포 권한 획득

CD는 GitHub-hosted Runner에서 실행되지만 실제 변경 대상은 AWS의 App·Worker EC2입니다. Runner에 운영 DB 비밀번호와 장기 AWS Access Key를 모두 전달하면 하나의 Workflow가 운영 자원 전체의 자격 증명을 보유하게 됩니다.

이에 `production` Environment 승인을 통과한 Job만 GitHub OIDC로 배포 전용 IAM Role을 일시적으로 사용하도록 했습니다. Role의 Trust Policy는 `KTB4-2nd-Cloud` 저장소와 `production` Environment에서 실행된 Workflow로 제한합니다.

```text
production 승인 → GitHub OIDC Token → AWS 배포 Role
                                      → SSM 배포 명령
```

OIDC를 사용하면 GitHub에 장기 AWS 자격 증명을 저장하지 않아도 됩니다. AWS에서도 OIDC Trust Policy의 `sub` 조건을 특정 저장소나 환경으로 제한하도록 안내합니다. ([GitHub Actions의 AWS OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws), [AWS OIDC Role 제한](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html))

### 7.2 배포 Role과 EC2 Role의 책임 분리

1단계에서 두 EC2의 기본 운영 경로를 Systems Manager로 정했으므로 CD도 SSH 대신 SSM Run Command를 사용합니다. 배포 Role은 명령을 전달하고 실행 상태를 관리하지만 애플리케이션 Secret은 읽지 않습니다.

| 주체 | 허용할 범위 |
| --- | --- |
| GitHub 배포 Role | EC2 상태 조회·Worker 시작/종료·SSM 명령/결과·배포 상태 갱신 |
| App EC2 Role | App Parameter와 필요한 S3 경로 접근 |
| Worker EC2 Role | Worker Parameter와 처리 대상·결과 S3 경로 접근 |

배포 Role의 EC2와 SSM 권한은 여담 운영 Tag가 지정된 App·Worker와 승인한 SSM 문서로 제한합니다. 이를 통해 CD가 다른 EC2에 임의 명령을 실행하지 못하게 합니다. AWS Systems Manager는 IAM과 Resource Tag를 이용해 Run Command 대상을 제한할 수 있습니다. ([SSM Run Command 권한 설정](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command-setting-up.html))

### 7.3 Secret은 각 EC2에서 직접 조회

GitHub Runner는 배포 명령만 전달하고, 각 EC2는 자신의 Instance Role로 Parameter Store에서 환경 설정을 가져옵니다. DB 비밀번호·OAuth Secret·GHCR PAT는 `SecureString`, 일반 설정은 `String`으로 유지합니다. `SecureString`은 KMS로 암호화되며 IAM으로 Parameter 조회 범위를 제한할 수 있습니다. ([AWS Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html))

- 임시 환경 파일은 `/run` 아래에 만들고 권한을 `600`으로 제한
- Workflow와 SSM 출력에 Secret 값 기록 금지
- GHCR PAT는 `docker login --password-stdin`으로 전달
- Image Pull 후 임시 Docker 인증 설정 제거
- Git 저장소와 Compose 파일에는 실제 Secret 저장 금지

GHCR PAT는 비공개 Image Pull에 필요한 `read:packages` 권한만 부여하며 GitHub Runner에는 전달하지 않습니다.

### 7.4 검증한 Cloud 배포 설정 전달

현재 Cloud 저장소가 공개되어 있으므로 EC2는 별도 Git 인증정보 없이 검증된 Cloud Commit을 `/opt/yeodam/releases/{cloud-commit-sha}`에 받을 수 있습니다. CD는 사전 확인을 통과한 `main` Commit SHA만 전달하고, Compose·Nginx·배포 스크립트는 해당 Release 경로에서 실행합니다.

Secret은 Release 파일에 포함하지 않고 Parameter Store에서 실행 시점에 주입합니다. 이전 성공 Commit의 Release 경로도 남겨 같은 설정과 Image 조합으로 Rollback할 수 있게 합니다.

<br>

## 8. 배포 기록·알림과 현재 구조의 한계

### 8.1 실제 운영 조합 기록

Cloud `main`에는 배포 후보가 계속 추가되지만 모든 후보가 운영에 반영되는 것은 아닙니다. 배포 실패 후 Rollback도 가능하므로 Git의 최신 커밋이나 EC2의 Container 목록만으로 운영 중인 FE/BE/AI 조합을 판단하기 어렵습니다.

이에 Parameter Store의 하나의 `String` 값에 현재와 이전 성공 Cloud Commit을 함께 기록하기로 했습니다.

```json
{
  "currentCloudCommit": "배포에 성공한 Cloud Commit SHA",
  "previousCloudCommit": "직전 성공 Cloud Commit SHA",
  "deployedAt": "배포 완료 시각",
  "deployedBy": "배포 실행자",
  "workflowRun": "GitHub Actions 실행 URL"
}
```

이 값은 App과 Worker의 기본 검증이 모두 성공한 뒤 한 번에 갱신합니다. 배포가 실패하거나 이전 조합 복구에 성공하면 `currentCloudCommit`은 기존 값을 유지합니다.

각 EC2에는 최근 성공 Release 경로 두 개를 남깁니다. Parameter Store는 현재 운영 조합을 판단하는 기준으로, EC2의 Release 경로는 실제 복구 대상으로 사용합니다.

```text
/opt/yeodam/releases/{current-cloud-sha}
/opt/yeodam/releases/{previous-cloud-sha}
```

### 8.2 배포 결과와 알림

V1은 Cloud 담당자와 대체 담당자가 수동으로 배포하고 결과를 직접 확인하므로 별도의 배포 관리 도구나 당직 알림 체계는 두지 않습니다. 배포 실행자는 시작한 Workflow가 성공하거나 복구를 마칠 때까지 확인합니다.

| 결과 | 기록과 후속 조치 |
| --- | --- |
| 배포 성공 | Job Summary와 Deployment History에 새 운영 조합 기록 |
| Container 교체 전 실패 | 실행자에게 GitHub 실패 알림·기존 운영 상태 유지 |
| 배포 실패·Rollback 성공 | 실행자와 승인자에게 실패 단계·복구 조합 표시 |
| Rollback 실패 | 업로드 차단 유지·Cloud와 관련 서비스 담당자에게 즉시 공유 |

Job Summary에는 대상 Cloud Commit, FE/BE/AI Digest, 실행자, 단계별 결과와 최종 운영 조합을 표시합니다. Secret, 사용자 사진, EXIF/GPS 정보와 인증 헤더는 기록하지 않습니다.

운영 재개 뒤에는 배포 실행자가 Container의 비정상 재시작, Nginx·Backend 오류와 AI 작업 실패 여부를 확인합니다. 이는 운영 조합 확정을 지연하는 추가 Gate가 아니라 배포 직후 이상을 발견하기 위한 관찰이며, 문제가 확인되면 이전 성공 조합을 대상으로 Rollback Workflow를 실행합니다.

배포 실패를 GitHub에서 놓치는 상황이 반복되면 팀 공용 메신저 Webhook을 추가할 예정입니다.

### 8.3 현재 구조의 한계와 변경 조건

현재 방식은 추가 App 서버 없이 진행 중인 업로드를 보호하는 대신 배포 시간과 운영 담당자의 확인에 의존합니다. 특히 사용자가 늘어 언제나 업로드가 진행되는 상태가 되면 현재 Drain 방식이 가장 먼저 한계에 도달합니다.

| 반복되는 상황 | 다음 검토 |
| --- | --- |
| 활성 업로드가 비지 않아 배포가 자주 취소됨 | App 실행 자원 추가와 Rolling 또는 Blue-Green |
| App 교체·검증이 5분을 반복해서 초과 | 신·구 App 동시 실행과 Traffic Switching |
| App·Worker EC2 수가 증가 | Compose 대신 중앙 배포·오케스트레이션 환경 |
| DB 변경으로 자동 Rollback이 어려워짐 | Migration 분리와 Staging 검증 강화 |
| 배포 실패를 GitHub에서 놓침 | 공용 메신저·운영 경보 연동 |
| Cloud 담당자와 대체 담당자의 승인 대기 증가 | 승인 범위와 Release 일정 재조정 |

업로드 Drain을 유지하기 어려워지면 신·구 App을 함께 실행하여 기존 업로드는 이전 버전에서 마치고 신규 요청은 새 버전으로 보내는 구조가 필요합니다.
