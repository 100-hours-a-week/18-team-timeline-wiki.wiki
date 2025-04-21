# Big Bang 방식 수작업 배포 설계

이 문서는 초기 MVP 단계의 서비스에 적용된 **Big Bang 방식의 수작업 배포 전략**을 정리한 것입니다.  
프론트엔드, 백엔드, AI 모듈을 포함한 전체 시스템의 배포 절차를 다루며, 향후 자동화 전환을 고려한 한계 분석도 포함되어 있습니다.

---
## 1. 필요성 (WHY)
서비스 개발 초기 단계에서는 빠르게 프로토타입을 배포하고 사용자 피드백을 수집하는 것이 가장 중요합니다. 특히 MVP(Minimum Viable Product) 단계에서는 빈번한 기능 변경과 구조 수정이 발생하기 때문에, 자동화된 CI/CD 파이프라인을 구축하기보다 단순하고 직관적인 배포 방식이 오히려 더 적합할 수 있습니다. 이때 적용되는 방식이 바로 Big Bang 방식의 수작업 배포 전략입니다.

Big Bang 배포는 전체 시스템을 한 번에 배포하여 변경사항을 통합적으로 반영하는 방식으로, 단일 EC2 인스턴스를 사용하는 구조와 결합할 경우 배포 환경을 간소화할 수 있는 장점이 있습니다. 개발된 프론트엔드(React)와 백엔드(Spring Boot), 데이터베이스(MySQL)를 통합하여 수작업으로 배포함으로써, 별도의 복잡한 도구나 자동화 없이도 전체 서비스를 신속하게 구축하고 점검할 수 있습니다.

또한, 수작업 배포는 각 단계의 흐름을 명확하게 이해할 수 있어 배포 프로세스에 대한 학습 효과도 큽니다. 개발자는 GitHub에서 코드를 빌드한 뒤, scp와 ssh 명령어를 통해 직접 EC2에 업로드하고 실행하는 과정을 거치며 클라우드 환경에 대한 이해를 심화할 수 있습니다. 이는 향후 CI/CD로 전환할 때에도 기반이 되는 실무 역량을 확보하는 데 도움이 됩니다.

결론적으로, 클라우드 기반의 Big Bang 수작업 배포는 초기 단계에서 속도, 단순성, 학습 효과라는 세 가지 측면에서 강력한 전략이 될 수 있으며, 향후 자동화 전환을 위한 기초를 다지는 과정으로 매우 유의미한 선택입니다.
---
## 2. 현행 배포 방식 분석
### 배포 절차 설명서

#### Frontend (React)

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


