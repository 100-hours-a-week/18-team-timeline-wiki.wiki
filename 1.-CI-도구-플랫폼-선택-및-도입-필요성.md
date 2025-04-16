<html><head></head><body><h1>1. CI 도구/플랫폼 선택 및 도입 필요성</h1>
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