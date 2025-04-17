# CD 파이프라인 구축 설계

## 목차

<br />

## CD 파이프라인 다이어그램

![CD 파이프라인 다이어그램](https://github.com/user-attachments/assets/fe8087b6-2a09-4480-919f-6d8125e0efdb)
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
| `VERSION`      | 배포 아티팩트 버전 (날짜 기반, 예: 20240417-1530)     | 워크플로 시작 시 `date` 명령어로 생성 후 `$GITHUB_ENV`에 저장 |
| `ENV`          | 배포 대상 환경 (blue/green 중 green 고정)             | `env:` 블록에서 고정값으로 지정 |
| `TF_STATE_FILE`| Terraform 상태 저장 경로 (예: `green.tfstate`)         | `terraform` 실행 시 인자로 전달 |

</br>

#### 주요 단계 정의

| 단계                      | 설명                                                 | 기술 스택                                                                 |
|-------------------------|----------------------------------------------------|--------------------------------------------------------------------------|
| Deploy AWS resource | Green Resource를 Terraform을 통해 생성             | `Terraform`, `GitHub Actions`                                            |
| Download Artifact   | 버전된 artifact 다운로드                              | `actions/download-artifact`                               |
| Switching traffic   | 트래픽을 기존 blue → green으로 전환                   | `Route 53`, `custom script`                                       |
| Delete Blue resource| 6시간 후 이전 blue 환경 제거 (예약)                   | `Lambda scheduler`                |

</br>

#### 상태 관리 및 배포 대상

- 본 워크플로는 Blue-Green 구조를 기반으로 `green.tfstate`, `blue.tfstate` 두 개의 상태 파일을 운영하며, 각 슬롯의 리소스를 독립적으로 관리한다.
- 트래픽 전환이 완료되면 기존 green 상태를 blue로 복사하여 롤백 대응을 준비한다.


#### 주요 단계 적용 방식

#### 보안 및 인증 정보

### 2. Roll-back

### 3. Deploy to stage


