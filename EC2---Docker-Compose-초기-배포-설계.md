## 1. 여담 V1 서비스/사용자/팀 상황

여담은 여행 후 여러 기기의 사진을 한 번에 업로드하면 촬영 시각과 위치를 복원하여 장소/시간순으로 정리하고, 여행일기를 생성하는 모바일 웹 서비스입니다. 매일 짧게 사용하는 서비스보다는 여행 직후 기록을 생성하고 이후 앨범과 여행일기를 몇 차례 확인하는 주기적 서비스에 가깝습니다.

일반 API 호출량보다 대용량 사진이 Backend를 통과하는 네트워크/임시 저장 부하와 업로드 이후의 AI 작업량이 V1 서버 구성에 더 큰 영향을 준다고 판단했습니다.

| 항목 | V1 전제 |
| --- | --- |
| 서비스 이용 방식 | 여행 후 대량 사진 업로드와 결과 재확인 |
| 팀 구성 | Frontend 1명, Backend 2명, AI 2명, Cloud 1명 |
| 운영 기간 | 공개 후 약 3주간 초기 검증 |
| 인프라 예산 | 3개월 총 90만 원, 월평균 30만 원 |
| 주요 부하 | 다량의 사진 업로드와 수 분간 이어지는 AI 처리 |

### 1.1 운영 우선순위

여담의 초기 사용자는 여러 기기에 흩어진 사진을 직접 정리하기 위해 서비스를 이용할 것으로 보았습니다. 빠른 결과보다 사진이 누락되지 않고 일관된 기준으로 정확하게 정리되는 것을 더 중요하게 여길 것이라고 판단하여, 초기 리소스에 한해서 몇 분의 AI 처리시간은 허용하기로 했습니다.

다만 처리 속도를 늦출 수 있다는 것이 업로드 실패까지 허용한다는 의미는 아닙니다. 원본이나 처리 상태를 잃으면 사용자가 여러 기기의 사진을 다시 고르고 전송해야 하므로, 이를 먼저 보존하는 것을 가장 높은 우선순위로 두었습니다. 그다음에는 AI팀이 검증한 모델과 라이브러리 조합이 실행 시점에 따라 달라지지 않도록 동일한 처리 환경을 재현해야 합니다. 또한 한 사용자의 AI 처리가 오래 걸리는 동안 다른 사용자의 새 업로드와 기존 여행 조회까지 느려지는 것은 별개의 피해이므로, 사용자 요청 경로 유지도 우선하기로 했습니다.

| 우선순위 | 지켜야 할 항목 | 여담에서의 이유 |
| ---: | --- | --- |
| 1 | 원본 사진과 처리 상태 보존 | 실패하면 사용자가 많은 사진을 다시 보내거나 여행 처리 상태를 잃을 수 있음 |
| 2 | 검증된 AI 처리 환경의 재현 | 같은 여행의 사진이 모델/라이브러리 차이로 서로 다른 조건에서 처리되지 않아야 함 |
| 3 | AI 처리 중 업로드와 기존 여행 조회 유지 | 결과 생성을 기다리는 동안에도 다른 사용자 요청은 계속 처리해야 함 |
| 4 | 초기 비용과 운영 범위 제한 | 3주 초기 운영과 Cloud 담당자 한 명이 감당할 수 있는 구조여야 함 |
| 5 | 배포 중 가용성과 AI 처리 속도 | 실시간 서비스가 아니므로 짧은 중단과 수분의 결과 대기는 허용 가능 |

<br>

## 2. 사용자 규모와 실제 부하

원본과 사용자 요청을 지키기 위해 필요한 자원은 분리하되, 3주 초기 운영에 비해 과한 구조는 피해야 합니다. 어디까지 분리하고 어느 정도의 자원을 준비할지 판단하기 위해, 먼저 공개 첫 달의 예상 사용자 수와 이들이 만드는 Backend 요청/사진 업로드/AI 처리 부하를 산정했습니다.

### 2.1 공개 첫 달 사용자 규모

#### 산정 방법 선택

국내 20~30대 인구와 국내여행 경험률은 공식 통계로 확인할 수 있지만, 여러 기기로 사진을 많이 촬영하면서 사진 정리와 여행 기록에 니즈가 있는 사용자의 교집합은 확인하기 어렵습니다. 트리플, 여기어때 등 기존 여행 앱도 예약과 여행 전 계획이 중심이므로 여담의 초기 사용자 수와 직접 비교하기 어렵습니다.

따라서 전체 시장의 일정 비율을 임의로 적용하는 대신, SNS 유료 광고와 사진/여행 커뮤니티 홍보 경로를 기준으로 첫 달 신규 활성 사용자를 추정했습니다.

#### 채널별 산정

| 유입 경로 | 핵심 가정 | 월 신규 활성 사용자 |
| --- | --- | ---: |
| SNS 유료 광고 | 월 100만 원, CPC $0.51, 가입 전환 7.4%, 최초 사용 70% | 약 74명 |
| 사진/여행 커뮤니티 | 8개 채널, 월 4회 게시, 1,500회 조회, CTR 1.2%, 가입 전환 4.8%, 최초 사용 70% | 약 19명 |
| 합계 | 채널별 중복 유입은 별도 보정하지 않음 | 약 93명 |

SNS 유료 광고는 계획 환율 `$1 = 1,379원`을 적용하면 약 1,422회 클릭, 약 105명 가입, 약 74명 최초 사용으로 계산됩니다. CPC는 [WordStream의 Meta Travel 자료](https://www.wordstream.com/blog/facebook-ads-benchmarks-2025), 가입 전환율은 [Unbounce의 여행 분야 Instagram 유료 트래픽 자료](https://unbounce.com/conversion-benchmark-report/travel-hospitality-conversion-rate/)를 대체값으로 사용했습니다.

커뮤니티는 소니 미러리스 클럽, 후지피플, 느영나영 제주여행을 포함한 8개 사진/여행 커뮤니티에 월 4회씩 게시한다고 가정했습니다. 후보 게시글의 조회 범위에서 게시글당 1,500회를 선택했으며, 외부 링크 CTR은 [Oktopost 외부 링크 게시물 자료](https://www.oktopost.com/blog/b2b-social-drives-engagement-and-lead-generation-oktopost-research/)의 1.2%, 가입 전환율은 [Unbounce 여행/숙박 랜딩페이지 자료](https://unbounce.com/conversion-benchmark-report/travel-hospitality-conversion-rate/)의 중앙값 4.8%를 대체값으로 사용했습니다.

가입 후 사진 업로드 또는 첫 여행 생성을 완료하는 비율 70%는 외부 통계가 아닌 여담의 초기 가정입니다.

#### 설계 기준

| 구분 | MAU | 의미 |
| --- | ---: | --- |
| 채널 기반 산정 결과 | 약 93명 | 공개 첫 달 신규 활성 사용자 계산값 |
| V1 예상 규모 | **100명** | 채널 성과 변동을 반영해 반올림한 설계 기준 |
| 인프라 검증 상한 | **500명** | 예상 유입량이 아닌 초기 구조의 여유 검증 범위 |

채널 간 중복 노출, 자연 유입과 기존 사용자의 재방문은 정밀하게 반영하지 않았습니다.

<br>

### 2.2 DAU와 피크 일자 사용자

일반적인 앱의 DAU/MAU 비율을 그대로 적용하면 여행 이후에 집중적으로 사용하는 여담의 행동을 반영하기 어렵습니다. 따라서 세 페르소나의 여행 빈도와 기록 목적을 월간 활동일로 변환했습니다.

| 페르소나 | 사용자 특징 | 월간 행동 가정 | 월평균 활동일 |
| --- | --- | --- | ---: |
| 박지은 | 휴대폰과 디지털카메라로 많은 사진을 찍고 여행 후 개인 기록을 정리하는 직장인 | 여행 기록 생성 1일, 결과 확인 1일, 앨범/여행일기 재조회 2일 | 4일 |
| 김여진 | 월 1~2회 여행하며 블로그 콘텐츠 작성을 위해 사진과 여행 기록을 반복해서 확인하는 사용자 | 여행 기록 생성 2일, 결과 확인 2일, 콘텐츠 작성을 위한 재조회 4일 | 8일 |
| 최민석 | 디지털카메라로 감성 사진을 찍고 최근/과거 여행의 순간을 정리해 남기려는 대학생 | 최근/과거 여행 기록 생성 2일, 결과 확인 2일, 앨범/여행일기 재조회 2일 | 6일 |

페르소나별 실제 사용자 비중이 없으므로 동일한 비중으로 단순화했습니다.

```text
월평균 활동일 = (4일 + 8일 + 6일) ÷ 3 = 6일
DAU/MAU = 6일 ÷ 30일 = 20%
평균 DAU = MAU × 20%
```

[2023 국민여행조사](https://datalab.visitkorea.or.kr/common/board/Download.do?bcIdx=307587&cbIdx=1127&streFileNm=4fd8ded1-fbf9-4664-9c2b-8665872bdd9f.pdf)의 주말 여행 비율 65.2%를 월간 주말 8일에 배분하면 주말 하루의 평균 여행 활동은 전체 일평균의 약 2.44배입니다. 여행일과 앱 접속일이 완전히 같지는 않으므로 이를 실제 측정값이 아닌 피크 일자 배수의 대체값으로 사용하고 2.5배로 반올림했습니다.

```text
피크 일자 DAU = 평균 DAU × 2.5
```

| 구분 | MAU | 평균 DAU | 피크 일자 DAU |
| --- | ---: | ---: | ---: |
| 예상 규모 | 100명 | 20명 | 약 50명 |
| 검증 상한 | 500명 | 100명 | 약 250명 |

<br>

### 2.3 세션과 Backend 요청

여담은 실시간 대화나 피드 탐색보다 여행 생성/결과 확인처럼 목적이 분명한 행동을 한 번에 수행하는 서비스이므로 활동일당 세션을 1회로 가정했습니다. 세 페르소나의 월간 행동을 합치면 총 18세션 중 여행 생성은 5세션, 생성 결과를 확인하는 일반 조회는 13세션입니다.

```text
여행 생성 세션 = 5 ÷ 18 ≈ 28%
일반 조회 세션 = 13 ÷ 18 ≈ 72%
```

화면/기능 설계서를 기준으로 서버 용량 산정에 필요한 요청만 단순화했습니다.

| 세션 유형 | 기준 요청 수 | 산정 기준 |
| --- | ---: | --- |
| 일반 조회 | 5회 | 사용자 확인, 지도/목록, 여행 상세, 사진 목록, 여행일기 조회 |
| 여행 생성 - 평균 150장 | 약 160회 | 기본 제어 5회 + 업로드 15회 + Polling 약 140회 |
| 여행 생성 - 최대 200장 | 약 212회 | 기본 제어 5회 + 업로드 20회 + Polling 약 187회 |

기본 제어 요청에는 앱 진입, 지도 조회, 업로드 세션 생성, 여행 생성 요청과 결과 상세 조회가 포함됩니다. AI팀이 전달한 CPU 처리시간은 평균 150장 약 280초, 최대 200장 약 373초입니다. 2초 간격 Polling을 유지하면 각각 약 140회와 187회의 상태 조회가 발생합니다.

<br>

### 2.4 Peak API RPS

여행 직후 저녁에 접속이 몰리는 상황을 확인하기 위해 피크 일자 세션의 30%가 가장 바쁜 1시간에 발생한다고 가정했습니다.

```text
피크 시간 세션 = 피크 일자 DAU × 활동일당 1세션 × 30%
Peak API RPS = 피크 시간 Backend 요청 수 ÷ 3,600초
```

| 구분 | 피크 일자 세션 | 피크 시간 세션 | 여행 생성 28% | 일반 조회 72% |
| --- | ---: | ---: | ---: | ---: |
| 예상 규모 | 약 50회 | 약 15회 | 약 4회 | 약 11회 |
| 검증 상한 | 약 250회 | 약 75회 | 약 21회 | 약 54회 |

| 구분 | 평균 150장 | 최대 200장 |
| --- | ---: | ---: |
| 예상 규모 | 약 0.193 RPS | 약 0.251 RPS |
| 검증 상한 | 약 1.008 RPS | 약 1.312 RPS |

예상 규모의 평균 사진 수 계산은 다음과 같습니다.

```text
(여행 생성 4세션 × 160회 + 일반 조회 11세션 × 5회) ÷ 3,600초
= 695회 ÷ 3,600초
≈ 0.193 RPS
```

<br>

## 3. 예상 부하를 수용하는 V1 실행 구조

앞에서 산정한 일반 API 요청량은 크지 않지만, 여담에서는 한 사용자가 평균 150장, 최대 200장의 사진을 Backend로 전송하고 이후 AI가 최대 373초 동안 처리합니다. 따라서 요청 수에 맞춰 서버 수를 늘리기보다, **원본과 처리 상태를 먼저 보존하고 무거운 이미지 연산을 App 자원에서 분리하는 구조**를 우선했습니다.

### 3.1 이미지 원본 보존 후 AI 동기 호출

여담에서 이미지 업로드가 중간에 실패하면 사용자는 여러 기기에서 고른 많은 사진을 다시 전송해야 할 수 있습니다. 그래서 AI 호출보다 먼저 원본을 S3에 보존하고, MySQL에는 작업 ID와 처리 상태를 기록하기로 했습니다.

```text
사진 업로드 완료
    → S3에 원본 보존
    → MySQL에 작업 ID와 처리 상태 기록
    → Backend가 AI FastAPI 생성 API를 동기로 호출
    → AI 최종 결과까지 Backend와 AI 연결 유지
    → Backend가 결과와 COMPLETED 상태 저장
    → 여행 생성 요청에 성공 응답

FE의 별도 상태 Polling
    → Backend가 MySQL의 완료 여부 조회
    → 미완료이면 같은 요청 안에서 AI 상태 API 조회
    → 완료이면 MySQL의 결과 반환
```

MySQL 작업 테이블은 AI Worker가 다음 작업을 가져가는 Queue가 아닙니다. FE의 상태 조회에 응답할 작업 ID와 `PENDING/PROCESSING/COMPLETED` 상태, 최종 결과 참조를 보존합니다. AI Worker도 MySQL을 직접 조회하지 않으며, 생성과 진행률 확인은 Backend가 Worker의 FastAPI를 호출하는 방식으로 이어집니다.

V1에서는 별도 Queue와 Background Poller를 두지 않습니다. AI 장애나 배포로 진행 중인 작업이 유실될 수 있는 한계는 감수하되, S3 원본과 MySQL 상태는 남깁니다. 작업 접수 뒤 Backend 연결을 먼저 반환하고 대기와 재전달을 보존하는 비동기 구조는 사용자와 작업량이 늘어나는 다음 단계에서 다시 판단합니다.

**3주 데이터량 산정**

```text
예상 규모 여행 수
= MAU 100명 × 월 6회 활동 × 생성 비율 28% × 21/30일
≈ 118건

원본 이미지
= 118건 × 평균 150장 × 평균 8MB
≈ 142GB

검증 상한 사진 메타데이터
= 500명 × 월 6회 × 28% × 21/30일 × 150장 × 장당 20KB
≈ 1.8GB
```

장당 20KB에는 EXIF/위치/촬영 시각/객체 Key/클러스터 관계와 Index 여유를 포함했습니다.

사진당 평균 8MB는 [Canon의 고화질 JPEG/HEIF 예시 용량 7.6MB](https://downloads.canon.com/nw/camera/products/eos/1d-x-mark-iii/resources/Canon_EOS_1DX_Mark_III_Still_White_Paper.pdf)를 여담의 혼합 업로드 대표값으로 반올림한 가정입니다. 업로드 속도 20Mbps는 [국내 통신사별 모바일 업로드 측정 범위 18.9~26.6Mbps](https://insights.opensignal.com/reports/2025/12/southkorea/mobile-network-experience) 안에서 선택했습니다. 이 기준에서 평균 150장은 약 8분, 기능 설계 상한인 3GB는 약 20분이 걸립니다. 두 값은 실제 운영 측정값이 아닌 업로드 지속시간을 계산하기 위한 기준입니다.

### 3.2 App 서버와 AI Worker 서버 분리

여담의 App은 평균 8분 동안 이어지는 사진 업로드와 처리 상태 조회를 계속 받아야 하지만, AI Worker는 여행 한 건을 처리하는 동안 최대 373초간 CPU를 사용합니다. 두 역할이 같은 서버의 CPU와 메모리를 공유하면 AI 작업이 시작될 때 진행 중인 업로드와 기존 여행 조회도 함께 느려질 수 있습니다.

초기 사용자는 AI 결과가 나올 때까지 몇 분 기다릴 수는 있어도, 그 처리 때문에 사진 전송이 끊기거나 이미 만들어진 여행을 확인하지 못하는 상황은 허용하기 어렵다고 판단했습니다. 따라서 사용자 요청을 상시 처리하는 **App 서버**와 CPU를 오래 사용하는 **AI Worker 서버**를 분리하기로 했습니다. 서버 한 대를 추가하는 비용보다 AI 처리 중에도 업로드와 조회를 유지하는 것을 우선한 선택입니다.

### 3.3 MySQL을 App 서버에 함께 배치

여담의 MySQL에는 사용자/여행 정보와 Backend가 상태 조회 및 완료 판단에 사용하는 AI 작업 상태가 남지만, 원본과 AI 결과는 객체 저장 영역에 보관합니다. 검증 상한에서도 3주 사진 메타데이터는 약 1.8GB이고 Peak API RPS는 최대 약 1.312입니다. 이 규모에서는 DB 전용 서버나 관리형 DB가 제공하는 자원 격리보다, 세 번째 상시 자원을 두지 않아 얻는 비용 절감의 이점이 더 크다고 판단했습니다.

이에 MySQL은 App과 같은 실행 자원에 두고 데이터만 애플리케이션 및 Root Disk와 분리한 영구 Block Storage와 Backup으로 보존하기로 했습니다. 작업 상태는 실행 환경과 분리해 보존하면서 초기 비용과 관리 대상은 줄이는 선택입니다.

### 3.4 AI Worker를 작업 시에만 실행

Worker는 AI팀 측정 기준 최대 200장을 373초에 처리하므로 시간당 약 9.6건을 처리할 수 있습니다. 피크 시간 작업 유입 약 4건은 Worker 한 대가 한 시간 안에 처리할 수 있는 범위입니다.

예상 규모의 3주 여행 약 118건을 모두 최대 처리시간으로 계산해도 순수 작업시간은 약 12.2시간입니다. 시작/종료 여유를 포함해 약 15시간만 실행하면 되므로, Worker를 3주 내내 유지하지 않고 작업이 있을 때만 실행하기로 했습니다. 최대 373초의 결과 대기는 허용할 수 있지만 사용하지 않는 Worker의 비용을 계속 지출할 이유는 없다고 판단했습니다.

### 3.5 재배포 중 업로드 보호를 위한 신규 업로드 차단

여담의 업로드는 평균 8분, 최대 20분 동안 이어지므로 Backend를 바로 교체하면 진행 중인 사용자가 사진을 다시 보내야 할 수 있습니다. 반면 V1은 실시간성이 높지 않고 피크 시간의 여행 생성도 약 4건이므로, 신/구 애플리케이션을 동시에 운영하기보다 새 업로드를 잠시 막고 진행 중인 업로드를 마친 뒤 교체하기로 했습니다.

```text
새 업로드 차단
    → 진행 중인 업로드 완료 확인
    → Frontend/Backend 교체
    → 상태 확인 후 업로드 재개
```

이 방식은 진행 중인 사용자의 재업로드 가능성을 줄이면서 무중단 배포를 위한 추가 서버 비용은 피할 수 있습니다. 대신 배포 중에는 기존 여행 조회를 포함한 짧은 서비스 중단을 감수합니다.

**무중단 배포를 제외한 이유**

Blue/Green 방식은 배포 중 각각 두 개씩의 Frontend/Backend를 동시에 실행해야 합니다. App의 예상 메모리 범위가 약 2.2~3.3GiB이고 시작 후보가 4GiB이므로, 애플리케이션을 중복 실행하면 MySQL과 업로드 처리 여유가 줄어듭니다. 별도 실행 자원을 추가하면 이 문제를 피할 수 있지만 V1의 낮은 DAU/RPS를 위해 상시 비용과 관리 대상을 늘려야 합니다.

최대 20분인 여행 업로드 전체를 Container 종료 대기시간으로 잡는 것은 아닙니다. 배포 시작 전에 새 여행 접수를 막고 활성 업로드 수가 0이 된 뒤 교체합니다.

위 결정을 반영한 V1의 구성요소와 담당 범위는 다음과 같습니다.

| 구성요소 | 여담 V1에서 담당하는 범위 | 실행 영역 |
| --- | --- | --- |
| Nginx | HTTPS 진입, Frontend/Backend Routing, 배포 전 신규 업로드 차단 | App |
| Frontend | 모바일 웹 화면과 SSR | App |
| Backend | 로그인/여행 API, 원본 저장, AI 생성/상태 API 호출, 작업 상태와 결과 저장 | App |
| MySQL | 사용자/여행/사진 메타데이터와 AI 작업 상태 저장 | App |
| AI Worker | 위치 복원, 유사도 계산, 클러스터링, 여행일기 생성 | Worker |
| 객체 저장 영역 | 원본 사진과 AI 처리 결과 보존 | App/Worker 공통 접근 |

<br>

## 4. CSP로 AWS 선택 (GCP와의 비교)

3번에서 App 서버 한 대, 작업 시에만 실행하는 CPU Worker 서버 한 대, 객체 저장소와 영구 Block Storage가 필요하다고 정했습니다. 이제 이 구조를 3주 안에 구축하고 운영할 CSP를 선택해야 했습니다. AWS와 GCP 모두 서울 Region에서 필요한 자원을 제공하므로, 여담의 사용자가 체감할 기능 차이보다 **동일한 구성의 비용과 V1 운영 범위**를 기준으로 비교했습니다.

**3주 비용 비교**

비교 조건은 2026년 9월 공개 가격 기준 App 504시간, Worker 15시간, Block Storage 70GiB(`App Root 30 + DB 10 + Worker Root 30`), 객체 저장소 142GB입니다. Network Egress/요청 비용/세금은 사용 패턴에 따라 달라지므로 공통 비교에서 제외했습니다.

| 항목 | AWS 서울 | GCP 서울 |
| --- | ---: | ---: |
| App 2 vCPU/4GiB | t3.medium 약 $26.21 | e2-medium 약 $16.89 |
| Worker 4 vCPU/8GiB | c7i.xlarge 약 $3.02 | c3-highcpu-4 약 $2.55 |
| Block Storage 70GiB | gp3 약 $4.47 | Balanced PD 약 $4.90 |
| 객체 저장소 142GB | S3 Standard 약 $2.49 | Standard Storage 약 $1.99 |
| 합계 | **약 $36.19** | **약 $26.33** |
| 신규 계정 Credit | 최대 $200 | $300 |
| 신규 계정 Credit 적용 시 V1 예상 실지출 | **$0** | **$0** |

자료: [Amazon EC2 On-Demand 요금](https://aws.amazon.com/ec2/pricing/on-demand/), [Amazon EBS 요금](https://aws.amazon.com/ebs/pricing/), [Amazon S3 요금](https://aws.amazon.com/s3/pricing/), [Google Cloud Compute Engine 요금](https://cloud.google.com/compute/all-pricing), [AWS Free Tier Credit](https://aws.amazon.com/free/complete-signup/), [Google Cloud Free Program](https://cloud.google.com/free/docs/free-cloud-features)

공개 가격만 비교하면 GCP가 약 10달러 저렴합니다. 그러나 AWS는 가입 시 제공되는 100달러만으로도 V1의 3주 기본 비용을 충당할 수 있고, 추가 활동을 포함하면 최대 200달러까지 받을 수 있습니다. GCP의 300달러 Credit을 선택하더라도 V1의 실지출은 동일하게 0달러이므로, 명목 가격 차이가 초기 자본의 차이로 이어지지는 않습니다.

V1은 GPU 비용을 피하기 위해 CPU Worker로 시작하며 관리형 AI 서비스도 사용하지 않습니다. 따라서 GCP의 GPU와 AI 환경이 현재 여담의 처리 속도나 운영 비용을 줄여주는 조건도 아닙니다. 이 상황에서는 Cloud 담당자 한 명이 익숙한 AWS에서 Network/IAM/복구 절차를 구성하는 편이 3주 배포 일정의 위험을 더 줄인다고 판단했습니다.

> **V1 결정:** CSP는 AWS를 사용합니다.

**AWS 인스턴스 후보 검토**

**App Instance: `t3.medium`**

App은 AI 연산을 하지 않고 V1 예상 규모의 최대 Peak API RPS도 약 0.251입니다. 아래 메모리는 운영 측정값이 아니라 첫 배포를 위한 구성요소별 예산입니다.

| App 사용 영역 | 검토 범위 |
| --- | ---: |
| OS/Nginx/Container 실행 환경 | 0.4~0.6GiB |
| Frontend | 0.3~0.5GiB |
| Backend/동시 업로드 2건 | 1.0~1.5GiB |
| MySQL | 0.5~0.7GiB |
| 합계 | **약 2.2~3.3GiB** |

최대 150MB 요청 두 건은 메모리에 모두 보관하지 않고 임시 파일로 전달하는 전제입니다. 이 범위에서 App 시작 후보는 2 vCPU/4GiB인 `t3.medium`으로 정했습니다.

`t3.medium`의 CPU 기준선은 2 vCPU의 20%인 약 0.4 vCPU입니다. Peak API RPS 0.251에서 이를 지속해서 넘으려면 요청 하나가 평균 약 1.6 CPU초를 사용해야 합니다. App은 사진 변환과 AI 추론을 수행하지 않고 업로드 파일도 임시 저장 후 S3로 전달하므로, 평소 CPU 사용량은 낮고 업로드가 겹치는 순간에만 사용량이 증가합니다. 이런 부하에는 CPU를 계속 점유하는 인스턴스보다 필요할 때 Credit을 사용해 순간 부하를 처리하는 T 계열이 맞다고 판단했습니다. 더 저렴한 `t4g.medium`도 검토했지만, 짧은 일정 안에 FE/BE/운영 도구의 ARM 호환성까지 추가로 확인하기보다 x86 환경에서 배포 구조를 먼저 완성하기로 했습니다. ([T 계열 CPU 기준선 자료](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-credit-baseline-concepts.html))

**AI Worker Instance: `c7i.xlarge`**

AI팀 측정값은 SigLIP2 가중치 약 2.53GB와 사진 200장 약 0.24GB로 합계 약 2.77GB입니다. OS/Container/Python/PyTorch와 중간 처리 공간을 포함하기 위해 8GiB가 필요하다고 보았습니다. Worker는 작업이 들어오면 사진 200장 기준 약 373초 동안 CPU 추론을 이어가므로, 순간 부하에 적합한 T 계열보다 연산 성능을 지속해서 사용하는 C 계열이 현재 처리 방식에 더 맞다고 판단했습니다. 이에 Worker 시작 후보는 4 vCPU/8GiB인 `c7i.xlarge`로 정했습니다.

<br>

## 5. 단일 VPC/Public Subnet 네트워크

여담 V1은 App 한 대와 작업할 때만 실행하는 Worker 한 대를 3주 동안 운영합니다. 장애를 넘겨받을 예비 서버가 없는 상태에서 Network만 여러 가용 영역으로 나누기보다, 초기 비용과 운영 범위를 줄이는 단일 VPC/Public Subnet으로 시작하기로 했습니다.

### 5.1 서울 Region의 단일 VPC/단일 가용 영역

초기 사용자가 국내 여행자이므로 App/Worker/S3는 서울 Region에 배치합니다. V1에는 대체 App이나 DB가 없어 두 EC2를 서로 다른 가용 영역에 두더라도 App 장애를 넘겨받을 수 없습니다. 짧은 배포 일정에 여러 Network 경로를 추가하기보다 하나의 가용 영역/Subnet에서 서버별 접근 권한을 제한하기로 했습니다.

### 5.2 NAT Gateway 없는 Public Subnet

두 EC2를 Private Subnet에 두면 GHCR Image Pull과 외부 API 호출을 위한 인터넷 출구가 필요합니다. 관리형 NAT Gateway를 사용할 경우 서울 Region의 3주 시간 요금만 약 29.74달러로, 같은 기간 App인 `t3.medium` 약 26.21달러보다 큽니다. 초기 사용자 100명을 위한 App보다 Network 출구에 더 많은 비용을 쓰는 것은 V1의 자본 우선순위와 맞지 않는다고 판단했습니다.

| Network 대안 | 여담 V1에서 발생하는 비용과 운영 범위 | 판단 |
| --- | --- | --- |
| Private Subnet + NAT Gateway | App보다 큰 3주 NAT 시간 비용과 데이터 처리 비용 발생 | 제외 |
| Public Subnet + Public IPv4 | App 504시간과 Worker 15시간 기준 약 $2.60, Inbound는 Security Group으로 제한 | 선택 |

자료: [Amazon VPC/NAT Gateway/Public IPv4 요금](https://aws.amazon.com/vpc/pricing/)

따라서 NAT Gateway를 사용하지 않고 두 EC2를 Public Subnet에 배치합니다. App에는 사용자의 접속 주소를 유지할 Elastic IP를 연결하고, Worker에는 실행 중 외부 통신에 필요한 Public IPv4만 할당합니다.

이 선택은 비용을 줄이는 대신 두 서버가 Public IP를 갖는 위험을 만듭니다. 이를 그대로 두지 않고 App은 사용자가 필요한 80/443만 공개하며, Worker는 모든 Inbound를 차단합니다. 운영 접속도 22번 Port를 상시 열지 않고 Session Manager를 사용합니다. 즉, V1에서는 Private Subnet의 고정 비용을 지불하는 대신 Security Group과 운영 접속 경로를 더 엄격하게 제한하기로 했습니다.

### 5.3 S3 Gateway Endpoint

여담은 일반 API보다 원본 사진 전송량이 크며, 예상 규모에서도 3주 동안 약 142GB가 S3에 저장됩니다. 이 주요 데이터 경로를 EC2의 Public 통신에 의존시킬 이유가 없고 S3 Gateway Endpoint에는 별도 시간 요금도 없으므로, Public Route Table에 Endpoint를 연결하기로 했습니다. 원본과 AI 결과는 S3 Endpoint를 사용하고 GHCR Image Pull과 외부 API 호출만 Internet Gateway를 통과합니다. ([S3 Gateway Endpoint 안내](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html))

```text
서울 Region
└─ 단일 VPC / 단일 가용 영역
   └─ Public Subnet
      ├─ App EC2 + Elastic IP
      ├─ Worker EC2 + 실행 중 Public IPv4
      ├─ 0.0.0.0/0 → Internet Gateway
      └─ S3 Prefix → S3 Gateway Endpoint
```

<br>

## 6. Route 53/Nginx 외부 진입과 Security Group/Session Manager 접근 제어

5번에서 초기 비용을 줄이기 위해 App과 Worker를 Public Subnet에 배치했습니다. 그러나 여담에는 얼굴/촬영 위치/시간이 포함된 개인 사진이 올라오므로, Public IP가 필요하다는 이유로 서버의 다른 구성요소까지 인터넷에 노출할 수는 없습니다. 사용자가 필요한 모바일 웹과 Backend API는 App의 Nginx 한 곳으로만 받고, Worker/MySQL과 운영 접속은 공개 경로에서 제외하기로 했습니다.

### 6.1 Route 53/Elastic IP/Nginx 사용자 진입

모바일 웹 사용자는 App EC2를 재시작한 뒤에도 같은 Domain으로 접속해야 합니다. EC2를 다시 시작하면 일반 Public IPv4가 바뀔 수 있으므로 App에 Elastic IP를 연결하고, Route 53의 단일 Public Hosted Zone에서 서비스 Domain을 해당 주소로 연결합니다. Hosted Zone은 월 0.50달러, App의 Public IPv4는 3주 약 2.52달러이므로 고정된 접속 주소를 유지하기 위해 감수할 수 있는 비용이라고 판단했습니다. ([Route 53 요금](https://aws.amazon.com/route53/pricing/), [Public IPv4 요금](https://aws.amazon.com/vpc/pricing/))

사용자 요청은 Nginx의 80/443으로만 받으며 Frontend와 Backend Port는 App 내부에서만 연결합니다. 여담의 일반 화면/API 요청과 최대 150MB 업로드 요청은 필요한 Timeout이 다르고, 배포 전에는 진행 중인 업로드를 유지하면서 신규 업로드만 차단해야 합니다. 이 경로를 Nginx 한 곳에서 구분하여 Backend 설정을 바꾸지 않고 사용자 진입을 제어하기로 했습니다.

```text
사용자
  → Route 53
  → App Elastic IP
  → Nginx 80/443
      → Frontend
      → Backend
```

V1에는 요청을 넘겨받을 두 번째 App이 없으므로 Load Balancer를 추가해도 장애 대응이나 요청 분산 효과가 없다고 판단했습니다. 따라서 Nginx에서 TLS를 종료하고 무료 ACME 인증서를 사용합니다. 초기 비용을 줄이는 대신 인증서 발급과 갱신을 App에서 관리하는 부담은 감수하기로 했습니다. ([Let's Encrypt 안내](https://letsencrypt.org/getting-started/))

### 6.2 App만 공개하는 Security Group

| 대상 | Inbound | 여담 V1에서 허용한 이유 |
| --- | --- | --- |
| App EC2 | 80/443: 전체 인터넷 | 모바일 웹/Backend API 요청을 Nginx에서 수신 |
| App EC2 | 22: 기본 차단 | 긴급 복구 시에만 현재 공인 IP `/32` 임시 허용 |
| Worker EC2 | 8000: App Security Group | Backend의 AI 생성/상태 API 호출만 허용 |

Public Subnet 배치로 절약한 비용을 이유로 사진과 작업 기록의 접근 범위까지 넓히지는 않습니다. Frontend/Backend는 App 내부 Port로만 연결하고, MySQL은 App 내부 Backend만 접근합니다. Backend가 Worker의 8000번 FastAPI를 호출하되 Source를 App Security Group으로 제한하고, Worker API는 인터넷에 공개하지 않습니다. 결과적으로 인터넷에서 접근 가능한 대상은 Nginx의 80/443만 남습니다.

### 6.3 IAM 계정과 Session Manager 운영 접속

Cloud 담당자가 한 명이기 때문에 여러 운영 계정과 Bastion을 추가하는 것보다, 한 명의 접근 권한과 서버 접속 경로를 명확하게 제한하는 것이 중요하다고 판단했습니다. Root는 MFA를 적용해 계정 복구에만 사용하고, 실제 운영은 MFA가 적용된 관리자 IAM 계정으로 진행합니다.

EC2 두 대를 관리하기 위해 22번을 계속 공개하면 접속 위치가 바뀔 때마다 허용 IP와 SSH Key를 함께 관리해야 합니다. 여담의 개인 사진과 작업 기록을 가진 서버에 이 공개 경로를 유지할 필요가 없으므로 Session Manager를 기본 접속 수단으로 사용합니다. Session Manager를 사용할 수 없는 긴급 복구 상황에만 현재 공인 IP `/32`로 22번을 열고 작업 후 다시 닫습니다. ([Session Manager 안내](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html))

App과 Worker가 S3/Parameter Store에 접근할 때도 담당자의 Access Key를 서버에 복사하지 않습니다. App Role에는 원본 저장과 App Parameter 조회, Worker Role에는 처리 대상/결과 객체와 Worker Parameter 조회 권한만 부여합니다. 이를 통해 한 명의 개인 Key가 두 서버와 사진 저장소의 공통 자격 증명이 되는 상황을 피하기로 했습니다.

<br>

## 7. 컨테이너화 범위와 Docker Compose 선택

여담 V1은 3주 동안 실제 사용자에게 업로드와 AI 처리 결과를 확인받는 단계입니다. 이 기간에는 Frontend/Backend 코드와 AI 모델 환경이 함께 바뀔 가능성이 있지만, Nginx와 MySQL의 실행 환경을 같은 빈도로 교체할 필요성은 낮다고 판단했습니다. Cloud 담당자 한 명이 모든 실행 환경을 직접 복구해야 하므로, **변경되는 코드와 실행 환경을 함께 고정해야 하는 구성요소만 Container Image로 관리**하기로 했습니다.

### 7.1 구성요소별 컨테이너화 결정

**Frontend/Backend**

초기 사용자 반응에 따라 사진 선택/10장 단위 업로드/상태 조회 흐름이 바뀌면 Frontend와 Backend를 함께 수정하게 됩니다. 이때 Node/Java Runtime과 Library Version도 코드와 함께 달라질 수 있습니다. Host에 직접 배포하면 소스 코드는 되돌릴 수 있어도 변경된 실행 환경은 별도로 복구해야 하므로, 이전의 검증된 조합을 다시 만드는 시간이 길어집니다.

여담은 Backend 교체가 길어질수록 새로운 사진 업로드를 더 오래 막아야 합니다. 검증한 코드와 실행 환경을 각각 Image로 남기면 같은 FE/BE 조합을 바로 다시 실행할 수 있으므로, 배포와 복구 범위를 줄이는 데 더 적합하다고 판단했습니다. Container가 진행 중인 업로드를 자동으로 보존하거나 무중단 배포를 제공하는 것은 아니므로, 배포 전 신규 업로드 차단과 진행 중 요청 종료 절차는 별도로 유지합니다.

> **결정:** Frontend와 Backend를 각각 컨테이너화합니다.

**AI Worker**

V1은 SigLIP2의 CPU 처리 결과를 검증하는 단계라서 모델 코드와 Python/PyTorch/시스템 Library 조합이 함께 바뀔 가능성이 큽니다. 같은 사진을 처리하더라도 실행 환경이 달라져 결과가 흔들리면 초기 사용자가 기대하는 일관된 사진 정리를 확인하기 어렵습니다.

Python 가상환경만 사용하면 Host의 시스템 Library까지 별도로 맞춰야 합니다. 검증한 모델과 실행 환경을 하나의 Image로 보관하면 작업할 때만 켜는 Worker에서도 같은 조건을 다시 사용할 수 있으므로, AI Worker는 Container로 실행하기로 했습니다.

> **결정:** AI Worker를 컨테이너화합니다.

**Nginx**

Nginx는 V1에서 한 대뿐인 App의 HTTPS와 Routing을 담당합니다. 애플리케이션처럼 Runtime과 Library가 함께 자주 바뀌지 않고, 업로드 용량/Timeout/Routing 설정은 `KTB4-2nd-Cloud` Repository에서 Version을 관리할 수 있습니다. 이 범위는 Host Package와 설정 파일로도 재현할 수 있다고 판단했습니다.

Container로 통일하면 실행 형식은 같아지지만 인증서와 설정 Volume까지 Compose 배포 범위에 들어갑니다. 반대로 Host에서 실행하면 Frontend/Backend Container를 교체하는 동안에도 점검 응답과 신규 업로드 차단 경로를 유지할 수 있습니다. V1에서는 실행 형식 통일보다는 외부 진입점과 애플리케이션의 수명 주기를 분리하는 이점이 더 크다고 보았습니다.

> **결정:** Nginx는 App EC2의 Host에서 systemd로 실행합니다. Compose와 systemd를 함께 관리하고 Host Package Version을 별도로 기록해야 하는 부담은 감수합니다.

**MySQL**

MySQL에는 사용자/여행 정보와 Backend가 Polling 응답 및 완료 판단에 사용하는 작업 상태가 남기 때문에 애플리케이션을 교체해도 데이터가 보존되어야 합니다. 그러나 이 보존은 MySQL을 Container로 실행하는지가 아니라, 데이터 디렉터리를 별도 EBS에 두고 Backup하는 방식으로 결정됩니다. 같은 App EC2와 EBS를 사용한다면 Container와 Host 실행의 데이터 내구성/장애 범위는 같습니다.

Frontend/Backend/AI Worker는 초기 피드백에 따라 코드와 실행 환경을 함께 교체할 가능성이 크지만, 3주 V1에서 MySQL Engine과 Runtime을 같은 방식으로 반복 교체할 이유는 적습니다. Schema 변경은 Migration으로 적용할 수 있으므로 MySQL까지 Image로 관리하면 데이터 보존이 강화되기보다 Docker Daemon/Volume 연결이 DB 기동과 복구 절차에 추가됩니다. 현재는 별도 EBS에 데이터를 직접 연결하고 systemd로 MySQL을 기동하는 편이 관리할 범위를 줄인다고 판단했습니다.

> **결정:** MySQL은 App EC2의 Host에서 실행하고 데이터는 별도 EBS와 Backup으로 보존합니다. 애플리케이션 Container와 실행 방식이 달라지는 점은 감수합니다.

```text
App EC2
├─ Nginx: Host
├─ Frontend: Container
├─ Backend: Container
└─ MySQL: Host

Worker EC2
└─ AI Worker: Container
```

**혼합 실행 구조에서 얻은 것과 감수한 것**

App EC2에는 Host Nginx/MySQL과 Frontend/Backend Container가 함께 실행됩니다. 이 구성으로 애플리케이션은 Image 단위로 교체하면서, 업로드의 진입점과 작업 상태는 Docker 수명 주기에서 분리할 수 있습니다.

| 관점 | 얻은 것 | 감수한 것 |
| --- | --- | --- |
| 배포/복구 | Nginx/MySQL을 유지한 채 Frontend/Backend만 교체 가능 | Compose 전체를 한 번에 내리는 단순한 배포는 사용할 수 없음 |
| 자원 사용 | 별도 Nginx/DB Instance 비용 없이 App 한 대 활용 | 네 프로세스가 2 vCPU/4GiB를 공유하므로 업로드가 몰리면 Backend와 MySQL이 경쟁할 수 있음 |
| 운영 범위 | 애플리케이션은 Compose, 진입점과 DB는 systemd로 수명 주기 분리 | Cloud 담당자 한 명이 두 실행 방식과 설정을 관리해야 함 |
| 장애 범위 | Worker 장애가 업로드/조회로 번지지 않고 S3 원본/EBS 데이터는 실행 환경과 분리 | App EC2 장애 시 화면/API/Nginx/MySQL이 함께 중단됨 |

자원 경쟁은 Frontend/Backend Container의 CPU/메모리 상한과 MySQL의 Buffer Pool/Connection 제한으로 완화할 수 있지만 제거할 수는 없습니다. 특히 동시 업로드가 설계 기준인 2건을 넘으면 Backend의 네트워크/임시 파일 처리와 MySQL 응답이 같은 자원을 사용합니다.

V1에서는 Peak API RPS가 낮고 운영 기간도 3주이므로 Nginx와 DB를 각각 분리하는 비용보다 **두 Instance 안에서 원본과 작업을 보존하고, 무거운 AI 처리만 사용자 요청과 분리하는 것**을 우선했습니다. 이에 혼합 관리와 App 내부 자원 경쟁, 짧은 서비스 중단을 감수하기로 했습니다.

### 7.2 Docker Compose 선택과 App/Worker 구성 분리

Frontend와 Backend는 같은 App EC2에서 함께 교체하고 서로 통신해야 합니다. 두 Container의 Image Version/Network/환경 변수/재시작 조건을 하나의 배포 파일에 남기기 위해 `app-compose.yml`로 관리합니다. AI Worker는 별도 EC2에서 작업이 있을 때만 실행하므로 `worker-compose.yml`로 분리합니다. 실행 자원은 나뉘지만 같은 Compose 형식을 사용하여 Cloud 담당자가 관리할 배포 방식을 늘리지 않기로 했습니다.

Podman/Quadlet도 현재 Container를 실행할 수 있지만, Rootless 실행과 systemd 통합은 여담이 지금 해결해야 할 배포 재현성이나 초기 비용에 추가 이점을 주지 않는다고 판단했습니다. 반면 Docker Engine/Compose를 사용하면 App과 Worker의 배포 명령과 파일 형식을 동일하게 유지할 수 있습니다. Kubernetes는 자동 배치와 확장이 필요한 단계가 아니며, 현재 Container 세 개를 위해 Control Plane 운영 범위를 늘리는 쪽이 더 불리하다고 판단했습니다.

> **결정:** App과 Worker 모두 Docker Engine/Compose를 사용하되 Compose 파일은 실행 자원별로 분리합니다.

**검토한 실행 방식**

| 후보 | 여담 V1에서의 판단 |
| --- | --- |
| Docker Engine/Compose | App/Worker에 같은 파일 형식과 명령을 사용하며 현재 세 Container를 관리하기 충분함 |
| Podman/Quadlet | Rootless/systemd 통합이 가능하지만 Host Nginx/MySQL을 함께 운영하는 현재 구조에서는 별도 실행 방식을 도입할 이점이 작음 |
| 개별 실행 | 가능하지만 Network/환경 변수/재시작/Version 정보가 명령과 Script에 나뉨 |
| Kubernetes | 다중 Worker 배치/자동 복구/확장에는 유리하지만 EC2 두 대와 한 명의 운영 인력에는 관리 범위가 큼 |

<br>

## 8. Docker Compose 배포 구성

5~6번에서 EC2 Network와 외부 진입 경로를 정했고, 7번에서 App/Worker의 Compose를 분리했습니다. 이제 Container를 다시 실행하거나 EC2를 재시작해도 같은 데이터/설정/Image Version으로 복구할 수 있도록 실제 배포 구성을 정했습니다.

### 8.1 Volume과 데이터 저장 위치

| 대상 | 저장 위치 | 수명 |
| --- | --- | --- |
| Frontend | 영구 Volume 없음 | Container와 함께 교체 |
| Nginx/Backend 업로드 임시 파일 | App Root gp3 30GiB | S3 저장 후 삭제 |
| MySQL | 별도 gp3 10GiB | App/Container 교체와 무관하게 보존 |
| Worker 모델/임시 파일 | Worker Root gp3 30GiB | 처리 후 임시 파일 삭제 |
| 원본/결과 이미지 | Private S3 | 실행 자원과 분리해 보존 |

동시 업로드 기준은 `150MB × 2건 = 약 300MB`입니다. 전송 중인 묶음만 App Root Volume에 임시 저장하고 S3 저장 후 삭제하므로 30GiB 안에서 처리할 수 있다고 판단했습니다. 반면 원본은 3주 동안 약 142GB까지 늘고 Worker도 함께 읽어야 하므로 특정 EC2의 EBS에 누적하지 않고 S3에 보존합니다.

MySQL 데이터는 검증 상한에서도 약 1.8GB이지만 작업 상태를 복구하려면 애플리케이션 교체 후에도 남아야 합니다. 이에 App Root와 별도의 10GiB EBS에 저장하여 Frontend/Backend 배포와 수명 주기를 분리합니다.

### 8.2 환경 변수와 Secret 전달

여담은 App과 Worker EC2에 각자 필요한 S3와 실행 설정을 전달해야 하며, Worker는 작업에 따라 중지와 실행을 반복합니다. 담당자 PC와 배포 Script에 `.env` 사본을 나눠 보관하면 EC2를 다시 구성할 때 값이 누락되거나 서로 달라질 수 있습니다.

따라서 두 EC2가 필요한 값을 같은 위치에서 가져오도록 Parameter Store를 운영 원본으로 사용합니다. V1에서 관리할 Secret은 DB 비밀번호/OAuth Secret/GHCR PAT 정도이므로, 자동 Rotation을 위한 Secrets Manager보다 Standard Parameter 범위에서 비용 없이 관리하는 이점이 더 크다고 판단했습니다. ([Parameter Store 요금](https://aws.amazon.com/systems-manager/pricing/))

- 일반 설정: Parameter Store `String`
- 비밀번호/OAuth Secret/GHCR PAT: Parameter Store `SecureString`
- S3/Parameter Store 접근: 장기 Access Key 대신 EC2 Instance Role
- Compose: 실제 값이 아닌 변수 이름만 기록

### 8.3 Container Restart/종료 정책

Frontend/Backend가 Host 재시작 후 자동으로 올라오지 않으면 사용자의 업로드와 기존 여행 조회가 운영자 개입 전까지 모두 막힙니다. 점검을 위해 명시적으로 중지한 경우만 제외하고 다시 실행되도록 `unless-stopped`를 사용합니다. Backend는 최대 150MB 요청 한 건의 전송에 약 60초가 걸리는 점을 반영해 종료 대기시간을 90초로 둡니다. 여행 전체 업로드는 배포 전 신규 접수 차단과 진행 중 요청 종료로 보호합니다.

Worker는 현재 요청을 마치면 EC2를 끄기 위해 정상 종료해야 하므로 `unless-stopped`를 적용하지 않습니다. 오류로 종료된 경우에만 최대 세 번 다시 실행하도록 `on-failure:3`을 사용합니다. 계획된 종료에서는 최대 처리시간 373초보다 긴 7분 동안 현재 작업을 마치게 합니다. 강제 종료된 진행 작업은 유실될 수 있으며 V1에서는 자동 이어받기를 보장하지 않습니다. 다만 S3 원본과 MySQL 작업 상태는 남겨 재처리 판단의 근거로 사용합니다.

```yaml
frontend:
  restart: unless-stopped

backend:
  restart: unless-stopped
  stop_grace_period: 90s

worker:
  restart: on-failure:3
  stop_grace_period: 7m
```

Host의 Nginx/MySQL은 systemd로 기동합니다.

### 8.4 Image Registry와 Tag 정책

V1에서 Image를 받는 대상은 App/Worker EC2 두 대이고 Source Repository도 GitHub의 세 Repository로 나뉘어 있습니다. ECR의 Instance Role 인증은 Pull 주체가 많아질수록 유리하지만, 현재는 GitHub의 코드와 배포 Image를 한 곳에서 Version별로 확인하는 편이 배포 조합을 추적하기 쉽습니다. 따라서 Frontend/Backend/Worker Image는 GHCR Private Package에 저장하고, 두 EC2가 공유할 `read:packages` 전용 PAT 하나를 Parameter Store에 보관합니다. ([GitHub Packages 요금](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-packages/about-billing-for-github-packages), [Amazon ECR 요금](https://aws.amazon.com/ecr/pricing/))

Host Nginx의 Package Version과 여담의 Routing/업로드 설정은 `KTB4-2nd-Cloud` Repository에서 관리합니다.

Tag는 `latest` 대신 Git Commit SHA를 사용합니다. 여담은 Frontend/Backend가 함께 바뀌고 Worker는 별도 시점에 바뀔 수 있으므로, 각 Compose에 배포한 SHA를 남겨 현재 실행 조합과 되돌릴 Version을 구분합니다.

```text
ghcr.io/{organization}/yeodam-frontend:sha-<commit>
ghcr.io/{organization}/yeodam-backend:sha-<commit>
ghcr.io/{organization}/yeodam-ai-worker:sha-<commit>
```

GHCR를 선택하면 AWS Role만으로 인증할 수 없고 PAT를 별도로 보관해야 합니다. V1에서는 두 EC2에 제한된 Pull Token 하나를 관리하는 부담을 감수합니다. EC2 수가 늘어 같은 PAT를 여러 실행 자원에 배포하거나 ECS/Auto Scaling으로 전환하면 Instance Role을 사용할 수 있는 ECR로 옮깁니다.

<br>

## 9. 최종 아키텍처

### 9.1 서비스 실행 아키텍처

사용자 요청은 App EC2에서 받고, CPU를 오래 사용하는 AI 처리는 별도 Worker EC2에서 실행합니다. Backend는 Worker의 Private FastAPI를 동기로 호출하고, Worker는 S3 원본을 읽어 처리합니다. MySQL 작업 테이블은 FE Polling에 응답할 상태와 최종 결과를 보존하며 Worker가 직접 조회하지 않습니다. AI 호출 한 건이 오래 걸리거나 실패해도 연산 자원을 분리했기 때문에 App은 다른 사용자의 새 업로드와 기존 여행 조회를 계속 처리할 수 있습니다.

![여담 V1 서비스 실행 아키텍처](./assets/architecture/v1-runtime-architecture.png)

### 9.2 EC2 + Docker Compose 배포 아키텍처

App EC2에서는 Frontend/Backend만 `app-compose.yml`과 `app-network`로 관리하고 Nginx/MySQL은 Host의 systemd에서 실행합니다. Worker EC2는 `worker-compose.yml`로 AI Worker만 관리합니다. 그림에는 각 Container의 Port/Restart 정책, Host와 Volume의 관계, GHCR Image와 Parameter Store 설정이 실제 실행 자원에 전달되는 범위를 표시했습니다.

![여담 V1 Docker Compose 배포 아키텍처](./assets/architecture/v1-compose-deployment-architecture.png)

<br>

## 10. 현재 구조의 한계

V1에서는 3주간의 초기 운영 비용을 줄이면서 사진 업로드와 AI 처리 흐름을 검증하는 것을 우선했습니다. 이에 App EC2와 Worker EC2 두 대만 사용하고, 낮은 부하에서는 별도 Queue나 관리형 DB 없이 운영할 수 있는 구조를 선택했습니다.

현재 구조는 V1 예상 규모에서 운영할 수 있다고 판단했지만, 사용자와 업로드량이 증가하면 다음 문제가 순서대로 나타날 수 있습니다.

### 10.1 App을 경유하는 대량 이미지 업로드

V1에서는 사진을 10장씩 Backend로 전송하고 Backend가 S3에 저장합니다. 이 방식은 업로드 검증과 저장 처리를 Backend에서 통제하기 쉽지만, 평균 1.2GB의 사진 전송이 App EC2의 네트워크와 임시 저장 공간을 사용합니다.

현재 설계 기준인 동시 업로드 2명까지는 App의 2 vCPU/4GiB와 Root gp3 안에서 처리 가능한 범위로 보았습니다. 하지만 동시 업로드가 반복해서 2명을 넘으면 일반 API RPS가 낮더라도 업로드 연결과 임시 파일 처리가 App 자원을 점유합니다. 이때 사진을 올리는 사용자뿐 아니라 기존 여행을 조회하는 사용자도 느린 응답을 경험할 수 있습니다.

### 10.2 App과 MySQL의 자원 및 장애 범위 공유

V1에서는 DB 부하가 작고 운영 기간이 짧으므로 MySQL을 App EC2의 Host에서 실행하고 데이터만 별도 EBS와 Backup으로 보존합니다. App EC2의 컴퓨팅 장애가 발생해도 EBS의 작업 상태가 바로 사라지는 것은 아니지만, 복구할 때까지 화면/API/MySQL이 함께 중단됩니다.

사용자가 늘어나면 Backend의 업로드 처리와 MySQL의 작업 상태 조회 및 결과 저장이 같은 CPU와 메모리를 사용합니다. 이때 MySQL 응답 지연은 일반 조회뿐 아니라 FE Polling 응답과 AI 완료 결과의 반영도 늦출 수 있습니다.

### 10.3 동기 AI 호출과 단일 AI Worker

V1의 CPU Worker는 최대 사진 200장을 약 373초에 처리하므로 시간당 처리량은 약 9.6건입니다. 예상 규모의 피크 작업 유입은 시간당 약 4건이므로 Worker 한 대가 처리할 수 있다고 판단했습니다.

하지만 Backend는 AI 최종 결과가 돌아올 때까지 최대 373초 동안 생성 요청을 유지합니다. Worker가 처리 중일 때 다음 요청이 겹치거나 AI가 중단되면 긴 연결과 Timeout이 Backend에 남고, 진행 중인 작업도 유실될 수 있습니다. MySQL 상태 테이블은 이 작업을 다른 Worker에게 전달하거나 자동으로 재시도하지 않습니다.

예상 규모에서는 이 한계를 감수할 수 있지만, 작업이 몰리기 시작하면 Worker 처리량뿐 아니라 Backend의 장기 연결과 실패 후 재처리도 함께 문제가 됩니다. 이 시점에는 상태 조회용 테이블을 비동기 작업 대기열로 확장할지, 별도 Queue로 작업 전달을 분리할지 다시 판단해야 합니다.

### 10.4 여러 EC2의 배포 상태 관리

V1은 App/Worker EC2 두 대와 Container 세 개뿐이므로 Cloud 담당자 한 명이 Compose 파일과 실행 상태를 직접 관리할 수 있다고 판단했습니다.

하지만 App이나 Worker를 여러 대로 늘리면 동일한 Image Version/환경 변수/Secret을 각 EC2에 맞춰 배포하고, 장애가 발생한 서버를 직접 찾아 복구해야 합니다. 이 시점부터는 Compose의 단순함보다 한 명이 관리해야 하는 서버별 상태가 더 빠르게 늘어나기 때문에 관리의 어려움이 증가합니다.

### 10.5 배포 중단

V1은 피크 시간에도 여행 생성 세션이 약 4건이므로, 새 업로드를 잠시 차단하고 진행 중인 업로드가 끝난 뒤 Frontend/Backend를 교체할 수 있다고 판단했습니다.

사용자가 늘어나 항상 누군가 사진을 업로드하는 상태가 되면 배포를 위해 업로드를 비우기 어려워지고, 배포를 미루거나 더 많은 사용자의 업로드를 차단해야 합니다.

업로드가 없는 배포 시간을 확보하기 어려워지면 App 실행 자원을 추가한 뒤 Rolling 또는 Blue/Green 방식으로 전환해야 합니다.
