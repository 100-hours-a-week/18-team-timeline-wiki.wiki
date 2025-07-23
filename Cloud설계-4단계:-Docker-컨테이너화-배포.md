![image](https://github.com/user-attachments/assets/54924f86-e8c6-47fc-bce5-3ef4c9cc04c8)


# Docker 컨테이너화 기반 클라우드 배포 설계 보고서

## 목차

> - [Docker 도입 전략 설명서](#1-docker-도입-전략-설명서)  
>   - [Docker 도입 결정 및 범위](#11-docker-도입-결정-및-범위)  
>   - [Docker 도입으로 인한 기대 효과](#12-docker-도입으로-인한-기대-효과)  
>   - [Docker 이미지 관리 전략](#13-docker-이미지-관리-전략)  
>   - [기존 배포와 Docker 기반 비교](#14-기존-배포와-docker-기반-비교)  
> - [컨테이너 구조 다이어그램 설명](#2-컨테이너-구조-다이어그램-설명)  
>   - [컨테이너 상세](#21-컨테이너-상세)  
> - [기술 구성 명세](#3-기술-구성-명세)  
>   - [Dockerfile 예시](#31-dockerfile-예시)  
>   - [Docker Compose(dev 환경)](#32-docker-composedev-환경)  
>   - [컨테이너 리소스 할당 계획](#33-컨테이너-리소스-할당-계획)  
> - [Prod 배포 전략 (Jenkins + Docker Compose 기반 Rolling Update)](#4-prod-배포-전략-jenkins--docker-compose-기반-rolling-update)  
>   - [배포 방식 개요](#41-배포-방식-개요)  
>   - [Jenkins 기반 자동 Rolling Update 흐름](#42-jenkins-기반-자동-rolling-update-흐름)  
>   - [Rolling Update 방법 (Docker Compose 사용)](#43-rolling-update-방법-docker-compose-사용)  
>   - [dev 환경 DB 운영 방식](#44-dev-환경-db-운영-방식)  
> - [모니터링 및 로그 저장 정책](#5-모니터링-및-로그-저장-정책)  
>   - [로그 수집 및 저장 계획](#51-로그-수집-및-저장-계획)  
>   - [로그 수집 방법](#52-로그-수집-방법)  
>   - [기대 효과](#53-기대-효과)  
> - [✦ 최종 요약](#-최종-요약)  



## 1. Docker 도입 전략 설명서

### 1.1 Docker 도입 결정 및 범위

#### 도입 배경 및 필요성 (Why)

현재 우리 서비스는 프론트엔드(React + Nginx), 백엔드(Spring Boot), DB(RDS MySQL)로 구성되어 있으며, EC2 기반의 수동 배포 구조를 사용하고 있습니다.  
Docker 도입은 다음과 같은 문제를 해결하고자 결정되었습니다.

- 환경 차이 문제 해소: 개발자 로컬 환경과 운영 서버 간 Java, Nginx, Node 버전 차이로 발생하는 이슈 최소화
- 배포 안정성 향상: 컨테이너 이미지 단위 배포로 인해 변경 없는 구성요소는 재배포 없이 유지
- 배포 속도 단축: 이미지 빌드 → 레지스트리 푸시 → EC2 Pull → 실행까지 일관된 자동화 가능
- 멀티존 확장 대비: C zone 추가 등 확장 시 동일 이미지로 빠르게 서버 증설 가능
- 프론트 동적 페이지 대응: SSR 구성 혹은 클라이언트 렌더링 기반 동적 페이지도 이미지화 가능

#### Docker 도입 범위

| 구성요소 | Docker화 여부 | 이유 |
|:---|:---|:---|
| 프론트엔드 (React + Nginx) | ✅ | SSR 대응 필요, 빌드 + 정적 파일 + 서버 통합 운영 |
| 백엔드 (Spring Boot) | ✅ | 실행환경(JDK 등) 포함 관리 용이 |
| RDS (MySQL) | ❌ | AWS RDS 관리형 서비스로 운영, 컨테이너화 불필요 |
| Jenkins, Scouter, Grafana | ✅ | 자체 서비스 구성 요소는 모두 Docker화하여 이미지 관리 통일성 확보 |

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

- 태깅: 서비스명:버전 (예: backend:1.0.3)
- 레지스트리: AWS ECR (AI 서버는 GCP Artifact Registry)
- 보안: 최소권한 베이스 이미지 사용, Private 인증 적용

---

### 1.4 기존 배포와 Docker 기반 비교

| 항목 | 수작업 배포 | Docker 컨테이너화 |
|:---|:---|:---|
| 배포 | 파일 업로드, 수작업 설정 | 이미지 pull & run |
| 운영 | 서버별 설정 편차 | 일관된 컨테이너 설정 |
| 복구 | 수시간 소요 | 수분 이내 복구 |
| 스케일 아웃 | 복잡한 작업 필요 | 컨테이너 수평 확장 |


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

## 4. Prod 배포 전략 (Jenkins + Docker Compose 기반 Rolling Update)

### 4.1 배포 방식 개요

- GitHub Push → Jenkins 빌드 트리거 → Docker 이미지 빌드 및 ECR Push → EC2 서버 SSH 접속 → docker-compose를 통한 Rolling Update 적용
- ECS 없이 EC2 서버에 직접 docker-compose로 배포 자동화
- 기존 EC2 인프라를 그대로 활용하여 추가 비용 없이 자동 배포 구축
- Rolling Update 방식을 유지하여 무중단 배포 실현
- Blue/Green 배포 전략은 스크립트와 docker-compose backup 파일을 활용해 수동 롤백이 가능하도록 설계

---

### 4.2 Jenkins 기반 자동 Rolling Update 흐름

1. GitHub Push 발생
2. Jenkins 빌드 잡 트리거
3. Docker 이미지 빌드 및 AWS ECR Push
4. Jenkins가 EC2 서버에 SSH 접속
5. 서버 내 docker-compose를 이용하여 최신 이미지 Pull 및 서비스 무중단 업데이트 수행
6. 헬스체크 수행 → 실패 시 자동 롤백 스크립트 실행

---

### 4.3 Rolling Update 방법 (Docker Compose 사용)

**Zero downtime 배포 절차**

1. 새 Docker 이미지 pull
2. 기존 컨테이너 down
3. 새로운 컨테이너 up
4. Health Check 실패 시 즉시 롤백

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

※ `{account_id}`, `{region}` 등은 실제 환경에 맞게 교체 필요

---

### 4.4 dev 환경 DB 운영 방식 (MySQL 컨테이너 + Storage 마운트)

- 개발 환경(dev)에서는 별도 AWS RDS를 사용하지 않고,  
  EC2 인스턴스 내에 MySQL 컨테이너를 띄워 운영
- 데이터 유실 방지를 위해 MySQL 컨테이너의 `/var/lib/mysql` 경로를 EC2 호스트 스토리지에 마운트하여 관리
- 주요 설정

| 항목 | 설정 내용 |
|:---|:---|
| 컨테이너 이미지 | mysql:8.0 |
| 마운트 경로 | EC2 `/mnt/data/mysql` → 컨테이너 `/var/lib/mysql` |
| 백업 전략 | 주기적으로 S3에 Snapshot 업로드 예정 |

**이유**  
- 컨테이너 재시작/삭제 시에도 데이터 유실 방지
- 서버 재부팅/컨테이너 재배포 이후에도 DB 데이터 유지
- dev 환경에서도 실제 운영과 유사한 구조로 신뢰성 확보

---

## 5. 모니터링 및 로그 저장 정책

### 5.1 로그 수집 및 저장 계획

- 모든 서비스 컨테이너의 로그를 EC2 서버 로컬 디스크에만 저장하지 않고,  
  S3 버킷에 실시간 업로드하여 중앙 집중식으로 관리
- 수집 대상 로그
  - 프론트엔드 Nginx 액세스 로그 / 에러 로그
  - 백엔드(Spring Boot) 애플리케이션 로그
  - MySQL DB 로그
  - Docker Engine 로그

---

### 5.2 로그 수집 방법

- Fluentd 또는 CloudWatch Agent를 EC2에 설치하여,  
  컨테이너 로그를 실시간 수집
- 수집된 로그를 S3로 전송하여 장기 저장 및 분석
- 필요 시 Athena/Glue 기반 로그 쿼리/분석 환경도 연동 가능

---

### 5.3 기대 효과

| 항목 | 설명 |
|:---|:---|
| 서버 디스크 사용량 최소화 | 로컬 저장 없이 바로 업로드 |
| 장애 분석 용이 | 장애 발생 시 로그 신속 확보 |
| 보안성 강화 | EC2 장애 발생해도 로그 데이터 안전하게 보존 |
| 운영 효율성 향상 | 장기 보관 및 대량 분석 가능 |

---


# ✦ 최종 요약

- dev/prod를 같은 VPC 안에 A zone으로 구분해 운영
- Docker로 서비스 구성요소를 표준화 및 컨테이너화
- 배포 자동화와 장애 대응력 강화
- prod 배포는 Rolling Update 및 Blue/Green 전략 기반으로 무중단 수행
- GCP AI 서버는 Kubernetes를 통한 안전한 Rolling Update 적용
