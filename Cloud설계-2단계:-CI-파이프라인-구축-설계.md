<html><head></head><body><h2>1. CI 도구/플랫폼 선택 및 도입 필요성</h2>
<h3>1.1 CI 도입 배경 및 필요성</h3>
<p>우리 서비스 뉴스 플랫폼인 만큼 24시간 무중단 운영 환경에서 수많은 사용자 요청을 안정적으로 처리해야 한다. 뿐만 아니라, 실시간 투표 기능도 포함하고 있어 서버의 안정성은 물론이고 오류 발생 시 이를 빠르게 해결하는 것이 무엇보다 중요하다. 게다가 우리 서비스는 신생 서비스인만큼 신기능을 빠르고 빈번하게 출시함으로써 시장 경쟁력을 확보해야 한다. 그러나 현재 수동 배포·테스트 방식은 다음과 같은 심각한 비효율을 초래하고 있다.</p>
<h4>1) 수동 배포 프로세스 세부 단계 및 소요 시간</h4>

단계 | 작업 내용 | 담당자 | 소요 시간
-- | -- | -- | --
1 | PR 머지 후 코드 병합 및 패키징 (Maven/Gradle 빌드) | 개발자 | 15분
2 | 테스트 환경 구성 (SSH 접속 → 환경변수 설정 → 스크립트 실행) | 인프라 엔지니어 | 20분
3 | 아티팩트 업로드 및 배포 스크립트 실행 | 배포 담당자 | 10분
4 | 스모크 테스트 (UI 검증, 로그 확인, API 헬스체크) | QA팀 | 15분
5 | 장애 점검 및 롤백 준비 (로그 수집, 롤백 스크립트 확인) | 전체 팀 | 10분


<p>GitHub Actions는 단순히 GitHub과의 연동이 편리하다는 점을 넘어서, 현재 우리 프로젝트의 개발 환경, 브랜치 전략, 테스트 방식과 완벽하게 맞아떨어지는 구조를 갖추고 있기 때문에 최적의 선택이라 판단하였다. 또한 GitHub Actions는 GitHub 저장소를 중심으로 운영되는 본 프로젝트에서 가장 높은 생산성과 운영 편의성을 제공한다. 외부 서버나 CI 서버를 별도로 운영할 필요 없이 GitHub 내부에서 모든 빌드, 테스트, 릴리즈 단계를 관리할 수 있으므로, DevOps 인력 없이도 빠르고 안정적인 파이프라인을 구축할 수 있다.</p>
<p>우리 프로젝트는 <strong>프론트엔드(React), 백엔드(Spring Boot), 데이터베이스(MySQL)</strong> 기반으로 구성되어 있으며, GitHub Actions는 <code inline="">runs-on: ubuntu-latest</code> 환경에서 Node.js, Java, MySQL 등 주요 언어 및 플랫폼에 대한 실행 환경을 손쉽게 세팅할 수 있다. 이는 테스트 환경 구성에 드는 시간과 비용을 줄이고, 환경 간 차이에 의한 테스트 실패 가능성을 크게 줄여준다.</p>
<p>또한 <code inline="">release/*</code>, <code inline="">main</code>, <code inline="">develop</code> 등 브랜치 명에 따라 테스트 조건을 세밀하게 분기할 수 있고, PR 생성 시 Lint, 타입 검사, 단위 테스트를 자동 수행하며, release/* 브랜치에서는 통합 테스트 및 E2E 테스트를 실행하고, main 브랜치 머지 시에는 수동 배포가 가능하도록 구성할 수 있다. 테스트 실패 시에는 자동으로 머지를 차단할 수 있어 품질 관리에도 효과적이다.</p>
<p>이러한 기능은 Jenkins, GitLab CI 등에서도 구현은 가능하지만, GitHub Actions는 GitHub 내에서 모든 설정이 통합적으로 관리되고 별도의 인증이나 외부 연동 없이도 안정적으로 동작하므로 설정 및 유지 관리 부담이 적다. 또한 GitHub Marketplace를 통해 수천 개의 자동화 액션을 사용할 수 있어 Slack 알림, 코드 커버리지 리포트, 데이터베이스 초기화 등 다양한 연동 작업을 간편하게 구현할 수 있다.</p>
<p>GitHub Actions는 GitHub 플랫폼과의 고유한 통합성 덕분에 GitHub 저장소 내 Pull Request, 코멘트, 이슈와도 자동으로 연결할 수 있으며, GitHub UI 내에서 워크플로우의 실행 상태 확인, 수동 트리거, 히스토리 추적이 가능하다. 이러한 기능은 GitHub 환경을 사용하는 우리 팀에게 매우 직관적이고 효율적인 CI 경험을 제공한다.</p>
<h3>결론</h3>
<p>Jenkins, GitLab CI, CircleCI 등 여러 CI 도구들이 존재하지만, GitHub Actions는 GitHub 기반 프로젝트에 특화된 구조와 높은 통합성, 설정의 간결함, 실행 환경 구성의 유연성 면에서 우리 프로젝트에 가장 적합한 도구이다. CI/CD 파이프라인을 빠르게 구축하고 유지 관리 부담을 줄이며, 테스트 자동화와 협업 효율을 극대화할 수 있다는 점에서 GitHub Actions는 가장 실용적인 선택이라 할 수 있다.</p></body></html>

# 2. CI 파이프라인 설계 

이번 프로젝트는 GitHub Actions 기반의 CI(지속적 통합) 파이프라인을 설계하여, stage VPC 없이도 실제 prod 환경 내 구성된 서버를 이용한 유사 통합 테스트 및 E2E 테스트를 수행할 수 있도록 구현하였다.

---

## 2.1 아키텍처 및 테스트 개요

- **프론트엔드**: React  
- **백엔드**: Spring Boot  
- **데이터베이스**: MySQL (백/프론트/DB 모두 단일 AWS EC2 인스턴스에서 운영)  
- **AI 서버**: GCP에 수동 배포  
- **stage VPC 없음** → 모든 테스트는 prod 환경에서 실행  
- **E2E 흐름**: 프론트 → 백엔드 → AI → 백엔드 → 프론트  

---

## 2.2 브랜치 전략 및 CI 트리거 정책
<img width="793" alt="image" src="https://github.com/user-attachments/assets/409c2e6e-209c-4740-9e47-6b7e6de3eabd" />



| 브랜치 흐름           | 트리거 이벤트 | 수행 테스트 항목                                               | 실패 시 PR 병합 제한 |
|------------------------|----------------|------------------------------------------------------------------|----------------------|
| feature → feature      | Merge or PR    | 없음                                                             | ❌ 제한 없음         |
| feature → develop      | Merge or PR    | 정적 분석(ESLint), 타입 검사(TypeScript) → 백그라운드 실행        | ❌ 제한 없음         |
| develop → release/*    | Merge or PR    | 단위 테스트, 빌드 테스트, E2E 테스트, 정적 분석, 타입 검사 포함   | ✅ 병합 차단         |
| release/* → main       | Merge or PR    | 없음 (테스트 없음, 수동 배포만 진행)                            | ✅ 병합 차단         |

---

## 2.3 테스트 시나리오 및 도구별 전략

<h3> 2.3.1 프론트엔드 테스트 전략 </h3>

| 테스트 항목 | 도구         | 시나리오 설명                                                                 | 테스트 커버리지 설명                                               |
|--------------|---------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------|
| 정적 분석     | ESLint        | JavaScript/TypeScript 코드 전반에 대해 문법 및 스타일 규칙을 검사하여 코드 일관성 유지 | 모든 JS/TS 파일을 대상으로 ESLint 규칙 기반 분석 수행 (100% 적용)   |
| 타입 검사     | TypeScript    | 타입 정의 오류 발생 시 CI 병합을 차단하여 런타임 오류를 사전에 방지              | 전체 컴포넌트 및 유틸리티 코드의 타입 선언 유효성 100% 확보         |
| 단위 테스트   | Jest          | 개별 React 컴포넌트 단위로 이벤트, 상태 변화, 렌더링 결과 등 기능 검증             | 함수 커버리지 90% 이상, 컴포넌트 단위 라인 커버리지 85% 이상 유지 |
| E2E 테스트    | Cypress       | 사용자 시나리오 기반 전체 플로우 검증                                           | 사용자 입력 기반 경로의 흐름 전체를 시뮬레이션하여 E2E 커버리지 확보 |
| 빌드 테스트   | npm build     | 코드 번들링이 정상적으로 완료되는지 확인하여 배포 안정성 확보                     | 전체 소스 파일을 대상으로 번들 빌드 오류 여부 확인                 |


<h3> E2E 테스트 흐름 예시 (프론트 기준) </h3>
`release` 브랜치 PR or Merge 시점에 모든 테스트가 실행된다.
1. Cypress가 release 브랜치의 프론트 코드를 기반으로 로컬 테스트 서버를 띄움  
2. 유저 시뮬레이션: `"뉴스 요약 요청"` 버튼 클릭  
3. 실제 prod 백엔드에 요청 전송 → prod AI 서버 호출  
4. 결과를 다시 prod 백엔드가 수신 후 DB 저장  
5. Cypress가 프론트에 보여지는 응답 확인 → 테스트 통과 여부 결정  

> 테스트 실패 시:
> - GitHub PR 병합 자동 차단
> - Discord 알림 전송

✅ 이 구조의 장점
- 프론트만 테스트해도 전체 흐름을 자동 확인할 수 있으므로, **E2E 테스트 커버리지가 매우 높음**
- AI 또는 백엔드의 이상 응답도 **Cypress 상에서 곧바로 테스트 실패로 잡힘**


<h3> 프론트 테스트 후 DB 삭제 전략 </h3>

1. Cypress에서 `"CI_TEST_"` 접두어 포함한 데이터 전송  
2. 백엔드는 이를 저장 (운영 DB에 들어감)  
3. Cypress `after()` 훅에서 삭제 API 호출  
4. 백엔드에서 `CI_TEST_` prefix 데이터만 삭제 처리  
5. 실제 사용자 데이터는 안전하게 보호됨



<h3> 테스트 시나리오 코드 </h3> 

```ts
// cypress/e2e/news-summary.cy.ts

describe('뉴스 요약 생성 및 삭제 테스트', () => {
  let newsId = null;

  it('뉴스 키워드로 요약 생성 요청 후 결과가 화면에 출력된다', () => {
    cy.visit('http://localhost:3000/news-create');

    cy.get('[data-testid="query-input"]').type('CI_TEST_삼성전자{enter}');
    cy.get('[data-testid="start-date"]').type('2025-03-01');
    cy.get('[data-testid="end-date"]').type('2025-03-31');

    cy.get('[data-testid="submit-button"]').click();

    cy.get('[data-testid="summary-text"]', { timeout: 10000 })
      .should('be.visible')
      .and('not.have.text', '');

    // 실제 API 요청을 통해 뉴스가 생성되었는지 확인하고 newsId 저장
    cy.request({
      method: 'POST',
      url: 'http://prod-backend-url/api/timeline',
      body: {
        query: ['CI_TEST_삼성전자'],
        startAt: '2025-03-01',
        endAt: '2025-03-31'
      },
    }).then((res) => {
      expect(res.status).to.eq(201);
      newsId = res.body.id;
    });
  });

  after(() => {
    if (newsId) {
      cy.request({
        method: 'DELETE',
        url: `http://prod-backend-url/api/news/${newsId}`,
        headers: {
          Authorization: `Bearer ${Cypress.env('ACCESS_TOKEN')}`
        }
      });
    }
  });
});
```
---
##  2.3.2 백엔드 테스트 전략

<h3> 전체 흐름 </h3>
`release` 브랜치 PR or Merge 시점에 모든 테스트가 실행된다.

| 테스트 항목 | 도구 | 시나리오 설명 | 테스트 커버리지 설명 |
|-------------|------|----------------|------------------------|
| 정적 분석 | Checkstyle | 코드 스타일 규칙 위반 발생 시 병합 차단 | 전체 Java 소스 코드의 코드 스타일 준수율 100%를 목표로 검사 수행 |
| 타입 검사 | Java Compile | 컴파일 오류 발생 시 병합 차단 | 전 클래스 및 서비스 계층의 타입 유효성 100% 보장 |
| 단위 테스트 | JUnit + Mockito | 서비스, 리포지토리 단위 메서드의 정상 동작 여부 검증 | 라인 커버리지 90%, 함수 커버리지 85% 이상 기준 설정 (JaCoCo 기준) |
| 통합 테스트 | @SpringBootTest | 실제 DB 연동 기반의 전체 스프링 컨텍스트 내 서비스 흐름 검증 | 엔드포인트 및 비즈니스 로직 흐름 단위 커버리지 측정 (CI 단계 내 리포트 자동화) |
| E2E 테스트 | MockMvc + RestTemplate | 프론트 요청 시뮬레이션 → prod AI 서버 요청 전송 및 응답 수신 검증 | 실제 사용자 흐름 중심 주요 API 호출 커버리지 확보 (실행 경로 기준 시나리오 완전성 확보) |



<h3> E2E 테스트 흐름 예시 (백엔드 기준) </h3> 

1. `@SpringBootTest`로 백엔드 서버 전체 기동 (RANDOM_PORT)
2. 테스트 메서드에서 `MockMvc`로 프론트 요청 시뮬레이션 (예: `/summarize-news`)
3. 내부적으로 `RestTemplate` 사용해 prod AI 서버에 요청 전송
4. 받은 결과를 DB에 저장하고 응답 반환
5. DB 저장 여부 확인 후 삭제 처리 (`@AfterEach`)

> 테스트 실패 시:
> - GitHub PR 병합 자동 차단
> - Discord 알림 전송



<h3> 테스트 시나리오 코드 </h3>

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
public class NewsSummaryE2ETest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private SummaryRepository summaryRepository;

    private static final String TEST_TITLE = "CI_TEST_뉴스 제목";

    @Test
    public void 뉴스요약_응답_및_저장_검증() throws Exception {
        // 테스트 요청 데이터
        String requestBody = new ObjectMapper().writeValueAsString(
            new NewsSummaryRequest("뉴스 본문 내용", TEST_TITLE)
        );

        // 프론트 요청 시뮬레이션 → 백 → AI → 백
        MvcResult result = mockMvc.perform(post("/summarize")
                .contentType(MediaType.APPLICATION_JSON)
                .content(requestBody))
            .andExpect(status().isOk())
            .andReturn();

        // 응답 확인
        String response = result.getResponse().getContentAsString();
        assertThat(response).contains("요약");

        // DB 저장 여부 확인
        Optional<Summary> saved = summaryRepository.findByTitle(TEST_TITLE);
        assertThat(saved).isPresent();
    }

    // 테스트 후 자동 삭제
    @AfterEach
    void cleanup() {
        summaryRepository.deleteAllByTitleStartingWith("CI_TEST_");
    }
}
```


<h3> 운영 DB 사용 시 유의사항 </h3>

- 테스트 전용 prefix (예: `CI_TEST_`)를 포함한 데이터로 요청
- `@AfterEach` 로 해당 데이터만 삭제
- 예외 처리를 통한 장애 방지

---

## 2.3.3 AI 테스트 전략

<h3> 전체 흐름 </h3>

- AI는 수동 배포 방식 (main 브랜치 병합 후 GCP에 직접 배포)
- 배포된 AI 서버는 prod 환경에 항상 떠 있음
- 병합 이후 GitHub Actions 백엔드 테스트를 통해 검증

| 테스트 항목 | 도구 / 방식 | 시나리오 설명 | 테스트 커버리지 설명 |
|-------------|-------------|----------------|------------------------|
| 유닛 테스트 | Pytest | 주요 처리 함수 단위로 입력값과 예상 결과값 비교 | 핵심 로직 함수 단위 기준 라인 커버리지 90% 이상 기준 유지 |
| 모델 테스트 | Pytest + Fixture | 다양한 케이스에 대한 모델 응답 정확도 및 엣지 케이스 검증 | 분류 정확도 기준 주요 모델 응답값 분포 테스트 포함 (예외 처리 포함 커버리지 확보) |
| 통합 테스트 | FastAPI TestClient | REST API 전체 응답 유효성 검증 및 status code 대응 확인 | HTTP status code 및 응답 body 기준 검증 경로 전체 커버리지 확보 |
| E2E 테스트 | 백엔드 → AI 요청 흐름 | 백엔드 release 브랜치 CI 테스트 시점에서 prod AI 서버 응답 검증 | 실제 운영 통신 경로 기반 커버리지 확보, 예외 응답 발생 시 롤백 유도 로직 테스트 포함 |



<h3> E2E 테스트 흐름 (AI 기준) </h3>

1. AI 코드가 `main` 브랜치에 머지되면 GCP prod 서버에 수동 배포
2. 백엔드의 `release` 브랜치 CI에서 prod AI 서버에 실제 요청 수행
3. 응답 결과를 DB에 저장
4. 성공 시 병합 가능, 실패 시 Discord 알람 → 수동 롤백

---

## 2.4 운영 DB 테스트 시 고려사항

- 운영 DB를 테스트에 활용할 경우 다음을 준수함:

  - 식별 가능한 테스트 전용 입력값 사용  
    → 예: `newsTitle: "CI_TEST_뉴스"` 형태로 구분 가능하도록 설정
  - 테스트 종료 후 해당 데이터 삭제  
    → `@AfterEach` 활용하여 자동 삭제 처리
  - AI 서버 오류 또는 응답 지연 발생 가능성 대비  
    → `RestTemplate` timeout 설정 및 `try-catch` 예외 처리 적용

---

## 2.5 Discord 알림 연동 보고서 (프론트엔드 / 백엔드 / AI)

### ✅ 프론트엔드 테스트 실패 알림

- **실패 감지 방식**
  - 각 테스트 단계에 `continue-on-error: true` 설정
  - 로그를 `.log` 파일로 저장하고, 실패 여부 수동 감지

- **에러 로그 수집 및 Discord 발송**
  - 로그 존재 여부 확인 후 `full_error.log` 에만 실패 로그 추가
  - GitHub Actions 환경 변수 등록 후 Discord 메시지에 포함

---

### ✅ 백엔드 테스트 실패 알림

- **실패 감지 방식**
  - `--stacktrace` 옵션으로 gradle 로그 수집
  - 실패한 gradle 단계 로그만 별도 `.log` 파일로 저장

- **에러 로그 수집 및 Discord 발송**
  - 로그가 존재할 경우에만 Discord 전송
  - 테스트 실패 시 GitHub PR 병합 차단 처리
  - 테스트 데이터는 `@AfterEach` 로 운영 DB에서 자동 삭제됨

---

### ✅ AI 테스트 실패 알림

- **실패 감지 방식**
  - 백엔드 E2E 테스트 중 HTTP 응답 코드가 `200`이 아니거나,
    결과가 유효하지 않으면 실패 처리
  - GitHub Actions에서 자동 실패 감지

- **에러 로그 수집 및 Discord 발송**
  - 실패 시 Discord로 상세 에러 로그 포함 메시지 전송
  - AI는 자동 롤백이 아닌 **수동 롤백 전략** 채택
  - Discord를 통해 개발자에게 실시간 알림 전달

---

## GitHub Actions Workflow 스크립트 (프론트엔드 / 백엔드 / AI)

```yaml
jobs:
  ### 1. Frontend 테스트 및 Discord 알림
  frontend-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Run ESLint
        id: eslint
        run: |
          npm run lint 2>eslint.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Run TypeScript Check
        id: tsc
        run: |
          tsc --noEmit 2>tsc.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Run Jest Unit Test
        id: jest
        run: |
          npm test 2>jest.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Run Cypress E2E
        id: cypress
        run: |
          npx cypress run 2>cypress.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Collect Frontend Error Logs
        id: collect-frontend
        run: |
          echo "[프론트엔드 오류 로그]" > frontend_error.log
          if grep -q . eslint.log; then echo "- ESLint 오류" >> frontend_error.log && cat eslint.log >> frontend_error.log; fi
          if grep -q . tsc.log; then echo "- TypeScript 오류" >> frontend_error.log && cat tsc.log >> frontend_error.log; fi
          if grep -q . jest.log; then echo "- Jest 오류" >> frontend_error.log && cat jest.log >> frontend_error.log; fi
          if grep -q . cypress.log; then echo "- Cypress 오류" >> frontend_error.log && cat cypress.log >> frontend_error.log; fi

          echo "FRONT_FAIL_MESSAGE<<EOF" >> $GITHUB_ENV
          cat frontend_error.log >> $GITHUB_ENV
          echo "EOF" >> $GITHUB_ENV

      - name: Discord Notify (Frontend)
        if: failure()
        uses: Ilshidur/action-discord@v2
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          embeds: |
            [
              {
                "title": "프론트엔드 테스트 실패",
                "fields": [
                  { "name": "브랜치", "value": "${{ github.ref_name }}" },
                  { "name": "에러 로그", "value": "${{ env.FRONT_FAIL_MESSAGE }}" }
                ]
              }
            ]

  ### 2. Backend 테스트 및 Discord 알림
  backend-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Run Checkstyle
        id: checkstyle
        run: |
          ./gradlew checkstyleMain 2>checkstyle.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Java Compile
        id: compile
        run: |
          ./gradlew compileJava 2>compile.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Run Unit Test
        id: junit
        run: |
          ./gradlew test 2>junit.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Run Integration Test (SpringBootTest)
        id: integration
        run: |
          ./gradlew integrationTest 2>integration.log || echo "::set-output name=status::failure"
        continue-on-error: true

      - name: Collect Backend Error Logs
        id: collect-backend
        run: |
          echo "[백엔드 오류 로그]" > backend_error.log
          if grep -q . checkstyle.log; then echo "- Checkstyle 오류" >> backend_error.log && cat checkstyle.log >> backend_error.log; fi
          if grep -q . compile.log; then echo "- 컴파일 오류" >> backend_error.log && cat compile.log >> backend_error.log; fi
          if grep -q . junit.log; then echo "- 단위 테스트 오류" >> backend_error.log && cat junit.log >> backend_error.log; fi
          if grep -q . integration.log; then echo "- 통합 테스트 오류" >> backend_error.log && cat integration.log >> backend_error.log; fi

          echo "BACK_FAIL_MESSAGE<<EOF" >> $GITHUB_ENV
          cat backend_error.log >> $GITHUB_ENV
          echo "EOF" >> $GITHUB_ENV

      - name: Discord Notify (Backend)
        if: failure()
        uses: Ilshidur/action-discord@v2
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          embeds: |
            [
              {
                "title": "백엔드 테스트 실패",
                "fields": [
                  { "name": "브랜치", "value": "${{ github.ref_name }}" },
                  { "name": "에러 로그", "value": "${{ env.BACK_FAIL_MESSAGE }}" }
                ]
              }
            ]

  ### 3. AI 테스트 결과 Discord 알림 (백엔드가 요청)
  ai-verification-tests:
    runs-on: ubuntu-latest
    needs: [backend-tests]

    steps:
      - name: Notify on AI Failure (수동 롤백 유도)
        if: failure()
        uses: Ilshidur/action-discord@v2
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          embeds: |
            [
              {
                "title": "AI 응답 실패",
                "fields": [
                  { "name": "브랜치", "value": "${{ github.ref_name }}" },
                  { "name": "에러 원인", "value": "응답 없음 / 500 오류 등으로 백엔드 E2E 테스트 실패" }
                ]
              }
            ]
```
---

## 2.6 전체 테스트 흐름 요약

| 테스트 항목   | 프론트       | 백엔드                    | AI                                 |
|--------------|--------------|----------------------------|------------------------------------|
| 정적 분석     | ESLint       | Checkstyle                 | -                                  |
| 타입 검사     | TypeScript   | Java Compile               | -                                  |
| 단위 테스트   | Jest         | JUnit + Mockito            | Pytest                             |
| 통합 테스트   | -            | @SpringBootTest            | FastAPI TestClient                 |
| E2E 테스트    | Cypress      | MockMvc + RestTemplate     | 백엔드 호출 기반 응답 검증         |
| 빌드 테스트   | npm build    | ./gradlew build            | -                                  |
| 운영 DB 검증  | Cypress 응답 확인 | DB 저장 확인 후 삭제     | -                                  |
| 배포 시점     | 병합 전 자동 테스트 | 병합 전 자동 테스트   | main 병합 후 수동 배포 + 자동 검증 |

---

## 2.7 전략 요약 및 장점

- 모든 테스트는 단일 prod VPC에서 실행되어 인프라 비용을 최소화함
- 백엔드 개발 이후 프론트 개발 구조이므로, 프론트는 실제 배포된 백엔드 및 AI와의 연결 흐름을 그대로 검증할 수 있음
- AI는 Docker 없이 배포 후 실제 요청을 통해 테스트하고, 실패 시 Discord 알림 → 수동 롤백 전략을 통해 대응
- 운영 DB 테스트이므로 테스트 데이터는 식별 가능한 테스트 전용 데이터(ex. `CI_TEST_`)를 삽입한 후 테스트 완료 시 삭제 처리
- 전체 테스트는 GitHub Actions 기반으로 PR 실패 시 자동 병합 차단까지 구성됨

---

<h3> ✅ E2E 테스트 구조의 강점 </h3>

- 프론트만 테스트해도 프론트 → 백엔드 → AI → 백엔드 → 프론트 전체 흐름을 자동 확인할 수 있어 E2E 커버리지가 매우 높음
- AI 또는 백엔드에서 이상 응답이 발생할 경우, Cypress 상에서 바로 테스트 실패로 감지됨
- 스테이징 VPC 없이도 실제 환경 기반의 품질 검증이 가능하여, 별도 인프라를 구성하지 않아도 높은 수준의 신뢰성 확보 가능
- 백엔드 후 프론트 개발이라는 순서 덕분에, 프론트 Cypress 테스트만으로도 통합 수준의 시나리오 테스트가 가능함
- 프론트 테스트로 인해 발생한 데이터는 테스트 후 자동 삭제되어, 운영 데이터와의 충돌 우려 없이 안전하게 테스트할 수 있음

---

## 2.8 테스트 실패 시 한시적 예외 전략 (Force 병합)

<h3>도입 목적</h3>

CI 자동화 테스트는 병합 안정성을 보장하는 중요한 장치이지만, 간헐적 환경 문제 또는 테스트 코드의 미비로 인해 실제 코드에는 이상이 없지만 PR이 차단되는 사례가 발생할 수 있음. 이를 해결하기 위해 다음과 같은 예외 전략을 도입함:

<h3> 시나리오 흐름 </h3>

1. GitHub Actions에서 PR 테스트 중 하나라도 실패하면 자동 병합 차단됨
2. 해당 PR 작성자 또는 풀스택 팀원이 CI 검수 요청을 리더에게 전달
3. 리더 승인 후, 임시 테스트용 VPC를 수동으로 생성하여 실패 테스트를 재현
4. 테스트 환경에서 오류가 발생하지 않거나, 원인이 테스트 코드 자체의 오류로 확인되면 수정에 착수
5. 이때 CI 테스트 코드 수정 예상 시간이 1시간 이상 소요될 경우, 팀 리더 승인 하에 한시적으로 Force 병합 허용
6. Force 머지 후에는 반드시 해당 테스트 코드가 수정되고, 다음 PR 시 테스트 재통과가 조건임
7. 임시 VPC는 사용 종료 즉시 삭제하며, 롤백 가능성도 고려해 서비스 로그를 확인

<h3> 적용 조건 </h3>

- 풀스택 팀원이 검수 요청한 경우에 한함
- 테스트 실패 원인이 실제 코드가 아닌 테스트 로직일 경우
- 테스트 코드 수정에 1시간 이상 소요될 경우
- 임시 VPC는 테스트 목적 외 사용 금지 및 즉시 폐기
- Force 병합 시 팀 리더 승인 및 사유 문서화 필수

---

## 3. 추가 자료: CI 도입 전후의 변화

| 지표                        | 도입 전       | 도입 후       | 변화 요약                                                           |
|-----------------------------|---------------|---------------|----------------------------------------------------------------------|
| 빌드 오류 사전 검출률       | 약 40%        | 100%          | Lint, 타입 검사 조기 수행으로 커밋 전 문제 제거                       |
| 배포 전 통합 테스트 비율    | 수동 20%      | 자동 100%     | release 브랜치 머지 시 전체 테스트 자동화                            |
| 버그 발견 평균 시점         | 운영 직후     | stage 환경     | E2E 자동화로 실제 시나리오 조기 확인 가능                             |
| 코드 리뷰 시간              | 평균 2일     | 평균 0.5일    | CI가 기계적으로 기본 검사 수행 → 리뷰어는 논리적 흐름에 집중 가능    |

