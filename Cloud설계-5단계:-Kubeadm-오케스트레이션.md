# Kubeadm 오케스트레이션

## 목차

> - [Kubeadm 도입 필요성 평가](#Kubeadm-도입-필요성-평가)
> - [Kubeadm 클러스터 설계](#Kubeadm-클러스터-설계)
> - [구성도 및 기술 명세](#구성도-및-기술-명세)
> - [Kubeadm 클러스터 아키텍처 다이어그램](#Kubeadm-클러스터-아키텍처-다이어그램)
> - [오케스트레이션 설계 설명](#오케스트레이션-설계-설명)
> - [구체적인 설정 명세](#구체적인-설정-명세)

## Kubeadm 도입 필요성 평가

### 1. 서비스 현황 및 확장 예상
현재 본 서비스는 AWS EC2 인스턴스 기반으로 구성된 A zone, C zone 이중화 구조 위에 Docker를 통해 컨테이너를 직접 배포하고 운영하고 있습니다.
React + Nginx 프론트엔드, Spring Boot 백엔드, Jenkins, Scouter, Grafana 등이 각각 컨테이너 단위로 배포되고 있으며, Amazon RDS와 외부 AI 엔진(GCP)과의 연동도 이루어지고 있습니다.
서비스는 현재까지 단일 또는 이중 노드 내에서 컨테이너 수준으로 잘 운영되고 있으나, 다음과 같은 상황이 예측되고 있습니다:

- 트래픽 증가: 사용자 수 증가 및 기능 추가에 따라 요청량 급증
- 서비스 분리: 마이크로서비스화에 따라 배포 대상 수 증가
- 모니터링/자동화 필요성 증가: 운영 복잡도 상승에 따른 효율화 요구

### 2. 기존 구조의 한계

| 항목 | 설명
|------ |------|
| 수동 운영 부담 | 컨테이너 배포, 로그 확인, 리소스 할당 등을 매번 수동으로 처리해야 함 |
| 무중단 배포 불가 | 컨테이너 업데이트 시 서비스 중단이 발생할 수 있음|
| 부하 분산 미지원 | Nginx 등을 통한 정적 분산만 가능하며, Pod 수준의 자동 분산은 불가|
| 장애 조치 미비 | 컨테이너 종료 시 자동 복구 불가, 사람이 직접 개입해야 함|
| 확장성 부족 | 노드 추가 시 배포 대상 재설정 필요, 스케줄링 자동화 불가|
| 운영 일관성 결여 | A zone과 C zone 간 컨테이너 상태 및 구성 불일치 가능성 존재|

## Kubeadm 클러스터 설계

### 1. 노드 구성


| 노드 종류 | 수량 | 구성 내용
| -- | -- | -- |
| Master Node | 1대 | kube-apiserver, etcd, controller-manager, scheduler
| Worker Node | 2대 | FE 및 BE Deployment 배포



## 구성도 및 기술 명세
해당 아키텍처는 AWS Cloud 내에 퍼블릭 서브넷과 프라이빗 서브넷을 분리하여 구성한 Kubeadm 기반 Kubernetes 클러스터로, CI/CD 자동화, 고가용성, 보안, 모니터링 체계를 함께 구현하고 있습니다. 

### 퍼블릭 서브넷
- Jenkins EC2: GitHub Actions와 통합되어 이미지 빌드 및 Amazon ECR 푸시 수행
- Grafana EC2: Prometheus 메트릭을 시각화하는 모니터링 대시보드 제공
- NAT Gateway: 프라이빗 서브넷에서 외부 인터넷으로 나가는 트래픽을 지원

### 프라이빗 서브넷
- Master Node (1개): kube-apiserver, controller-manager, scheduler, etcd 등 Control Plane 구성
- Worker Node #1: FE(React)
- Worker Node #2: BE(SpringBoot)
- Amazon RDS (MySQL): 모든 서비스에서 접근 가능한 공통 데이터베이스, 고가용성 구성

## Kubeadm 클러스터 아키텍처 다이어그램
<img width="607" alt="스크린샷 2025-05-13 13 03 36" src="https://github.com/user-attachments/assets/17c39f3d-0bde-426a-a546-0fe6cba46a4f" />


## 오케스트레이션 설계 설명

### Kubeadm 도입 목적 및 기대 효과

항목 | 설명
-- | --
확장성 | HPA 및 Metrics Server 기반 수평 확장 지원 (CPU 60% 이상 시 자동 확장)
가용성 | 워커 노드 장애 시 파드 자동 재스케줄링 및 서비스 연속성 보장
운영 편의성 | Helm Chart와 ArgoCD를 통한 GitOps 자동화 배포 구성
모니터링 | Prometheus & Grafana 연동으로 메트릭 수집 및 시각화
보안성 | 퍼블릭-프라이빗 서브넷 분리, NAT Gateway 및 IAM을 통한 통신 제한

### 오케스트레이션 세부 전략
- 디플로이먼트 단위: FE, BE 등의 모듈들은 각기 다른 Deployment로 구성
- 배포 전략: GitHub Actions → ECR → Jenkins(CD) → Kubernetes (Helm chart 기반 배포 자동화)

## 구체적인 설정 명세

```bash
kubeadm 주요 명령어

kubeadm init --pod-network-cidr=192.168.0.0/16
kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

```

```bash
배포 YAML 예시 (Backend)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: be-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  strategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: springboot-app
        image: myrepo/backend:1.0.0
        ports:
        - containerPort: 8000
        env:
        - name: DB_HOST
          value: my-rds-instance.rds.amazonaws.com
```