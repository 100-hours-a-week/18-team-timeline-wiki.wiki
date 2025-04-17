## 1. CI 도입 배경 및 필요성

현대의 IT 서비스는 24시간 무중단 운영 환경에서 수많은 사용자 요청을 안정적으로 처리해야 하며, 신기능을 빠르고 빈번하게 출시함으로써 시장 경쟁력을 확보해야 합니다. 그러나 현재 수동 배포·테스트 방식은 다음과 같은 심각한 비효율을 초래하고 있습니다:

### 1) 수동 배포 프로세스 세부 단계 및 소요 시간

| 단계 | 작업 내용                                               | 담당자          | 소요 시간 |
| ---- | -------------------------------------------------------- | --------------- | -------- |
| 1    | PR 머지 후 코드 병합 및 패키징 (Maven/Gradle 빌드)        | 개발자           | 15분     |
| 2    | 테스트 환경 구성 (SSH 접속 → 환경변수 설정 → 스크립트 실행) | 인프라 엔지니어   | 20분     |
| 3    | 아티팩트 업로드 및 배포 스크립트 실행                   | 배포 담당자       | 10분     |
| 4    | 스모크 테스트 (UI 검증, 로그 확인, API 헬스체크)        | QA팀            | 15분     |
| 5    | 장애 점검 및 롤백 준비 (로그 수집, 롤백 스크립트 확인)   | 전체 팀         | 10분     |

- **이론상 소요**: 60분  
- **실제 소요**: 승인 대기(30~60분), 스케줄 조율 지연(20~30분), 인력 동원 시간(10~20분) 등 비가시적 대기 시간 포함해 **평균 120분**이 소요됩니다.

---

- **버그 누락 및 배포 리스크**  
  사람이 수동으로 실행하는 테스트는 누락 가능성이 높아, 에러가 포함된 코드가 프로덕션에 배포될 확률이 높습니다.  
  최근 3개월 간 수동 배포 후 평균 2건의 치명적 버그가 운영 환경에서 발견되었습니다.

- **테스트 일관성 결여**  
  환경 설정(환경 변수, 버전 등)이 매번 달라져 동일한 검증 시나리오라도 결과가 달라지는 경우가 잦았습니다.  
  환경 불일치로 인한 테스트 실패율은 약 20%에 달합니다.

- **휴먼 에러 및 운영 비용**  
  수동 스크립트 실행·커맨드 입력 오류로 매월 평균 1회 이상 롤백이 발생하며, 복구 시간은 평균 4시간입니다.

---

또한, 코드 변경 시마다 즉각적으로 빌드·테스트·배포 워크플로우를 통과해야만 프로덕션에 배포되므로, CI 도입을 통해 다음을 달성할 수 있습니다:

- **버그 사전 차단**: 통합·회귀 테스트 자동화로 코드 품질 보장  
- **리스크 최소화**: 자동 배포 승인 및 롤백 정책으로 장애 영향 범위 축소  
- **테스트 커버리지 보장**: 모든 커밋에 대해 동일한 테스트 시나리오 실행  
- **감사 및 추적성 확보**: 실행 로그와 리포트가 자동 누적되어 감사(audit) 및 **추적(traceability)** 가능  


<html><head></head><body><h1>2. CI 도구/플랫폼 선택 및 도입 필요성</h1>
<p>이번 프로젝트에서는 <strong>GitHub Actions</strong>를 CI(지속적 통합, Continuous Integration) 도구로 선택하였다. 우리 팀은 GitHub를 코드 저장소로 사용하고 있으며, GitHub Actions는 GitHub 저장소와의 높은 통합성을 가지고 있어 푸시, PR, 머지 등의 이벤트에 즉시 반응하여 테스트, 빌드, 배포 과정을 자동화할 수 있다는 장점이 있다.</p>
<p>CI 도구는 Jenkins, GitLab CI, CircleCI, Travis CI, GitHub Actions 등 다양한 대안이 존재한다. 아래는 각 도구의 주요 특성과 GitHub Actions의 선택 근거를 비교 분석한 표이다.</p>

도구 | 장점 | 단점
-- | -- | --
Jenkins | 다양한 플러그인과 높은 유연성을 통해 복잡한 빌드 파이프라인 구성 가능하다. 자체 서버를 사용하므로 온프레미스 환경에 적합하다. | 인프라 직접 운영이 필요하며 설치, 관리, 보안 설정이 복잡하다. DevOps 인력이 필요하고, UI가 비직관적이며 학습 난이도가 높다.
GitLab CI | GitLab 저장소와의 기본 통합으로 Merge Request 기반의 파이프라인 운영에 적합하다. 설정도 간단한 편이다. | GitHub 기반 저장소를 사용하는 프로젝트에서는 별도의 연동 작업이 필요하고, GitHub 사용자 입장에서는 비효율적이다.
CircleCI / Travis CI | GitHub와 연동이 쉬우며, 다양한 언어와 런타임을 기본 지원하고 설정도 간단하다. | 무료 플랜에서 제한이 많고, 워크플로우 조건 분기나 고급 커스터마이징에 제약이 존재한다.
GitHub Actions | GitHub 저장소와 기본적으로 통합되어 있어, Push, PR, Merge 이벤트에 즉각 반응하여 CI 프로세스를 실행할 수 있다. 설정은 .github/workflows 경로 내 YAML 파일로 구성되어 직관적이며, 커뮤니티 기반 액션(Marketplace)이 풍부해 Slack 연동, 테스트 리포트, DB 초기화 등 다양한 작업을 간편하게 설정할 수 있다. GitHub 내에서 워크플로우 실행 결과를 시각적으로 확인하고 리트리거할 수 있으며, GitHub API, PR 코멘트, Issue 기반 자동화 등 GitHub 환경 전반과 연계된 자동화가 가능하다. | 고급 워크플로우(병렬 처리, 멀티잡 분기 등)를 구성할 경우 러닝 커브가 존재하며, 무료 사용량을 초과할 경우 과금이 발생할 수 있다.


<p>GitHub Actions는 단순히 GitHub과의 연동이 편리하다는 점을 넘어서, 현재 우리 프로젝트의 개발 환경, 브랜치 전략, 테스트 방식과 완벽하게 맞아떨어지는 구조를 갖추고 있기 때문에 최적의 선택이라 판단하였다.</p>
<p>우리 프로젝트는 프론트엔드(React), 백엔드(Spring Boot), 데이터베이스(MySQL) 기반으로 구성되어 있으며, GitHub Actions는 <code inline="">runs-on: ubuntu-latest</code> 환경에서 Node.js, Java, MySQL 등 주요 언어 및 플랫폼에 대한 실행 환경을 손쉽게 세팅할 수 있다. 이는 테스트 환경 구성에 드는 시간과 비용을 줄이고, 환경 간 차이에 의한 테스트 실패 가능성을 크게 줄여준다.</p>
<p>또한 <code inline="">release/*</code>, <code inline="">main</code>, <code inline="">develop</code> 등 브랜치 명에 따라 테스트 조건을 세밀하게 분기할 수 있고, PR 생성 시 Lint, 타입 검사, 단위 테스트를 자동 수행하며, <code inline="">release/*</code> 브랜치에서는 통합 테스트 및 E2E 테스트를 실행하고, <code inline="">main</code> 브랜치 머지 시에는 자동 배포가 가능하도록 구성할 수 있다. 테스트 실패 시에는 자동으로 머지를 차단할 수 있어 품질 관리에도 효과적이다.</p>
<p>이러한 기능은 Jenkins, GitLab CI 등에서도 구현은 가능하지만, GitHub Actions는 GitHub 내에서 모든 설정이 통합적으로 관리되고 별도의 인증이나 외부 연동 없이도 안정적으로 동작하므로 설정 및 유지 관리 부담이 적다. 또한 GitHub Marketplace를 통해 수천 개의 자동화 액션을 사용할 수 있어 Slack 알림, 코드 커버리지 리포트, 데이터베이스 초기화 등 다양한 연동 작업을 간편하게 구현할 수 있다.</p>
<p>GitHub Actions는 GitHub 플랫폼과의 고유한 통합성 덕분에 GitHub 저장소 내 Pull Request, 코멘트, 이슈와도 자동으로 연결할 수 있으며, GitHub UI 내에서 워크플로우의 실행 상태 확인, 수동 트리거, 히스토리 추적이 가능하다. 이러한 기능은 GitHub 환경을 사용하는 우리 팀에게 매우 직관적이고 효율적인 CI 경험을 제공한다.</p></body></html>


<html><head></head><body><h1>2. CI 파이프라인 설계</h1>
<p>이번 프로젝트는 <strong>GitHub Actions</strong>를 기반으로 한 CI 파이프라인을 도입하였으며, 프론트엔드는 <strong>React</strong>, 백엔드는 <strong>Spring Boot</strong>, 데이터베이스는 <strong>MySQL</strong>로 구성되어 있다. 브랜치 전략은 <code inline="">main</code>, <code inline="">develop</code>, <code inline="">release</code>, <code inline="">feature</code>로 구분되어 있으며, <code inline="">release</code> 브랜치는 실질적인 <strong>stage 환경</strong>으로 활용된다. 이러한 구조에 맞춰 CI 파이프라인은 각 브랜치의 역할과 목적에 따라 테스트 범위와 단계가 차등 적용되도록 설계되었다.</p>
<h2>브랜치 전략 및 CI 트리거 정책</h2>

브랜치 | 트리거 이벤트 | 수행 테스트 항목
-- | -- | --
develop | push, pull_request | 정적 분석 (Lint), 타입 검사 (TypeScript/Java)
release/* | push, pull_request | 정적 분석, 단위 테스트, 통합 테스트, 빌드 테스트, E2E 테스트
main | push | 최종 빌드 확인 또는 배포 트리거 (필요 시 sanity check)


<ul>
<li>
<p><strong><code inline="">develop</code> 브랜치</strong>는 기능 통합과 초기 코드 품질 검사를 위한 단계로, 빠르게 오류를 식별하기 위한 Lint 및 타입 검사 위주로 구성된다.</p>
</li>
<li>
<p><strong><code inline="">release</code> 브랜치</strong>는 stage 환경으로 기능하며, 운영 배포 전 모든 테스트를 종합적으로 수행하는 핵심 검증 단계이다.</p>
</li>
<li>
<p><strong><code inline="">main</code> 브랜치</strong>는 운영용으로, release에서 충분한 검증이 끝난 후 병합되며, 배포를 트리거하는 역할을 한다.</p>
</li>
</ul>
<h2>GitHub Actions 기반 CI 파이프라인 단계 구성</h2>
<h3>1. 코드 체크아웃 단계</h3>
<ul>
<li>
<p>GitHub 저장소의 코드를 워크플로 환경으로 가져옴.</p>
</li>
<li>
<p>필요한 경우 서브모듈 포함, <code inline="">.env</code> 템플릿 로드 등 환경 설정을 함께 수행.</p>
</li>
</ul>
<h3>2. 환경 구성 단계</h3>
<ul>
<li>
<p><code inline="">ubuntu-latest</code> 기반 실행 환경을 설정.</p>
</li>
<li>
<p>Node.js (React용), Java 17 (Spring Boot용), MySQL 등 필요한 런타임을 설치.</p>
</li>
</ul>
<h3>3. 정적 분석 단계</h3>
<ul>
<li>
<p>프론트엔드: ESLint, Prettier, TypeScript 타입 검사</p>
</li>
<li>
<p>백엔드: Checkstyle, SpotBugs, Java 컴파일 오류</p>
</li>
<li>
<p>공통: 코드 스타일 위반, 잠재적 오류, 타입 불일치 조기 감지</p>
</li>
</ul>
<h3>4. 테스트 단계</h3>
<ul>
<li>
<p>단위 테스트: React의 Jest, Spring의 JUnit + Mockito</p>
</li>
<li>
<p>통합 테스트: SpringBootTest 기반의 DB 포함 흐름 테스트</p>
</li>
<li>
<p>E2E 테스트: Cypress를 활용해 사용자 시나리오 전반 자동화 검증</p>
</li>
</ul>
<h3>5. 빌드 단계</h3>
<ul>
<li>
<p>React: <code inline="">npm run build</code>로 최종 정적 자산 번들링</p>
</li>
<li>
<p>Spring Boot: <code inline="">./gradlew build</code>로 JAR 생성</p>
</li>
<li>
<p>빌드 실패 시 파이프라인 중단</p>
</li>
</ul>
<h3>6. 산출물 저장 (Artifacts)</h3>
<ul>
<li>
<p>GitHub Actions의 <code inline="">upload-artifact</code>를 통해 생성된 JAR 파일, 번들, 테스트 리포트를 저장</p>
</li>
<li>
<p>또는 S3, Nexus, DockerHub 등 외부 저장소에 업로드하여 이후 배포에 활용</p>
</li>
</ul>
<h3>7. 배포 트리거 단계</h3>
<ul>
<li>
<p><code inline="">main</code> 브랜치로 머지되면 CD 파이프라인이 시작되어 배포 자동화</p>
</li>
<li>
<p>예: S3 정적 파일 업로드, ECS 배포, 서버 재시작, Helm Chart 배포 등</p>
</li>
</ul>
<h2>GitHub Actions 설정 예시</h2>
<pre><code class="language-yaml">ame: CI Pipeline

on:
  push:
    branches:
      - develop
      - release/**
      - main
  pull_request:
    branches:
      - develop
      - release/**

jobs:
  tests:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/release/stage'
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Set up Java
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Start MySQL
        run: sudo systemctl start mysql

      - name: Lint
        run: npm run lint

      - name: Frontend Test
        run: npm run test

      - name: Backend Test
        run: ./gradlew test

      - name: Build frontend
        run: npm run build

      - name: Build backend
        run: ./gradlew build

      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-result
          path: build/
</code></pre>
<h2>결론</h2>
<p>이번 CI 파이프라인 설계는 GitHub Actions를 기반으로 브랜치 전략과 테스트 단계를 유기적으로 연결하는 방식으로 구성되었다. 개발 초기 단계인 <code inline="">develop</code>에서는 정적 분석 중심의 빠른 피드백을 제공하고, <code inline="">release</code> 브랜치에서는 운영 직전의 stage 환경으로서 전면적인 테스트(E2E, 통합, 빌드 등)를 수행하여 품질을 철저히 검증한다. 최종적으로 <code inline="">main</code> 브랜치는 모든 검증을 통과한 코드만이 병합되어 실제 배포가 이루어지도록 설계되어 있어, 전체 개발 주기 내내 품질을 보장할 수 있는 구조를 갖춘다.</p>
<p>GitHub Actions는 GitHub 저장소 내 이벤트 기반 자동화에 강점을 가지고 있으며, 브랜치 전략별로 다양한 테스트 조건을 유연하게 설정할 수 있어 CI 설계의 효율성과 일관성을 동시에 확보할 수 있다. 이를 통해 코드 품질 저하를 사전에 방지하고, 기능 단위로 안정적인 배포 흐름을 유지하는 것이 가능하다. 본 파이프라인은 단순 자동화를 넘어 팀 개발 문화에 실질적인 안정성과 속도를 더하는 핵심 도구로 기능하게 될 것이다.</p></body></html>


<html><head></head><body><h1>3. 파이프라인 구성 명세</h1>
<p>이번 프로젝트는 <strong>GitHub Actions</strong>를 활용해 CI 파이프라인을 구성하였다. 모든 설정은 <code inline="">.github/workflows</code> 디렉토리 하위에 YAML 파일로 정의되어 있으며, 브랜치 전략과 연동된 다단계 워크플로우 구조를 갖는다. 각 브랜치에 따라 실행 단계와 도구가 유동적으로 설정되어 있으며, 빌드 성공 여부, 테스트 커버리지, 알림 연계 등 다양한 품질 확보 장치가 함께 포함되어 있다.</p>
<h2>1) 주요 구성 파일: <code inline="">.github/workflows/ci.yml</code></h2>
<pre><code class="language-yaml">name: CI Pipeline

on:
  push:
    branches:
      - develop
      - release/**
      - main
  pull_request:
    branches:
      - develop
      - release/**

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Setup MySQL (for integration test)
        run: sudo systemctl start mysql
</code></pre>
<h2>2) 단계별 구조 및 사용 도구</h2>

단계 | 설명 | 사용 도구 / 명령어
-- | -- | --
정적 분석 | 코드 스타일 및 타입 검사 | npm run lint, tsc --noEmit, Checkstyle
단위 테스트 | 유닛 레벨 테스트 자동화 | npm test, ./gradlew test
통합 테스트 | DB, 서비스, API 흐름 테스트 | @SpringBootTest, MySQL 연결 테스트 포함
E2E 테스트 | 사용자 시나리오 전반 검증 | Cypress (npx cypress run)
빌드 테스트 | 실제 배포 가능 여부 확인 | npm run build, ./gradlew build
산출물 저장 | 빌드 결과를 다음 단계에서 활용 | actions/upload-artifact, ghcr, S3
배포 트리거 (main) | 운영 반영을 위한 배포 | 추후 CD 파이프라인에서 정의

</body></html>