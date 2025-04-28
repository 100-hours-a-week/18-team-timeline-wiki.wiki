# 인공지능

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](https://github.com/100-hours-a-week/18-team-timeline-ai)

---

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

---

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

---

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

---

## [API 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/API-%EC%84%A4%EA%B3%84)
### API 엔드포인트
- timeline: 새로운 뉴스 생성
- merge: 뉴스 카드 병합
- hot: 핫이슈 키워드 수집
- comment: 댓글 수집 및 통계

### 에러 목록 및 처리
- 400 Bad request: 백엔드 쪽에서의 입력이 잘못된 형식일 경우 반환
- 404 Not found: 연관 뉴스가 없는 경우 / 검색어가 필터링된 경우 반환
- 429 Too many requests: API Rate limit 정책에 의해, 재시도 시간 반환
- 500 Internal server error: 인공지능 서버에 에러가 발생한 경우 반환(타임아웃, 재생성 limit)

---

## [모델 성능 최적화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
### 서빙 프레임워크 - vLLM
- Continuous Batching: GPU 활용률을 100%에 가깝게 함
- PagedAttention: 여러 사용자의 요청을 병렬 처리

### 모델 후보
- EXAONE: LG의 한국어 특화 2.4B 모델
- Hyper CLOVA: Naver의 한국어 특화 1.5B / 0.5B 모델

---

## [아키텍처 모듈화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
### 대분류
- api: 엔드포인트 및 라우팅 관련
- ai_model: 실제 ai모델들
- scraper: 스크래핑을 위한 모듈들
- config: API KEY 등 민감 정보 관리

---

## [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
- 뉴스 기사 요약 -> 뉴스 제목 선정 -> 뉴스 태그 분류 등의 다단계 프로세스

```mermaid
graph TD
    Post[🚀 START - 사용자 입력] --> Summary_total[📝 전체 요약 생성]

    Summary_total --> Check_total{📊 요약 평가<br>Score ≥ 85?}

    %% 평가 실패 분기
    Check_total -- ❌ 부적절 (score < 85) --> RetryCheck{🔁 재시도 가능?<br>시도 수 < 3?}
    RetryCheck -- ✅ 가능 --> Adjust[⚙️ 파라미터 조정 후 재시도]
    Adjust --> Summary_total

    RetryCheck -- ❌ 불가 --> FailLogType{🪵 실패 유형 판단}
    FailLogType -- 품질 문제 --> LogQuality[🧾 품질 문제 로그]
    FailLogType -- 시스템 오류 --> LogSystem[🧯 시스템 오류 로그]
    LogQuality --> END
    LogSystem --> END

    %% 평가 성공 분기
    Check_total -- ✅ 적절 (score ≥ 85) --> Save[💾 요약 결과 저장]
    Save --> FeedbackReady[🗳️ 사용자 피드백 준비]
    FeedbackReady --> LogSuccess[📌 성공 로그 기록]
    LogSuccess --> END[✅ END]

```

---

## [RAG 적용 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/RAG-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
- 댓글 긍정 / 부정 분류 시, 반어법과 같이 문맥을 알아야만 하는 경우가 있음
- 생성했던 뉴스들을 지식베이스로 활용

```mermaid
graph TD
    A[__START__] --> B[유튜브 댓글 수집]
    
    %% 수집 및 쿼리 생성
    B --> D[댓글 수집 완료]
    D --> D1[댓글 기반 쿼리 생성]

    %% 문맥 보충 필요 여부 판단
    D1 --> check{문맥 보충이 필요한가?}

    check --> |인물, 장소, 시간 포함| ner[NER 기반 엔티티 추출]
    check --> |키워드 부족 등| keyword[Keyword 추출 및 유사도 기반 판단]
    check --> |충분한 문맥| mergeContext

    %% 외부 지식 기반 흐름
    ner --> sourceSelect{정보 출처 선택}
    keyword --> sourceSelect
    sourceSelect --> wiki[Wikipedia 검색]
    sourceSelect --> web[웹 검색]
    wiki --> docProcess1[외부 문서 정제 및 요약]
    web --> docProcess1

    %% 내부 타임라인 기반 흐름
    D1 --> timelineSearch[내부 타임라인에서 카드 검색]
    timelineSearch --> docProcess2[타임라인 카드 정제]

    %% 문맥 통합 및 분석
    docProcess1 --> mergeContext[문맥 통합 → LLM 입력]
    docProcess2 --> mergeContext
    mergeContext --> sentimentAnalysis[LLM 감정 분석]
    sentimentAnalysis --> ratioOutput[감정 비율 반환]
    ratioOutput --> feedbackLog[피드백 로그 기록 및 개선 학습]

    feedbackLog --> END[__END__]

```

---

## [MCP 활용 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/MCP-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
- MCP는 사용하지 않기로 결정
- 사용하는 도구 수가 3~5개로 제한적임
- 모델이 Tool을 동적으로 선택하거나, 복잡한 조건 분기를 처리하지 않음
- 즉 도구 선택에 있어 에이전트 수준의 유연성은 과설계

---

## [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
- 현재 구조는 ThreadPoolExecutor를 이용해 LangGraph를 병렬로 실행
- 추후 Kafka를 통해 비동기 이벤트 큐 기반 아키텍처로 전환한다면 확장성, 안정성, 유연성을 크게 개선

```mermaid
graph TD
    A[User 요청] --> P[Kafka Producer]
    P --> T1(Kafka Topic<br>news-summary-input)
    T1 --> C1[LangGraph Server 1 -vLLM 8000]
    T1 --> C2[LangGraph Server 2 -vLLM 8001]
    C1 --> T2[Kafka Topic<br>news-summary-output]
    C2 --> T2
    T2 --> R[클라이언트 응답 수신 or DB 저장]
```

---

## [최종 통합 설계 및 회고](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)
- 다음과 같은 내용 정리 예정
- 최종 통합된 서비스 아키텍처 다이어그램 및 설명
- 단계별 설계 적용 결과 요약표
- 현재 완성된 시스템의 성능/품질에 대한 평가
- 프로젝트 수행에 대한 회고 및 평가
- 앞으로의 개선 제안 및 계획
- 현 시점에서 팀의 AI 모델 서빙 아키텍처가 왜 타당하고 적절한지

---
