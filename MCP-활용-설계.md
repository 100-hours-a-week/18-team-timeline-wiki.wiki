# 목차
> - [MCP 도입 시나리오](#MCP-도입-시나리오)
>   - [우리 서비스와 외부 도구 연계](#우리-서비스와-외부-도구-연계)
>   - [상호작용 다이어그램](#상호작용-다이어그램)
>   - [MCP 연동 도구 목록](#MCP-연동-도구-목록)
>   - [MCP 메시지 포맷 예시](#MCP-메시지-포맷-예시)
>   - [MCP의 장단점](#MCP의-장단점)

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
    participant Scrapers
    participant Kakao & Youtube API
    participant Summarizer
    participant CommentClassifier

    User->>LLM App: "이슈에 대한 요약 알려줘"
    LLM App->>MCP Server: Scraper 사용 요청
    MCP Server->>Scrapers: 뉴스 수집 요청
    Scrapers-->>MCP Server: 뉴스 링크
    MCP Server-->>LLM App: 컨텍스트 데이터 전달
    LLM App->>Summarizer: 기사 요약 요청
    Summarizer-->>LLM App: 요약 결과
    LLM App-->>User: 결과 제공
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