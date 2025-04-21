# 인공지능

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](https://github.com/100-hours-a-week/18-team-timeline-ai)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [데이터 수집 및 전처리](#데이터-수집-및-전처리)
> - [API 설계](#API-설계)
> - [모델 성능 최적화](#모델-성능-최적화)
> - [아키텍처 모듈화](#아키텍처-모듈화)
> - [LangChain 기반 멀티스텝 AI 구현 검토](#LangChain-기반-멀티스텝-AI-구현-검토)
> - [RAG 적용 설계](#RAG-적용-설계)
> - [MCP 활용 설계](#MCP-활용-설계)
> - [서비스 인프라 확장성과 모니터링 설계](#서비스-인프라-확장성과-모니터링-설계)
> - [최종 통합 설계 및 회고](#최종-통합-설계-및-회고)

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

| 수집방법                | 장점                | 단점                      |
|----------------------|--------------------|---------------------------|
| [Serper](https://serper.dev/)                | 기능적으로 완벽        | 첫 2500토큰이 끝, 시한부 서비스 |
| [SearchAPI](https://searchapi.io/)           | 기능적으로 무난        | 1달에 100토큰               |
| [SerpAPI](https://serpapi.com/)              | 기능적으로 무난        | 1달에 100토큰               |
| [Google Custom Search](https://developers.google.com/custom-search/v1/introduction?hl=ko) | 1일에 100토큰  | 검색의 질이 매우 낮음    |
| [Kakao API](https://developers.kakao.com/)   | 무제한 사용           | 뉴스만 필터링하기 쉽지 않음     |
| [YouTubeTranscriptAPI](https://pypi.org/project/youtube-transcript-api/)  | 완전히 무료         | 속도가 느려서 대량 수집은 피해야 함     |
| 직접 스크래핑                                   | 무료, 정보의 질도 괜찮음 | 속도가 매우 느림              |

### 법적인 문제가 없는가?
- Serper, SearchAPI 자체는 법적 문제 없이 제공되고 있는 서비스
- 한 계정당 정해진 범위 내에서, 무료 Tier에 맞게 사용
- 여러 외부 API를 연동하고, 트래픽 분산하는 전략은 흔하다
- 현재 수익을 창출하는 것이 아닌, 프로젝트의 MVP 단계일 뿐이므로 문제 없음

### 유지보수의 어려움?
- 공통 파싱 인터페이스를 만든다 (같은 Input, 같은 Output, 내부 구조만 다름)
- search_news(query, source='serper')와 같이 함수를 작성한다

### 지속가능성?
- 현재 MVP 단계이기 때문에 완벽한 유지보수보다는 실험적 접근
- 미래에 실제 수익을 창출하는 서비스가 된다면, API도 유료 플랜으로 전환 가능

<br />

## [API 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/API-%EC%84%A4%EA%B3%84)
1. API 입출력 규격 설정
2. API 인증 방법 및 흐름
3. 에러 목록 및 처리

<br />

## [모델 성능 최적화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
1. 성능 평가 기준
2. 모델 간의 성능 비교
3. 모델 경량화나 속도 개선 전략 등

<br />

## [아키텍처 모듈화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
**전체 흐름**

유저 검색 → 백엔드 → (AI API 서버) → 백엔드 → 유저

---

**AI API 서버 내 모듈**
- Scraper
- Summarizer
- Timeliner

<br />

---
## [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)

---

## RAG 적용 설계

---

## MCP 활용 설계

---

## 서비스 인프라 확장성과 모니터링 설계

---

## 최종 통합 설계 및 회고

---
