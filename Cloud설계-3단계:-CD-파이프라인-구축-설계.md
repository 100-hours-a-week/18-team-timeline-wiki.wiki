# CD 파이프라인 구축 설계

## 목차

> - [클라우드 인프라 스트럭처](#클라우드-인프라-스트럭처)
> - [CD 도입 배경 및 효과](#cd-도입-배경-및-효과)
> - [CD 파이프라인 다이어그램](#cd-파이프라인-다이어그램)
> - [CD 설계 설명서](#cd-설계-설명서)
> - [모니터링 설계](#모니터링-설계)

<br/>

## 클라우드 인프라 스트럭처

![k8s diagram-3단계 인프라 스트럭처 drawio (3)](https://github.com/user-attachments/assets/c763f921-c239-4488-9b8a-add5d31dd4b5)

### 비용 계산

| 항목 |월간 비용 |내용       |비고  |
|:---|:---|:---|:---|
|RDS|10.64$| - Single-AZ<br> - db.t4g.small</br> - 60 Hours/week<br> - RDS 프록시 X<br> - gp2 20GB<br> - CloudWatch Insights X||
|EC2-jenkins|0.00$| - free-tier 사용||
|EC2-Monitoring|0.00$| - free-tier 사용||
|EC2-main|12.95~23.79$| - t3.medium(vCPU: 2, RAM: 4GB)~t3.large(vCPU: 2, RAM: 8GB)<br> - 60 Hours/week<br> - 모니터링 활성화 | - 어림 잡아 RAM 3.1~3.5GB 내에서 처리가 될 것으로 보임. <br> - 모니터링 후, 성능이 부족하면 t3.large로 Vertical Scaling |

**총 비용**: 23.59 ~ 34.43$(33939.40 ~ 49535.13원)

### GCP 예상 비용

| 조합 | 시간당 금액 | 하루 8시간 금액 | 월간 비 |
|:---|:---|:---|:---|
| n1-standard-2 + T4 | $0.096 + $0.35 = **$0.446** | 0.446 × 8 = **$3.568** | 3.568 × 30 = **$107.04** |
| n1-standard-2 + L4 | $0.096 + $0.514 = **$0.61** | 0.61 × 8 = **$4.88** | 4.88 × 30 = **$146.4** |

현재 선정된 모델이 충분히 돌아가는 스펙이며 L4의 경우, 더 성능이 좋은 모델이 가동 가능하다. 
두 조합 모두 기본 지원 금액 300$ 내에서 2달 사용이 가능할 것으로 판단된다.

<br>

### 3단계 CD RDS 도입 이유

현재 우리 서비스는 Blue-Green 배포 전략을 사용하고 있으며, 배포 시마다 새로운 인스턴스를 생성하여 아티팩트를 내려받는 구조로 운영됩니다. 또한 롤백 가능성을 고려해, 기존 배포 환경(Blue)을 6시간 동안 유지하고 있습니다.

그러나 이 구조에서 데이터베이스까지 함께 마이그레이션하려 할 경우, 다음과 같은 문제가 발생할 것으로 판단됩니다. 롤백이 발생했을 때 기존 Green에서 수 시간 동안 축적된 사용자 데이터까지 복구하려면 추가적인 데이터 이전 작업이 필요하며, 배포 시점에서도 기존 DB를 복사하거나 이전하는 과정이 병렬로 수행되어야 합니다. 이는 우리가 지향하는 신속한 배포와 빠른 롤백 전략에 치명적인 병목으로 작용할 수 있습니다.

따라서, 데이터베이스는 배포 대상에서 제외하고 항상 고정된 외부 DB로 분리 운영하는 것이 필요하다고 판단했습니다. 이를 위해 AWS RDS를 도입하여, 인스턴스 수명 주기와 관계없이 데이터의 일관성과 접근성을 유지할 수 있도록 구조를 변경합니다.

## CD 도입 배경 및 효과

### CD 도입 배경

본 서비스는 '뉴스 이슈 타임라인 요약'을 핵심 기능으로 하며, 스포츠·경제·연예 등 다양한 시사 이슈의 흐름을 요약 및 시각화하여 제공하는 플랫폼이다. 주요 사용자는 최신 이슈에 민감하며, 정보를 빠르게 파악하고 공유하는 데 관심이 많은 집단이다. 이들은 결과물의 정확성과 신뢰도에 민감하게 반응하는 경향이 있으며, 이는 곧 서비스 품질과 사용자 이탈 사이의 연결 고리를 형성한다.

특히 AI 기반 뉴스 요약 및 타임라인 구성은 서비스의 중심 기능으로, 해당 알고리즘의 정밀도와 업데이트 주기는 곧 사용자 신뢰와 직결된다. 모델 성능이 개선되거나 새로운 정제 로직이 도입되었을 때, 이를 적절한 검증과 함께 빠르게 반영하지 못한다면 결과물의 품질이 저하되고 이는 서비스 신뢰도 하락으로 이어질 수 있다. 반대로, 개선 사항을 빠르게 적용하고 그에 따른 안정성을 확인할 수 있다면 사용자 만족도와 서비스 차별화를 동시에 확보할 수 있다.

개발팀은 현재 풀스택, 클라우드, AI로 나뉘어 운영되며, 특히 풀스택 개발자는 프론트엔드와 백엔드 작업을 일정 단위로 교차 수행한다. 이처럼 개발과 통합의 주기가 일정하게 묶여 있고, 기능 변경이 누적되어 반영되는 구조에서는 다음과 같은 리스크가 반복적으로 발생한다:

- 통합 타이밍에서 발생하는 연동 오류나 예외 상황을 사전에 확인하기 어려움
- QA 및 기능 검증을 수작업에 의존할 경우 리소스 소모 증가
- 프론트/백/AI 기능 간 상호작용 오류가 뒤늦게 발견될 가능성

이러한 상황에서 CD는 단순히 배포를 자동화하는 수단이 아니라, 개발 주기 중 변경 사항을 조기에 감지하고 통합 과정을 예측 가능하게 만드는 실행 기반으로 작용한다. 구체적으로는 다음과 같은 목적을 위해 CD가 필요하다:

- 전체 기능 간 연동을 배포 전 운영 환경과 유사한 환경에서 검증하여 불일치 최소화
- 소규모 팀 구조에서도 반복적인 릴리즈와 운영 품질을 일정 수준 이상으로 유지할 수 있는 워크플로 형성
- 배포 이후 이상 징후를 신속히 감지하고, 문제가 발생할 경우 해당 시점으로 되돌릴 수 있는 장애 대응 체계 확보

결국 CD는 변화가 적더라도, 작은 변경이 전체 흐름에 미치는 영향을 조기에 파악하고 그것이 사용자 경험으로 연결되기 전 단계에서 안정적으로 통제할 수 있는 구조를 만드는 데 기여한다.

### DORA 지표 기반 DevOps 성과 측정

CD의 도입 효과를 객관적으로 평가하기 위해, Google Cloud가 후원하는 DORA(DevOps Research and Assessment)의 4대 핵심 지표를 참고 기준으로 삼는다. 이 지표들은 전 세계적으로 DevOps 성과를 측정하는 표준으로 자리잡고 있으며, 다음과 같이 정의된다:

- **배포 빈도 (Deployment Frequency)**: 코드 변경이 운영 환경에 배포되는 횟수  
- **변경 리드타임 (Lead Time for Changes)**: 코드 커밋부터 운영 반영까지 걸리는 시간  
- **변경 실패율 (Change Failure Rate)**: 배포 후 장애가 발생한 비율  
- **평균 복구 시간 (MTTR, Mean Time to Recovery)**: 장애 발생 후 정상 복구까지 소요되는 시간  

우리 팀은 소규모 인력 구조와 교차 개발 방식의 특성상, 배포 빈도 자체는 상대적으로 낮지만 배포의 신뢰성과 변경 반영의 정확성은 매우 중요하게 작용한다.  
이러한 배경에서, 다음 세 가지 지표를 중점적으로 고려하고 있다:

- **변경 리드타임**은 AI 요약 로직이나 시각화 기능의 개선이 실제 사용자 환경에 적용되기까지의 속도를 의미하며, **경쟁력 있는 서비스 개선 주기 유지에 필수적**이다.
- **변경 실패율**은 프론트·백·AI 기능 간 연동 과정에서 발생할 수 있는 오류를 의미하며, **사전 테스트 자동화 및 통합 검증 체계의 필요성**을 시사한다.
- **MTTR**은 장애나 예외 상황 발생 시 이를 얼마나 빠르게 인지하고 복구할 수 있는지를 보여주는 지표로, **서비스 안정성과 운영 신뢰도 확보에 직결**된다.

### CD 도입 기대 효과

실제 기업 사례에서도 CD 도입 후 위 지표들이 크게 개선된 것이 다수 확인된다. 예를 들어, 부동산 플랫폼 **Zoopla**는 GitLab 기반 DevOps 파이프라인 도입 이후 다음과 같은 변화가 있었다:

- 배포 빈도: 주 1회 → 하루 40회 이상
- 리드타임: 수일 → 수시간 이내
- 복구 시간: 수시간 → 30분 이내

이외에도 Google Cloud의 **2023 State of DevOps Report**에 따르면, 고성과 팀은 CD를 통해 일반 팀 대비 **배포 실패율을 평균 3배 이상 낮추고**, **변경 리드타임을 6배 이상 단축**시킨 것으로 나타났다.

이러한 수치는 CD가 단순한 자동화 도구를 넘어서, 전반적인 서비스 품질과 시장 대응 속도를 획기적으로 향상시킬 수 있음을 보여준다.


<br/>

## CD 파이프라인 다이어그램



### 설계 방향 및 이유

![CD 파이프라인 다이어그램-jenkins-2](https://github.com/user-attachments/assets/f383c174-f9b7-4f42-bd94-31550ea0d684)

#### 1. Blue-Green 배포 구조 도입 이유

> 본 서비스는 **뉴스 사건 흐름 요약**이라는 특성상, 타임라인 및 댓글 기능을 포함한 **복합 기능**이 동시에 배포되어야 하며,  
> 실시간으로 사용자 트래픽을 처리하고 있어 **중단 없는 배포와 빠른 롤백 대응**이 중요한 요건으로 설정됨.

이에 따라 다음과 같은 이유로 Blue-Green 배포 전략을 채택하였다:

- 무중단 배포 보장 
   - 기존 서비스(Blue)에 트래픽을 유지한 채로 새 버전(Green)을 배포한 뒤, 충분한 확인을 거쳐 트래픽을 전환함으로써  
     사용자 경험에 영향을 주지 않고 배포 가능

- 즉시 롤백 구조 확보  
   - 새 배포 버전에서 이슈가 발견될 경우, 트래픽을 다시 기존 환경(Blue)으로 되돌리는 방식으로  
     빠르게 장애 대응이 가능 (DNS/ALB 전환 기반)

#### 2. Blue 환경 6시간 지연 삭제 이유

트래픽이 Green 환경으로 전환된 이후에도 Blue 환경을 즉시 제거하지 않고,  
6시간 동안 유예 기간을 두는 이유는 다음과 같다:

- 실제 사용자 트래픽 기반 오류 탐지 시간 확보 
   - 배포 직후에는 문제가 발견되지 않아도, 수 분~수 시간에만 나타나는 버그가 존재  
     (ex: 특정 이벤트가 발생했을 때만 깨지는 UI, 요약이 안 되는 기사 구조 등)

- 롤백 가능성을 고려한 안전 장치 
   - 이슈 발생 시 기존 환경(Blue)을 그대로 유지하고 있어 즉시 트래픽만 되돌리면 복구 가능  
   - 특히 댓글 기능, 요약 오류 등은 사용자 로그 확인 후 대응하므로 수 분 이상 시간 필요

#### 3. CD 파이프라인에서 Jenkins 선택 이유

- 예약 실행 및 롤백 흐름 제어의 유연성
	- GitHub Actions는 기본적으로 "예약된 실행" 기능이 없어 Lambda 등 외부 트리거에 의존해야 했음
	- Jenkins는 자체 스케줄링 기능을 활용하여 “6시간 후 자동 삭제” 또는 “조건부 롤백 취소” 같은 CD 흐름을 내부에서 완결 가능
  
- 인프라 내 구축으로 보안 및 인증 제어 수월
	- Jenkins를 AWS EC2 내부에 배치함으로써 IAM Role 연동을 통한 인증 처리가 간단해졌고,
GitHub OIDC를 설정하거나 토큰을 외부로 노출할 필요 없이 직접 AWS CLI, Terraform 등 사용 가능
	- 보안 그룹, VPC, CIDR 제어 등을 통해 사내 보안 요구사항에도 유연하게 대응 가능

<br />

## CD 설계 설명서

### 1. Deploy to production

#### 워크플로 이름 및 위치
- 이름: `deploy to production`
- 위치: `./github/workflows/`

</br>

#### 트리거 조건
- `main` 브랜치에 push 발생 시 자동 실행
```yaml
on:
  push:
    branches:
      - main
```
</br>

#### 입력값 및 변수 정의

| 변수 이름       | 설명                                                | 정의 방식                         |
|----------------|-----------------------------------------------------|----------------------------------|
| `VERSION`      | 배포 아티팩트 버전 (날짜 기반, 예: 20240417-1530)     | GitHub Actions 내에서 생성, Jenkins Job 파라미터로 전달 |
| `ENV`          | 배포 대상 환경 (blue/green 중 green 고정)             | Jenkins 내부 default 설정 |
| `TF_STATE_FILE`| Terraform 상태 저장 경로 (예: `green.tfstate`)         | Jenkins 내부에서 Slot 이름 기준으로 결정됨 |

</br>

#### 주요 단계 정의

| 단계                      | 설명                                                 | 기술 스택                                                                 |
|-------------------------|----------------------------------------------------|--------------------------------------------------------------------------|
| Deploy AWS resource | Green Resource를 Terraform을 통해 생성             | `Terraform`, `Jenkins`                                            |
| Download Artifact   | 버전된 artifact 다운로드                              | `github Release`                               |
| Switching traffic   | 트래픽을 기존 blue → green으로 전환                   | `Route 53`, `custom script`                                       |
| Delete Blue resource| 6시간 후 이전 blue 환경 제거 (예약)                   | `Jenkins scheduler`                |

</br>

#### 상태 관리 및 배포 대상

- 배포 시 green 슬롯에 새 환경을 생성한다.
- 기존 환경은 blue 슬롯에 유지된다.
- 각 슬롯은 상태 파일로 관리되며, 이름은 다음과 같다:
  - green 환경 → `green.tfstate`
  - blue 환경 → `blue.tfstate`
- 상태 파일은 S3에 저장되며, Jenkins에서 `terraform init` 시 불러온다.
- 트래픽 전환 후, Jenkins가 `green.tfstate`를 `blue.tfstate`로 복사하여 롤백을 대비한다.

```groovy
pipeline {
  agent any
  parameters {
    string(name: 'ENV', defaultValue: 'green')
    string(name: 'VERSION', defaultValue: '20240417-1543')
  }
  environment {
    TF_STATE_KEY = "${params.ENV}.tfstate"
  }
  stages {
    stage('Terraform Init') {
      steps {
        sh """
          cd terraform/${params.ENV}
          terraform init -backend-config="key=${TF_STATE_KEY}"
        """
      }
    }
    stage('Terraform Apply') {
      steps {
        sh """
          terraform apply -auto-approve \
            -var="env=${params.ENV}" \
            -var="version=${params.VERSION}"
        """
      }
    }
    stage('Copy state to blue') {
      when {
        expression { return params.ENV == 'green' }
      }
      steps {
        sh """
          aws s3 cp s3://my-tf-backend/${TF_STATE_KEY} \
                    s3://my-tf-backend/blue.tfstate
        """
      }
    }
  }
}
```

#### 주요 단계 적용 방식

##### 1. Deploy AWS resource
- Jenkins Job이 `green.tfstate`를 backend로 지정하여 Terraform 실행
- 작업 순서:
  1. `cd terraform/green`
  2. `terraform init -backend-config="key=green.tfstate"`
  3. `terraform apply -auto-approve -var="env=green" -var="version=$VERSION"`

##### 2. Download Artifact
- Jenkins가 S3에서 아티팩트를 다운로드
- 사용 명령:
  - `aws s3 cp s3://my-artifacts/$VERSION/app.zip artifacts/app.zip`

##### 3. Deploy to Green
- 압축 해제 후 green 인스턴스로 아티팩트 배포
- 사용 명령:
  - `unzip -o artifacts/app.zip -d artifacts/deploy/`
  - `scp -r artifacts/deploy/* ec2-user@green-instance:/srv/app/`

##### 4. Switching traffic
- Route 53 전환 스크립트 실행
- 사용 명령:
  - `./scripts/switch_traffic.sh --to green`

##### 5. Copy TF State
- green 상태 파일을 blue 상태로 복사하여 롤백 대비
- 사용 명령:
  - `aws s3 cp s3://my-tf-backend/green.tfstate s3://my-tf-backend/blue.tfstate`

##### 6. Schedule Delete Blue
- Jenkins에서 `delete-blue` 잡을 6시간 뒤 자동 실행으로 예약
- 예약 시 파라미터 전달:
  - `DELAY_MINUTES = 360`
  - `ALLOW_DELETE_FLAG = true`

##### Jenkins 예시

```groovy
pipeline {
  agent any

  parameters {
    string(name: 'VERSION', defaultValue: '20240418-0000', description: '배포할 아티팩트 버전')
    string(name: 'ENV', defaultValue: 'green', description: '배포 대상 슬롯')
  }

  environment {
    TF_STATE_KEY = "${params.ENV}.tfstate"
    ARTIFACT_PATH = "s3://my-artifacts/${params.VERSION}/app.zip"
  }

  stages {

    stage('Deploy AWS Resource') {
      steps {
        sh """
          cd terraform/${params.ENV}
          terraform init -backend-config="key=${TF_STATE_KEY}"
          terraform apply -auto-approve \\
            -var="env=${params.ENV}" \\
            -var="version=${params.VERSION}"
        """
      }
    }

    stage('Download Artifact') {
      steps {
        sh """
          mkdir -p artifacts
          aws s3 cp ${ARTIFACT_PATH} artifacts/app.zip
        """
      }
    }

    stage('Deploy to Green') {
      steps {
        sh """
          unzip -o artifacts/app.zip -d artifacts/deploy/
          scp -r artifacts/deploy/* ec2-user@green-instance:/srv/app/
        """
      }
    }

    stage('Switch Traffic') {
      steps {
        sh """
          ./scripts/switch_traffic.sh --to green
        """
      }
    }

    stage('Copy TF State') {
      when {
        expression { return params.ENV == 'green' }
      }
      steps {
        sh """
          aws s3 cp s3://my-tf-backend/green.tfstate s3://my-tf-backend/blue.tfstate
        """
      }
    }

    stage('Schedule Delete Blue') {
      steps {
        build job: 'delete-blue',
          parameters: [
            string(name: 'DELAY_MINUTES', value: '360'),
            string(name: 'ALLOW_DELETE_FLAG', value: 'true')
          ],
          wait: false
      }
    }
  }
}

```

</br>

#### 보안 및 인증 정보

| 항목                             | 인증 방식                         | 설명 |
|----------------------------------|------------------------------------|------|
| Jenkins 서버 → AWS         | IAM Role                          | EC2에 연결된 Instance Profile로 Terraform, S3 접근 인증 |
| GitHub Actions → Jenkins 호출 | API Token                         | GitHub Secrets에 저장된 Jenkins API Token 사용 |
| Jenkins 외부 접근 제어      | 보안 그룹 + VPN                   | Jenkins를 내부망에 위치시키고 외부 접근은 VPN 및 CIDR로 제한 |
| Jenkins → S3 (Artifact 다운로드) | IAM Role                      | EC2 인스턴스의 IAM Role로 인증 후 `aws s3 cp` 수행 |
| Jenkins → GitHub (Release 다운로드 등) | Personal Access Token (PAT) | GitHub API 사용 시 토큰 인증 (예: `curl`로 Release 다운로드 시) |

</br>

---

### 2. Roll-back (Triggered by GitHub Actions, Executed by Jenkins)

#### 워크플로 트리거 위치 및 이름
- 트리거 위치: `./github/workflows/rollback-trigger.yml`
- 실행 주체: Jenkins 파이프라인 Job (`rollback-production`)



#### 트리거 조건

- **자동 트리거**
    - AWS CloudWatch Alarm 또는 Lambda에서 이상 감지 시 GitHub Actions를 통해 Jenkins REST API 호출
    - GitHub Actions 예시:

<pre><code>on:
  repository_dispatch:
    types: [trigger-rollback]

jobs:
  call-jenkins:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger rollback-production job in Jenkins
        run: |
          curl -X POST "https://jenkins.example.com/job/rollback-production/buildWithParameters" \
            --user "${{ secrets.JENKINS_USER }}:${{ secrets.JENKINS_API_TOKEN }}" \
            --data "VERSION=${{ github.event.client_payload.version }}&TARGET_SLOT=${{ github.event.client_payload.target_slot }}&ROLLBACK_TYPE=${{ github.event.client_payload.rollback_type }}"
</code></pre>

- **수동 트리거**
    - Jenkins UI에서 직접 파라미터 입력 후 `rollback-production` Job 실행


#### Jenkins Job 파라미터 정의

| 변수 이름        | 설명                                                  | 정의 방식                       |
|------------------|-------------------------------------------------------|------------------------------|
| `VERSION`        | 롤백 대상 아티팩트 버전 (예: 20240417-1530)           | GitHub Actions 또는 수동 입력 |
| `TARGET_SLOT`    | 롤백 대상 슬롯 (green 또는 blue)                       | GitHub Actions 또는 수동 입력 |
| `TF_STATE_FILE`  | 상태 파일 이름 (예: green.tfstate)                     | TARGET_SLOT 기준 자동 계산    |
| `ROLLBACK_TYPE`  | 롤백 방식 (traffic-switch 또는 redeploy)              | GitHub Actions 또는 수동 입력 |


#### 주요 단계 정의 (Jenkins Pipeline)

| 단계                      | 설명                                                                  | 기술 스택                         |
|---------------------------|---------------------------------------------------------------------|----------------------------------|
| Check Existing Infra      | 롤백 대상 인프라(VERSION)가 존재하는지 확인                           | AWS CLI, Custom Script           |
| Switching Traffic         | 기존 인프라가 존재할 경우 트래픽을 해당 슬롯으로 전환                  | Route 53, Shell Script           |
| Redeploy Previous Version | 인프라가 없을 경우, 지정 버전 기반으로 신규 배포                        | Terraform, SCP, AWS CLI          |
| Update TF State           | 현재 인프라 상태를 기준으로 반대 슬롯에 상태 파일 복사                 | AWS S3 CLI, Backend Config       |
| Clean Up Previous Slot    | 기존 슬롯 리소스 및 상태 파일 제거                                   | Terraform, AWS S3, Jenkins Shell |

---

#### Jenkins Pipeline 예시 (Groovy 기반)

<pre><code>pipeline {
  agent any

  parameters {
    string(name: 'VERSION', defaultValue: '', description: '롤백할 버전')
    string(name: 'TARGET_SLOT', defaultValue: 'green', description: '롤백 대상 슬롯')
    string(name: 'ROLLBACK_TYPE', defaultValue: 'redeploy', description: 'traffic-switch 또는 redeploy')
  }

  environment {
    TF_STATE_KEY = "${params.TARGET_SLOT}.tfstate"
    ARTIFACT_PATH = "s3://my-artifacts/${params.VERSION}/app.zip"
  }

  stages {
    stage('Check Existing Infra') {
      steps {
        sh """
        aws ec2 describe-instances --filters \\
          "Name=tag:Version,Values=${params.VERSION}" \\
          --query 'Reservations[*].Instances[*].State.Name'
        """
      }
    }

    stage('Redeploy if Needed') {
      when {
        expression { return params.ROLLBACK_TYPE == 'redeploy' }
      }
      steps {
        sh """
        cd terraform/${params.TARGET_SLOT}
        terraform init -backend-config="key=${TF_STATE_KEY}"
        terraform apply -auto-approve \\
          -var="env=${params.TARGET_SLOT}" \\
          -var="version=${params.VERSION}"

        aws s3 cp ${ARTIFACT_PATH} artifacts/app.zip
        unzip -o artifacts/app.zip -d deploy/
        scp -r deploy/* ec2-user@${params.TARGET_SLOT}-instance:/srv/app/
        """
      }
    }

    stage('Switch Traffic') {
      when {
        expression { return params.ROLLBACK_TYPE == 'traffic-switch' }
      }
      steps {
        sh """
        ./scripts/switch_traffic.sh --to ${params.TARGET_SLOT}
        """
      }
    }

    stage('Update TF State') {
      steps {
        sh """
        if [ "${params.TARGET_SLOT}" = "green" ]; then
          aws s3 cp s3://my-tf-backend/green.tfstate s3://my-tf-backend/blue.tfstate
        else
          aws s3 cp s3://my-tf-backend/blue.tfstate s3://my-tf-backend/green.tfstate
        fi
        """
      }
    }

    stage('Clean Up Previous Slot') {
      steps {
        sh """
        if [ "${params.TARGET_SLOT}" = "green" ]; then
          terraform -chdir=terraform/blue destroy -auto-approve || true
          aws s3 rm s3://my-tf-backend/blue.tfstate || true
        else
          terraform -chdir=terraform/green destroy -auto-approve || true
          aws s3 rm s3://my-tf-backend/green.tfstate || true
        fi
        """
      }
    }
  }
}
</code></pre>

#### 보안 및 인증 정보

| 항목                                | 인증 방식                        | 설명                                                  |
|-------------------------------------|----------------------------------|-------------------------------------------------------|
| GitHub Actions → Jenkins 호출       | Jenkins API Token                | GitHub Secrets에 저장된 사용자 인증을 통한 API 호출     |
| Jenkins 서버 → AWS                  | IAM Role (EC2 Instance Profile)  | Terraform, S3, EC2, Route53 권한                        |
| Jenkins → EC2 (아티팩트 배포)       | SSH Key 인증                     | Jenkins → 대상 슬롯 인스턴스 배포 시 사용               |
| Jenkins → S3 (아티팩트, tfstate)    | IAM Role 또는 Access Key         | 아티팩트 다운로드 및 상태 파일 복사/삭제 처리에 사용     |

---

### 3. E2E Test for FE-BE Integration

#### 워크플로 이름 및 위치
- 이름: `fe-be-e2e-test`
- 위치: `./github/workflows/fe-be-e2e-test.yml`

</br>

#### 트리거 조건
- `fe`, `be` 레포지토리에 변경이 감지되었을 때 실행
```yaml
on:
  push:
    paths:
      - 'frontend/**'
      - 'backend/**'
```

</br>

#### 입력값 및 변수 정의

| 변수 이름        | 설명                                                               | 정의 방식                     |
|------------------|--------------------------------------------------------------------|------------------------------|
| `BE_PORT`        | BE 테스트 서버 포트                                                | GitHub Actions 내에서 지정   |
| `PROFILE`        | Spring Boot profile (`test`) 지정                                  | GitHub Actions에서 고정 입력 |
| `AI_MOCK_MODE`   | AI API 호출 방식 선택 (mock 또는 prod 호출)                         | GitHub Actions 환경변수      |
| `CYPRESS_BASE_URL` | Cypress에서 테스트할 FE 서비스 주소 (`http://localhost:3000`)   | GitHub Actions에서 전달      |

</br>

#### 주요 단계 정의

| 단계                     | 설명                                                       | 기술 스택                             |
|--------------------------|------------------------------------------------------------|----------------------------------------|
| Checkout frontend/backend | FE와 BE 레포를 동시에 불러옴                                | GitHub Actions                          |
| Build frontend            | FE 번들 빌드 (`npm run build`)                            | Node.js, npm                            |
| Start backend             | Spring Boot test profile로 BE 실행                         | Java 17, Gradle, test profile + mock    |
| Run Cypress               | Cypress로 브라우저 기반 시나리오 테스트 수행              | Cypress                                 |

</br>

#### 상태 관리 및 배포 대상

- 이 테스트는 **운영 배포가 아닌**, GitHub Actions에서 **FE ↔ BE 통합 시나리오 검증을 위한 일시적 환경**을 구성함.
- BE는 `test` profile로 실행되며, 내부 AI 호출은 아래 기준에 따라 작동:
  - `AI_MOCK_MODE=mock` → 내부 더미 응답 사용
  - `AI_MOCK_MODE=prod` → 실제 운영 AI 서버와 통신
- BE 포트는 `8080`으로 고정하고, Cypress는 `CYPRESS_BASE_URL=http://localhost:3000` 을 통해 FE와 연결

</br>

#### 주요 단계 적용 방식

##### 1. Checkout frontend/backend
```yaml
- name: Checkout frontend
  uses: actions/checkout@v4
  with:
    path: frontend

- name: Checkout backend
  uses: actions/checkout@v4
  with:
    repository: myorg/backend-repo
    path: backend
```

##### 2. Build frontend
```yaml
- name: Build FE
  run: |
    cd frontend
    npm ci
    npm run build
```

##### 3. Start backend (test profile)
```yaml
- name: Start BE with test profile
  run: |
    cd backend
    ./gradlew build
    nohup java -jar build/libs/app.jar \
      --spring.profiles.active=test \
      --ai.mock.mode=${{ env.AI_MOCK_MODE }} \
      --server.port=8080 &
```

##### 4. Run Cypress
```yaml
- name: Run Cypress tests
  run: |
    cd frontend
    npx cypress run --config baseUrl=http://localhost:3000
```

</br>

#### 실패 처리 전략

- Cypress 테스트 실패 시 워크플로는 실패로 처리됨
- 테스트 결과는 GitHub Actions Summary에 자동 기록됨
- 특정 에러 패턴 (`connect ECONNREFUSED`, `timeout`, `unexpected response`) 에 대해 슬랙 알림 연동 가능
- 불안정한 테스트의 경우 `retries` 옵션을 활용

</br>

#### 보안 및 인증 정보

| 항목                             | 인증 방식                      | 설명 |
|----------------------------------|-------------------------------|------|
| GitHub Actions → BE 실행 시 환경 제어 | 환경변수/Secrets 사용 | `AI_MOCK_MODE` 및 `PROFILE` 값 지정 |
| BE 내부 AI 연동 (prod)         | API Key 또는 인증 토큰 사용 | GitHub Secrets로 저장하여 `--ai.token=$TOKEN` 전달 |
| Cypress → 로컬 FE 연결        | `localhost:3000` 기준        | 포트 충돌 방지를 위한 고정 값 사용 |

### 4. AI API Test (on AI repo update)

#### 워크플로 이름 및 위치
- 이름: `ai-api-test`
- 위치: `./github/workflows/ai-api-test.yml`

</br>

#### 트리거 조건
- AI 레포 내 주요 소스 코드 변경 시 자동 실행
```yaml
on:
  push:
    paths:
      - 'app/**'
      - 'models/**'
      - 'routes/**'
      - 'tests/**'
```

</br>

#### 입력값 및 변수 정의

| 변수 이름       | 설명                                      | 정의 방식             |
|------------------|-------------------------------------------|------------------------|
| `PROFILE`        | FastAPI 실행 시 환경 (`test`, `prod`)       | GitHub Actions에서 고정 |
| `MODEL_PATH`     | 모델 로딩 경로 지정 (더미/실제 선택 가능)   | GitHub Actions에서 설정 |
| `PORT`           | API 서버 실행 포트 (`8000` 등)             | 고정 값 or env 사용     |

</br>

#### 주요 단계 정의

| 단계                    | 설명                                             | 기술 스택               |
|-------------------------|--------------------------------------------------|--------------------------|
| Checkout AI repo        | 코드 체크아웃                                     | GitHub Actions           |
| Install dependencies    | 테스트 및 실행에 필요한 라이브러리 설치          | pip, requirements.txt    |
| Start AI server         | 테스트용 서버 실행 (`--env=test`)                | FastAPI, uvicorn         |
| Run API Tests           | API 응답 구조, 상태 코드, 예외 흐름 테스트       | `pytest`, `httpx`        |

</br>

#### 상태 관리 및 배포 대상

- 이 워크플로는 **AI 서버의 안정성 검증 전용**이다.
- 실제 배포는 포함되지 않으며, 모델 로딩 경로는 테스트 전용으로 설정 가능
- 서버는 백그라운드로 실행되며, 테스트 완료 후 자동 종료됨

</br>

#### 주요 단계 적용 방식

##### 1. Checkout
```yaml
- name: Checkout AI repo
  uses: actions/checkout@v4
```

##### 2. Install Dependencies
```yaml
- name: Install dependencies
  run: |
    python -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
```

##### 3. Start AI API (test mode)
```yaml
- name: Run AI server (test mode)
  run: |
    uvicorn app.main:app --host 0.0.0.0 --port 8000 &
    sleep 5
```

##### 4. Run API Tests
```yaml
- name: Run API tests
  run: |
    pytest tests/api
```

</br>

#### 실패 처리 전략

- API 테스트 실패 시 워크플로 중단 및 실패 알림 전송
- FastAPI 서버의 오류 로그를 Actions Summary에 첨부
- 일정 범위 내 테스트 실패 시 `continue-on-error` 옵션을 줄 수도 있음 (선택)

</br>

#### 보안 및 인증 정보

| 항목                          | 인증 방식              | 설명                                  |
|-------------------------------|-------------------------|-----------------------------------------|
| 외부 모델 접근 (옵션)         | GitHub Secrets 사용     | HuggingFace, S3 등 토큰 저장 가능       |
| 내부 API KEY                 | 환경변수 또는 `.env`   | 테스트용 인증 Key 필요 시 사용         |
| 테스트 서버 접근             | localhost               | 외부 노출 없음 (8000 포트 내부 실행)   |

## 모니터링 설계

### 모니터링 다이어그램

![모니터링 다이어그램](https://github.com/user-attachments/assets/50e3aa1e-5330-4bc5-9b73-a19530d87aef)

현재 모니터링 시스템은 Scouter를 통해 BE 성능 지표, CloudWatch를 통해 로그 기반 알람을 수집합니다.
Grafana 대시보드를 통해 실시간 시각화를 제공하고 있으며, CloudWatch Alarm은 이상 징후 감지 시
Lambda를 통해 GitHub Actions를 트리거하여 Jenkins 롤백 파이프라인을 호출합니다.

### 메트릭 수집 정의

| 범주                      | 주요 항목                                | 도구                          |
|--------------------------|------------------------------------------|------------------------------|
| Application | API 응답시간, TPS, 에러율 | Scouter |
| System | CPU 사용률, Memory 사용량, GC | Scouter |
| AI 응답 시간 | 모델 응답 지연, 실패 여부 | CloudWatch Logs |
| 배포 상태 로그 | 배포/전환 이벤트 로그 | CloudWatch Logs |


### 로그 수집 정의

| 범주                      | 수집 대상                                | 예시 필터 키워드               |
|--------------------------|------------------------------------------|------------------------------|
| BE 에러 로그 | stdout/ log 파일 | `Exception`, `500`, `timeout` |
| AI 에러 로그 | ingerence log | `model latency`, `load_fail` |
| 배포 로그 | Jenkins 실행 결과 | `apply failed`, `switch traffic` |

### 알람 구성(CloudWatch Alarm 기준)

| 이름                      | 조건                                | 목적               |
|--------------------------|------------------------------------------|------------------------------|
| API 5xx Spike | 5xx 비율 > 5%(5분 평균) | 배포 후 에러 여부 탐지 |
| AI 응답 지연 | 평균 응답 시간 > x분(AI 팀과 협의 후 자세한 수치 결정)| 모델 응답 장애 감지 |
| 시스템 과부화 | CPU > 80%(3분 연속)| 리소스 과부화 탐지 |

### 롤백 트리거

- Auto Roll-back: CloudWatch Alarm → Lambda → GitHub Actions Dispatch
- Manual Roll-back: GitHub Actions → Jenkins curl 호출로 롤백 수행

---

### 대시보드 구성(Grafana)

우리 팀은 애플리케이션 성능, 시스템 리소스, 배포 이벤트 상태를 통합적으로 모니터링하기 위해 Grafana를 사용합니다.  
대시보드는 Scouter와 AWS CloudWatch를 Datasource로 연결해 구성하며, 다음과 같은 영역별 시각화와 활용 흐름을 따릅니다.

운영자와 개발자는 배포 이후 30분간 주요 지표 변화(에러율, 응답시간 등)를 집중 관찰하며,  
이상 상황 발생 시 알람과 함께 해당 시점의 대시보드 상태를 공유합니다.

#### 🔹 1. 대시보드 영역 구성

| 대시보드 구분           | 포함 항목                                                  | 목적 |
|-------------------------|-------------------------------------------------------------|------|
| Application 성능        | - URI별 평균 응답시간<br>- TPS<br>- 오류율 (4xx, 5xx)      | API 병목 / 오류 감지 |
| System 리소스           | - CPU 사용률<br>- Memory 사용량<br>- GC 시간               | 리소스 과부하 탐지 |
| AI 응답 상태 (간단형)   | - 평균 응답 시간<br>- timeout 로그 수 발생                 | AI 인프라 이상 조짐 탐지 |
| 배포 이벤트 뷰어        | - slot 전환 이력<br>- Jenkins 실행 로그 요약              | 배포/롤백 상태 관찰 |

#### 🔹 2. Datasource 연결 방식

| 대상             | 연결 방식                           | 비고 |
|------------------|--------------------------------------|------|
| **Scouter Collector** | Scouter InfluxDB Exporter 또는 REST API Plugin 사용 | JVM 메트릭 수집 |
| **CloudWatch**       | Grafana CloudWatch Datasource (IAM Role 인증) | Logs & Alarm 지표 조회 |

> Datasource는 모니터링 전용 EC2 인스턴스(Grafana 서버)에 구성되어 있음

#### 🔹 3. 시각화 구성 방식

- **시간 범위 선택**: 기본 1시간, 6시간, 1일 기준 필터 탑재
- **슬롯 전환 이벤트 연동**: slot 변경 시점에 vertical marker 표시 (`event_annotation`)
- **에러 spike 시 강조**: 5xx 급증 구간은 붉은 영역 음영 처리
- **로그 연동**: 특정 구간 클릭 시 CloudWatch 로그로 딥링크 이동 가능 (설정 중)


