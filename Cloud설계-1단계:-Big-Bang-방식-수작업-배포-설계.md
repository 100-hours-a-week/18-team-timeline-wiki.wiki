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
| 설치 위치 | React(FE), Spring Boot(BE), MySQL(DB), Redis 전부 동일 인스턴스 |
| 배포 방식 | GitHub → EC2 직접 clone → 수동 빌드 & 실행 (로컬 빌드 아님) |
| 자동화 수준 | CI/CD 미도입 상태, 모든 단계 수동 진행 |

---
## 2. 배포 프로세스 설계
### 배포 시점
- 기준: 기능 단위 개발 완료 또는 버그 수정 반영 직후
- 빈도: MVP 단계에서는 보통 주 1회 이하, 혹은 수시
- 시간대: 카테부 입실 시간 후 오전 8분 50분(핫토픽 생성 시간 확도)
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
6. GCP AI 모듈 실행 (FastAPI)
7. MySQL DB 상태 점검 
8. 전체 서비스 상태 확인
- 프론트엔드 포트 (ex. 3000), 백엔드 API 포트 (ex. 8080), AI 포트 확인
- /health, /status, /ping 등의 엔드포인트 응답 확인

---
## 3. 구성도 및 명세 작성
| 항목 | 내용 |
|------|------|
| 프론트엔드 | Nginx, React |
| 백엔드 | Spring Boot |
| 데이터베이스 | MySQL, Redis |
| AI | GCP, fastAPI |
| Cloud | AWS EC2 |


### 수작업 배포 아키텍처 다이어그램
![image](https://github.com/user-attachments/assets/13dd9e5b-9083-411d-8f5c-93b51bc56e12)

#### AWS 예상 비용
##### 예상비용: 16.96달러(30일기준), 2만4천원 
- EC2: 14.24 | t3.medium , 하루 9시간
- CloudWatch: 1.72  | (수집된 데이터 (1 GB), Infrequent Access 로그: 수집된 데이터 (0 GB), CloudWatch Logs로 전송된 표준 로그 (0 GB), CloudWatch Logs로 전송된 Infrequent Access 로그 (1 GB), S3에 전송된 로그: 수집된 데이터 (1 GB),)
- S3 : 0.1 | (S3 Standard 스토리지 (4 GB 기준 월) DT 인바운드: Internet (0 월별 TB), DT 아웃바운드: Not selected (0 월별 TB))
- Route53: 0.9 | 호스팅 영역 (1), 호스팅 영역의 추가 레코드 ()
- Vpc: 0


#### GCP 예상 비용

| 조합 | 시간당 금액 | 하루 8시간 금액 | 한 달(30일) 금액 |
|:---|:---|:---|:---|
| n1-standard-2 + T4 | $0.096 + $0.35 = **$0.446** | 0.446 × 8 = **$3.568** | 3.568 × 30 = **$107.04** |
| n1-standard-2 + L4 | $0.096 + $0.514 = **$0.61** | 0.61 × 8 = **$4.88** | 4.88 × 30 = **$146.4** |

현재 선정된 모델이 충분히 돌아가는 스펙이며 L4의 경우, 더 성능이 좋은 모델이 가동 가능하다. 
두 조합 모두 기본 지원 금액 300$ 내에서 2달 사용이 가능할 것으로 판단된다.


### 도입 배경

| 항목 | 설명 |
|------|------|
| 서비스 상황 | - 초기 MVP 단계로 기능이 단순함<br>- 빠른 피드백 확보와 기능 검증 목적 |
| 인프라 구조 | 하나의 EC2 인스턴스에 FE(React), BE(Spring Boot), DB(MySQL), Redis 구성 |
| 기술 스택 | AWS EC2, GitHub 사용 (CI 미도입) |
| 배포 자동화 수준 | EC2에서 Git clone |

✅ **결론**:  
현재는 Big Bang 방식이 단순하고 신속하게 적용 가능하여 적합함.  
하지만 향후 기능 확장 시 자동화된 **CI/CD 파이프라인** 전환이 필요함.

---

### 배포 절차 설명서

#### Frontend (React)
| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Node.js, npm, nginx |
| 배포 위치 | `/home/18_tamnara/frontend/` |
| 예상 소요 시간 | 약 2~3분 |

- Node.js 설치 확인 (node -v, npm -v)
```bash
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs
```

- EC2에서 React 프로젝트 clone & build
```bash
# 1. EC2 접속
ssh -i <your-key.pem> ec2-user@<your-ec2-ip>

# 2. frontend 폴더 생성 및 이동
mkdir -p ~/frontend
cd ~/frontend

# 3. GitHub에서 프로젝트 clone
git clone https://github.com/<your-username>/<your-frontend-repo>.git .

# 4. Node 패키지 설치
npm install

# 5. React 빌드
npm run build

# 6. Nginx 설정 (build 디렉토리를 루트로 서비스)
# /etc/nginx/nginx.conf 수정
sudo vim /etc/nginx/nginx.conf
# 예시
# server {
#     listen 80;
#     server_name _;
#     location / {
#         root /home/ec2-user/frontend/build;
#         index index.html;
#         try_files $uri /index.html;
#     }
# }

# 7. Nginx 재시작
sudo nginx -t
sudo systemctl reload nginx
```


#### Backend (Spring)

| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Java 21, Gradle |
| 배포 위치 | `/home/18_tamnara/backend/` |
| 예상 소요 시간 | 약 3~5분 |

- Java 설치 확인 (java -version)
- EC2에서 Spring Boot 프로젝트 clone & build

```bash
# 1. EC2 접속
ssh -i <your-key.pem> ec2-user@<your-ec2-ip>

# 2. Java 21 및 Git 설치
sudo apt update
sudo apt install openjdk-21-jdk git -y
java -version

# 3. GitHub에서 프로젝트 clone
git clone --branch develop https://github.com/ 18-team-timeline-be.git

# 4. 프로젝트 빌드
./gradlew clean build

# 5. 새로운 JAR 파일 교체
cd build/libs
java -jar backend-0.0.1-SNAPSHOT.jar
or 백그라운드 실행
nohup java -jar backend-0.0.1-SNAPSHOT.jar > app.log 2>&1 &

# 6. 서버 상태 확인
ps -ef | grep java
ss -tuln | grep 8080
curl localhost:8080
```
#### DB(MySQL - EC2)

```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl start mysql
sudo systemctl enable mysql

외부접속 허용
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf

bind-address = 0.0.0.0로 수정 후 저장

sudo systemctl restart mysql

MySQL 접속 및 DB, 계정 생성
sudo mysql -u root
CREATE DATABASE tamnara CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'spring'@'%' IDENTIFIED BY 'spring123!';
GRANT ALL PRIVILEGES ON tamnara.* TO 'spring'@'%';
FLUSH PRIVILEGES;


 MySQL 방화벽 열기
보안 그룹 인바운드: 포트 3306 허용 (소스: 10.0.0.8 또는 0.0.0.0/0)
```


#### AI (FastAPI)

| 항목 | 내용 |
|------|------|
| 담당자 | cinnamon, ian.ryu, eric.hwang |
| 사용 도구 | Git, Python 3.11, pip, virtualenv, systemd |
| 배포 위치 | `/home/18_tamnara/ai/` |
| 예상 소요 시간 | 약 3~4분 |

- Python 설치 확인 (python3 --version)
- GCP VM에서 FastAPI 프로젝트 clone & build

```bash
ssh -i <your-key.pem> <username>@<public-ip>

# 패키지 업데이트
sudo apt update -y
sudo apt upgrade -y

# git 설치
sudo apt install git -y

# python3, pip 설치
sudo apt install python3 python3-pip -y

# venv 설치
sudo apt install python3-venv -y

```

- FastAPI 서버 코드 가져오기 및 준비

```bash
# 홈 디렉토리 이동
cd ~

# ai 디렉토리 만들기
mkdir ai
cd ai

# GitHub에서 코드 clone
git clone https://github.com/<your-username>/<your-ai-repo>.git .

# 가상환경 생성
python3 -m venv venv

# 가상환경 진입
source venv/bin/activate

# 라이브러리 설치
pip install --upgrade pip
pip install -r requirements.txt

```
- 시스템 서비스 등록 (systemd)
서버 재부팅 후에도 자동으로 FastAPI가 돌아가도록 한다.

```bash
sudo vim /etc/systemd/system/ai.service
```

- ai.service 내용 예시
```bash
[Unit]
Description=FastAPI AI Server
After=network.target

[Service]
User=<your-username>
WorkingDirectory=/home/<your-username>/ai
Environment="PATH=/home/<your-username>/ai/venv/bin"
ExecStart=/home/<your-username>/ai/venv/bin/uvicorn app:app --host 0.0.0.0 --port 8000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target

# systemd 명령어
# systemd 데몬 리로드
sudo systemctl daemon-reload

# 서비스 활성화
sudo systemctl enable ai.service

# 서비스 시작
sudo systemctl start ai.service

# 서비스 상태 확인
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

