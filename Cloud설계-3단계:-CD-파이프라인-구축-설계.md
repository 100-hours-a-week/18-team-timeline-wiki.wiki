# CD 파이프라인 구축 설계

## 목차

<br />

## CD 파이프라인 다이어그램

![CD 파이프라인 다이어그램-jenkins](https://github.com/user-attachments/assets/0e02402f-5140-4d84-8605-ec70f49f6068)

### 설계 방향 및 이유

#### 1. CD 파이프라인에서 Jenkins 선택 이유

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

- Jenkins Job은 green.tfstate, blue.tfstate 두 개의 상태 파일을 각각의 슬롯에 대응시켜 사용
- 트래픽 전환이 완료되면 Jenkins가 자동으로 green.tfstate를 blue.tfstate로 복사하여 롤백 대비
- 상태 파일은 S3 backend를 사용하며 Jenkins 내에서 pull/push 방식으로 관리


#### 주요 단계 적용 방식

</br>

#### 보안 및 인증 정보

</br>

### 2. Roll-back

### 3. Deploy to stage


