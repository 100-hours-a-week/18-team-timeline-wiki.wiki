# Kubernetes(AWS ECS or EKS)기반 배포 자동화

## 목차

> - [클라우드 인프라 스트럭처](#클라우드-인프라-스트럭처)
> - [Kubernetes 아키텍처 다이어그램](#kubernetes-아키텍처-다이어그램)
> - [설계 상세 설명 및 타당성 보고서](#설계-상세-설명-및-타당성-보고서)
> - [Kubernetes 리소스 명세서](#kubernetes-리소스-명세서)

## 클라우드 인프라 스트럭처

## Kubernetes 아키텍처 다이어그램

### EKS 클러스터 다이어그램

![k8s diagram-k8s cluster diagram drawio](https://github.com/user-attachments/assets/072c1ffa-db5a-4f54-9731-e318e190d574)

### 클러스터 내 애플리케이션 배포 구조

#### dev-stage cluster

![6단계 dev+stage 클러스터 애플리케이션 다이어그램](https://github.com/user-attachments/assets/1db11121-e358-4e16-9d8d-a6e21cddc4c6)

#### prod cluster

![6단계 prod 클러스터 애플리케이션 다이어그램](https://github.com/user-attachments/assets/02579799-3b69-4815-9507-3bf872b75b50)

### 변화한 CD 다이어그램

![6단계 CD 파이프라인](https://github.com/user-attachments/assets/7f43d9c9-6cc7-45bf-9780-7cc23333aa81)

### 모니터링 + 오토 스케일링 다이어그램

![6단계 모니터링 다이어그램 v2](https://github.com/user-attachments/assets/6fd45d2a-fcc9-4828-bf18-d5e78c9b7244)

## 설계 상세 설명 및 타당성 보고서

### 1. Prod cluster 설계

#### 1-1. Ingress + Frontend

#### 1-2. backend

#### 1-3. kafka

### 2. Dev + Stage 설계

#### 2-1. dev

#### 2-2. stage

### 3. CD 설계

### 4. HPA + Monitoring 설계

## Kubernetes 리소스 명세서