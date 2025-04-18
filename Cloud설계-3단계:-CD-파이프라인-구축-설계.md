# CD 파이프라인 구축 설계

## 목차

<br />

## CD 도입 배경 및 효과

<br/>

## CD 파이프라인 다이어그램

![CD 파이프라인 다이어그램-jenkins](https://github.com/user-attachments/assets/0e02402f-5140-4d84-8605-ec70f49f6068)

### 설계 방향 및 이유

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

### 2. Roll-back

### 3. Deploy to stage


