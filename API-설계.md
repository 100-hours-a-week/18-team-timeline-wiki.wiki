**왜 필요한가?**
- Request 및 Response의 JSON 포맷을 확실히 하여 혼선이 없도록 함
- 각 엔드포인트가 어떤 기능을 하는지, 오류 상황마다 어떻게 처리되는지를 확정함

**현황 및 이슈**
- 타임라인 카드 하나의 기간을 고정하지 않도록 하면서, Date를 넘겨받기로 함
- 대표 이미지는 URL을 전달하는 것으로 확정. 추후 이미지를 여러 개 넘길 수도

**향후 방향**
- 기간이 오래된 타임라인을 합치는 merge 엔드포인트 추가 필요
- 핫이슈를 스크래핑하여, 백엔드에 POST하는 API 필요

---

1. [API 입출력 규격](https://docs.google.com/spreadsheets/d/1igP9JajoZO6TfKZO6gsBdjbvkaK8mHlD7vKtxnnJPrw/edit?usp=sharing)
- timeline: 키워드와 기간(일수)을 요청, 해당하는 일수만큼의 타임라인 카드 반환
- merge: 일 단위 카드가 7개 초과, 주 단위 카드가 4개 초과 시 해당 카드들을 요약하여 상위 단위로 변환
2. API 인증 방법 및 흐름
- HTTP X-API-KEY를 활용
3. 에러 목록 및 처리
- 400 Bad request: 백엔드 쪽에서의 입력이 잘못된 형식일 경우 반환
- 404 Not found: 연관 뉴스가 없는 경우 / 검색어가 필터링된 경우 반환
- 429 Too many requests: API Rate limit 정책에 의해, 재시도 시간 반환
- 500 Internal server error: 인공지능 서버에 에러가 발생한 경우 반환(타임아웃, 재생성 limit)