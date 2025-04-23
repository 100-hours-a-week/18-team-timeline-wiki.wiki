# 목차
> - [MCP 도입 시나리오](#MCP-도입-시나리오)
>   - [우리 서비스와 외부 도구 연계](#우리-서비스와-외부-도구-연계)
>   - [우리 서비스와 외부 도구 연계](#우리-서비스와-외부-도구-연계)
>   - [우리 서비스와 외부 도구 연계](#우리-서비스와-외부-도구-연계)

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


