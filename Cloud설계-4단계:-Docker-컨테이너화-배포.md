![image](https://github.com/user-attachments/assets/54924f86-e8c6-47fc-bce5-3ef4c9cc04c8)


# Docker 컨테이너화 기반 클라우드 배포 설계 보고서

## 1. Docker 도입 전략 설명서

### 1.1 Docker 도입 필요성

- **환경 불일치 문제 해결**  
  Docker로 OS, 라이브러리, 설정값까지 패키징하여 개발/운영 환경 일치를 보장할 수 있다.

- **배포 자동화 및 표준화**  
  이미지 pull 및 run 만으로 수초 내 배포가 가능하다.

- **멀티 언어/멀티 런타임 대응**  
  AWS(React, Spring Boot)와 GCP(Flask) 간 기술 스택 차이를 Docker로 일관성 있게 관리할 수 있다.

- **리소스 격리와 효율화**  
  컨테이너 단위로 자원을 격리하여 EC2 인스턴스를 효율적으로 사용할 수 있다.

---

### 1.2 Docker 도입으로 인한 기대 효과

| 구분 | Docker 도입 전 | Docker 도입 후 |
|:---|:---|:---|
| 배포 속도 | 수작업 수시간 | 이미지 pull 수분 |
| 환경 통일성 | 로컬/운영 환경 차이 존재 | 완전 동일 |
| 확장성 | 신규 서버 세팅 필요 | 컨테이너 수평 확장 |
| 복구 속도 | 서버 수동 복구 | 컨테이너 재생성 |

---

### 1.3 Docker 이미지 관리 전략

- **태깅:** `서비스명:버전` (`backend:1.0.3`)
- **레지스트리:** AWS ECR (AI는 GCP Artifact Registry)
- **보안:** 최소권한 베이스 이미지, Private 인증 사용

---

### 1.4 기존 배포와 Docker 기반 비교

| 항목 | 수작업 배포 | Docker 컨테이너화 |
|:---|:---|:---|
| 배포 | 파일 업로드, 수작업 설정 | 이미지 pull & run |
| 운영 | 서버별 설정 편차 | 일관된 컨테이너 |
| 복구 | 수시간 | 수분 |
| 스케일 아웃 | 복잡 | 간단 수평 확장 |

---

## 2. 컨테이너 구조 다이어그램 설명

- AWS 한 VPC 안에서 A Zone(dev) / A Zone+C Zone(prod)로 구성
- 프론트, 백엔드, DB 각자 독립 컨테이너
- AI 서버는 별도 GCP(GKE)에서 Flask 기반으로 운영
- Zone 간 통신은 내부 로드밸런서 사용

---

### 2.1 컨테이너 상세

| 서비스 | 컨테이너 | 베이스 이미지 | 포트 | 환경변수 |
|:---|:---|:---|:---|:---|
| Frontend | React App | node:18-alpine | 3000 | REACT_APP_API_URL |
| Backend | Spring Boot | openjdk:17-slim | 8080 | DB_URL, DB_USER, DB_PASSWORD |
| Database | MySQL | mysql:8.0 | 3306 | MYSQL_ROOT_PASSWORD, MYSQL_DATABASE |
| AI Server | Flask | python:3.9-slim | 5000 | MODEL_PATH, DB_CONN_STRING |

---

## 3. 기술 구성 명세

### 3.1 Dockerfile 예시

**백엔드(Spring Boot)**

```Dockerfile
FROM openjdk:17-slim
WORKDIR /app
COPY build/libs/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
EXPOSE 8080
```

**프론트엔드(React)**

```Dockerfile
FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

**AI 서버(Flask - GCP)**

```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

---

### 3.2 Docker Compose(dev 환경)

```yaml
version: "3.8"
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8080

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - DB_URL=jdbc:mysql://db:3306/devdb
      - DB_USER=root
      - DB_PASSWORD=example
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: devdb
    ports:
      - "3306:3306"
```

---

### 3.3 컨테이너 리소스 할당 계획

| 컨테이너 | CPU | 메모리 |
|:---|:---|:---|
| frontend | 0.5 vCPU | 512MB |
| backend | 1 vCPU | 1GB |
| db | 1 vCPU | 2GB |
| AI Server | 0.5 vCPU | 512MB |

---

## 4. Prod 배포 전략 (배포 스크립트 + Rolling Update)

### 4.1 배포 방식 개요

- Blue/Green 방식 적용 (새 버전 컨테이너를 띄우고 검증 후 트래픽 전환)
- Rolling Update 기본 (컨테이너 순차 교체)
- ECS 또는 EKS 기반 확장 고려

---

### 4.2 Rolling Update 방법 (Docker Compose 사용시)

Zero downtime 배포 순서:

1. docker-compose로 새 이미지 업데이트
2. 헬스체크 통과 확인
3. 실패 시 롤백

**배포 스크립트 예시 (Shell)**

```bash
#!/bin/bash

echo "Docker Image Pull 시작"
docker pull {account_id}.dkr.ecr.{region}.amazonaws.com/backend:latest
docker pull {account_id}.dkr.ecr.{region}.amazonaws.com/frontend:latest

echo "기존 컨테이너 중지 및 제거"
docker-compose down

echo "컨테이너 업데이트 후 재시작"
docker-compose up -d

echo "헬스체크 수행"
sleep 10
curl -f http://localhost:8080/actuator/health || {
  echo "Health check 실패. 롤백합니다."
  docker-compose down
  docker-compose -f docker-compose.backup.yml up -d
  exit 1
}

echo "배포 성공 완료"
```

- `{account_id}`, `{region}` 은 환경에 맞게 교체
- 실패 시 자동 롤백 처리

---

### 4.3 GCP AI 서버 Rolling Update 방법

GKE 기반 RollingUpdate 설정:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

- 파드 하나씩 교체하여 안정성 확보
- 실패 시 Deployment 롤백 기능 사용

---

# ✦ 최종 요약

- dev/prod를 같은 VPC 안에 A zone으로 구분해 운영
- Docker로 서비스 구성요소를 표준화 및 컨테이너화
- 배포 자동화와 장애 대응력 강화
- prod 배포는 Rolling Update 및 Blue/Green 전략 기반으로 무중단 수행
- GCP AI 서버는 Kubernetes를 통한 안전한 Rolling Update 적용
