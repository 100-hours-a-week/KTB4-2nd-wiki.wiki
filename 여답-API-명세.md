# 여담 AI 서버 API 명세

- 작성일: 2026-09-02
- 작성: AI 파트
- 기준: ERD DDL 정합 반영 (2026-09-02)
- 식별자와 필드명은 **ERD 컬럼명을 따른다**. §0 매핑표 참조

---

## 0. ERD 매핑

API 필드명은 ERD 컬럼명을 그대로 사용한다. 백엔드가 별도 매핑 코드를 작성하지 않아도 되게 하기 위함이다.

| API 필드 | ERD | 비고 |
| --- | --- | --- |
| `trip_attachment_id` | `trip_attachments.trip_attachment_id` | 사진 식별자 |
| `analyze_storage_key` | `trip_attachments.analyze_storage_key` | **AI 분석용 사본 키.** AI가 받는 유일한 스토리지 키 |
| `region_origin` | `trip_attachments.region_origin` | EXIF · INFERRED · UNKNOWN |
| `issue` | `trip_attachments.issue` | NONE · UNCLEAR_LOCATION · BLURRY · DUPLICATED |
| `evaluation` | `trip_attachments.evaluation` | 품질 점수. 썸네일 선정용 |
| `taken_at` · `latitude` · `longitude` | `trip_attachments.*` | |
| `visit_id` | — | 응답 내에서만 유효한 임시 식별자 |
| `matched_trip_place_id` | `trip_detail_places.trip_place_id` | 재처리 시 기존 폴더 대응 |
| `started_at` · `ended_at` · `order_number` | `trip_detail_places.*` | **컬럼 추가 필요** |
| `place_name` | `trip_detail_places.place_name` | AI는 `null` 반환 |
| `representative_attachment_id` | — | 백엔드가 사본 키를 조회해 `thumbnail_key`에 저장 |

**AI가 반환하지 않는 것** — `classification_status`는 백엔드가 유도한다.

| AI 결과 | `classification_status` |
| --- | --- |
| `visits[].attachments`에 포함 | `ACTIVE` |
| `unclassified` | `DISCARDED` |
| `failed` | `UNCLASSIFIED` 유지 |

---

## 1. 공통 규약

### 기본 정보

| 항목 | 값 |
| --- | --- |
| Base URL (개발) | **미정** — 클라우드 협의 필요 |
| Base URL (운영) | **미정** |
| 프로토콜 | HTTP + JSON |
| 문자 인코딩 | UTF-8 |
| 경로 접두어 | 없음. 필요 시 `/v1` 도입 검토 |
| OpenAPI 문서 | `/docs` (FastAPI 자동 생성) |

### 인증

**미정** — 클라우드 담당과 협의 필요. 후보는 아래와 같다.

| 방식 | 비고 |
| --- | --- |
| 내부망 제한 | 같은 VPC·compose 네트워크에서만 접근. 별도 토큰 불필요 |
| 고정 API 키 | `Authorization: Bearer {token}` 헤더 |

AI 서버는 사용자 인증을 수행하지 않는다. **백엔드만 호출하는 내부 서비스**이며, 사용자 식별은 요청 본문의 `user_id`로 전달받는다.

### 시각 표기 — 반드시 지킬 것

| 항목 | 규약 |
| --- | --- |
| 형식 | ISO 8601, **오프셋 포함** |
| 예시 | `2026-10-12T06:14:00+09:00` |
| 타임존 | **KST(+09:00) 고정** |
| 날짜 전용 | `2026-10-12` (오프셋 없음) |

**오프셋 없는 시각 문자열은 주고받지 않는다.** EXIF의 `DateTimeOriginal`에는 타임존 정보가 없어 AI가 KST로 해석해 붙이며, 백엔드가 이를 UTC로 재해석하면 9시간이 어긋나 클러스터링 결과가 통째로 달라진다.

### HTTP 상태 코드

| 코드 | 의미 | 사용처 |
| --- | --- | --- |
| 200 | 조회·검색 성공 | 작업 실패(`status: FAILED`) 포함 |
| 202 | 작업 접수 | 정리·스토리 생성 |
| 400 | 요청 형식 오류 | JSON 파싱 실패 |
| 404 | 대상 없음 | 존재하지 않는 `task_id` |
| 409 | 중복 작업 | 동일 멱등성 키의 작업이 진행 중 |
| 422 | 검증 실패 | 사진 0장·200장 초과·필드 누락 |
| 429 | 처리 한도 초과 | 동시 처리 + 대기열 포화 |
| 500 | 서버 내부 오류 | 예상하지 못한 예외 |
| 503 | 준비되지 않음 | 모델 로딩 미완료 |

**작업의 실패는 5xx가 아니다.** `GET /tasks/{task_id}`는 조회가 성공하면 200을 반환하고, 작업의 성패는 본문의 `status`로 판단한다. 전송 계층의 오류와 도메인 상태를 분리하기 위함이며, 이로써 클라이언트가 5xx 재시도 로직과 작업 실패 처리를 혼동하지 않는다.

### 오류 응답 형식

```json
{
  "error": {
    "code": "TIMEOUT",
    "message": "처리 시간 상한을 초과했습니다.",
    "detail": null
  }
}
```

| 코드 | 상황 |
| --- | --- |
| `INVALID_REQUEST` | 필드 누락·형식 오류 |
| `TOO_MANY_ATTACHMENTS` | 200장 초과 |
| `DUPLICATE_TASK` | 동일 작업 진행 중 (409와 함께 기존 `task_id` 반환) |
| `RATE_LIMITED` | 동시 처리 한도 초과 |
| `MODEL_NOT_READY` | 모델 로딩 미완료 |
| `TIMEOUT` | 처리 시간 상한 초과 |
| `DOWNLOAD_FAILED` | S3 접근 실패 (작업 전체 실패 시) |
| `INTERNAL_ERROR` | 그 외 |

### 식별자 규칙

| 식별자 | 발급 | 유효 범위 |
| --- | --- | --- |
| `trip_id` · `trip_attachment_id` · `trip_place_id` | 백엔드 | 영속 |
| `task_id` | AI (UUID v4) | 작업 생명주기 |
| `visit_id` | AI (`v1`, `v2` …) | **해당 응답 내에서만** |

`visit_id`는 저장하지 않는다. 영속 식별자는 `trip_place_id`이며, 재처리 시 `matched_trip_place_id`로 대응 관계를 전달한다.

---

## 2. 공통 열거형

```python
class RegionOrigin(str, Enum):
    EXIF = "EXIF"          # 사진 원본 GPS
    INFERRED = "INFERRED"  # AI가 추론한 좌표 (앵커 매칭 + 시간 보간)
    UNKNOWN = "UNKNOWN"    # 위치 판별 실패


class OffsetStatus(str, Enum):
    APPLIED = "APPLIED"        # 카메라 시계 오프셋 추정 성공, 적용함
    REJECTED = "REJECTED"      # 신뢰도 미달, 미적용 (해당 사진 전량 미분류)
    NOT_NEEDED = "NOT_NEEDED"  # 보정 대상 사진 없음


class AttachmentIssue(str, Enum):
    NONE = "NONE"
    UNCLEAR_LOCATION = "UNCLEAR_LOCATION"
    BLURRY = "BLURRY"
    DUPLICATED = "DUPLICATED"


class FailReason(str, Enum):
    DOWNLOAD_FAILED = "DOWNLOAD_FAILED"
    DECODE_FAILED = "DECODE_FAILED"
    UNSUPPORTED_FORMAT = "UNSUPPORTED_FORMAT"


class TaskStatus(str, Enum):
    QUEUED = "QUEUED"          # 대기열
    PROCESSING = "PROCESSING"  # 처리 중
    COMPLETED = "COMPLETED"    # 완료
    FAILED = "FAILED"          # 실패
    CANCELED = "CANCELED"      # 취소


class ProcessStep(str, Enum):
    DOWNLOADING = "DOWNLOADING"    # S3 다운로드 · 디코딩
    PARSING_EXIF = "PARSING_EXIF"  # EXIF 파싱
    FILTERING = "FILTERING"        # 블러 · 중복 판정
    EMBEDDING = "EMBEDDING"        # 임베딩 계산
    MATCHING = "MATCHING"          # 앵커 매칭 · 좌표 보간
    CLUSTERING = "CLUSTERING"      # 세그먼트 · DBSCAN
    FINALIZING = "FINALIZING"      # 대표컷 선정 · 결과 조립


class StoryStep(str, Enum):
    SELECTING = "SELECTING"             # 사진 선별
    BUILDING_FACTS = "BUILDING_FACTS"   # 사실 테이블 구성
    GENERATING = "GENERATING"           # LLM 생성
    VERIFYING = "VERIFYING"             # 사실 검증


class StoryMood(str, Enum):
    PLAIN = "PLAIN"            # 담백하게
    EMOTIONAL = "EMOTIONAL"    # 감성적으로
    HUMOROUS = "HUMOROUS"      # 유머러스하게
    CALM = "CALM"              # 차분하게
    LITERARY = "LITERARY"      # 문학적으로
```

`ProcessStep`은 프론트 로딩 화면의 단계 표시에 사용한다. 값이 추가될 수 있으므로 프론트는 알 수 없는 값을 받으면 기본 문구로 처리한다.

---

## 3. POST /trips/{trip_id}/process

사진 정리를 시작하고 작업 ID를 즉시 반환한다.

**경로 파라미터**

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| trip_id | int | 백엔드의 여행 ID |

### 요청 본문

```json
{
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "hinted_places": ["제주도"],
  "attachments": [
    {
      "trip_attachment_id": 301,
      "analyze_storage_key": "trips/77/analyze/new001.jpg"
    },
    {
      "trip_attachment_id": 101,
      "analyze_storage_key": "trips/77/analyze/a1b2c3.jpg",
      "taken_at": "2026-10-12T06:14:00+09:00",
      "latitude": 33.4580,
      "longitude": 126.9423,
      "region_origin": "EXIF"
    }
  ],
  "existing_visits": [
    {
      "trip_place_id": 5001,
      "latitude": 33.4580,
      "longitude": 126.9423,
      "started_at": "2026-10-12T06:14:00+09:00",
      "ended_at": "2026-10-12T07:30:00+09:00"
    }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| trip_name | string(1~10) | O | 여행 이름 |
| period | object | X | 여행 기간. 클러스터링 시간 범위 제한에 사용 |
| hinted_places | string[] (항목 1~40자, 최대 10개) | X | 사용자가 입력한 장소. **힌트로만 사용하며 강제하지 않음** |
| attachments | object[] (1~200) | O | **처리 대상 사진 전체 목록** |
| attachments[].trip_attachment_id | int | O | 백엔드가 부여한 사진 ID |
| attachments[].analyze_storage_key | string(1~500) | O | **AI 분석용 사본 키.** 긴 변 1024px, EXIF 보존 |
| attachments[].taken_at | datetime | X | **재처리 시 백엔드가 채움.** 비어 있으면 신규 사진 |
| attachments[].latitude | float | X | 재처리 시 백엔드가 채움 |
| attachments[].longitude | float | X | 재처리 시 백엔드가 채움 |
| attachments[].region_origin | RegionOrigin | X | 재처리 시 백엔드가 채움 |
| existing_visits | object[] | X | **재처리 시에만.** 기존 방문 정보 |
| existing_visits[].trip_place_id | int | O | 백엔드의 영속 방문 식별자 |

### AI가 읽는 이미지

AI는 원본이 아니라 **리사이즈 사본만 읽는다.** 프론트가 업로드 시 원본과 사본을 함께 S3에 올리므로, AI 호출 시점에 사본이 항상 존재한다.

**요청에는 `analyze_storage_key` 하나만 전달한다.** 원본 키는 AI가 사용하지 않으므로 받지 않는다. UI 미리보기용 `preview_storage_key`와는 별개 파일이다.

### 요청에 포함할 사진의 조건 — 백엔드 담당

`trip_attachments.analyze_storage_key`는 ERD상 `NULL`을 허용하고, `files.upload_status`는 `PENDING`으로 시작한다. 따라서 백엔드는 아래 조건을 만족하는 사진만 요청에 담는다.

```sql
WHERE f.upload_status = 'READY'
  AND a.analyze_storage_key IS NOT NULL
  AND a.deleted_at IS NULL
```

업로드가 완료되지 않은 사진이 포함되면 AI가 422를 반환한다. 업로드 진행 중에 정리를 시작하는 흐름이라면 **전체 업로드 완료 후 호출**해야 한다.

| 항목 | 값 |
| --- | --- |
| 규격 | 긴 변 1024px, JPEG 품질 85 |
| **EXIF** | **반드시 보존** |
| 원본 용도 | 사용자 표시·다운로드 전용. AI는 사용하지 않음 |

원본 200장은 약 660MB, 사본은 약 36MB다. AI가 원본을 읽으면 다운로드와 디코딩 시간이 수 배로 늘어난다.

> **EXIF가 제거된 사본은 사용할 수 없다.** 이미지 처리 라이브러리 상당수가 리사이즈 과정에서 EXIF를 제거하는데, 촬영 시각과 GPS가 사라지면 클러스터링이 동작하지 않는다. `ImageOps.exif_transpose()` 등으로 회전만 픽셀에 적용하고 나머지 태그는 유지해야 한다.

### 신규 사진과 기존 사진의 구분

`taken_at`이 **비어 있으면 신규 사진**으로 간주해 S3에서 내려받아 EXIF를 파싱한다. 채워져 있으면 기존 사진으로 보고 다운로드를 생략한다.

> **EXIF 파싱 주체는 변경되지 않는다.** 백엔드가 EXIF를 직접 읽는 것이 아니라, **AI가 이전 응답에서 반환했던 값을 그대로 되돌려 보내는 것**이다. EXIF 파싱은 여전히 AI 단독 책임이다.

### 재처리 정책

사진이 추가되면 **항상 전체 재클러스터링**한다. 증분 배정은 구현하지 않는다.

- 기존 사진의 좌표·시각을 요청에서 받으므로 재다운로드가 발생하지 않음
- 클러스터링은 좌표 계산이므로 200장이어도 1초 미만
- 새 사진이 기존 두 그룹을 이어주는 경우까지 자동으로 교정됨

`hinted_places`를 강제하지 않는 이유: 사용자가 방문지를 빠뜨릴 수 있고, 실제 위치의 근거는 GPS다. 지명 후보 매칭과 검증에만 사용한다.

### 재처리 시 폴더 정리 — 백엔드 담당

AI 응답을 반영한 뒤, **연결된 사진이 0개인 `trip_detail_places`를 soft delete**한다.

```sql
UPDATE trip_detail_places SET deleted_at = NOW()
WHERE trip_id = :trip_id
  AND deleted_at IS NULL
  AND trip_place_id NOT IN (
    SELECT DISTINCT trip_place_id FROM trip_attachments
    WHERE trip_id = :trip_id AND trip_place_id IS NOT NULL
      AND deleted_at IS NULL
  );
```

**연결된 사진은 `ACTIVE`와 `DISCARDED`를 모두 센다.**

| 상태 | 폴더를 유지해야 하는 이유 |
| --- | --- |
| `ACTIVE` | 폴더에 표시되는 사진 |
| `DISCARDED` | **복구 시 돌아갈 자리가 필요** |
| `UNCLASSIFIED` (failed) | 기존 `trip_place_id`를 유지하므로 폴더도 자동 보존 |

**AI 응답에 해당 `trip_place_id`가 나타났는지로 판단하지 않는다.** 다운로드 실패 등으로 클러스터가 일시적으로 만들어지지 않은 경우를 영구 삭제로 처리하면, 다음 재처리에서 새 `trip_place_id`로 부활해 사용자의 폴더 설정이 소실된다. 실패는 일시적이고 삭제는 영구적이므로 판단 기준을 사진 수로 둔다.

### 응답 (202 Accepted)

```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "QUEUED",
  "total_attachments": 2
}
```

### 오류

| 코드 | 상황 |
| --- | --- |
| 409 | 동일 여행·동일 사진 집합의 작업이 이미 진행 중 (기존 task_id 함께 반환) |
| 422 | 사진 0장, 200장 초과, 필드 누락 |
| 429 | 동시 처리 한도 초과 |
| 503 | 모델 로딩 미완료 |

---

## 4. GET /tasks/{task_id}

작업 상태를 조회한다. 프론트 로딩 화면의 폴링 대상이다. 권장 폴링 주기 2초.

### 응답 — 처리 중 (200)

```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "PROCESSING",
  "progress": { "done": 45, "total": 128 },
  "current_step": "EMBEDDING",
  "step_index": 3,
  "step_total": 7,
  "result": null,
  "error": null
}
```

### 응답 — 정리 완료 (200)

```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "COMPLETED",
  "progress": { "done": 128, "total": 128 },
  "current_step": null,
  "started_at": "2026-10-12T06:14:00+09:00",
  "ended_at": "2026-10-12T08:40:00+09:00",
  "result": {
    "visits": [
      {
        "visit_id": "v1",
        "matched_trip_place_id": 5001,
        "order_number": 1,
        "place": { "latitude": 33.4580, "longitude": 126.9423, "place_name": null },
        "started_at": "2026-10-12T06:14:00+09:00",
        "ended_at": "2026-10-12T07:30:00+09:00",
        "attachments": [
          {
            "trip_attachment_id": 101,
            "taken_at": "2026-10-12T06:14:00+09:00",
            "latitude": 33.4580,
            "longitude": 126.9423,
            "region_origin": "EXIF",
            "evaluation": 74
          },
          {
            "trip_attachment_id": 102,
            "taken_at": "2026-10-12T06:31:00+09:00",
            "latitude": 33.4582,
            "longitude": 126.9420,
            "region_origin": "INFERRED",
            "evaluation": 91
          }
        ],
        "representative_attachment_id": 102
      },
      {
        "visit_id": "v2",
        "matched_trip_place_id": null,
        "order_number": 2,
        "place": { "latitude": 33.4996, "longitude": 126.5312, "place_name": null },
        "started_at": "2026-10-12T08:00:00+09:00",
        "ended_at": "2026-10-12T08:40:00+09:00",
        "attachments": [
          {
            "trip_attachment_id": 110,
            "taken_at": "2026-10-12T08:00:00+09:00",
            "latitude": 33.4996,
            "longitude": 126.5312,
            "region_origin": "EXIF",
            "evaluation": 68
          }
        ],
        "representative_attachment_id": 110
      }
    ],
    "unclassified": [
      {
        "trip_attachment_id": 210,
        "issue": "UNCLEAR_LOCATION",
        "visit_id": null,
        "taken_at": null,
        "latitude": null,
        "longitude": null,
        "region_origin": "UNKNOWN",
        "evaluation": null,
        "duplicate_of_attachment_id": null
      },
      {
        "trip_attachment_id": 211,
        "issue": "BLURRY",
        "visit_id": "v1",
        "taken_at": "2026-10-12T06:20:00+09:00",
        "latitude": 33.4580,
        "longitude": 126.9423,
        "region_origin": "EXIF",
        "evaluation": 31,
        "duplicate_of_attachment_id": null
      },
      {
        "trip_attachment_id": 212,
        "issue": "DUPLICATED",
        "visit_id": "v2",
        "taken_at": "2026-10-12T08:01:00+09:00",
        "latitude": 33.4996,
        "longitude": 126.5312,
        "region_origin": "EXIF",
        "evaluation": 55,
        "duplicate_of_attachment_id": 110
      }
    ],
    "failed": [
      { "trip_attachment_id": 230, "reason": "DOWNLOAD_FAILED" }
    ],
    "offset_status": "APPLIED",
    "offset_seconds": -32400
  },
  "error": null
}
```

### 응답 구조 설명

1. **`visits`는 "장소"가 아니라 "방문" 단위다.** 같은 장소를 1일차와 3일차에 방문했다면 visit 2건으로 나온다. 화면에서 합쳐 보여줄지는 프론트가 결정한다.

2. **`visits[].attachments`는 사진별 시각·좌표를 포함한다.** 백엔드는 이 값으로 `trip_attachments.taken_at`과 좌표 컬럼을 채운다. 카메라 사진의 보정된 시각과 추론된 좌표는 **AI만 산출 가능**하므로 이 응답이 유일한 출처다.

3. **`region_origin`는 좌표의 출처를 표시한다.**

   | 값 | 의미 | 신뢰도 |
   | --- | --- | --- |
   | `EXIF` | 사진 원본 GPS | 높음 |
   | `INFERRED` | AI가 앵커 매칭 + 시간 보간으로 산출 | 추정값. 사용자 수정 여지 필요 |
   | `UNKNOWN` | 위치 판별 실패 | 좌표 없음 |

4. **`matched_trip_place_id`는 재처리 시 기존 방문과의 대응을 표시한다.** `null`이면 새로 생성된 방문이다. 백엔드는 이 값으로 폴더를 유지한 채 사진만 갱신한다.

5. **`order_number`는 방문 순서다.** `started_at` 기준 1부터 부여한다. 스토리 생성 시 서술 순서가 되며, 백엔드가 `trip_detail_places`에 저장한다.

6. **`evaluation`은 품질 점수다.** 선명도와 해상도로 산출한 0~100 정수이며, 방문 내 최고값을 가진 사진이 `representative_attachment_id`가 된다. 미분류 사진에도 부여해 사용자가 복구했을 때 정렬 기준으로 쓸 수 있게 한다.

7. **`place.place_name`은 항상 `null`이다.** 좌표→지명 변환은 백엔드가 처리한다.

8. **`unclassified`와 `failed`는 다르다.**
   - `unclassified` — 정상 처리했으나 폴더에 배정하지 않기로 판정한 사진. "검토 필요" 화면에 표시되며 오류가 아니다
   - `failed` — 다운로드 실패 등 처리 자체가 불가능했던 사진. `trip_attachments.issue`에 저장하지 않는다

9. **`unclassified[].visit_id`의 필수 조건**

   | issue | visit_id | 복구 동작 |
   | --- | --- | --- |
   | `BLURRY` | **반드시 채움** | 해당 방문 폴더로 즉시 복구 |
   | `DUPLICATED` | **반드시 채움** | 해당 방문 폴더로 즉시 복구 |
   | `UNCLEAR_LOCATION` | `null` | 사용자가 장소를 지정해야 함 |

   `BLURRY`·`DUPLICATED`는 위치를 알면서 걸러낸 사진이므로 복구 대상 폴더가 존재한다. 이 값이 비면 복구 기능이 동작하지 않는다.

10. **`unclassified` 사진도 시각·좌표를 포함한다.** 미배정 사진 역시 `trip_attachments` 테이블의 행이므로 `taken_at`과 좌표를 저장해야 한다.

11. **`offset_status`는 카메라 시계 오프셋 추정 결과다.**

   | 값 | 프론트 안내 |
   | --- | --- |
   | `APPLIED` | 별도 안내 없음 |
   | `REJECTED` | "카메라 사진의 촬영 시각을 확인하지 못해 위치를 찾지 못했습니다" |
   | `NOT_NEEDED` | 별도 안내 없음 |

   `REJECTED`인 경우 해당 카메라 사진이 전량 `UNCLEAR_LOCATION`으로 반환된다. AI 처리 실패가 아니므로 오류 문구와 구분해야 한다.

12. **`representative_attachment_id`는 `evaluation`이 가장 높은 사진의 식별자**다. 백엔드는 이 사진의 스토리지 키를 조회해 `trip_detail_places.thumbnail_key`에 저장한다.

13. **부분 실패를 허용한다.** 일부 사진이 실패해도 나머지 결과를 정상 반환한다.

### 응답 — 실패 (200)

```json
{
  "task_id": "b7f3c9e1-...",
  "status": "FAILED",
  "progress": { "done": 12, "total": 128 },
  "result": null,
  "error": { "code": "TIMEOUT", "message": "처리 시간 상한을 초과했습니다." }
}
```

작업이 실패해도 HTTP 상태는 200이다. 조회 자체는 성공했기 때문이다. 작업의 성패는 `status` 필드로 판단한다.

### ERD 저장 상태 매핑

| AI `TaskStatus` | `trips.processing_status` |
| --- | --- |
| `QUEUED`, `PROCESSING` | `PROCESSING` |
| `COMPLETED` | `COMPLETED` |
| `FAILED` | `FAILED` |
| `CANCELED` | `CANCELED` |

---

## 5. DELETE /tasks/{task_id}

진행 중인 작업을 취소한다.

```json
{ "task_id": "b7f3c9e1-...", "status": "CANCELED" }
```

- 취소는 협조적(cooperative)으로 동작한다. 배치 처리 사이마다 플래그를 확인하므로 즉시 중단되지 않고 최대 수 초가 소요될 수 있다
- 이미 계산된 임베딩은 캐시에 유지한다. 재요청 시 두 번째 실행이 훨씬 빠르다
- 이미 완료된 작업에 호출하면 상태 변화 없이 현재 상태를 반환한다

---

## 6. POST /stories

여행 스토리 생성을 시작한다.

### 요청 본문

```json
{
  "trip_id": 77,
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "visits": [
    {
      "visit_id": "v1",
      "place_name": "성산일출봉",
      "started_at": "2026-10-12T06:14:00+09:00",
      "ended_at": "2026-10-12T07:30:00+09:00",
      "attachments": [
        { "trip_attachment_id": 101, "taken_at": "2026-10-12T06:14:00+09:00" },
        { "trip_attachment_id": 102, "taken_at": "2026-10-12T06:31:00+09:00" }
      ]
    }
  ],
  "mood": "EMOTIONAL"
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| trip_id | int | O | |
| period | object | O | **여행 기간.** 일차 계산(`day_label`)에 사용 |
| visits[].place_name | string(1~50) | O | 백엔드의 역지오코딩 결과 |
| visits[].attachments[].taken_at | datetime | O | **사진별 촬영 시각** |
| mood | StoryMood | X | 기본값 `EMOTIONAL` |

### 사진별 시각이 필요한 이유

AI 서버는 상태를 보관하지 않으므로 이전 정리 결과를 기억하지 못한다. 시각이 없으면 사진을 다시 내려받아 EXIF를 재파싱해야 하는데, **카메라 사진은 기준 궤적이 없어 오프셋 재추정이 불가능하다.** 방문 단위 `started_at`/`ended_at`만으로는 개별 사진의 시간대를 알 수 없다.

### 여행 기간이 필요한 이유

`day_label`의 "첫째 날"을 계산하려면 여행 시작일이 필요하다. 응답의 첫 날짜를 1일차로 간주하면 **첫날에 사진이 없는 경우 전체가 하루씩 밀린다.**

### 응답 (202)

```json
{ "task_id": "d9a1f2b3-...", "status": "QUEUED" }
```

결과는 `GET /tasks/{task_id}`로 조회한다.

### 완료 시 result 형태

```json
{
  "story_summary": "스토리 요약 내용",
  "days": [
    {
      "date": "2026-10-12",
      "day_label": "첫째 날 · 성산일출봉",
      "entries": [
        {
          "visit_id": "v1",
          "trip_attachment_id": 102,
          "detail_summary": "성산일출봉 · 일출",
          "memo": "새벽 어스름을 헤치고 오른 능선 위에서 하루가 시작됐다."
        }
      ]
    }
  ],
  "verification": { "passed": true, "retry_count": 0 }
}
```

`verification`은 생성된 문장의 장소·날짜가 실제 근거와 일치하는지 코드로 검증한 결과다. 검증 실패 시 최대 2회까지 재생성하며, 그래도 실패하면 해당 항목을 제외하고 반환한다.

**`story_summary`는 필수다.** `stories.story_summary`가 `NOT NULL VARCHAR(20)`이므로 비워서 반환하지 않는다. 개별 블록이 검증 실패로 제외되더라도 요약은 생성한다.

> **20자 제약** — 부제목 수준의 길이다("제주도에서 보낸 가을 사흘" 13자). 담을 내용의 성격을 프론트 화면과 맞춰 확정할 것.

> **미확정** — 방문당 `entries` 최대 개수와 사진 선별 기준. 현재 구조상 방문에 사진 50장이 있으면 블록 50개가 생성된다. `detail_summary`의 생성 근거(메타데이터만으로 가능한지, 이미지 캡션이 필요한지)와 함께 결정 필요.

---

## 7. POST /query (v2)

자연어 입력을 받아 **사진을 찾아 주거나, 사진을 근거로 답변을 생성**한다. 검색과 질의응답은 별개 기능이 아니라 하나의 진입점이며 의도에 따라 분기한다.

```
사용자 입력
   │
[1] 의도 판별 (규칙 기반)
   │
   ├── SEARCH "노을 진 바다"
   │      → 유사도 상위 사진 목록                     수십 ms
   │
   └── QUESTION "작년 가을 속초에서 뭐 먹었지?"
          → 상위 사진 → 3장으로 압축 → VLM 답변       2~5초
```

두 갈래는 "메타데이터 필터 → 임베딩 유사도 → 상위 N장"까지 동일하며, `QUESTION`일 때만 VLM 호출이 뒤에 붙는다. **응답 구조도 동일**하고 `answer`·`evidence_attachment_ids`의 채움 여부만 다르다.

### 요청 본문

```json
{
  "user_id": 5,
  "query": "작년 가을 속초에서 뭐 먹었지?",
  "trip_id": null,
  "candidate_attachment_ids": [401, 405, 412, 415, 418, 423, 430, 441],
  "limit": 30
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| user_id | int | O | |
| query | string(2~100) | O | 자연어 입력 |
| trip_id | int | X | 특정 여행으로 범위 제한 |
| candidate_attachment_ids | int[] | X | **백엔드가 메타데이터로 선별한 후보** |
| limit | int(1~50) | X | 기본 30. **상한이며 목표치가 아님** (아래 참조) |

### 후보 목록이 필요한 이유

**임베딩 모델은 날짜와 지명을 이해하지 못한다.** "속초"를 벡터로 변환해 유사도를 계산해도 속초에서 촬영한 사진이 상위에 오지 않는다. 학습된 것은 시각적 내용이지 지명이 아니기 때문이다.

```
"작년 가을 속초에서 먹은 음식"
   ↓
백엔드 : taken_at 범위 + 지역으로 후보 선별   → candidate_attachment_ids
   ↓
AI     : 후보 안에서 "먹은 음식" 유사도 정렬   → 상위 N건
```

`candidate_attachment_ids`를 생략하면 사용자 전체 사진을 대상으로 유사도만 계산한다. 날짜·지명 조건이 포함된 입력에서는 정확도가 크게 떨어진다.

**후보 필터가 걸린 질의가 훨씬 정확하다.** 후보가 수십 건으로 좁혀진 상태의 정렬과, 2,000건 전체에서 미묘한 시각적 차이를 구분하는 것은 난이도가 다르다.

### 의도 판별

| 방식 | 지연 | 채택 |
| --- | --- | --- |
| **규칙 기반** | 0ms | **v2 채택** |
| 소형 LLM | 수백 ms | 유보 |

한국어는 의문 패턴이 뚜렷하다 — 의문사(`뭐 · 어디 · 누구 · 언제 · 얼마나`)와 어미(`~더라 · ~했지 · ~였나`)의 조합으로 판별한다.

**애매하면 `SEARCH`로 폴백한다.** 사진만 제시해도 사용자가 스스로 확인할 수 있으나, 잘못된 답변은 신뢰를 잃는다.

### 결과 개수와 임계값 — 반드시 지킬 것

**`limit`은 상한이지 반환 목표치가 아니다.** 유사도 정렬은 항상 순위를 만들어내므로, 조건을 두지 않으면 **앨범에 정답이 없어도 무관한 사진 30장이 반환된다.**

두 단계로 자른다.

| 단계 | 기준 | 목적 |
| --- | --- | --- |
| 절대 하한 | `score ≤ 0.097` 제외 | 무작위 쌍 코사인 p99. 우연 수준 제거 |
| 상대 컷오프 | `score < top1_score × 0.7` 제외 | 1위와 격차가 큰 결과 제거 |

```
top1_score = 0.312
cutoff     = 0.312 × 0.7 = 0.218
   → 0.218 미만 제외, 남은 것만 반환 (최대 limit개)
```

**결과가 0건인 것은 정상 응답이다.** `attachments: []`로 반환하며, 프론트는 "찾지 못했습니다"를 표시한다. 억지로 채우지 않는다.

> **`score`를 절대 임계값으로 쓰지 않는 이유** — 무작위로 고른 두 이미지의 코사인 값이 모델마다 0.097(qwen3vl-emb-2b) ~ 0.499(siglip2-b16-256)로 **5.1배 차이**난다. "0.8 이상이면 유사" 같은 고정 임계값은 모델 교체 시 즉시 무의미해진다. 위 두 값은 현재 모델 기준이며 **모델 변경 시 함께 갱신**해야 한다.

> **미확정** — 상대 컷오프 계수 0.7은 초안이다. 실제 여행 사진으로 구성한 평가셋(검색 질의 20~30개)으로 튜닝해 확정한다. 벤치마크는 캡션 데이터셋 기준이며, 여행 사진은 유사한 장면이 다수 포함되어 구분 난이도가 더 높다.

### `limit` 기본값이 30인 이유

| 뷰 | 필요 사진 수 |
| --- | --- |
| 사진 그리드 | 10~30 |
| **폴더 묶음** | **30~50** — 폴더 다양성 확보 |

프론트가 검색 결과를 **사진 뷰와 폴더 뷰로 전환**하므로, 한 번의 응답으로 두 화면이 모두 그려져야 한다. 폴더 뷰는 사진을 폴더별로 묶어 보여주므로 10건으로는 폴더가 2~3개밖에 나오지 않는다.

유사도 계산은 2ms 수준이라 개수를 늘려도 비용이 거의 없다. 다만 정확도는 상위권이 높으므로(R@1 65.5% / R@10 93.2%), **사진 뷰는 상위 10건을 먼저 노출하고 스크롤로 확장**하는 것을 권장한다.

### 응답 (200)

**SEARCH**

```json
{
  "query": "노을 진 바다",
  "intent": "SEARCH",
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.312 },
    { "trip_attachment_id": 415, "score": 0.288 },
    { "trip_attachment_id": 508, "score": 0.265 }
  ],
  "answer": null,
  "evidence_attachment_ids": null
}
```

**QUESTION**

```json
{
  "query": "작년 가을 속초에서 뭐 먹었지?",
  "intent": "QUESTION",
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.288 },
    { "trip_attachment_id": 415, "score": 0.271 }
  ],
  "answer": "물회와 회국수를 드셨습니다.",
  "evidence_attachment_ids": [412, 415, 418]
}
```

**결과 없음**

```json
{
  "query": "눈 오는 산",
  "intent": "SEARCH",
  "attachments": [],
  "answer": null,
  "evidence_attachment_ids": null
}
```

### 응답 설명

1. **`attachments`는 사진 식별자와 점수만 담는다.** 폴더 정보(`trip_place_id`)는 포함하지 않는다. AI 서버는 DB를 읽지 않으며 벡터 저장소에도 사진 식별자와 벡터만 보관하므로 폴더를 알지 못한다.

2. **폴더 집계는 백엔드가 담당한다.**

   | 작업 | 담당 |
   | --- | --- |
   | 날짜 · 지명 필터링 | 백엔드 (`candidate_attachment_ids`) |
   | 시각적 유사도 정렬 | **AI** |
   | `trip_place_id` 조인 | 백엔드 |
   | 폴더별 집계 · 정렬 | 백엔드 |
   | 여행 이름 · 썸네일 | 백엔드 |
   | 사진 뷰 · 폴더 뷰 전환 | 프론트 |

   폴더 표시에 필요한 `place_name`·`thumbnail_key`가 백엔드에만 있고, 정렬 기준(점수 순 vs 사진 수 순)은 화면 정책에 가깝다. 백엔드가 `GROUP BY trip_place_id` 한 번으로 처리한다.

3. **`intent`를 반환한다.** 프론트가 결과 화면을 다르게 구성해야 하므로 어느 갈래로 처리했는지 알려야 한다.

4. **`answer`와 `evidence_attachment_ids`는 `QUESTION`일 때만 채워진다.** 답변의 정확성은 자동 검증이 불가능하므로 **근거 사진을 함께 반환**해 사용자가 확인할 수 있게 한다.

5. **`QUESTION`에는 완충 장치가 있고 `SEARCH`에는 없다.** VLM은 사진 픽셀을 직접 확인하므로 후보에 무관한 사진이 섞여도 답변 단계에서 걸러진다. `SEARCH`는 검증 없이 사용자 화면에 그대로 노출되므로 위 임계값 규칙이 더 중요하다.

### 처리 시간

| 의도 | 소요 | 방식 |
| --- | --- | --- |
| `SEARCH` | 수십 ms | 동기 |
| `QUESTION` | 2~5초 | 동기 (타임아웃 10초) |

`QUESTION`은 VLM 호출로 수 초가 소요된다. v2는 단순 동기로 시작하고, 체감 지연이 문제되면 **사진 목록을 먼저 내려주고 답변을 토큰 단위로 흘리는 스트리밍(SSE)** 을 검토한다.

---

## 8. GET /health

```json
{
  "status": "ok",
  "model_loaded": true,
  "model_name": "ViT-B/32",
  "queue_depth": 2
}
```

- `model_loaded`가 `false`이면 서버는 떠 있으나 모델 로딩이 끝나지 않은 상태다. 이때 처리 요청은 503을 반환한다
- 로드밸런서·헬스체크 설정 시 `model_loaded`까지 확인해야 한다

---

## 9. 실패 · 취소 · 재시도 정책

### 부분 실패

일부 사진이 실패해도 나머지 결과를 정상 반환하며 작업 전체를 실패로 처리하지 않는다. 실패한 사진은 `failed` 배열에 사유와 함께 담긴다.

작업 전체가 실패하는 경우는 다음뿐이다.

| 상황 | `error.code` |
| --- | --- |
| 처리 시간 상한 초과 | `TIMEOUT` |
| S3 접근 자체가 불가 | `DOWNLOAD_FAILED` |
| 예상하지 못한 예외 | `INTERNAL_ERROR` |

`TIMEOUT`인 경우에도 **그 시점까지의 부분 결과를 `result`에 함께 반환**한다.

### 멱등성

```
멱등성 키 = hash(trip_id + trip_attachment_id 집합)
```

동일 키의 작업이 진행 중이면 **409와 함께 기존 `task_id`를 반환**한다. 중복 요청이 새 작업을 만들지 않으므로 백엔드는 안전하게 재요청할 수 있다.

```json
{
  "error": { "code": "DUPLICATE_TASK", "message": "동일한 작업이 처리 중입니다." },
  "task_id": "b7f3c9e1-..."
}
```

백엔드는 이 `task_id`로 기존 작업을 이어서 폴링하면 된다.

### 재시도

| 항목 | 정책 |
| --- | --- |
| 재시도 주체 | **백엔드**. AI 서버는 자체 재시도를 수행하지 않음 |
| 근거 | 작업 생명주기의 소유자가 백엔드 |
| 재시도 이득 | 임베딩 캐시가 유지되어 두 번째 실행이 더 빠름 |
| 권장 대상 | 429 · 503 · 5xx |
| 재시도 금지 | 422 (요청 자체가 잘못됨) |

### 처리 시간 상한

```
상한 = 180초 + (사진 수 × 0.5초),  절대 상한 900초
```

200장이면 280초다. 초과 시 `status: FAILED` · `error.code: TIMEOUT`으로 종료한다.

### 동시 처리

| 항목 | 값 |
| --- | --- |
| 동시 처리 | 세마포어로 제한 (초기 1건) |
| 대기열 | FIFO. 대기 중인 작업은 `QUEUED`로 노출 |
| 대기열 포화 | 429 + `RATE_LIMITED` |

> 백엔드가 자체 큐를 운영하는 경우 AI 서버의 대기열과 이중 구조가 된다. **대기 책임의 소재는 협의 항목**이며, 백엔드 큐로 일원화하는 방안을 제안한다.

### 취소

- **협조적(cooperative) 취소**다. 배치 처리 사이마다 플래그를 확인하므로 즉시 중단되지 않고 최대 수 초가 소요된다
- 이미 계산된 임베딩은 캐시에 유지한다. 재요청 시 두 번째 실행이 빠르다
- 이미 완료된 작업에 호출하면 상태 변화 없이 현재 상태를 반환한다

### 폴링

| 항목 | 값 |
| --- | --- |
| 권장 주기 | 2초 |
| 작업 정보 보존 | 완료 후 최소 10분 |
| 만료된 `task_id` | 404 |

---

## 10. 미확정 항목

| 항목 | 협의 대상 | 비고 |
| --- | --- | --- |
| Base URL (개발 · 운영) | 클라우드 | |
| 인증 방식 | 클라우드 | 내부망 제한 vs API 키 |
| 대기열 일원화 | 백엔드 | §9 동시 처리 참조 |
| `trip_detail_places` 컬럼 추가 | 백엔드 | `started_at` · `ended_at` · `order_number` |
| 스토리 사진 선별 규칙 | AI · 기획 | 방문당 `entries` 최대 개수 |
| `detail_summary` 생성 근거 | AI | 메타데이터만으로 가능한지, 캡션이 필요한지 |
| 의도 판별 규칙 | AI | 의문사 · 어미 패턴 목록 |
| 폴더 랭킹 k값 | AI | 상위 k개 사진 평균 |
| `QUESTION` 응답 방식 | AI | 동기 vs 스트리밍(SSE) |

---

## 부록. Pydantic 스키마 전문

```python
from datetime import datetime, date
from enum import Enum
from typing import Optional, Union
from pydantic import BaseModel, Field


# ---------- 공통 ----------

class Period(BaseModel):
    start_date: date
    end_date: date


class Place(BaseModel):
    latitude: float = Field(..., ge=-90, le=90)
    longitude: float = Field(..., ge=-180, le=180)
    place_name: Optional[str] = Field(None, max_length=50)   # AI는 항상 None


class Progress(BaseModel):
    done: int = Field(..., ge=0)
    total: int = Field(..., ge=0)


class ErrorBody(BaseModel):
    code: str
    message: str
    detail: Optional[str] = None


class FailedAttachment(BaseModel):
    trip_attachment_id: int
    reason: FailReason


# ---------- 요청 ----------

class ProcessAttachment(BaseModel):
    trip_attachment_id: int = Field(..., ge=1)
    analyze_storage_key: str = Field(..., min_length=1, max_length=500)  # AI 분석용 사본
    # 재처리 시 백엔드가 채움. 신규 사진이면 전부 None
    taken_at: Optional[datetime] = None
    latitude: Optional[float] = Field(None, ge=-90, le=90)
    longitude: Optional[float] = Field(None, ge=-180, le=180)
    region_origin: Optional[RegionOrigin] = None


class ExistingVisit(BaseModel):
    trip_place_id: int
    latitude: float = Field(..., ge=-90, le=90)
    longitude: float = Field(..., ge=-180, le=180)
    started_at: datetime
    ended_at: datetime


class ProcessRequest(BaseModel):
    trip_name: str = Field(..., min_length=1, max_length=10)
    period: Optional[Period] = None
    hinted_places: list[str] = Field(default_factory=list, max_length=10)
    attachments: list[ProcessAttachment] = Field(..., min_length=1, max_length=200)
    existing_visits: list[ExistingVisit] = Field(default_factory=list)


# ---------- 응답: 정리 결과 ----------

class VisitAttachment(BaseModel):
    trip_attachment_id: int
    taken_at: datetime                      # 카메라 사진은 오프셋 보정된 값
    latitude: Optional[float] = Field(None, ge=-90, le=90)
    longitude: Optional[float] = Field(None, ge=-180, le=180)
    region_origin: RegionOrigin
    evaluation: Optional[int] = Field(None, ge=0, le=100)   # 품질 점수 (선명도 + 해상도)


class Visit(BaseModel):
    visit_id: str                           # 이번 응답에서만 유효한 임시 id
    matched_trip_place_id: Optional[int] = None   # 재처리 시 기존 방문 대응
    order_number: int                       # 방문 순서 (1부터, started_at 기준)
    place: Place
    started_at: datetime
    ended_at: datetime
    attachments: list[VisitAttachment]
    representative_attachment_id: int


class UnclassifiedAttachment(BaseModel):
    trip_attachment_id: int
    issue: AttachmentIssue
    visit_id: Optional[str] = None          # BLURRY·DUPLICATED는 필수
    taken_at: Optional[datetime] = None
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    region_origin: RegionOrigin
    evaluation: Optional[int] = Field(None, ge=0, le=100)
    duplicate_of_attachment_id: Optional[int] = None


class ProcessResult(BaseModel):
    visits: list[Visit]
    unclassified: list[UnclassifiedAttachment]
    failed: list[FailedAttachment]
    offset_status: OffsetStatus
    offset_seconds: Optional[int] = None


# ---------- 스토리 ----------

class StoryAttachment(BaseModel):
    trip_attachment_id: int
    taken_at: datetime


class StoryVisitInput(BaseModel):
    visit_id: str
    place_name: str = Field(..., min_length=1, max_length=50)
    started_at: datetime
    ended_at: datetime
    attachments: list[StoryAttachment] = Field(..., min_length=1)


class StoryRequest(BaseModel):
    trip_id: int
    period: Period
    visits: list[StoryVisitInput] = Field(..., min_length=1)
    mood: StoryMood = StoryMood.EMOTIONAL


# ---------- 질의 (검색 · 질의응답 통합) ----------

class QueryIntent(str, Enum):
    SEARCH = "SEARCH"      # 사진 · 폴더 찾기
    QUESTION = "QUESTION"  # 답변 생성


class QueryRequest(BaseModel):
    user_id: int
    query: str = Field(..., min_length=2, max_length=100)
    trip_id: Optional[int] = None
    candidate_attachment_ids: Optional[list[int]] = None
    limit: int = Field(30, ge=1, le=50)      # 상한이며 목표치가 아님


class AttachmentHit(BaseModel):
    trip_attachment_id: int
    score: float                              # 코사인 유사도. 상대 순위 전용


class QueryResponse(BaseModel):
    query: str
    intent: QueryIntent
    attachments: list[AttachmentHit]          # 임계값 미달 시 빈 배열
    answer: Optional[str] = None              # QUESTION일 때만
    evidence_attachment_ids: Optional[list[int]] = None   # QUESTION일 때만


# ---------- 스토리 결과 ----------

class StoryBlock(BaseModel):
    visit_id: str
    trip_attachment_id: int
    detail_summary: str = Field(..., min_length=1, max_length=40)
    memo: Optional[str] = Field(None, max_length=125)


class StoryDay(BaseModel):
    date: date
    day_label: str = Field(..., min_length=1, max_length=40)
    entries: list[StoryBlock]


class Verification(BaseModel):
    passed: bool
    retry_count: int = Field(..., ge=0, le=2)


class StoryResult(BaseModel):
    story_summary: str = Field(..., min_length=1, max_length=20)   # NOT NULL
    days: list[StoryDay]
    verification: Verification


# ---------- 작업 ----------

class ProcessResponse(BaseModel):
    task_id: str
    status: TaskStatus
    total_attachments: int


class TaskStatusResponse(BaseModel):
    task_id: str
    status: TaskStatus
    progress: Progress
    current_step: Optional[str] = None       # ProcessStep | StoryStep
    step_index: Optional[int] = None
    step_total: Optional[int] = None
    started_at: Optional[datetime] = None
    ended_at: Optional[datetime] = None
    result: Optional[Union[ProcessResult, StoryResult]] = None
    error: Optional[ErrorBody] = None


class CancelResponse(BaseModel):
    task_id: str
    status: TaskStatus


# ---------- 헬스체크 ----------

class HealthResponse(BaseModel):
    status: str                    # "ok" | "degraded"
    model_loaded: bool
    model_name: str
    queue_depth: int
```
