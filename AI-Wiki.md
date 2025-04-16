# 인공지능

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](https://github.com/100-hours-a-week/18-team-timeline-ai)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [데이터 수집 및 전처리](#데이터-수집-및-전처리)
> - [API 설계](#API-설계)
> - [모델](#모델)
> - [모델 성능 최적화](#모델-성능-최적화)
> - [아키텍처 모듈화](#아키텍처-모듈화)

<br />

## 개발 일정
| 기간 | 주요 작업 | 비고 |
|------|-------------|-------------|
| 03/31 ~ 04/11 | 서비스 기획 단계| 04/11 휴강 |
| 04/14 ~ 04/25 | API 및 모델 최적화 설계 | |
| 04/28 ~ 05/09 | 스크래핑 및 요약 MVP 개발 | 05/05 ~ 05/06 휴강 |
| 05/12 ~ 05/23 | 1차 출시, 피드백 수집 및 반영, 유지보수 | |
| 05/26 ~ 06/06 | 투표 / 댓글 분류 기능 추가 | 06/06 휴강 |
| 06/09 ~ 06/20 | 2차 출시, 지속적인 유지보수 | |
| 06/23 ~ 07/04 | 지속적인 유지보수 | |
| 07/07 ~ 07/18 | 지속적인 유지보수 | 07/14 ~ 07/18 부하테스트 |
| 07/21 ~ 08/01 | 지속적인 유지보수 | 07/28 ~ 07/29 휴강 |


<br />

## 데이터 수집 및 전처리
- [1. Youtube data API v3](https://developers.google.com/youtube/v3?hl=ko)
- [2. Webbaseloader by Wikipedia(HuggingFace api)](https://python.langchain.com/docs/integrations/document_loaders/wikipedia/)

| 수집방법                | 장점                | 단점                      |
|----------------------|--------------------|---------------------------|
| [Serper](https://serper.dev/)    | 기능적으로 완벽        | 첫 2500토큰이 끝, 시한부 서비스 |
| [SearchAPI](https://searchapi.io/)            | 기능적으로 무난        | 1달에 100토큰               |
| [SerpAPI](https://serpapi.com/)              | 기능적으로 무난        | 1달에 100토큰               |
| [Google Custom Search](https://developers.google.com/custom-search/v1/introduction?hl=ko) | 1일에 100토큰  | 검색의 질이 매우 낮음    |
| [Kakao API](https://developers.kakao.com/)            | 무제한 사용           | 뉴스만 필터링하기 쉽지 않음     |
| 직접 스크래핑           | 무료, 정보의 질도 괜찮음 | 속도가 매우 느림              |

<br />

## API 설계
1. [API 입출력 규격](https://docs.google.com/spreadsheets/d/1igP9JajoZO6TfKZO6gsBdjbvkaK8mHlD7vKtxnnJPrw/edit?usp=sharing)
2. API 인증 방법 및 흐름
- HTTP X-API-KEY를 활용
3. 에러 목록 및 처리
- 400 Bad request: 백엔드 쪽에서의 입력이 잘못된 형식일 경우 반환
- 404 Not found: 연관 뉴스가 없는 경우 / 검색어가 필터링된 경우 반환
- 429 Too many requests: API Rate limit 정책에 의해, 재시도 시간 반환
- 500 Internal server error: 인공지능 서버에 에러가 발생한 경우 반환(타임아웃, 재생성 limit)

**왜 필요한가?**
- Request 및 Response의 JSON 포맷을 확실히 하여 혼선이 없도록 함
- 각 엔드포인트가 어떤 기능을 하는지, 오류 상황마다 어떻게 처리되는지를 확정함

**현황 및 이슈**
- 타임라인 카드 하나의 기간을 고정하지 않도록 하면서, Date를 넘겨받기로 함
- 대표 이미지는 URL을 전달하는 것으로 확정. 추후 이미지를 여러 개 넘길 수도

**향후 방향**
- 기간이 오래된 타임라인을 합치는 merge 엔드포인트 추가 필요
- 핫이슈를 스크래핑하여, 백엔드에 POST하는 API 필요

<br />

## [모델 성능 최적화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
1. [성능 평가 기준]
2. [모델 간의 성능 비교]
3. [모델 경량화나 속도 개선 전략 등]

<br />

## [모델](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EB%AA%A8%EB%8D%B8)
- [1. KoBART]
- [2. KoGPT]
- [3. llama3.1]
- [4. eeve-Korean]
- [5. Kullm]

<br />

## 아키텍처 모듈화
**왜 필요한가?**
- 기능이 추가되고, 고도화되어도 유지보수를 편하게 하기 위해서
- 기능마다 모듈을 분리하여, 하나의 모듈은 하나의 역할에만 집중, 개발하기가 편해진다

**현황 및 이슈**
- API별 스크래핑 함수가 준비 완료됨
- 요약 모듈 및 타임라인 모듈은 최적화가 필요

**향후 방향**
- 여러 스크래핑 함수를 번갈아 가며 호출하는 중앙 스크래핑 모듈 개발 필요
- 요약 Langauge model의 시간 단축, 모델 확정 필요

<pre>
get_news(query, API_KEY):
    검색어 query를 받아, 뉴스 링크를 반환
</pre>

<pre>
summarize(news_list):
    뉴스 링크들을 받아, 요약본 리스트를 반환
</pre>

<pre>
make_timeline(content):
    요약본 리스트를 받아, 추가로 일정 단위기간으로 묶어 추가 요약
    타임라인 리스트를 반환한다
</pre>

<pre>
@app.get(”/timeline”)
API_KEY_LIST = […]
API_USAGE_CNT = [0, 0, 0, …]
# API Token이 남은 API만 사용

links = get_news(…)
content = summarize(links)
timeline = make_timeline(content)

...
</pre>

![module_img](https://github.com/100-hours-a-week/18-team-timeline-ai/blob/main/img/module.png?raw=true)

<br />
