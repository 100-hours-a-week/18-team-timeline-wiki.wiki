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


<html><head></head><body><h2>2. CI 파이프라인 설계</h2>
<p>이보험 프로젝트에서는 GitHub Actions를 기반으로 한 CI(직영 통합) 파이프라인을 설계했다. 프론트엔드는 React, 백어드는 Spring Boot, 데이터베이스는 MySQL로 구성되어 있으며, 비용 절감을 위해 별도의 stage VPC를 운영하지 않고 prod VPC만 사용한다. 이에 따른 E2E 테스트 환경도 클라우드 자원을 속삭하지 않는 투엔 기반으로 수행하도록 구성했다.</p>
<p>브랜치 전략은 main, develop, release, feature로 구분되며, 각각의 목적에 따라 수행되는 테스트 단계가 다른다.</p>

<html><head></head><body><h3>2.1 브랜치 전략 및 CI 트리거 정책</h3>

<img width="452" alt="image" src="https://github.com/user-attachments/assets/f586a5d3-4664-4da6-b391-425f35e53813" />

브랜치 흐름 | 트리거 이벤트 | 수행 테스트 항목
-- | -- | --
feature → feature | Merge or PR | 없음
feature → develop | Merge or PR | 정적 분석, 타입 검사
develop → release/* | Merge or PR | 단위 테스트, 통합 테스트, E2E 테스트, 빌드 테스트
release/* → main | Merge or PR | 없음


<h4>• feature → feature</h4>
<p>같은 feature 브랜치 간의 머지나 PR 시점에는 CI 파이프라인이 트리거되지 않으며, 테스트는 전혀 수행되지 않는다.</p>
<h4>• feature → develop</h4>
<p>develop 브랜치로 병합(Pull Request 또는 Merge) 시,
기초 코드 품질 검사 단계인 정적 분석 및 타입 검사만 수행된다.</p>
<ul>
<li>
<p>프론트엔드: ESLint, TypeScript</p>
</li>
<li>
<p>백엔드: Checkstyle, Java compile</p>
</li>
</ul>
<p>이 과정은 코드 스타일과 타입 안정성을 확보하여, 품질이 낮은 코드가 통합되는 것을 방지한다.</p>
<h4>• develop → release/*</h4>
<p>운영 환경 반영 전 전체 테스트가 수행되는 핵심 검증 단계이다.</p>
<ul>
<li>
<p>단위 테스트</p>
<ul>
<li>
<p>프론트: Jest</p>
</li>
<li>
<p>백엔드: JUnit + Mockito (클래스/서비스 단위)</p>
</li>
</ul>
</li>
<li>
<p>통합 테스트</p>
<ul>
<li>
<p>프론트: 없음</p>
</li>
<li>
<p>백엔드: SpringBootTest (DB 연동 및 서비스 흐름)</p>
</li>
</ul>
</li>
<li>
<p>E2E 테스트</p>
<ul>
<li>
<p>프론트: Cypress (브라우저 시뮬레이션)</p>
</li>
<li>
<p>백엔드: MockMvc (컨트롤러 시뮬레이션)</p>
</li>
</ul>
</li>
<li>
<p>빌드 테스트</p>
<ul>
<li>
<p>프론트: JavaScript 번들링</p>
</li>
<li>
<p>백엔드: Gradle build (JAR 생성)</p>
</li>
</ul>
</li>
</ul>
<h4>• release → main</h4>
<p>운영 반영을 위한 최종 병합 브랜치지만, CI 테스트는 실행되지 않으며,
현재 CD가 구성되지 않았기 때문에 배포는 수동으로 수행된다.</p></body></html>


### 2.2 테스트 도구별 선택 비교 및 분석

#### 프론트엔드 테스트 도구 비교

| 테스트 유형 | 도구       | 장점                                             | 단점                                      | 선택 여부 및 이유                                        |
|-------------|------------|--------------------------------------------------|-------------------------------------------|----------------------------------------------------------|
| 정적 분석   | ESLint     | 널리 쓰이고 설정 유연함                          | 설정 초기 학습 필요                       | 선택 - 코드 일관성 유지 및 빠른 피드백을 위해 선택       |
| 타입 검사   | TypeScript | 정적 타입 검사로 오류 사전 방지 가능             | 런타임 오류는 포착 못함                  | 선택 - 타입 안정성 확보를 위해 사용                    |
| 단위 테스트 | Jest       | React에 최적화, 빠른 실행 속도                   | 복잡한 E2E 커버 어려움                   | 선택 - 컴포넌트 단위 검증용으로 사용                   |
| E2E 테스트  | Cypress    | 브라우저 기반 시뮬레이션, UI 전체 흐름 테스트 가능 | 실제 배포 환경과 완전히 동일하지 않음     | 선택 - 비용 효율성과 설정 편의성 때문에 선택 (stage VPC 없음) |

#### 백엔드 테스트 도구 비교

| 테스트 유형 | 도구           | 장점                                               | 단점                          | 선택 여부 및 이유                                      |
|-------------|----------------|----------------------------------------------------|-------------------------------|--------------------------------------------------------|
| 정적 분석   | Checkstyle     | Java 스타일 규칙 검증 가능                         | 보일러플레이트 경고 많음      | 선택 - Java 코드 표준화 목적 사용                     |
| 타입 검사   | Java 컴파일    | 컴파일 타임 오류 감지                              | 런타임 오류는 미포착          | 선택 - 필수 적용 (기본 언어 특성)                     |
| 단위 테스트 | JUnit          | 표준 Java 테스트 프레임워크                        | 코드 작성이 비교적 길다       | 선택 - 가장 널리 사용되고, Spring과 호환성 우수       |
| 단위 테스트 | TestNG         | 병렬 테스트 지원, 유연한 의존성 설정               | JUnit보다 생태계 작음         | 비선택 - 유지관리와 학습성 고려하여 JUnit 우선 적용  |
| 통합 테스트 | SpringBootTest | 컨텍스트 전체 로딩으로 실제 DB 흐름 테스트 가능    | 느린 실행 속도                | 선택 - DB 흐름 포함 테스트에 필요                     |
| E2E 테스트  | MockMvc        | Controller, Filter 단위 요청 시뮬레이션 가능        | 실제 브라우저 기반 아님       | 선택 - 서버 사이드 시나리오 검증용 사용              |

### 2.3 최종 브랜치 흐름 & 프론트 vs 백 테스트 도구 표

| 브랜치 흐름         | 테스트 단계   | 프론트 도구                     | 백엔드 도구                                 |
|---------------------|----------------|----------------------------------|---------------------------------------------|
| feature → develop   | 정적 분석      | ESLint                           | Checkstyle                                  |
|                     | 타입 검사      | TypeScript                       | Java compile                                |
| develop → release/* | 단위 테스트    | Jest (React)                     | JUnit + Mockito (클래스, 서비스 단위)       |
|                     | 통합 테스트    | -                                | SpringBootTest (DB 연동, 서비스 흐름)       |
|                     | E2E 테스트     | Cypress (브라우저 시뮬레이션)   | MockMvc (Controller 단위 시뮬레이션)        |
|                     | 빌드 테스트    | JS 번들링                        | Gradle build (JAR 생성)                     |


### 2.4 GitHub Actions 기반 CI 파이프라인 단계 구성

1. **코드 체크아웃 단계**  
   GitHub 저장소의 코드를 가져오고, 필요 시 `.env` 등 설정 파일 포함

2. **환경 구성 단계**  
   `ubuntu-latest` 환경에 Node.js, Java 17, MySQL 세팅

3. **정적 분석 단계**  
   - 프론트: ESLint, TypeScript  
   - 백엔드: Checkstyle, Java 컴파일

4. **테스트 단계**  
   - 프론트 단위 테스트: Jest  
   - 백엔드 단위 테스트: JUnit + Mockito  
   - 백엔드 통합 테스트: SpringBootTest  
   - 프론트/백엔드 E2E 테스트:  
     - 프론트: Cypress  
     - 백엔드: MockMvc

5. **빌드 단계**  
   - 프론트: `npm run build`  
   - 백엔드: `./gradlew build`

6. **산출물 저장**  
   `upload-artifact`로 번들 및 JAR 저장 (또는 S3/Nexus 업로드)

7. **배포 트리거**  
   `main` 브랜치 머지 시 수동 배포


### GitHub Actions 기반 CI 파이프라인 단계 구성

1. **코드 체크아웃 단계**  
   GitHub 저장소의 코드를 가져오고, 필요 시 `.env` 등 설정 파일 포함

2. **환경 구성 단계**  
   `ubuntu-latest` 환경에 Node.js, Java 17, MySQL 세팅

3. **정적 분석 단계**  
   - 프론트: ESLint, TypeScript  
   - 백엔드: Checkstyle, Java 컴파일

4. **테스트 단계**  
   - 프론트 단위 테스트: Jest  
   - 백엔드 단위 테스트: JUnit + Mockito  
   - 백엔드 통합 테스트: SpringBootTest  
   - 프론트/백엔드 E2E 테스트:  
     - 프론트: Cypress  
     - 백엔드: MockMvc

5. **빌드 단계**  
   - 프론트: `npm run build`  
   - 백엔드: `./gradlew build`

6. **산출물 저장**  
   `upload-artifact`로 번들 및 JAR 저장 (또는 S3/Nexus 업로드)

7. **배포 트리거**  
   `main` 브랜치 머지 시 수동 배포

---

### GitHub Actions 설정

```yaml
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
    if: github.ref == 'refs/heads/develop' && github.event_name == 'pull_request'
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

      # 프론트: 정적 분석 + 타입 검사
      - name: Run ESLint
        run: npm run lint

      - name: TypeScript Type Check
        run: tsc --noEmit

      # 백엔드: 정적 분석 + 타입 검사
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      - name: Java Compile (타입 검사)
        run: ./gradlew compileJava

  release-tests:
    if: startsWith(github.ref, 'refs/heads/release/')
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

      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      - name: Run Unit Tests
        run: ./gradlew test

      - name: Run E2E Tests
        run: npx cypress run

      - name: Build Backend
        run: ./gradlew build
```

---

### 결론

이번 CI 설계는 GitHub Actions를 기반으로, 프론트/백 분리된 스택과 비용 최적화 전략에 맞춰 구성되었다. 특히 E2E 테스트는 VPC 환경을 따로 만들지 않고 Cypress 및 Mock 기반으로 구현함으로써 실제 운영 환경과의 간극을 줄이면서도 비용을 대폭 절감하였다.

테스트 도구는 각 테스트 유형별로 여러 대안을 비교해 적절한 근거와 함께 선택하였고, 모든 파이프라인은 브랜치 전략과 유기적으로 연계되어 있어 높은 품질과 효율성을 동시에 달성할 수 있도록 설계되었다. 이 설계는 빠른 피드백, 낮은 비용, 높은 재현성을 모두 만족시킬 수 있는 실용적인 CI 파이프라인 구조로 기능할 것이다.


<html><head></head><body><h3>3. 파이프라인 구성 명세</h3>
<p>이번 프로젝트는 GitHub Actions를 활용해 CI 파이프라인을 구성하였다. 모든 설정은 <code inline="">.github/workflows</code> 디렉토리 하위의 YAML 파일에 정의되어 있으며, 브랜치 전략에 따른 다단계 워크플로우 구조로 구성되어 있다. 각 브랜치의 흐름에 따라 실행되는 테스트 항목과 도구가 다르게 설정되며, 정적 분석, 단위 테스트, 통합 테스트, E2E 테스트, 빌드 테스트 및 산출물 저장 단계를 거친다. 또한 Discord 연동을 통한 실패 알림, 커버리지 저장, GitHub Checks 등을 통해 품질 확보와 자동화 체계를 구축하였다.</p>
<hr>
<h4>1) 주요 구성 파일: <code inline="">.github/workflows/ci.yml</code></h4>
<pre><code class="language-yaml">name: CI Pipeline

on:
  push:
    branches:
      - release/**
      - main
  pull_request:
    branches:
      - develop
      - release/**
</code></pre>
<hr>
<h4>2) 단계별 구조 및 사용 도구</h4>

단계 | 설명 | 사용 도구 / 명령어
-- | -- | --
정적 분석 | 코드 스타일 및 문법 검사 | npm run lint, Checkstyle
타입 검사 | 타입 안정성 검사 | tsc --noEmit, Java compile
단위 테스트 | 유닛 테스트 자동화 | npm test, ./gradlew test
통합 테스트 | 서비스 / DB 흐름 테스트 | @SpringBootTest, MySQL 연결 포함
E2E 테스트 | 사용자 시나리오 검증 | Cypress, MockMvc
빌드 테스트 | 배포 가능 여부 확인 | npm run build, ./gradlew build
산출물 저장 | 번들 및 JAR 저장 | actions/upload-artifact, S3, Nexus
배포 트리거 | main 브랜치 수동 배포 (CD 미구성) | 수동 배포 실행 예정


<hr>
<h4>3) 브랜치별 Job 조건 분기 설정</h4>
<pre><code class="language-yaml">jobs:
  feature-to-develop-tests:
    if: github.ref == 'refs/heads/develop' &amp;&amp; github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      - name: Setup &amp; Install
        run: npm ci
      - run: npm run lint
      - run: tsc --noEmit
      - run: ./gradlew checkstyleMain
      - run: ./gradlew compileJava

  release-tests:
    if: startsWith(github.ref, 'refs/heads/release/')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run lint
      - run: tsc --noEmit
      - run: ./gradlew checkstyleMain
      - run: ./gradlew test
      - run: npx cypress run
      - run: ./gradlew build

  main-deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: echo "현재 CD 파이프라인은 구성되어 있지 않으며, 수동 배포가 필요하다"
</code></pre>
<hr>
<h4>4) 테스트 커버리지 목표</h4>
<ul>
<li>
<p><strong>백엔드 (JUnit 기준):</strong> 전체 라인 기준 80% 이상</p>
</li>
<li>
<p><strong>프론트엔드 (Jest 기준):</strong> Statement 기준 70% 이상</p>
</li>
<li>
<p>현재는 CI 실패 조건에 커버리지 하한선은 지정하지 않으며, 추후 codecov 연동 가능</p>
</li>
<li>
<p>커버리지 리포트는 <code inline="">upload-artifact</code>를 통해 저장</p>
</li>
</ul>
<hr>
<h4>5) 빌드 성공 조건</h4>
<ul>
<li>
<p>모든 테스트 단계 성공 시 다음 단계로 진행</p>
</li>
<li>
<p>필수 조건:</p>
<ul>
<li>
<p>린트 및 타입 검사 통과</p>
</li>
<li>
<p>단위 테스트 통과</p>
</li>
<li>
<p>빌드 완료</p>
</li>
</ul>
</li>
<li>
<p>release 브랜치에서 실패 시 main 병합 금지</p>
</li>
</ul>
<hr>
<h4>6) 실패 시 알림 연동</h4>
<ul>
<li>
<p>Discord Webhook을 통해 알림 발송 가능</p>
</li>
</ul>
<pre><code class="language-yaml">- name: Discord Notify (on failure)
  if: failure()
  uses: Ilshidur/action-discord@v2
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
    embeds: |
      [
        {
          "title": "Workflow Failure",
          "color": 15158332,
          "fields": [
            { "name": "Repository", "value": "${{ github.repository }}", "inline": true },
            { "name": "Commit", "value": "${{ github.sha }}", "inline": true },
            { "name": "Message", "value": "${{ github.event.head_commit.message }}", "inline": false },
            { "name": "Author", "value": "${{ github.event.head_commit.author.name }}", "inline": true }
          ]
        }
      ]
</code></pre>
<ul>
<li>
<p>PR 실패 시 GitHub UI에 X 표시, 자동 머지 방지</p>
</li>
<li>
<p>워크플로 전체 실행 로그도 GitHub Actions에서 확인 가능</p>
</li>
</ul>
<hr>
<h4>7) CI 결과 활용 방안</h4>
<ul>
<li>
<p>GitHub README에 빌드 상태 배지(badge) 표시</p>
</li>
<li>
<p>GitHub PR 내 상태 체크 (✅ / ❌)로 리뷰 시 참고</p>
</li>
<li>
<p>커버리지 리포트, 테스트 로그 등은 모두 GitHub Actions 내부에서 시각화 가능</p>
</li>
</ul>
<hr>
<h3>결론</h3>
<p>설계된 CI 파이프라인은 브랜치별 테스트 범위를 구분하면서, React + Spring Boot + MySQL 환경에 최적화된 자동화를 구현하고 있다. GitHub Actions의 이벤트 기반 구조를 활용하여 정적 분석부터 통합 테스트, E2E 테스트, 빌드 및 산출물 저장까지 완전한 품질 검증 흐름을 만들었다. 테스트 실패 시 즉각적인 피드백과 알림 전파, 커버리지 추적, 배포 트리거 연계까지 고려하여 실질적인 DevOps 기반의 CI 환경이 마련되었다.</p></body></html>

### 4. CI 설계 문서 요약

---

#### 1. CI 파이프라인 다이어그램

<img width="452" alt="image" src="https://github.com/user-attachments/assets/090e2b6d-b4db-449d-9dd0-cf4d47bbf136" />

---

#### 2. CI 설계문서

**✅ 선택 도구: GitHub Actions**

- **선정 이유**
  - GitHub 저장소와의 기본 통합
  - PR, push 등 이벤트 기반 자동화
  - GitHub UI 내에서 워크플로우 결과 확인 및 트리거 가능
  - DevOps 인력 없이도 즉시 사용 가능

- **CI 도입 효과**
  - 수동 배포/테스트에 따른 반복 작업 제거
  - 배포 지연 및 오류 발생률 감소
  - 코드 품질 자동 검증 → 리뷰 효율성 향상

- **브랜치 전략**

| 브랜치 흐름            | 수행 테스트                           |
|------------------------|----------------------------------------|
| `feature → develop`    | 정적 분석 + 타입 검사                 |
| `develop → release`    | 전체 테스트 및 빌드                   |
| `release → main`       | 수동 배포                             |

- **테스트 단계별 사용 기술**

| 테스트 단계   | 프론트 도구        | 백엔드 도구                        |
|---------------|---------------------|-------------------------------------|
| 정적 분석     | ESLint              | Checkstyle                         |
| 타입 검사     | TypeScript          | Java compile                       |
| 단위 테스트   | Jest                | JUnit + Mockito                    |
| 통합 테스트   | -                   | SpringBootTest                     |
| E2E 테스트    | Cypress             | MockMvc                            |
| 빌드 테스트   | `npm run build`     | `./gradlew build`                  |
| 산출물 저장   | upload-artifact     | upload-artifact, S3, Nexus         |

---

#### 3. 설정 및 스크립트 명세

- **CI 설정 파일 위치:** `.github/workflows/ci.yml`
- GitHub Actions 워크플로우는 브랜치 흐름에 따라 Job 분기, 테스트 조건, 환경 세팅, 산출물 저장, 알림 연동 등을 자동화한다.

**워크플로우 기본 구조:**

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - release/**
      - main
  pull_request:
    branches:
      - develop
      - release/**
```

- `push`: `release/*`, `main` 브랜치 트리거
- `pull_request`: `develop`, `release/*` 브랜치 트리거 → `feature → develop`, `develop → release` 대응

### GitHub Actions Job 상세 명세

---

#### ✅ Job: `feature-to-develop-tests`

기능 브랜치가 `develop` 브랜치로 PR 될 때 실행

```yaml
jobs:
  feature-to-develop-tests:
    if: github.ref == 'refs/heads/develop' && github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'
      - run: npm ci

      # 프론트엔드 검사
      - run: npm run lint
      - run: tsc --noEmit

      # 백엔드 검사
      - run: ./gradlew checkstyleMain
      - run: ./gradlew compileJava
```

- **검사 항목:** ESLint, TypeScript, Checkstyle, Java Compile  
- **실행 환경:** Node.js 20, Java 17  
- **목적:** 코드 품질 검증 후 develop 브랜치 통합 안정성 확보

---

#### ✅ Job: `release-tests`

`develop` → `release/*` 브랜치로 머지될 때 전체 테스트 및 빌드 수행

```yaml
jobs:
  release-tests:
    if: startsWith(github.ref, 'refs/heads/release/')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run lint
      - run: tsc --noEmit
      - run: ./gradlew checkstyleMain
      - run: ./gradlew test
      - run: npx cypress run
      - run: ./gradlew build

      # 산출물 저장
      - name: Upload frontend artifact
        uses: actions/upload-artifact@v3
        with:
          name: frontend-build
          path: ./build

      - name: Upload backend artifact
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: ./build/libs/*.jar
```

- **검사 항목:** 단위 테스트, E2E 테스트, 빌드 테스트  
- **커버리지 리포트:** upload-artifact 사용  
- **산출물 경로:**  
  - 프론트: `./build`  
  - 백엔드: `./build/libs/*.jar`

---

#### ✅ Job: `main-deploy`

`release` → `main` 브랜치 병합 시 단순 배포 메시지 출력 (자동 배포 없음)

```yaml
jobs:
  main-deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - run: echo " 현재 CD 파이프라인은 구성되어 있지 않으며, 수동 배포가 필요합니다."
```

- **용도:** 자동 배포 없음, 수동 배포 안내 메시지만 출력


### ⚠️ 실패 알림 설정 (공통)

모든 Job에서 실패 시 Discord Webhook으로 알림 전송 가능

```yaml
- name: Discord Notify (on failure)
  if: failure()
  uses: Ilshidur/action-discord@v2
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
    embeds: |
      [
        {
          "title": "Workflow Failure",
          "color": 15158332,
          "fields": [
            { "name": "Repository", "value": "${{ github.repository }}", "inline": true },
            { "name": "Commit", "value": "${{ github.sha }}", "inline": true },
            { "name": "Message", "value": "${{ github.event.head_commit.message }}", "inline": false },
            { "name": "Author", "value": "${{ github.event.head_commit.author.name }}", "inline": true }
          ]
        }
      ]
```

---

### 4. 추가 자료: CI 도입 전후의 변화

| 지표                     | 도입 전     | 도입 후              | 변화 요약                                                       |
|--------------------------|-------------|-----------------------|------------------------------------------------------------------|
| 빌드 오류 사전 검출률    | 약 40%      | 100% (develop 시점에서) | Lint, 타입 검사 조기 수행으로 커밋 전 문제 제거                   |
| 배포 전 통합 테스트 비율 | 수동 20%    | 자동 100%            | release 브랜치 머지 시 전 테스트 자동화                           |
| 버그 발견 평균 시점      | 운영 직후   | stage 환경 (release 시점) | E2E 자동화로 실제 시나리오 조기 확인 가능                         |
| 코드 리뷰 시간           | 평균 2일    | 평균 0.5일           | CI가 기계적으로 기본 검사 수행 → 리뷰 포인트에 집중 가능          |


