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

<html><head></head><body><h2>2. CI 파이프라인 설계</h2>
<p>이번 프로젝트에서는 GitHub Actions를 기반으로 한 CI(지속적 통합) 파이프라인을 설계하였다. 프론트엔드는 React, 백엔드는 Spring Boot, 데이터베이스는 MySQL로 구성되어 있으며, 비용 절감을 위해 별도의 stage VPC를 운영하지 않고 prod VPC만 사용한다. 이에 따라 E2E 테스트 환경도 클라우드 자원을 소모하지 않는 툴 기반으로 수행하도록 구성하였다.</p>
<p>브랜치 전략은 <code inline="">main</code>, <code inline="">develop</code>, <code inline="">release</code>, <code inline="">feature</code>로 구분되며, 각각의 목적에 따라 수행되는 테스트 단계가 다르다.</p>


<h3>2.1 브랜치 전략 및 CI 트리거 정책</h3>
<img width="452" alt="image" src="https://github.com/user-attachments/assets/b9b5cb82-0f28-4115-a32e-7c7eba0efbd0" />


브랜치 흐름 | 트리거 이벤트 | 수행 테스트 항목
-- | -- | --
feature → feature | Merge or PR | 없음
feature → develop | Merge or PR | 정적 분석, 타입 검사
develop → release/* | Merge or PR | 단위 테스트, 통합 테스트, E2E 테스트, 빌드 테스트
release/* → main | Merge or PR | 없음


<hr>
<h3>GitHub Actions 기반 CI 파이프라인 단계 구성</h3>
<ol>
<li>
<p><strong>코드 체크아웃 단계</strong></p>
<ul>
<li>
<p>GitHub 저장소의 코드를 가져오고, 필요 시 .env 등 설정 파일 포함</p>
</li>
</ul>
</li>
<li>
<p><strong>환경 구성 단계</strong></p>
<ul>
<li>
<p><code inline="">ubuntu-latest</code> 환경에 Node.js, Java 17, MySQL 세팅</p>
</li>
</ul>
</li>
<li>
<p><strong>정적 분석 단계</strong></p>
<ul>
<li>
<p>프론트: ESLint, TypeScript</p>
</li>
<li>
<p>백엔드: Checkstyle, Java 컴파일</p>
</li>
</ul>
</li>
<li>
<p><strong>테스트 단계</strong></p>
<ul>
<li>
<p>프론트 단위 테스트: Jest</p>
</li>
<li>
<p>백엔드 단위 테스트: JUnit + Mockito</p>
</li>
<li>
<p>백엔드 통합 테스트: SpringBootTest</p>
</li>
<li>
<p>프론트/백 E2E 테스트:</p>
<ul>
<li>
<p>프론트: Cypress</p>
</li>
<li>
<p>백엔드: MockMvc</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>빌드 단계</strong></p>
<ul>
<li>
<p>프론트: <code inline="">npm run build</code></p>
</li>
<li>
<p>백엔드: <code inline="">./gradlew build</code></p>
</li>
</ul>
</li>
<li>
<p><strong>산출물 저장</strong></p>
<ul>
<li>
<p><code inline="">upload-artifact</code>로 번들 및 JAR 저장 (또는 S3/Nexus 업로드)</p>
</li>
</ul>
</li>
<li>
<p><strong>배포 트리거</strong></p>
<ul>
<li>
<p>main 브랜치 머지 시 수동 배포</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>GitHub Actions 설정 예시</h3>
<pre><code class="language-yaml">yaml
name: CI Pipeline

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
  feature-to-develop-tests:
    if: github.ref == 'refs/heads/develop' &amp;&amp; github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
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

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: TypeScript Type Check
        run: tsc --noEmit

      - name: Run Checkst
</code></pre></body></html>
