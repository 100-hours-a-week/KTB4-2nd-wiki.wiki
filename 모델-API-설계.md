## API 엔드포인트 목록

| Method | 엔드포인트 | 기능 | 방식 | 버전 |
| --- | --- | --- | --- | --- |
| POST | `/trips/{trip_id}/process` | 사진 정리, 완료까지 대기 후 결과 반환 | 동기, 200. v2부터 비동기 202 | v1 |
| GET | `/trips/{trip_id}/process` | 정리 작업 상태와 결과 조회 | 동기. v1은 선택(진행률 표시, 연결 끊김 뒤 결과 회수), v2는 2초 폴링 | v1 |
| DELETE | `/trips/{trip_id}/process` | 정리 작업 취소 | 동기 | v1 |
| GET | `/health` | 헬스체크와 유휴 상태 | 동기 | v1 |
| POST | `/trips/{trip_id}/story` | 스토리 생성 작업 접수 | 비동기, 202 | v2 |
| GET | `/trips/{trip_id}/story` | 스토리 작업 상태와 결과 조회 | 동기, 2초 폴링 | v2 |
| DELETE | `/trips/{trip_id}/story` | 스토리 작업 취소 | 동기 | v2 |
| POST | `/trips/{trip_id}/story/rewrite` | 분위기 변경 미리보기, 캡션 재사용 | 동기, 30초 이내 | v2 |
| POST | `/trips/{trip_id}/attachments/similar` | 유사 사진 후보 | 동기 | v2 |
| POST | `/query/parse` | 자연어 질의를 검색 조건으로 분해 | 동기 | v2 |
| POST | `/query/search` | 후보 안에서 사진 검색과 답변 | 동기 | v2 |

## 공통 규약

| 항목 | 값 |
| --- | --- |
| 인증 | `Authorization: Bearer {API_KEY}`, 없거나 틀리면 401 |
| 시각 | ISO 8601, KST 오프셋 포함 `2026-10-12T06:14:00+09:00`. 날짜 전용은 `YYYY-MM-DD` |
| 식별자 | `trip_id`, `trip_place_id`, `trip_attachment_id`는 백엔드 DB 값. 작업은 `trip_id`와 종류(정리, 스토리)로 식별 |
| 작업 규칙 | 여행과 종류당 진행 중 작업 1개. 진행 중에 다시 `POST`하면 409. `FAILED`, `CANCELED`, `COMPLETED` 뒤의 `POST`는 새 시도로 접수하고 이전 결과를 덮어씀. 재시도와 재처리가 이 경로 |
| v1 동기 호출 | 정리 `POST`는 파이프라인 완료까지 연결을 유지하고 최종 상태를 반환. 대기 상한은 타임아웃 30분. 연결이 끊겨도 작업은 계속되고 결과는 남으므로 `GET`으로 회수. v2부터 202 접수 후 폴링 |
| 오류 본문 | `{ "error": { "code", "message", "detail" } }` |

| 오류 코드 | HTTP | 상황 |
| --- | --- | --- |
| `INVALID_REQUEST` | 422 | 필드 누락 또는 형식 오류 |
| `UNAUTHORIZED` | 401 | API 키 없음 또는 불일치 |
| `DUPLICATE_TASK` | 409 | 같은 여행의 같은 종류 작업이 진행 중 |
| `TASK_NOT_CANCELABLE` | 409 | 이미 완료, 실패, 취소된 작업 |
| `TASK_NOT_FOUND` | 404 | 그 여행의 작업 기록 없음. AI 재기동 뒤에는 다시 `POST` |
| `RATE_LIMITED` | 429 | 동시 4건 초과는 대기열에 `QUEUED`, 대기열 20건 초과 시 429. 지수 백오프 재요청 |
| `MODEL_NOT_READY` | 503 | 모델 적재 미완료 |
| `DOWNLOAD_FAILED` | 작업 FAILED | 사본 다운로드 3회 재시도 실패. `detail`에 키 목록 |
| `WORKER_DEAD` | 작업 FAILED | 워커 콜백 120초 중단 |
| `TIMEOUT` | 작업 FAILED | 처리 시간 상한 초과. 정리는 v1 CPU 30분, v2 이후 GPU 5분. 스토리는 5분 |
| `DECODE_FAILED` | 작업 FAILED | 이미지 디코딩 실패. `detail`에 `trip_attachment_id` 목록 |
| `INTERNAL_ERROR` | 500 또는 작업 FAILED | 그 외 |

---

## 사진 정리

`POST /trips/{trip_id}/process`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| execution_id | `string` \| `null` | 백엔드가 실행마다 발급하는 식별자. AI는 저장만 하고 모든 응답에 그대로 반환, 백엔드가 이전 실행의 늦은 응답을 걸러내는 용도 |
| trip_name | `string` | 1~10자 |
| period | `object` | `start_date`, `end_date` |
| regions | `object[]` | 여행 지역 좌표, 1~10개, `trip_regions` 값. v1 미사용, v2 이후 지역 검증용으로 계약에 유지 |
| regions[].latitude | `number` | |
| regions[].longitude | `number` | |
| attachments | `object[]` | 1~200개, `trip_attachments` 값. 상한은 프론트와 백엔드가 보장하며 AI는 초과 시 `INVALID_REQUEST` |
| attachments[].trip_attachment_id | `number` | |
| attachments[].analyze_storage_key | `string` | 1024px JPEG 사본 키 |
| attachments[].taken_at | `string` \| `null` | 백엔드가 원본 EXIF에서 추출 |
| attachments[].latitude | `number` \| `null` | |
| attachments[].longitude | `number` \| `null` | |
| attachments[].device_model | `string` \| `null` | EXIF Make + Model, 기기별 일 단위 시계 보정용. 보정 미채택 시 삭제 |
| existing_places | `object[]` | 재처리 시에만, v2 |
| existing_places[].trip_place_id | `number` | |
| existing_places[].latitude | `number` | |
| existing_places[].longitude | `number` | |

```json
{
  "execution_id": "a3f9c2e1",
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "regions": [
    { "latitude": 33.4996, "longitude": 126.5312 }
  ],
  "attachments": [
    { "trip_attachment_id": 101, "analyze_storage_key": "trips/77/analyze/a1b2c3.jpg",
      "taken_at": "2026-10-12T06:14:00+09:00", "latitude": 33.4580, "longitude": 126.9423,
      "device_model": "Apple iPhone 15" },
    { "trip_attachment_id": 102, "analyze_storage_key": "trips/77/analyze/d4e5f6.jpg",
      "taken_at": "2026-10-09T06:31:00+09:00", "latitude": null, "longitude": null,
      "device_model": "Canon EOS M50" }
  ],
  "existing_places": []
}
```

**Response 200, v1**

완료까지 연결을 유지한 뒤 최종 상태를 반환. 본문은 아래 "정리 작업 상태 조회"의 200 응답과 같은 형식이며 `status`는 `COMPLETED`, `FAILED`, `CANCELED` 중 하나. 대기 상한은 타임아웃 30분이며 초과 시 `FAILED`, `TIMEOUT`으로 반환

**Response 202, v2부터**

```json
{ "trip_id": 77, "status": "QUEUED", "total_attachments": 2 }
```

---

## 정리 작업 상태 조회

`GET /trips/{trip_id}/process`

**Response 200**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_id | `number` | |
| execution_id | `string` \| `null` | 요청의 값 그대로 |
| status | `string` | `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`, `CANCELED` |
| progress | `object` | `done`, `total` |
| current_step | `string` \| `null` | `DOWNLOADING`, `EMBEDDING`, `CLOCK`, `LOCATING`, `CLUSTERING`, `FILTERING`, `FINALIZING` |
| result | `object` \| `null` | COMPLETED일 때만 |
| error | `object` \| `null` | FAILED일 때만 |

```json
{
  "trip_id": 77, "status": "PROCESSING",
  "progress": { "done": 45, "total": 128 }, "current_step": "EMBEDDING",
  "result": null, "error": null
}
```

### 정리 result

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| places | `object[]` | 장소 폴더, 재방문은 한 폴더 |
| places[].place_id | `string` | 응답 안에서만 유효, `p1` 형식 |
| places[].matched_trip_place_id | `number` \| `null` | v2 재처리 시 좌표가 대응되는 기존 폴더, null이면 신규. v1은 항상 null |
| places[].latitude | `number` | 폴더 기준 좌표 |
| places[].longitude | `number` | |
| places[].first_taken_at | `string` \| `null` | 폴더 안 첫 사진 시각, `started_at`용. 폴더 전체가 시각 없음이면 null, 백엔드는 `created_at`으로 대체 |
| places[].last_taken_at | `string` \| `null` | 폴더 안 마지막 사진 시각, `ended_at`용 |
| places[].representative_attachment_id | `number` | 폴더 썸네일 |
| places[].attachments | `object[]` | |
| places[].attachments[].trip_attachment_id | `number` | |
| places[].attachments[].taken_at | `string` \| `null` | 시계 보정이 적용된 값, 원래 없으면 null |
| places[].attachments[].latitude | `number` | |
| places[].attachments[].longitude | `number` | |
| places[].attachments[].region_origin | `string` | `EXIF`, `INFERRED` |
| places[].attachments[].evaluation | `number` | 품질 점수 0~100, 선명도 기반. v1은 저장만, v2 스토리 선별용 |
| unclassified | `object[]` | 폴더에 넣지 않은 사진 |
| unclassified[].trip_attachment_id | `number` | |
| unclassified[].issue | `string` | `UNCLEAR_LOCATION` 위치 불명과 여행 기간 밖, `BLURRY`, `DUPLICATED` |
| unclassified[].place_id | `string` \| `null` | 복구 대상 폴더, `BLURRY`와 `DUPLICATED`는 필수 |
| unclassified[].duplicate_of_attachment_id | `number` \| `null` | `DUPLICATED`일 때 원본 |
| unclassified[].taken_at | `string` \| `null` | |
| unclassified[].latitude | `number` \| `null` | |
| unclassified[].longitude | `number` \| `null` | |
| unclassified[].region_origin | `string` | `EXIF`, `INFERRED`, `UNKNOWN` |
| unclassified[].evaluation | `number` \| `null` | |
| failed | `object[]` | 정상 경로에서는 빈 배열 |
| failed[].trip_attachment_id | `number` | |
| failed[].reason | `string` | `DECODE_FAILED`. 다운로드 실패는 작업 전체 `FAILED` |
| clock_offsets | `object[]` | 기기별 적용한 날짜 보정 |
| clock_offsets[].device_model | `string` | |
| clock_offsets[].days | `number` | 적용 일수, 정수 |
| clock_offsets[].matched_pairs | `number` | 근거가 된 사진 쌍 수 |

```json
{
  "trip_id": 77, "execution_id": "a3f9c2e1", "status": "COMPLETED",
  "progress": { "done": 128, "total": 128 }, "current_step": null,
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
        "region_origin": "EXIF", "evaluation": 31 }
    ],
    "failed": [],
    "clock_offsets": [ { "device_model": "Canon EOS M50", "days": 3, "matched_pairs": 5 } ]
  },
  "error": null
}
```

**Response 200, 실패**

```json
{
  "trip_id": 77, "status": "FAILED",
  "progress": { "done": 12, "total": 128 }, "current_step": null,
  "result": null,
  "error": { "code": "DOWNLOAD_FAILED", "message": "사본 다운로드에 실패했습니다.",
             "detail": { "keys": ["trips/77/analyze/d4e5f6.jpg"] } }
}
```

---

## 정리 작업 취소

`DELETE /trips/{trip_id}/process`

**Response 200**

```json
{ "trip_id": 77, "execution_id": "a3f9c2e1", "status": "CANCELED" }
```

---

## 헬스체크

`GET /health`

**Response 200, 준비 미완료와 장애 시 503**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| status | `string` | `ok` 200, `starting` 503 모델 적재 중, `degraded` 503 워커 재기동 중 |
| model_loaded | `boolean` | false면 처리 요청에 503 |
| model_name | `string` | |
| active_tasks | `number` | 처리 중 |
| queued | `number` | 대기열 |
| idle_seconds | `number` | 마지막 작업 종료 후 경과 초. 작업이 없었으면 기동 후 경과 초 |

기동 확인: 5초 간격, 연결 실패와 503은 같은 "아직", 200이고 `model_loaded: true`면 접수. 3분 초과 시 포기
정지 판단: 1분 간격, `active_tasks == 0`, `queued == 0`, `idle_seconds > 600`이면 `StopInstances`

```json
{ "status": "ok", "model_loaded": true, "model_name": "siglip2-so400m-naflex",
  "active_tasks": 0, "queued": 0, "idle_seconds": 640 }
```

```json
{ "status": "starting", "model_loaded": false, "model_name": "siglip2-so400m-naflex",
  "active_tasks": 0, "queued": 0, "idle_seconds": 0 }
```

---

## 스토리 생성, v2

`POST /trips/{trip_id}/story`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_name | `string` | 요약 문장에 사용 |
| period | `object` | `start_date`, `end_date`, `day_label`의 N째 날 계산에 사용 |
| mood | `string` | `PLAIN`, `EMOTIONAL`, `HUMOROUS`, `CALM`, `LITERARY` |
| places | `object[]` | 선택한 폴더 1~10개 |
| places[].trip_place_id | `number` | |
| places[].place_name | `string` | 백엔드 역지오코딩 결과 |
| places[].attachments | `object[]` | 폴더의 사진 전부, `ACTIVE` 상태만. AI가 이 중에서 고름 |
| places[].attachments[].trip_attachment_id | `number` | |
| places[].attachments[].analyze_storage_key | `string` | |
| places[].attachments[].taken_at | `string` | |
| places[].attachments[].evaluation | `number` \| `null` | 정리 결과의 품질 점수 |

```json
{
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "mood": "EMOTIONAL",
  "places": [
    { "trip_place_id": 5001, "place_name": "성산일출봉",
      "attachments": [
        { "trip_attachment_id": 101, "analyze_storage_key": "trips/77/analyze/a1.jpg",
          "taken_at": "2026-10-12T06:14:00+09:00", "evaluation": 74 },
        { "trip_attachment_id": 102, "analyze_storage_key": "trips/77/analyze/a2.jpg",
          "taken_at": "2026-10-12T06:31:00+09:00", "evaluation": 91 },
        { "trip_attachment_id": 107, "analyze_storage_key": "trips/77/analyze/a7.jpg",
          "taken_at": "2026-10-12T07:02:00+09:00", "evaluation": 80 }
      ] },
    { "trip_place_id": 5002, "place_name": "협재해수욕장",
      "attachments": [
        { "trip_attachment_id": 131, "analyze_storage_key": "trips/77/analyze/b1.jpg",
          "taken_at": "2026-10-12T15:20:00+09:00", "evaluation": 88 },
        { "trip_attachment_id": 158, "analyze_storage_key": "trips/77/analyze/b8.jpg",
          "taken_at": "2026-10-13T18:05:00+09:00", "evaluation": 93 },
        { "trip_attachment_id": 163, "analyze_storage_key": "trips/77/analyze/b9.jpg",
          "taken_at": "2026-10-13T18:22:00+09:00", "evaluation": 85 }
      ] }
  ]
}
```

**Response 202**

```json
{ "trip_id": 77, "status": "QUEUED" }
```

### 스토리 작업 상태 조회

`GET /trips/{trip_id}/story`, `DELETE /trips/{trip_id}/story`

정리 작업 상태 조회와 같은 구조. `current_step`은 `SELECTING`, `CAPTIONING`, `WRITING`, `VERIFYING`이고 `progress`는 단계 기준 `{ "done": 2, "total": 4 }`. 정리처럼 사진 수를 세지 않음

### 스토리 result

블록 하나가 사진 한 장, `story_blocks` 행과 1:1. 폴더마다 최대 3장을 골라 촬영 시각순으로 나열하며, 여러 날 방문한 폴더는 날마다 최소 1장. 폴더 최대 10개이므로 블록은 최대 30개. `day_label`과 `trip_place_id`는 블록마다 반복되므로 백엔드가 그대로 저장하고 조회 시 `day_label`로 묶음

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| story_summary | `string` | 최대 40자, 스토리 전체 한 줄 요약 |
| blocks | `object[]` | 촬영 시각순 |
| blocks[].order_number | `number` | 1부터 |
| blocks[].trip_place_id | `number` | 사진이 속한 폴더 |
| blocks[].trip_attachment_id | `number` | 사진 |
| blocks[].day_label | `string` | 최대 40자, `N째 날, 장소명` |
| blocks[].detail_summary | `string` | 최대 40자, 사진 한 장의 캡션 |
| blocks[].memo | `string` | 최대 125자, 사진 한 장의 서술 문장 |
| verification | `object` | `passed`, `retry_count` |

```json
{
  "story_summary": "바람과 노을로 채운 제주 사흘",
  "blocks": [
    { "order_number": 1, "trip_place_id": 5001, "trip_attachment_id": 102,
      "day_label": "첫째 날, 성산일출봉", "detail_summary": "능선 위에서 본 일출",
      "memo": "새벽 어스름을 헤치고 오른 능선 위에서 하루가 시작됐다." },
    { "order_number": 2, "trip_place_id": 5001, "trip_attachment_id": 107,
      "day_label": "첫째 날, 성산일출봉", "detail_summary": "정상 표지석 앞 단체 사진",
      "memo": "정상에 오르니 바람이 세서 모두 머리를 붙잡고 웃었다." },
    { "order_number": 3, "trip_place_id": 5002, "trip_attachment_id": 131,
      "day_label": "첫째 날, 협재해수욕장", "detail_summary": "에메랄드빛 바다와 백사장",
      "memo": "오후에는 협재로 옮겨 발만 담그고 한참을 앉아 있었다." },
    { "order_number": 4, "trip_place_id": 5002, "trip_attachment_id": 158,
      "day_label": "둘째 날, 협재해수욕장", "detail_summary": "노을 진 바다",
      "memo": "다음 날 같은 자리에 다시 왔다. 이번엔 노을을 보려고." },
    { "order_number": 5, "trip_place_id": 5002, "trip_attachment_id": 163,
      "day_label": "둘째 날, 협재해수욕장", "detail_summary": "노을 앞 실루엣",
      "memo": "해가 다 넘어갈 때까지 아무도 자리를 뜨지 않았다." }
  ],
  "verification": { "passed": true, "retry_count": 0 }
}
```

위 예시에서 협재해수욕장 폴더 5002는 첫째 날과 둘째 날 두 번 방문했으므로 같은 `trip_place_id`가 다른 `day_label`로 두 번 나옴

---

## 분위기 변경 미리보기, v2

`POST /trips/{trip_id}/story/rewrite`

캡션은 재사용하고 요약과 `memo`만 다시 생성. 저장하지 않음

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_name | `string` | |
| period | `object` | `start_date`, `end_date`, `day_label` 계산용 |
| mood | `string` | 바꿀 분위기 |
| blocks | `object[]` | 현재 스토리 블록 |
| blocks[].order_number | `number` | |
| blocks[].trip_attachment_id | `number` | |
| blocks[].place_name | `string` | |
| blocks[].taken_at | `string` | |
| blocks[].detail_summary | `string` | 기존 캡션, 그대로 재사용 |

```json
{
  "trip_name": "제주도 가을",
  "period": { "start_date": "2026-10-12", "end_date": "2026-10-14" },
  "mood": "CALM",
  "blocks": [
    { "order_number": 1, "trip_attachment_id": 102, "place_name": "성산일출봉",
      "taken_at": "2026-10-12T06:31:00+09:00", "detail_summary": "능선 위에서 본 일출" },
    { "order_number": 2, "trip_attachment_id": 107, "place_name": "성산일출봉",
      "taken_at": "2026-10-12T07:02:00+09:00", "detail_summary": "정상 표지석 앞 단체 사진" }
  ]
}
```

**Response 200**

```json
{
  "story_summary": "차분히 돌아본 제주",
  "blocks": [
    { "order_number": 1, "trip_attachment_id": 102,
      "day_label": "첫째 날, 성산일출봉", "memo": "새벽의 공기가 차분하게 느껴졌다." },
    { "order_number": 2, "trip_attachment_id": 107,
      "day_label": "첫째 날, 성산일출봉", "memo": "바람이 세었지만 오히려 정신이 맑아졌다." }
  ]
}
```

---

## 유사 사진 후보, v2

`POST /trips/{trip_id}/attachments/similar`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 기준 사진 |
| candidate_attachment_ids | `number[]` | 같은 여행의 후보, 백엔드가 선별 |
| limit | `number` | 1~50, 기본 10 |

**Response 200**

```json
{
  "source_attachment_id": 501,
  "items": [
    { "trip_attachment_id": 506, "score": 0.94 },
    { "trip_attachment_id": 507, "score": 0.91 }
  ]
}
```

---

## 질의 분해, v2

`POST /query/parse`

검색은 두 번 호출. 분해 결과로 백엔드가 DB에서 후보를 좁힌 뒤 검색을 호출

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| query | `string` | 2~100자 |
| trip_id | `number` \| `null` | 범위 제한 |

**Response 200**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| intent | `string` | `SEARCH`, `QUESTION` |
| date_from | `string` \| `null` | 촬영일 하한 |
| date_to | `string` \| `null` | 촬영일 상한 |
| region_names | `string[]` \| `null` | `trip_regions.region_name`과 대조 |
| visual_query | `string` \| `null` | 사진 내용 조건 |

```json
{ "intent": "QUESTION", "date_from": "2025-09-01", "date_to": "2025-11-30",
  "region_names": ["속초"], "visual_query": "먹은 음식" }
```

---

## 사진 검색과 답변, v2

`POST /query/search`

**Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| intent | `string` | 분해 결과 |
| visual_query | `string` \| `null` | 분해 결과 |
| candidate_attachment_ids | `number[]` | 백엔드가 좁힌 후보, 빈 배열이면 결과 없음 |
| limit | `number` | 1~50, 기본 30. `SEARCH`의 반환 상한. `QUESTION`은 무시하고 AI 설정값 k장(초안 5)만 반환 |

**Response 200**

응답 모양은 intent와 무관하게 같음. 폴더 단위 결과는 백엔드가 `trip_place_id`로 묶어 만들고 폴더 점수는 사진 최고 점수

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| attachments | `object[]` | 유사도순, 임계값 미달은 제외, 없으면 빈 배열. `SEARCH`는 최대 `limit`, `QUESTION`은 VLM에 입력한 상위 k장(초안 5)이며 이것이 답변의 근거 |
| attachments[].trip_attachment_id | `number` | |
| attachments[].score | `number` | 상대 순위용 |
| answer | `string` \| `null` | `QUESTION`이고 답변 생성에 성공했을 때만 |
| answer_error | `string` \| `null` | `QUESTION`인데 답변 생성에 실패한 경우의 오류 코드, 사진 목록은 그대로 반환 |

```json
{
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.312 },
    { "trip_attachment_id": 415, "score": 0.288 },
    { "trip_attachment_id": 508, "score": 0.265 },
    { "trip_attachment_id": 511, "score": 0.259 },
    { "trip_attachment_id": 520, "score": 0.244 },
    { "trip_attachment_id": 533, "score": 0.231 },
    { "trip_attachment_id": 540, "score": 0.219 }
  ],
  "answer": null,
  "answer_error": null
}
```

```json
{
  "attachments": [
    { "trip_attachment_id": 412, "score": 0.288 },
    { "trip_attachment_id": 415, "score": 0.271 },
    { "trip_attachment_id": 418, "score": 0.240 },
    { "trip_attachment_id": 423, "score": 0.221 },
    { "trip_attachment_id": 430, "score": 0.205 }
  ],
  "answer": "물회와 회국수를 드셨습니다.",
  "answer_error": null
}
```
