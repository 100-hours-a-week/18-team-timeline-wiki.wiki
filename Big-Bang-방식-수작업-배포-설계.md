# 🚀 Big Bang 방식 수작업 배포 설계

이 문서는 초기 MVP 단계의 서비스에 적용된 **Big Bang 방식의 수작업 배포 전략**을 정리한 것입니다.  
프론트엔드, 백엔드, AI 모듈을 포함한 전체 시스템의 배포 절차를 다루며, 향후 자동화 전환을 고려한 한계 분석도 포함되어 있습니다.

---

## 🔹 도입 배경

| 항목 | 설명 |
|------|------|
| 서비스 상황 | - 초기 MVP 단계로 기능이 단순함<br>- 빠른 피드백 확보와 기능 검증 목적 |
| 인프라 구조 | 하나의 EC2 인스턴스에 FE(React), BE(Spring Boot), DB(MySQL) 구성 |
| 기술 스택 | AWS EC2, GitHub Actions 일부 사용 (CI 미도입) |
| 배포 자동화 수준 | 대부분 수작업(SCP, SSH 방식) |

✅ **결론**:  
현재는 Big Bang 방식이 단순하고 신속하게 적용 가능하여 적합함.  
하지만 향후 기능 확장 시 자동화된 **CI/CD 파이프라인** 전환이 필요함.

---

## 🧱 배포 절차 설명서

### 📘 Frontend (React)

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

### 📘 Backend (Spring)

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

### 📘 AI (Flask)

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