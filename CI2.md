<html><head></head><body><h1>1. CI 도구/플랫폼 선택 및 도입 필요성</h1>
<p>이번 프로젝트에서는 <strong>GitHub Actions</strong>를 CI(지속적 통합, Continuous Integration) 도구로 선택하였다. 우리 팀은 GitHub를 코드 저장소로 사용하고 있으며, GitHub Actions는 GitHub 저장소와의 높은 통합성을 가지고 있어 <strong>Push, PR, Merge 등의 이벤트에 즉시 반응</strong>하여 테스트, 빌드, 배포 과정을 자동화할 수 있다는 장점이 있다.</p>
<p>CI 도구는 Jenkins, GitLab CI, CircleCI, Travis CI, GitHub Actions 등 다양한 대안이 존재한다. 아래는 각 도구의 주요 특성과 GitHub Actions의 선택 근거를 비교 분석한 표이다.</p>
<h2>CI 도구 비교</h2>

도구 | 장점 | 단점
-- | -- | --
Jenkins | 다양한 플러그인과 높은 유연성을 통해 복잡한 빌드 파이프라인 구성 가능. 자체 서버 사용 시 온프레미스 환경에 적합 | 인프라 직접 운영 필요, 설치/보안/관리 복잡, DevOps 인력 필요, UI 비직관적, 학습 난이도 높음
GitLab CI | GitLab 저장소와의 기본 통합, Merge Request 기반 파이프라인 운영에 적합, 설정 간단 | GitHub 기반 프로젝트에서는 연동 필요, GitHub 사용자에게 비효율적
CircleCI / Travis CI | GitHub와 연동 쉬움, 다양한 언어와 런타임 지원, 설정 간편 | 무료 플랜 제약, 고급 조건 분기나 커스터마이징에 제약 존재
GitHub Actions | GitHub 저장소와 기본 통합, 이벤트 기반 CI 실행, YAML 설정 직관적, Marketplace에서 다양한 액션 사용 가능, GitHub UI 내 시각적 확인 및 리트리거 가능 | 복잡한 워크플로우 구성 시 러닝 커브 존재, 무료 사용량 초과 시 과금 발생


<p>또한 GitHub Actions는 GitHub 내에서 설정이 통합적으로 관리되며 별도 인증 없이도 안정적으로 동작한다. 수천 개의 액션이 등록된 <strong>GitHub Marketplace</strong>를 활용하면 Slack 알림, DB 초기화, 코드 커버리지 리포트 등 다양한 연동 작업을 손쉽게 구현할 수 있다.</p>
<p>GitHub 내 Pull Request, 코멘트, 이슈와 자동 연계가 가능하고, UI에서 워크플로 상태 확인 및 수동 트리거가 가능해 직관적인 사용성과 높은 생산성을 제공한다.</p>
<h2>결론</h2>
<p>Jenkins, GitLab CI, CircleCI 등 다양한 CI 도구가 존재하지만, <strong>GitHub 기반 프로젝트</strong>에 특화된 구조와 높은 통합성, 설정의 간결함, 실행 환경 구성의 유연성 측면에서 <strong>GitHub Actions</strong>는 우리 프로젝트에 가장 적합하다.</p>
<p>CI/CD 파이프라인을 빠르게 구축하고 유지관리 부담을 줄이며, 테스트 자동화와 협업 효율을 극대화할 수 있다는 점에서 <strong>가장 실용적인 선택</strong>이라 할 수 있다.</p></body></html>