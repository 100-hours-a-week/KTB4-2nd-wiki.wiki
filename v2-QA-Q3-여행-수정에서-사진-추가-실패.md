[[v2 QA 이슈 정리]]의 Q3 상세. 담당 BE, 해결됨

- 원인: BE의 사진 추가 요청에 `trigger` 필드가 빠져 AI가 요청 형식 오류(`INVALID_REQUEST`)로 거부
- 해결: BE PR #321
