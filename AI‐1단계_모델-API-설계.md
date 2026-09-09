## API 엔드포인트 목록

| **HTTP Method** | **엔드포인트** | **기능 설명** |
| --- | --- | --- |
| POST | /trips/{trip_id}/process | 여행 사진 정리 작업 접수 후 작업 ID 반환 |
| GET | /tasks/{task_id} | 정리 및 스토리 작업의 진행 상태와 결과 조회 |
| DELETE | /tasks/{task_id} | 진행 중인 작업 취소 |
| POST | /stories | 여행 스토리 생성 작업 접수 |
| POST | /query (v2) | 자연어 입력 기반 사진 검색 및 질의응답 |
| GET | /health | 헬스체크 |

---
## 공통 오류 응답 형식

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| error | `object` | 오류 정보 |
| error.code | `string` | 오류 코드 |
| error.message | `string` | 오류 메시지 |
| error.detail | `object` \| `null` | 부가 정보 |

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
| `INVALID_REQUEST` | 필드 누락 또는 형식 오류 |
| `TOO_MANY_ATTACHMENTS` | 사진 200장 초과 |
| `DUPLICATE_TASK` | 동일 멱등성 키의 작업 진행 중, 기존 task_id 동반 반환 |
| `RATE_LIMITED` | 동시 처리 한도 초과 |
| `MODEL_NOT_READY` | 모델 로딩 미완료 |
| `TIMEOUT` | 처리 시간 상한 초과 |
| `DOWNLOAD_FAILED` | 스토리지 접근 자체가 불가 |
| `INTERNAL_ERROR` | 그 외 예외 |

모든 시각 필드는 ISO 8601 오프셋 포함 형식이며 KST 고정, 날짜 전용 필드는 `YYYY-MM-DD` 형식

---
## API 입력과 출력 형식 명세서

### 사진 정리
`/trips/{trip_id}/process`

### **Path Parameter**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_id | `number` | 백엔드의 여행 식별자 |

### **Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_name | `string` | 여행 이름, 1~10자 |
| period | `object` \| `null` | 여행 기간, 클러스터링 시간 범위 제한에 사용 |
| period.start_date | `string` | 여행 시작일, 날짜 전용 형식 |
| period.end_date | `string` | 여행 종료일, 날짜 전용 형식 |
| hinted_places | `string[]` \| `null` | 사용자 입력 장소 힌트, 항목 1~40자, 최대 10개, 강제하지 않음 |
| attachments | `object[]` | 처리 대상 사진 목록, 1~200개 |
| existing_visits | `object[]` \| `null` | 재처리 시에만 전달하는 기존 방문 정보 |

**Attachments 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 백엔드가 부여한 사진 식별자 |
| analyze_storage_key | `string` | AI 분석용 리사이즈 사본 키, 최대 500자, 긴 변 1024px, EXIF 보존 |
| taken_at | `string` \| `null` | 촬영 시각, 재처리 시 백엔드가 전달, 비어 있으면 신규 사진 |
| latitude | `number` \| `null` | 위도, 재처리 시 백엔드가 전달 |
| longitude | `number` \| `null` | 경도, 재처리 시 백엔드가 전달 |
| region_origin | `string` \| `null` | 좌표 출처: "EXIF", "INFERRED", "UNKNOWN" |

**Existing Visits 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_place_id | `number` | 백엔드의 영속 방문 식별자 |
| latitude | `number` | 방문 지점 위도 |
| longitude | `number` | 방문 지점 경도 |
| started_at | `string` | 방문 시작 시각 |
| ended_at | `string` | 방문 종료 시각 |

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

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | UUID v4 |
| status | `string` | 작업 상태: "QUEUED" |
| total_attachments | `number` | 접수된 사진 수 |

**202 Accepted**
```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "QUEUED",
  "total_attachments": 2
}
```

**409 Conflict / 422 Unprocessable Entity / 429 Too Many Requests / 503 Service Unavailable**
```json
{
  "error": {
    "code": "TOO_MANY_ATTACHMENTS",
    "message": "Error Message",
    "detail": null
  }
}
```

---

### 작업 상태 조회
`/tasks/{task_id}`

### **Path Parameter**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | 작업 식별자 UUID |

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | 작업 식별자 |
| status | `string` | 작업 상태: "QUEUED", "PROCESSING", "COMPLETED", "FAILED", "CANCELED" |
| progress | `object` | 처리 진척도, done 및 total |
| current_step | `string` \| `null` | 진행 단계: 정리는 "DOWNLOADING", "PARSING_EXIF", "FILTERING", "EMBEDDING", "MATCHING", "CLUSTERING", "FINALIZING", 스토리는 "SELECTING", "BUILDING_FACTS", "GENERATING", "VERIFYING" |
| step_index | `number` \| `null` | 현재 단계 번호 |
| step_total | `number` \| `null` | 전체 단계 수 |
| started_at | `string` \| `null` | 작업 시작 시각 |
| ended_at | `string` \| `null` | 작업 종료 시각 |
| result | `object` \| `null` | 완료 시 결과, 미완료 시 null |
| error | `object` \| `null` | 실패 시 오류 정보, 그 외 null |

**Result 항목, 사진 정리**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| visits | `object[]` | 방문 단위 정리 결과 |
| unclassified | `object[]` | 폴더에 배정하지 않은 사진, 오류가 아닌 판정 결과 |
| failed | `object[]` | 처리 자체가 불가능했던 사진 |
| offset_status | `string` | 카메라 시계 오프셋 추정 결과: "APPLIED", "REJECTED", "NOT_NEEDED" |
| offset_seconds | `number` \| `null` | 적용한 보정 초 |

**Visits 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| visit_id | `string` | 응답 내에서만 유효한 임시 방문 식별자 |
| matched_trip_place_id | `number` \| `null` | 재처리 시 대응되는 기존 방문 식별자, null이면 신규 방문 |
| order_number | `number` | started_at 기준 방문 순서, 1부터 부여 |
| place | `object` | 방문 지점 좌표 및 place_name, place_name은 항상 null |
| started_at | `string` | 방문 시작 시각 |
| ended_at | `string` | 방문 종료 시각 |
| attachments | `object[]` | 방문에 배정된 사진 |
| representative_attachment_id | `number` | evaluation 최고값 사진의 식별자 |

**Visits Attachments 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 사진 식별자 |
| taken_at | `string` | 보정이 적용된 촬영 시각 |
| latitude | `number` \| `null` | 위도 |
| longitude | `number` \| `null` | 경도 |
| region_origin | `string` | 좌표 출처: "EXIF", "INFERRED", "UNKNOWN" |
| evaluation | `number` | 품질 점수 0~100, 대표컷 선정 기준 |

**Unclassified 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 사진 식별자 |
| issue | `string` | 미배정 사유: "UNCLEAR_LOCATION", "BLURRY", "DUPLICATED" |
| visit_id | `string` \| `null` | 복구 대상 방문, "BLURRY"와 "DUPLICATED"는 필수, "UNCLEAR_LOCATION"은 null |
| taken_at | `string` \| `null` | 촬영 시각 |
| latitude | `number` \| `null` | 위도 |
| longitude | `number` \| `null` | 경도 |
| region_origin | `string` | 좌표 출처 |
| evaluation | `number` \| `null` | 품질 점수 |
| duplicate_of_attachment_id | `number` \| `null` | "DUPLICATED"인 경우 원본으로 판정한 사진의 식별자 |

**Failed 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 사진 식별자 |
| reason | `string` | 실패 사유: "DOWNLOAD_FAILED", "DECODE_FAILED", "UNSUPPORTED_FORMAT" |

**200 OK, 처리 중**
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

**200 OK, 정리 완료**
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
      }
    ],
    "unclassified": [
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

**200 OK, 실패**
```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "FAILED",
  "progress": { "done": 12, "total": 128 },
  "current_step": null,
  "result": null,
  "error": {
    "code": "TIMEOUT",
    "message": "처리 시간 상한을 초과했습니다.",
    "detail": null
  }
}
```

**404 Not Found**
```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "존재하지 않는 task_id입니다.",
    "detail": null
  }
}
```

---

### 작업 취소
`/tasks/{task_id}`

### **Path Parameter**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | 작업 식별자 UUID |

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | 작업 식별자 |
| status | `string` | 작업 상태: "CANCELED" |

**200 OK**
```json
{
  "task_id": "b7f3c9e1-4a2d-4f88-9c11-2e5a7d0b1234",
  "status": "CANCELED"
}
```

---

### 스토리 생성
`/stories`

### **Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_id | `number` | 여행 식별자 |
| period | `object` | 여행 기간, 일차 계산에 사용 |
| visits | `object[]` | 스토리 대상 방문 목록 |
| mood | `string` | 문체: "PLAIN", "EMOTIONAL", "HUMOROUS", "CALM", "LITERARY", 기본값 "EMOTIONAL" |

**Visits 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| visit_id | `string` | 정리 결과의 방문 식별자 |
| place_name | `string` | 백엔드 역지오코딩 결과, 1~50자 |
| started_at | `string` | 방문 시작 시각 |
| ended_at | `string` | 방문 종료 시각 |
| attachments | `object[]` | 사진 식별자와 촬영 시각의 목록 |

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

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| task_id | `string` | UUID v4 |
| status | `string` | 작업 상태: "QUEUED" |

**202 Accepted**
```json
{
  "task_id": "d9a1f2b3-7c40-4e15-8b62-91a03f5d7788",
  "status": "QUEUED"
}
```

### **작업 완료 시 result**

결과는 `GET /tasks/{task_id}`의 `result` 필드로 조회

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| story_summary | `string` | 스토리 요약, 최대 20자, 비워서 반환하지 않음 |
| days | `object[]` | 일자별 스토리 |
| verification | `object` | 사실 검증 결과, passed 및 retry_count |

**Days 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| date | `string` | 해당 일자, 날짜 전용 형식 |
| day_label | `string` | 일차 표기와 대표 장소명 |
| entries | `object[]` | 사진 단위 서술 블록 |

**Entries 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| visit_id | `string` | 방문 식별자 |
| trip_attachment_id | `number` | 서술 대상 사진 식별자 |
| detail_summary | `string` | 사진 한 줄 요약 |
| memo | `string` | 생성된 서술 문장 |

```json
{
  "story_summary": "제주에서 보낸 가을 사흘",
  "days": [
    {
      "date": "2026-10-12",
      "day_label": "첫째 날, 성산일출봉",
      "entries": [
        {
          "visit_id": "v1",
          "trip_attachment_id": 102,
          "detail_summary": "성산일출봉 일출",
          "memo": "새벽 어스름을 헤치고 오른 능선 위에서 하루가 시작됐다."
        }
      ]
    }
  ],
  "verification": { "passed": true, "retry_count": 0 }
}
```

---

### 사진 검색 및 질의응답
`/query`

### **Request**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| user_id | `number` | 사용자 식별자 |
| query | `string` | 자연어 입력, 2~100자 |
| trip_id | `number` \| `null` | 특정 여행으로 범위 제한 |
| candidate_attachment_ids | `number[]` \| `null` | 백엔드가 날짜 및 지역 조건으로 선별한 후보 사진 식별자 |
| limit | `number` \| `null` | 반환 개수 상한, 1~50, 기본값 30 |

```json
{
  "user_id": 5,
  "query": "작년 가을 속초에서 뭐 먹었지?",
  "trip_id": null,
  "candidate_attachment_ids": [401, 405, 412, 415, 418, 423, 430, 441],
  "limit": 30
}
```

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| query | `string` | 입력 원문 |
| intent | `string` | 판별된 의도: "SEARCH", "QUESTION" |
| attachments | `object[]` | 유사도 상위 사진 목록, 임계값 미달 시 빈 배열 |
| answer | `string` \| `null` | "QUESTION"일 때만 채워지는 생성 답변 |
| evidence_attachment_ids | `number[]` \| `null` | 답변의 근거로 사용한 사진 식별자 |

**Attachments 항목**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| trip_attachment_id | `number` | 사진 식별자 |
| score | `number` | 코사인 유사도 점수 |

**200 OK, SEARCH**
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

**200 OK, QUESTION**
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

**200 OK, 결과 없음**
```json
{
  "query": "눈 오는 산",
  "intent": "SEARCH",
  "attachments": [],
  "answer": null,
  "evidence_attachment_ids": null
}
```

---

### 헬스 체크
`/health`

### **Response**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| status | `string` | 서버 상태: "ok" |
| model_loaded | `boolean` | 모델 로딩 완료 여부, false이면 처리 요청에 503 반환 |
| model_name | `string` | 적재된 모델 이름 |
| queue_depth | `number` | 대기열의 작업 수 |

**200 OK**
```json
{
  "status": "ok",
  "model_loaded": true,
  "model_name": "Qwen3-VL-Embedding-2B",
  "queue_depth": 2
}
```
