## 사진 정리 발행 방식

BE는 업로드 묶음(10장)의 사본 생성이 끝날 때마다 `photos_ready`, 마지막 묶음 뒤 `process`를 발행. v2부터 적용 *(10/13, 기존 v2.1 계획을 v2로 당김)*

| 메시지 | 발행 시점 | AI 처리 |
| --- | --- | --- |
| `photos_ready` | 업로드 묶음(10장)의 사본 생성 직후 | 업로드 중 임베딩 선처리. 유실되거나 처리하지 않아도 결과는 같음 |
| `process` | 마지막 묶음의 `photos_ready` 발행 뒤 한 번 | 임베딩되지 않은 사진만 임베딩하고 판정 |

`photos_ready`를 선처리할지는 AI 내부 동작이라 BE 계약에 영향 없음. 기준선 측정 기간에는 선처리를 끄고 `process` 때 전부 처리

## v1 대비 변경 요약

| 항목 | v1 | v2 |
| --- | --- | --- |
| 사진 정리 접수 | `POST /trips/{trip_id}/process`, 동기 | Kafka 요청 토픽(`trip-create`, `trip-update`)에 `photos_ready`와 `process` 발행 |
| 스토리 생성 접수 | `POST /trips/{trip_id}/story`, 202 | Kafka 요청 토픽(`story-create`)에 `story` 발행 |
| 진행률 확인 | 정리는 동기 응답, 스토리는 `GET` 폴링 | `GET` 2초 폴링, 상태와 진행률만 반환 |
| 결과 수신 | 정리 POST 응답, 스토리 `GET` 응답 | 요청 토픽에 대응하는 결과 토픽, 종료 상태(`COMPLETED`, `FAILED`, `CANCELED`)마다 AI가 발행. `result` 형식은 v1과 같음 |
| 업로드 중 선처리 | 없음 | 업로드 묶음마다 `photos_ready`로 임베딩 선처리 |
| 사진 추가 재처리 | `existing_places`로 기존 폴더 대응 | 기존 사진과 새 사진 전부를 원본 값으로 다시 정리, 결과로 기존 폴더 통째 대체 |
| 검색 | `/query/parse`, `/query/search` 동기 | 동기 유지. `/query/parse`의 `trip_id` 삭제(검색 범위는 항상 전체 여행), 요청 필드 보강(제안) |

---

## API 목록

| 방식 | 대상 | 기능 | 비고 |
| --- | --- | --- | --- |
| Kafka | `{env}.yeodam.trip-create.request`, `type: photos_ready`, `process` | 여행 생성 뒤 사진 정리 | `photos_ready`는 BE 이미지 워커, `process`는 BE API가 발행 |
| Kafka | `{env}.yeodam.trip-update.request`, `type: photos_ready`, `process` | 사진 추가 재처리 | 같음 |
| Kafka | `{env}.yeodam.story-create.request`, `type: story` | 스토리 생성 | BE API가 발행 |
| Kafka | `{env}.yeodam.trip-create.result`, `{env}.yeodam.trip-update.result`, `type: process_result` | 정리 결과 | AI가 발행, BE가 소비 |
| Kafka | `{env}.yeodam.story-create.result`, `type: story_result` | 스토리 결과 | AI가 발행, BE가 소비 |
| GET | `/trips/{trip_id}/process` | 정리 상태와 진행률 조회 | 2초 폴링 |
| DELETE | `/trips/{trip_id}/process` | 정리 취소 | |
| GET | `/trips/{trip_id}/story` | 스토리 상태와 진행률 조회 | 2초 폴링 |
| DELETE | `/trips/{trip_id}/story` | 스토리 취소 | |
| POST | `/query/parse` | 질문의 의도 분류와 검색 조건 추출 | 동기 |
| POST | `/query/search` | 후보 안 사진 검색과 질문 답변 | 동기 |
| POST | `/trips/{trip_id}/story/rewrite` | 분위기 변경 미리보기 | v1 명세와 같음, 동기. **v2 미구현** |
| POST | `/trips/{trip_id}/attachments/similar` | 유사 사진 후보 | v1 명세와 같음, 동기. **v2 미구현** |
| GET | `/runpod/status` | RunPod 생성 서버 상태 | Pod 실행 여부(`running`)와 모델 준비 여부(`ready`), 10초 캐시 *(10/19 #121)* |
| GET | `/health` | 헬스체크 | ECS 헬스체크용 |

삭제: `POST /trips/{trip_id}/process`, `POST /trips/{trip_id}/story`

## 공통 규약

| 항목 | 값 |
| --- | --- |
| Kafka 토픽 | 요청 토픽 `{env}.yeodam.{trip-create, trip-update, story-create}.request`(BE → AI), 결과 토픽 `{env}.yeodam.{trip-create, trip-update, story-create}.result`(AI → BE). `{env}`는 `staging`, `prod` 등 환경명. 토픽 안에서는 메시지 `type`으로 구분 |
| 토픽 설정 | 업무 토픽 파티션 2개, 보존 7일. DLT는 `요청 토픽명-dlt`, 파티션 2개, 보존 30일 |
| 메시지 키 | `trip_id`의 문자열 값. 같은 실행의 `photos_ready`와 `process`는 같은 요청 토픽 |
| 결과 전달 | 요청 토픽에 대응하는 결과 토픽(`trip-create.request` → `trip-create.result`)으로 종료 상태마다 한 번 발행. 최소 한 번 전달이라 같은 메시지가 다시 올 수 있음. BE는 `execution_id`로 중복을 무시하고, 현재 실행이 아닌 `execution_id`의 결과도 무시 |
| 인증 | HTTP는 `Authorization: Bearer {API_KEY}`, 없거나 틀리면 401. Kafka 인증 방식은 클라우드와 협의 |
| 시각 | ISO 8601, KST 오프셋 포함 `2026-10-12T06:14:00+09:00`. 날짜 전용은 `YYYY-MM-DD` |
| 식별자 | `trip_id`, `trip_place_id`, `trip_attachment_id`는 백엔드 DB 값. 작업은 `trip_id`와 종류(정리, 스토리)로 식별 |
| 실행 식별 | `execution_id`는 BE가 실행마다 새로 발급. 같은 실행의 메시지는 같은 값. AI는 모든 응답에 그대로 반환 |
| 작업 규칙 | 여행과 종류당 진행 중 작업 1개. BE는 진행 중이면 발행하지 않음. 그래도 오면 AI는 새 메시지를 무시 |
| 재시도 | 결과 토픽의 `FAILED` 수신 뒤 BE가 새 `execution_id`로 `process` 또는 `story`만 재발행 |
| 오류 본문 | `{ "error": { "code", "message", "detail" } }` |

| 오류 코드 | 전달 | 상황 |
| --- | --- | --- |
| `INVALID_REQUEST` | HTTP 422 또는 작업 FAILED | HTTP 필드 오류, 또는 큐 메시지 형식 오류 |
| `UNAUTHORIZED` | HTTP 401 | API 키 없음 또는 불일치 |
| `TASK_NOT_FOUND` | HTTP 404 | 작업 기록 없음. 발행 직후 짧은 구간이면 재조회 |
| `TASK_NOT_CANCELABLE` | HTTP 409 | 이미 완료, 실패, 취소된 작업 |
| `MODEL_NOT_READY` | HTTP 503 | 임베딩 모델 사용 불가, 검색에서 발생 |
| `VLM_UNAVAILABLE` | 작업 FAILED 또는 `answer_error` | vLLM 연결 실패(코드 이름 미정) |
| `DOWNLOAD_FAILED` | 작업 FAILED | 사본 다운로드 3회 재시도 실패. `detail`에 키 목록 |
| `DECODE_FAILED` | 작업 FAILED | 이미지 디코딩 실패. `detail`에 `trip_attachment_id` 목록 |
| `WORKER_DEAD` | 작업 FAILED | 실행 주체의 heartbeat 120초 중단 |
| `TIMEOUT` | 작업 FAILED | 처리 시간 상한 초과, 정리와 스토리 모두 5분 |
| `INTERNAL_ERROR` | HTTP 500 또는 작업 FAILED | 그 외 |

작업 FAILED의 오류는 결과 토픽 `FAILED` 메시지의 `error`로 전달. v1의 `DUPLICATE_TASK`(409)와 `RATE_LIMITED`(429)는 접수가 큐로 바뀌어 사용하지 않음

### 요청 메시지 처리 실패, 제안

BE와 합의 전인 제안. AI는 요청 토픽을 읽고 결과 토픽과 요청 DLT에 씀

| 상황 | 처리 |
| --- | --- |
| JSON 파싱 불가, `trip_id`나 `execution_id` 없음 | 요청 DLT로 격리. 결과를 보낼 대상을 알 수 없음 |
| 파싱은 되나 필드 검증 실패 | 결과 토픽에 `FAILED`(`INVALID_REQUEST`). BE가 해당 실행을 바로 종료 |
| AI 내부 일시 오류(Redis 연결 실패 등) | offset을 commit하지 않고 재시도, DLT로 보내지 않음 |
| 같은 실행의 중복 수신 | 무시 |
| 정상 접수 뒤 분석 실패 | 결과 토픽에 `FAILED` |

DLT 메시지에는 원본과 함께 오류 코드, 원본 토픽, 파티션, offset을 헤더로 기록. DLT 재처리 정책은 미정

---

## 사진 정리

### 메시지 발행 순서

```
여행 생성, 요청 토픽 trip-create.request
  photos_ready  batch_no 1    사진 101에서 110
  photos_ready  batch_no 2    사진 111에서 120
  ...
  photos_ready  batch_no 20   사진 291에서 300
  process       사진 200장 전부

여행 수정, 사진 추가, 요청 토픽 trip-update.request
  photos_ready  batch_no 1    새 사진 315에서 324
  photos_ready  batch_no 2    새 사진 325에서 334
  process       삭제되지 않은 기존 사진 전부 + 새 사진
```

### process, BE API → AI

v1 요청 본문에 `type`, `trip_id` 추가, `existing_places` 삭제

마지막 묶음의 `photos_ready` 발행 뒤 한 번 발행. AI는 이미 임베딩된 사진은 건너뛰고 빠진 사진만 임베딩한 뒤 판정

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| type | `string` | `"process"` |
| trip_id | `number` | |
| execution_id | `string` | 실행마다 새로 발급 |
| trigger | `string` | `TRIP_CREATED` 여행 생성 뒤 첫 정리, `PHOTOS_ADDED` 사진 추가 뒤 재정리. 로그와 측정용, AI 처리 방식은 같음. 결과 토픽은 요청 토픽 기준으로 정함 |
| trip_name | `string` | 1에서 10자 |
| period | `object` | `start_date`, `end_date` |
| regions | `object[]` | 여행 지역 좌표, `trip_regions` 값 |
| regions[].latitude | `number` | |
| regions[].longitude | `number` | |
| attachments | `object[]` | 정리할 사진 전부, 1에서 200개 |
| attachments[].trip_attachment_id | `number` | |
| attachments[].analyze_storage_key | `string` | 1024px JPEG 사본 키 |
| attachments[].taken_at | `string` \| `null` | 원본 촬영 시각, 오프셋 포함 |
| attachments[].latitude | `number` \| `null` | 원본 EXIF 위도 |
| attachments[].longitude | `number` \| `null` | 원본 EXIF 경도 |
| attachments[].device_model | `string` \| `null` | EXIF Make + Model |

```json
{
  "type": "process",
  "trip_id": 77,
  "execution_id": "a3f9c2e1",
  "trigger": "TRIP_CREATED",
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "regions": [{ "latitude": 33.4996, "longitude": 126.5312 }],
  "attachments": [
    { "trip_attachment_id": 101, "analyze_storage_key": "trips/77/analyze/a1b2c3.jpg",
      "taken_at": "2026-10-12T06:14:00+09:00", "latitude": 33.4580, "longitude": 126.9423,
      "device_model": "Apple iPhone 15" },
    { "trip_attachment_id": 102, "analyze_storage_key": "trips/77/analyze/d4e5f6.jpg",
      "taken_at": "2026-10-09T06:31:00+09:00", "latitude": null, "longitude": null,
      "device_model": "Canon EOS M50" }
  ]
}
```

### photos_ready, BE 이미지 워커 → AI

업로드 묶음(10장)의 1024 사본 생성이 끝난 직후 발행. 사본 생성 전에 발행하면 다운로드 실패. 유실되거나 늦어도 `process` 때 빠진 사진을 임베딩하므로 결과는 같음

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| type | `string` | `"photos_ready"` |
| trip_id | `number` | |
| execution_id | `string` | 같은 실행의 `process`와 같은 값 |
| batch_no | `number` | 실행 안의 묶음 번호, 1부터 |
| attachments | `object[]` | 묶음의 사진, 1에서 16장 |
| attachments[].trip_attachment_id | `number` | |
| attachments[].analyze_storage_key | `string` | 1024px JPEG 사본 키 |

```json
{
  "type": "photos_ready",
  "trip_id": 77,
  "execution_id": "a3f9c2e1",
  "batch_no": 1,
  "attachments": [
    { "trip_attachment_id": 101, "analyze_storage_key": "trips/77/analyze/a1b2c3.jpg" },
    { "trip_attachment_id": 102, "analyze_storage_key": "trips/77/analyze/d4e5f6.jpg" }
  ]
}
```

### 사진 추가 재처리 규칙

| 항목 | 규칙 |
| --- | --- |
| execution_id | 새로 발급, 생성 때 값 재사용 금지 |
| trigger | `PHOTOS_ADDED` |
| photos_ready | 새 사진만 |
| attachments | 삭제되지 않은 기존 사진 전부(미분류 포함) + 새 사진 |
| 기존 사진 taken_at | `initial_attachment_upload_items.taken_at_with_offset`의 원본. `trip_attachments.taken_at`은 AI 보정값이라 사용 금지 |
| 기존 사진 좌표 | `region_origin`이 `EXIF`면 저장된 좌표, 그 외는 null |
| 기존 사진 device_model | `trip_attachments.device_model` 그대로 |
| 결과 반영 | 기존 폴더를 새 결과로 통째 대체 |

AI가 만든 값(보정 시각, 추론 좌표)을 보내면 시각 이중 보정과 추론 좌표의 기준점화가 발생

### 정리 상태와 진행률 조회, BE → AI

`GET /trips/{trip_id}/process`

결과 본문은 반환하지 않음. 종료 상태가 되면 결과는 결과 토픽으로 수신

**Response 200**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_id | `number` | |
| execution_id | `string` | 메시지의 값 그대로 |
| status | `string` | `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`, `CANCELED` |
| progress | `object` | `done`, `total` |
| current_step | `string` \| `null` | `DOWNLOADING`, `EMBEDDING`, `CLOCK`, `LOCATING`, `CLUSTERING`, `FILTERING`, `FINALIZING` |

```json
{
  "trip_id": 77, "execution_id": "a3f9c2e1", "status": "PROCESSING",
  "progress": { "done": 45, "total": 128 }, "current_step": "EMBEDDING"
}
```

### 정리 결과, AI → BE

Kafka 결과 토픽(`trip-create.result` 또는 `trip-update.result`, 요청 토픽 기준), `type: process_result`. 작업이 종료 상태가 된 직후 발행

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| type | `string` | `"process_result"` |
| trip_id | `number` | |
| execution_id | `string` | `process` 메시지의 값 그대로 |
| status | `string` | `COMPLETED`, `FAILED`, `CANCELED` |
| result | `object` \| `null` | `COMPLETED`일 때만, 아래 정리 result |
| error | `object` \| `null` | `FAILED`일 때만, 공통 오류 본문의 `code`, `message`, `detail` |

**정리 result**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| places | `object[]` | 장소 폴더, 재방문은 한 폴더 |
| places[].place_id | `string` | 응답 안에서만 유효, `p1` 형식 |
| places[].matched_trip_place_id | `number` \| `null` | 항상 null, 기존 폴더 대응 도입 시 사용 |
| places[].latitude | `number` | 폴더 기준 좌표 |
| places[].longitude | `number` | |
| places[].first_taken_at | `string` \| `null` | 폴더 안 첫 사진 시각, 전부 시각 없음이면 null |
| places[].last_taken_at | `string` \| `null` | 폴더 안 마지막 사진 시각 |
| places[].representative_attachment_id | `number` | 폴더 대표 사진 |
| places[].attachments | `object[]` | |
| places[].attachments[].trip_attachment_id | `number` | |
| places[].attachments[].taken_at | `string` \| `null` | 시계 보정이 적용된 값 |
| places[].attachments[].latitude | `number` | |
| places[].attachments[].longitude | `number` | |
| places[].attachments[].region_origin | `string` | `EXIF`, `INFERRED` |
| places[].attachments[].evaluation | `number` | 품질 점수 0에서 100, 선명도 기반 |
| unclassified | `object[]` | 폴더에 넣지 않은 사진 |
| unclassified[].trip_attachment_id | `number` | |
| unclassified[].issue | `string` | `UNCLEAR_LOCATION`(위치 불명, 여행 기간 밖), `BLURRY`(흐림), `DUPLICATED`(중복). 흐림을 먼저 판정하고, 중복은 같은 장소 사진끼리 또는 위치 불명 사진끼리만 비교 *(10/20 Q1)* |
| unclassified[].place_id | `string` \| `null` | 복구 대상 폴더. `UNCLEAR_LOCATION`은 null, 위치 불명 사진의 `BLURRY`와 `DUPLICATED`도 null *(10/20 Q1)* |
| unclassified[].duplicate_of_attachment_id | `number` \| `null` | `DUPLICATED`일 때 원본. 위치 불명 사진의 중복이면 원본도 `UNCLEAR_LOCATION` 사진 |
| unclassified[].taken_at | `string` \| `null` | |
| unclassified[].latitude | `number` \| `null` | |
| unclassified[].longitude | `number` \| `null` | |
| unclassified[].region_origin | `string` | `EXIF`, `INFERRED`, `UNKNOWN` |
| unclassified[].evaluation | `number` \| `null` | 품질 점수, `UNCLEAR_LOCATION`만 null |
| failed | `object[]` | 정상 경로에서는 빈 배열 |
| clock_offsets | `object[]` | 기기별 적용한 날짜 보정 |
| clock_offsets[].device_model | `string` | |
| clock_offsets[].days | `number` | 적용 일수, 정수 |
| clock_offsets[].matched_pairs | `number` | 근거가 된 사진 쌍 수 |

```json
{
  "type": "process_result", "trip_id": 77, "execution_id": "a3f9c2e1", "status": "COMPLETED",
  "result": {
    "places": [
      {
        "place_id": "p1", "matched_trip_place_id": null,
        "latitude": 33.4580, "longitude": 126.9423,
        "first_taken_at": "2026-10-12T06:14:00+09:00", "last_taken_at": "2026-10-12T07:30:00+09:00",
        "representative_attachment_id": 102,
        "attachments": [
          { "trip_attachment_id": 101, "taken_at": "2026-10-12T06:14:00+09:00",
            "latitude": 33.4580, "longitude": 126.9423, "region_origin": "EXIF", "evaluation": 74 },
          { "trip_attachment_id": 102, "taken_at": "2026-10-12T06:31:00+09:00",
            "latitude": 33.4582, "longitude": 126.9420, "region_origin": "INFERRED", "evaluation": 91 }
        ]
      }
    ],
    "unclassified": [
      { "trip_attachment_id": 211, "issue": "BLURRY", "place_id": "p1", "duplicate_of_attachment_id": null,
        "taken_at": "2026-10-12T06:20:00+09:00", "latitude": 33.4580, "longitude": 126.9423,
        "region_origin": "EXIF", "evaluation": 31 },
      { "trip_attachment_id": 212, "issue": "BLURRY", "place_id": null, "duplicate_of_attachment_id": null,
        "taken_at": null, "latitude": null, "longitude": null,
        "region_origin": "UNKNOWN", "evaluation": 12 }
    ],
    "failed": [],
    "clock_offsets": [ { "device_model": "Canon EOS M50", "days": 3, "matched_pairs": 5 } ]
  },
  "error": null
}
```

**실패**

```json
{
  "type": "process_result", "trip_id": 77, "execution_id": "a3f9c2e1", "status": "FAILED",
  "result": null,
  "error": { "code": "DOWNLOAD_FAILED", "message": "사본 다운로드에 실패했습니다.",
             "detail": { "keys": ["trips/77/analyze/d4e5f6.jpg"] } }
}
```

**취소**

```json
{ "type": "process_result", "trip_id": 77, "execution_id": "a3f9c2e1", "status": "CANCELED",
  "result": null, "error": null }
```

### 정리 취소

`DELETE /trips/{trip_id}/process`

```json
{ "trip_id": 77, "execution_id": "a3f9c2e1", "status": "CANCELED" }
```

대기 중이면 즉시 취소, 실행 중이면 다음 단계 경계에서 중단. 중단이 끝나면 결과 토픽에 `CANCELED` 발행

---

## 스토리 생성

### story, BE API → AI

v1 요청 본문에 `type`, `trip_id`, `execution_id` 추가

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| type | `string` | `"story"` |
| trip_id | `number` | |
| execution_id | `string` | 실행마다 새로 발급 |
| trip_name | `string` | 1에서 10자, 요약 문장에 사용 |
| period | `object` | `start_date`, `end_date`, `day_label`의 N일차 계산에 사용 |
| mood | `string` | `PLAIN`, `EMOTIONAL`, `HUMOROUS`, `CALM`, `LITERARY` |
| places | `object[]` | 선택한 폴더 1에서 10개 |
| places[].trip_place_id | `number` | |
| places[].place_name | `string` | 백엔드 역지오코딩 결과 |
| places[].attachments | `object[]` | 폴더의 `ACTIVE` 사진 전부(장소당 최대 200장), AI가 이 중에서 고름 |
| places[].attachments[].trip_attachment_id | `number` | |
| places[].attachments[].analyze_storage_key | `string` | |
| places[].attachments[].taken_at | `string` | 정리 결과의 보정된 시각, `+09:00` 오프셋 포함 |
| places[].attachments[].evaluation | `number` \| `null` | 정리 결과의 품질 점수, 0에서 100. 현재 선별에서는 미사용 |

```json
{
  "type": "story",
  "trip_id": 77,
  "execution_id": "c5d6e7f8",
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "mood": "EMOTIONAL",
  "places": [
    { "trip_place_id": 5001, "place_name": "성산일출봉",
      "attachments": [
        { "trip_attachment_id": 101, "analyze_storage_key": "trips/77/analyze/a1.jpg",
          "taken_at": "2026-10-12T06:14:00+09:00", "evaluation": 74 },
        { "trip_attachment_id": 102, "analyze_storage_key": "trips/77/analyze/a2.jpg",
          "taken_at": "2026-10-12T06:31:00+09:00", "evaluation": 91 }
      ] },
    { "trip_place_id": 5002, "place_name": "협재해수욕장",
      "attachments": [
        { "trip_attachment_id": 131, "analyze_storage_key": "trips/77/analyze/b1.jpg",
          "taken_at": "2026-10-12T15:20:00+09:00", "evaluation": 88 },
        { "trip_attachment_id": 158, "analyze_storage_key": "trips/77/analyze/b8.jpg",
          "taken_at": "2026-10-13T18:05:00+09:00", "evaluation": 93 }
      ] }
  ]
}
```

스토리는 정리와 반대로 보정된 시각을 사용. `trip_attachments.taken_at`은 오프셋 없는 값이라 BE가 `+09:00`을 붙여 전송

### 스토리 상태와 진행률 조회, BE → AI

`GET /trips/{trip_id}/story`, `DELETE /trips/{trip_id}/story`

정리 조회와 같은 구조, 결과 본문은 반환하지 않음. `current_step`은 `SELECTING`, `CAPTIONING`, `WRITING`, `VERIFYING` 중 하나, 현재 구현은 `CAPTIONING` 없이 나머지 셋만 보고. `progress`는 단계 기준 `{ "done": 2, "total": 4 }`. 취소 규칙도 정리와 같음

### 스토리 결과, AI → BE

Kafka `story-create.result`, `type: story_result`. 필드는 정리 결과와 같고 `type`과 `result` 형식만 다름. `FAILED`, `CANCELED` 메시지도 정리와 같은 형식

**스토리 result**

블록 하나가 사진 한 장, `story_blocks` 행과 1:1. 스토리 전체 사진 예산(`STORY_IMAGE_BUDGET`, 현재 10장)을 장소당 최소 1장, 나머지는 장소별 사진 수에 비례해 선별하고 촬영 시각순으로 정렬. 현재 블록은 최대 10개, 스키마 상한은 30개 유지 *(10/21 구현 기준 정정)*

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| story_summary | `string` | 최대 40자, 스토리 전체 한 줄 요약 |
| blocks | `object[]` | 촬영 시각순 |
| blocks[].order_number | `number` | 1부터 |
| blocks[].trip_place_id | `number` | 사진이 속한 폴더 |
| blocks[].trip_attachment_id | `number` | |
| blocks[].day_label | `string` | 최대 40자, `N일차, 장소명`. 일차는 서울 시간 날짜로 시작일부터 센다. 시작일 앞의 사진은 `YYYY-MM-DD, 장소명` |
| blocks[].detail_summary | `string` | 최대 40자, 사진 캡션 |
| blocks[].memo | `string` | 최대 125자, 사진 서술 문장 |
| verification | `object` | `passed`, `retry_count`. 로그용, BE 저장 불필요 |

```json
{
  "type": "story_result", "trip_id": 77, "execution_id": "c5d6e7f8", "status": "COMPLETED",
  "result": {
    "story_summary": "바람과 노을로 채운 제주 사흘",
    "blocks": [
      { "order_number": 1, "trip_place_id": 5001, "trip_attachment_id": 102,
        "day_label": "1일차, 성산일출봉", "detail_summary": "능선 위에서 본 일출",
        "memo": "새벽 어스름을 헤치고 오른 능선 위에서 하루가 시작됐다." },
      { "order_number": 2, "trip_place_id": 5002, "trip_attachment_id": 131,
        "day_label": "1일차, 협재해수욕장", "detail_summary": "에메랄드빛 바다와 백사장",
        "memo": "오후에는 협재로 옮겨 발만 담그고 한참을 앉아 있었다." },
      { "order_number": 3, "trip_place_id": 5002, "trip_attachment_id": 158,
        "day_label": "2일차, 협재해수욕장", "detail_summary": "노을 진 바다",
        "memo": "다음 날 같은 자리에 다시 왔다. 이번엔 노을을 보려고." }
    ],
    "verification": { "passed": true, "retry_count": 0 }
  },
  "error": null
}
```

---

## 검색

### 흐름

```
① FE → BE      사용자 질문
② BE → AI      POST /query/parse 요청    질문, 오늘 날짜
③ AI           LLM으로 의도 분류와 조건 추출
④ AI → BE      /query/parse 응답          intent, 날짜 범위, 지역, 사진 내용 조건
⑤ BE           DB 필터                    사용자의 전체 여행 중 장소 폴더에 배정된 사진에서 권한, 날짜, 지역으로 후보 선별
⑥ BE → AI      POST /query/search 요청   질문, 분해 결과, 후보 사진
⑦ AI           질문 임베딩 → 후보 안 유사도 측정 → 컷오프
               QUESTION이면 상위 k장과 질문으로 VLM 답변
⑧ AI → BE      /query/search 응답         사진 목록(유사도순), 답변
⑨ BE → FE      사진 목록과 답변, 폴더 묶음은 BE가 구성
```

- 검색 범위는 항상 사용자의 전체 여행. 여행 하나를 지정하는 검색은 없음
- 권한 판정과 DB 필터는 BE에만 존재, AI는 BE가 넘긴 후보 안에서만 검색

### 질의 분해

`POST /query/parse`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| query | `string` | 사용자 질문, 2에서 100자 |
| reference_date | `string` | 제안. 요청 시점의 오늘 날짜(KST), `YYYY-MM-DD`. "지난달", "작년 가을" 같은 상대 날짜를 실제 날짜 범위로 바꾸는 기준 |

```json
{ "query": "작년 가을 속초에서 뭐 먹었지?", "reference_date": "2026-10-08" }
```

`reference_date`는 BE가 요청을 보낼 때의 서울 기준 오늘 날짜(Java `LocalDate.now(ZoneId.of("Asia/Seoul"))`). 날짜 조건으로 DB를 거르는 쪽이 BE라 "오늘"의 기준도 BE에 맞춤

**Response 200**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| intent | `string` | `SEARCH` 사진 찾기, `QUESTION` 사진을 근거로 한 질문 |
| date_from | `string` \| `null` | 촬영일 하한 |
| date_to | `string` \| `null` | 촬영일 상한 |
| region_names | `string[]` \| `null` | `trip_regions.region_name`과 대조 |
| visual_query | `string` \| `null` | 사진 내용 조건, 임베딩 검색에 사용 |
| parsed | `boolean` | 제안. LLM 분해 성공 여부. 실패 시 false, `intent`는 `SEARCH`, `visual_query`는 질문 원문, 나머지 null로 반환해 검색은 계속 가능 |

조건 필드(`date_from`, `date_to`, `region_names`, `visual_query`)는 intent와 무관하게 질문에서 찾은 만큼 채움. BE의 DB 필터도 intent와 무관하게 같은 방식. intent는 `/query/search`에서 답변 생성 여부와 반환 장수에만 영향

질문 "작년 가을 속초에서 찍은 바다 사진 보여줘", SEARCH

```json
{ "intent": "SEARCH", "date_from": "2025-09-01", "date_to": "2025-11-30",
  "region_names": ["강원특별자치도 속초시"], "visual_query": "바다", "parsed": true }
```

질문 "작년 가을 속초에서 뭐 먹었지?", QUESTION

```json
{ "intent": "QUESTION", "date_from": "2025-09-01", "date_to": "2025-11-30",
  "region_names": ["강원특별자치도 속초시"], "visual_query": "먹은 음식", "parsed": true }
```

LLM 분해 실패 시. 조건을 못 뽑았으므로 BE는 날짜와 지역 필터 없이 전체 여행을 후보로 하고, AI는 질문 원문으로 임베딩 검색

```json
{ "intent": "SEARCH", "date_from": null, "date_to": null,
  "region_names": null, "visual_query": "작년 가을 속초에서 뭐 먹었지?", "parsed": false }
```

### 사진 검색과 답변

`POST /query/search`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| query | `string` | 제안 추가. 사용자 질문 원문, `QUESTION` 답변 생성에 사용 |
| intent | `string` | 분해 결과 |
| visual_query | `string` \| `null` | 분해 결과. null이면 `query`로 임베딩 |
| candidates | `object[]` | 제안 변경(v1은 `candidate_attachment_ids`). BE가 좁힌 후보, 빈 배열이면 결과 없음. 정리에서 장소 폴더에 배정된 사진만 대상, 미분류(위치 불명, 기간 밖, 흐림, 중복)는 제외 *(10/14)* |
| candidates[].trip_attachment_id | `number` | |
| candidates[].analyze_storage_key | `string` | `QUESTION` 답변 때 VLM에 넘길 사진 |
| candidates[].taken_at | `string` \| `null` | 답변 문맥, "언제" 질문용 |
| candidates[].place_name | `string` \| `null` | 답변 문맥, "어디서" 질문용 |
| candidates[].trip_name | `string` \| `null` | 답변 문맥, 여러 여행에 걸친 질문용 |
| limit | `number` | 1에서 50, 기본 30. `SEARCH`의 반환 상한, `QUESTION`은 무시하고 k장(초안 5) |

```json
{
  "query": "작년 가을 속초에서 뭐 먹었지?",
  "intent": "QUESTION",
  "visual_query": "먹은 음식",
  "candidates": [
    { "trip_attachment_id": 412, "analyze_storage_key": "trips/31/analyze/q1.jpg",
      "taken_at": "2025-10-04T12:31:00+09:00", "place_name": "속초중앙시장", "trip_name": "속초 가을" },
    { "trip_attachment_id": 415, "analyze_storage_key": "trips/31/analyze/q4.jpg",
      "taken_at": "2025-10-04T18:02:00+09:00", "place_name": "동명항", "trip_name": "속초 가을" }
  ],
  "limit": 30
}
```

**Response 200**

응답 모양은 intent와 무관하게 같음. 폴더 단위 결과는 BE가 `trip_place_id`로 묶고 폴더 점수는 사진 최고 점수

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| attachments | `object[]` | 유사도순, 임계값 미달은 제외, 없으면 빈 배열. `SEARCH`는 최대 `limit`, `QUESTION`은 VLM에 넣은 상위 k장이며 답변의 근거 |
| attachments[].trip_attachment_id | `number` | |
| attachments[].score | `number` | 상대 순위용 |
| answer | `string` \| `null` | `QUESTION`이고 근거 사진으로 답할 수 있을 때만, 두세 문장. 확인 불가 문장은 붙이지 않음 *(10/20 Q10)* |
| answer_error | `string` \| `null` | `QUESTION`인데 답변이 없을 때, `VLM_UNAVAILABLE`, `TIMEOUT`, `NO_EVIDENCE`. `NO_EVIDENCE`는 컷오프를 통과한 근거 사진이 없거나, 근거 사진으로 질문에 답할 수 없다고 판단한 경우 *(10/20 Q10)*. 사진 목록은 그대로 반환 |

```json
{
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.288 },
    { "trip_attachment_id": 415, "score": 0.271 }
  ],
  "answer": "속초중앙시장에서 닭강정을, 저녁에는 동명항에서 회를 드셨습니다.",
  "answer_error": null
}
```

```json
{
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.288 },
    { "trip_attachment_id": 415, "score": 0.271 }
  ],
  "answer": null,
  "answer_error": "VLM_UNAVAILABLE"
}
```

| 오류 | 상황 |
| --- | --- |
| 422 `INVALID_REQUEST` | 필드 누락, 형식 오류 |
| 503 `MODEL_NOT_READY` | 임베딩 모델 사용 불가, 검색 자체 불가 |
| 200 + `answer_error` | 사진 검색은 성공, 답변만 실패 |

---

## 헬스체크

`GET /health`, v1 명세와 같은 필드. worker 상시 가동으로 `idle_seconds` 기반 정지 판단은 사용하지 않음

## 미정

| 항목 | 협의 대상 |
| --- | --- |
| Kafka 인증, 복제 수와 `min.insync.replicas`, AI consumer group 이름 | 클라우드 |
| 요청 메시지 처리 실패 규칙(DLT와 FAILED의 경계, 위 제안), DLT 재처리 정책 | BE |
| `trigger`와 요청 토픽의 중복, 결과 토픽을 요청 토픽 기준으로 정하는 것 | BE |
| 사진 상한 200장이 기존 사진과 새 사진 합산인지 | BE, FE |
| 분위기 변경 미리보기를 동기 HTTP로 유지할지 | AI, BE |
| 진행률 규칙, 단계마다 0부터 시작하는 현재 방식 유지 여부 | FE, BE |
