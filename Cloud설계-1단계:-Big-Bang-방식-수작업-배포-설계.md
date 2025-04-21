# Big Bang 방식 수작업 배포 설계

이 문서는 초기 MVP 단계의 서비스에 적용된 **Big Bang 방식의 수작업 배포 전략**을 정리한 것입니다.  
프론트엔드, 백엔드, AI 모듈을 포함한 전체 시스템의 배포 절차를 다루며, 향후 자동화 전환을 고려한 한계 분석도 포함되어 있습니다.

---
## 1. 현행 배포 방식 분석
### 필요성 (WHY)
서비스 개발 초기 단계에서는 빠르게 프로토타입을 배포하고 사용자 피드백을 수집하는 것이 가장 중요합니다. 특히 MVP(Minimum Viable Product) 단계에서는 빈번한 기능 변경과 구조 수정이 발생하기 때문에, 자동화된 CI/CD 파이프라인을 구축하기보다 단순하고 직관적인 배포 방식이 오히려 더 적합할 수 있습니다. 이때 적용되는 방식이 바로 Big Bang 방식의 수작업 배포 전략입니다.

Big Bang 배포는 전체 시스템을 한 번에 배포하여 변경사항을 통합적으로 반영하는 방식으로, 단일 EC2 인스턴스를 사용하는 구조와 결합할 경우 배포 환경을 간소화할 수 있는 장점이 있습니다. 개발된 프론트엔드(React)와 백엔드(Spring Boot), 데이터베이스(MySQL)를 통합하여 수작업으로 배포함으로써, 별도의 복잡한 도구나 자동화 없이도 전체 서비스를 신속하게 구축하고 점검할 수 있습니다.

또한, 수작업 배포는 각 단계의 흐름을 명확하게 이해할 수 있어 배포 프로세스에 대한 학습 효과도 큽니다. 개발자는 GitHub에서 코드를 빌드한 뒤, scp와 ssh 명령어를 통해 직접 EC2에 업로드하고 실행하는 과정을 거치며 클라우드 환경에 대한 이해를 심화할 수 있습니다. 이는 향후 CI/CD로 전환할 때에도 기반이 되는 실무 역량을 확보하는 데 도움이 됩니다.

결론적으로, 클라우드 기반의 Big Bang 수작업 배포는 초기 단계에서 속도, 단순성, 학습 효과라는 세 가지 측면에서 강력한 전략이 될 수 있으며, 향후 자동화 전환을 위한 기초를 다지는 과정으로 매우 유의미한 선택입니다.

### 분석 표
| 항목 | 내용 |
|------|------|
| 인프라 구성 | AWS EC2 인스턴스 1개 |
| 설치 위치 | React(FE), Spring Boot(BE), MySQL(DB) 전부 동일 인스턴스 |
| 배포 방식 | GitHub → EC2 직접 clone → 수동 빌드 & 실행 (로컬 빌드 아님) |
| 자동화 수준 | CI/CD 미도입 상태, 모든 단계 수동 진행 |

---
## 2. 배포 프로세스 설계
### 배포 시점
- 기준: 기능 단위 개발 완료 또는 버그 수정 반영 직후
- 빈도: MVP 단계에서는 보통 주 1회 이하, 혹은 수시
- 시간대: 카테부 입실 시간 후 오전 10시
- 담당자 : 클라우드 팀

### 배포 절차 시나리오
1. 배포 준비
- 목표: GitHub 저장소의 최신 버전 기준으로 전체 시스템을 배포
- 사전 조건:
  - GitHub에 변경사항이 merge되어 있어야 함
  - EC2 인스턴스에 SSH 접근 가능해야 함
  - 필요 시 이전 버전 백업 디렉토리 확보
2. 기존 서비스 백업 및 정리
- 예기치 않은 실패에 대비하여 기존 실행 중인 파일 및 디렉토리를 백업
3. GitHub 저장소에서 코드 clone
4. 프론트엔드(React) 빌드
5. 백엔드(Spring Boot) 빌드 및 실행
6. AI 모듈 실행 (예: Flask 또는 FastAPI)
7. MySQL DB 상태 점검 (필요 시 초기화)
8. 전체 서비스 상태 확인
- 프론트엔드 포트 (ex. 3000), 백엔드 API 포트 (ex. 8080), AI 포트 확인
- /health, /status, /ping 등의 엔드포인트 응답 확인

---
## 3. 구성도 및 명세 작성
| 항목 | 내용 |
|------|------|
| 프론트엔드 | React |
| 백엔드 | Spring Boot |
| 데이터베이스 | MySQL |
| AI | fastAPI or Flask |
| Cloud | AWS EC2 |

### 수작업 배포 아키텍처 다이어그램
![image](https://github.com/100-hours-a-week/18-team-timeline-wiki/blob/main/Bigbang_cloud_architecture.png)

### 도입 배경

| 항목 | 설명 |
|------|------|
| 서비스 상황 | - 초기 MVP 단계로 기능이 단순함<br>- 빠른 피드백 확보와 기능 검증 목적 |
| 인프라 구조 | 하나의 EC2 인스턴스에 FE(React), BE(Spring Boot), DB(MySQL) 구성 |
| 기술 스택 | AWS EC2, GitHub 사용 (CI 미도입) |
| 배포 자동화 수준 | 대부분 수작업(SCP, SSH 방식) |

✅ **결론**:  
현재는 Big Bang 방식이 단순하고 신속하게 적용 가능하여 적합함.  
하지만 향후 기능 확장 시 자동화된 **CI/CD 파이프라인** 전환이 필요함.

---

### 배포 절차 설명서

#### Frontend (React
| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Node.js, npm, nginx |
| 배포 위치 | `/home/18_tamnara/frontend/` |
| 예상 소요 시간 | 약 2~3분 |

```bash
ssh -i <key.pem> ec2-user@<EC2-IP>
cd ~/frontend
git pull origin main
npm install
npm run build
sudo nginx -t
sudo systemctl reload nginx
```

#### Backend (Spring)

| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Java 17, Gradle, systemd |
| 배포 위치 | `/home/18_tamnara/backend/` |
| 예상 소요 시간 | 약 3~5분 |

```bash
ssh -i <key.pem> ec2-user@<EC2-IP>
cd ~/backend
git pull origin main
./gradlew clean build
sudo systemctl stop backend.service
cp build/libs/*.jar app.jar
sudo systemctl start backend.service
sudo systemctl status backend.service
```

#### AI (Flask)

| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Python 3.11, pip, virtualenv, systemd |
| 배포 위치 | `/home/18_tamnara/ai/` |
| 예상 소요 시간 | 약 3~4분 |

```bash
ssh -i <key.pem> ec2-user@<EC2-IP>
cd ~/ai
git pull origin main
source venv/bin/activate
pip install -r requirements.txt
sudo systemctl restart ai.service
sudo systemctl status ai.service

```

--- 
### 한계 분석 및 대응 전략

#### 한계점 (향후 확장성을 고려한 위험 요소)

| 문제점 | 상세 설명 | 정량적 영향 |
|--------|-------------|---------------|
| **서비스 중단 위험** | 전체 애플리케이션 재시작 → 사용자는 일시적 장애를 경험 | 배포 시 약 **4~5분간 서비스 불가** |
| **버전 롤백 어려움** | 이전 상태 저장 미흡, 긴급 대응 시 수동 조치 필요 | 평균 **20분 이상 복구 지연** |
| **테스트 미비** | 사전 단계적 배포 없이 전체 사용자 대상 적용 → 장애 확산 가능 | 에러 발생 시 **전체 사용자 노출** |
| **운영 병목** | 배포 담당자 1인에 의존 → 부재 시 일정 지연 가능성 | 배포 가능 시간: **주간 업무 시간 내 제한** |

---

#### 향후 확장에 따른 대응 전략: CI/CD 전환 필요성

현재는 하나의 EC2 인스턴스에 프론트엔드, 백엔드, 데이터베이스를 통합 구성하여 수작업 배포로 충분히 관리 가능합니다.  
하지만 **기능이 확장되고**, **트래픽이 증가하며**, **팀 규모가 커지는 상황**에서는 다음과 같은 문제들이 발생할 수 있습니다.

#### 기능 확장 및 트래픽 증가 시 발생할 수 있는 문제점

| 변화 요소 | 발생 가능 문제점 |
|------------|--------------------|
| **프론트/백엔드 기능 다중화** | 모듈 단위 배포 불가 → 전체 서비스 재배포 필요 |
| **사용자 수 증가** | 다운타임 발생 시 사용자 신뢰도 저하 |
| **개발 주기 가속화** | 배포 반복 증가 → 수작업 실수 가능성 증가 |
| **협업 인력 증가** | 배포 환경이 일관되지 않아 충돌 발생 가능성 |

---

#### 자동화된 CI/CD 파이프라인 도입 시 기대 효과

| 항목 | 효과 |
|------|------|
| **무중단 배포** | Blue-Green 또는 Canary 방식 적용 시 실시간 트래픽 전환 가능 |
| **버전 관리 및 롤백 용이** | GitHub Actions, AWS CodeDeploy 기반 자동화 → 신속 복구 |
| **배포 일관성 확보** | IaC (Terraform), Docker 등을 통해 환경 차이 최소화 |
| **배포 속도 향상** | PR 또는 커밋 기반 자동 빌드/배포 → 배포 주기 단축 |
| **품질 확보** | 테스트 자동화 + 정적 분석(SonarQube 등)으로 코드 품질 유지 |

---

✅ **결론**:  
현재는 단순성과 속도가 핵심인 MVP 단계이므로 수작업 배포가 효과적이지만,  
서비스가 성장함에 따라 CI/CD 자동화를 통한 **확장성, 안정성, 운영 효율성 확보**가 필수적입니다.

