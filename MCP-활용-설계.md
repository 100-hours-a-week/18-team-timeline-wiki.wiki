# 목차
> - [MCP 도입 시나리오](#MCP-도입-시나리오)
>   - [우리 서비스와 외부 도구 연계](#우리-서비스와-외부-도구-연계)
>   - [상호작용 다이어그램](#상호작용-다이어그램)
>   - [MCP 연동 도구 목록](#MCP-연동-도구-목록)
>   - [MCP 메시지 포맷 예시](#MCP-메시지-포맷-예시)
>   - [MCP의 장단점](#MCP의-장단점)
> - [MCP 미사용 시나리오](#MCP-미사용-시나리오)
>   - [외부 연계 요구를 처리하는 방식](#외부-연계-요구를-처리하는-방식)
>   - [MCP 미적용 방식의 한계점](#MCP-미적용-방식의-한계점)
>   - [MCP가 없어도 되는 이유](#MCP가-없어도-되는-이유)

# MCP 도입 시나리오

## 우리 서비스와 외부 도구 연계
- /timeline 호출 시 Scraping API → 외부 뉴스 사이트
- 댓글 감정 분석 시 → 유튜브 댓글 Scraper + Classifier

## 상호작용 다이어그램
```mermaid
sequenceDiagram
    participant User
    participant LLM App
    participant MCP Server
    participant NewsScraper
    participant Summarizer
    participant CommentAPI as Kakao & Youtube API
    participant CommentClassifier

    User->>LLM App: "이슈에 대한 요약과 여론 알려줘"
    
    %% 뉴스 요약 흐름
    LLM App->>MCP Server: NewsScraper 사용 요청
    MCP Server->>NewsScraper: 뉴스 수집 요청
    NewsScraper-->>MCP Server: 기사 목록
    MCP Server-->>LLM App: context.articles 전달
    LLM App->>Summarizer: 기사 요약 요청
    Summarizer-->>LLM App: 요약 결과

    %% 댓글 수집 및 감정 분석 흐름
    LLM App->>MCP Server: CommentAPI 사용 요청 (keyword: 이슈)
    MCP Server->>CommentAPI: 댓글 수집 요청 (Kakao & Youtube)
    CommentAPI-->>MCP Server: 댓글 리스트
    MCP Server-->>LLM App: context.comments 전달
    LLM App->>CommentClassifier: 댓글 감정 분석 요청
    CommentClassifier-->>LLM App: 긍정/부정/중립 비율

    %% 사용자에게 최종 응답
    LLM App-->>User: 요약 + 여론 분석 결과 제공
```

## MCP 연동 도구 목록
도구/서비스              | 용도
--------------------- | ------------
Scrapers              | 기사 수집
Kakao & Youtube API   | 유튜브 댓글 수집
CommentClassifier     | 댓글 감정 분석

## MCP 메시지 포맷 예시
**LLM → MCP 요청**
<pre>
{
  "tool": "NewsScraperAPI",
  "action": "fetch_articles",
  "params": {
    "keyword": "초전도체",
    "days": 3
  }
}
</pre>

**MCP → LLM 응답**
<pre>
{
  "context": {
    "articles": [
      { "title": "...", "content": "...", "url": "..." },
      ...
    ]
  }
}
</pre>

## MCP의 장단점
**기대 이점**
- 외부 도구와의 일관된 인터페이스 관리 가능
- 툴 추가/변경 시 LLM 코드의 재사용성 유지
- 다양한 도구가 참여하는 멀티 에이전트 시스템으로 확장 용이

**도전 과제**

문제                       | 극복 방안
------------------------- | -------------------------------
각 도구의 표준화된 schema 부족 | 내부 표준을 문서화하고 도구별 adapter 정의
MCP 서버 구축 비용/시간       | 최소 기능만 갖춘 MCP로 시작 후 확장
권한 관리/보안 이슈           | API key, OAuth 방식 도입 고려

---

# MCP 미사용 시나리오

## 외부 연계 요구를 처리하는 방식
- 외부 도구에는 Scraper, Summarizer, Evaluator, Comment classifier가 있음
- 서로가 필요할 때는 내부 API로 직접 호출하거나, Python 모듈로 임포트하여 사용
- JSON 포맷, 에러 핸들링 등은 도구마다 별도

## MCP 미적용 방식의 한계점
항목                            | 한계 설명
------------------------------ | --------------------------------------------------------------------------------
재사용성 저하                      | 새로운 기능이나 도구가 추가될 때 마다 LLM 호출 코드 수정할 수도. 모듈 종속성이 늘어나고 유지보수 어려움.
통신 포맷 비일관성                  | 도구마다 요청/응답 포맷이 달라, 예외 처리, 로깅, 디버깅이 복잡함.
보안 및 권한 관리 부재               | API Key, 인증, 접근 제어를 각 도구별로 처리해야 하며, 중앙에서 통합적으로 제어하기 어려움.
Multimodal 연동 어려움            | 향후 PDF 요약, 음성 인식 등 툴이 다양해질 경우, 도구마다 호출 방식이 달라져 시스템 확장이 제한됨.
LangChain, Agent 등과의 호환성 부족 | 외부 도구를 표준화된 Tool 형식으로 등록하지 못하므로, LLM 프레임워크 활용이 제한됨.

## MCP가 없어도 되는 이유
### 현재 상황
- 시스템 규모가 작고, 사용하는 도구 수도 3~5개로 제한적임.
- 모든 도구가 내부 개발이거나 우리 팀의 제어 하에 있어, 호출 방식이 일정하고 변경 가능.
- 내부에서 통합한 FastAPI 서비스로 충분히 연결 가능하며, 표준화가 반드시 필요한 상황은 아님.
- 모델이 Tool을 동적으로 선택하거나, 사용자 입력에 따라 복잡한 조건 분기를 처리하지 않음 → 에이전트 수준의 유연성은 아직 불필요.

### 예시 비교
항목     | MCP 미도입 방식
------- | --------------------------------
호출 방식 | import 또는 requests.post() 직접 호출
도구 수  | 3~5개 제한적
유지보수  | 초기에 빠르게 개발 가능
필요 수준 | 단순한 파이프라인 내 호출로 충분

### 최종 판단
- 현재 서비스 범위에 한정하면 MCP 도입은 과잉 설계
- 특히 MVP 단계 + 예상되는 사용자 트래픽이 낮기에, 직접 연결이 더 빠르고 효율적
- 향후 중장기적 확장 계획이 있다면, MCP 미니버전 정도는 고려할 가치 있음