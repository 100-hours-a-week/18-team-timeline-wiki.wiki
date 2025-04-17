**왜 필요한가?**
- Request 및 Response의 JSON 포맷을 확실히 하여 혼선이 없도록 함
- 각 엔드포인트가 어떤 기능을 하는지, 오류 상황마다 어떻게 처리되는지를 확정함

**현황**
- /timeline: 키워드와 기간을 입력받으면, 기간만큼의 1-day 타임라인 카드 반환 (예: 90일이면 90개)
- /merge: 1-day 카드가 7개 초과 시 1-week 카드로 병합, 1-week 카드가 4개 초과 시 1-month 카드로 병합
- /hot: 개수(num)를 입력받아, 실시간 핫이슈 키워드를 num개만큼 반환

**향후 논의 필요**
- 핫이슈 생성 시 각각의 키워드로 여러 번 생성 요청? (장점: 구현이 단순 / 단점: 느릴 수도 있음)
- 키워드 리스트를 전달, 한번에 응답받기? (장점: 빠를 수도 있음 / 단점: 새로운 엔드포인트 설계, API를 또 재정의해야 함)

---

1. [API 입출력 규격](https://docs.google.com/spreadsheets/d/1igP9JajoZO6TfKZO6gsBdjbvkaK8mHlD7vKtxnnJPrw/edit?usp=sharing)
- timeline: 키워드와 기간(일수)을 요청, 해당하는 일수만큼의 타임라인 카드 반환
- merge: 일 단위 카드가 7개 초과, 주 단위 카드가 4개 초과 시 해당 카드들을 요약하여 상위 단위로 변환
2. API 인증 방법 및 흐름
- HTTP X-API-KEY를 활용. 추가 조사 필요
3. 에러 목록 및 처리
- 400 Bad request: 백엔드 쪽에서의 입력이 잘못된 형식일 경우 반환
- 404 Not found: 연관 뉴스가 없는 경우 / 검색어가 필터링된 경우 반환
- 429 Too many requests: API Rate limit 정책에 의해, 재시도 시간 반환
- 500 Internal server error: 인공지능 서버에 에러가 발생한 경우 반환(타임아웃, 재생성 limit)