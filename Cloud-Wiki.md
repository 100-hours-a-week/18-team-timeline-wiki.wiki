
# 프로젝트 이름 Cloud Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Cloud Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [설계 단계](#설계-단계)


<br />

## 개발 일정
| 기간 | 주요 작업 | 비고 |
|------|-------------|-------------|
| 03/31 ~ 04/06 | 서비스 기획 | |
| 04/07 ~ 04/13 | 아키텍처 설계, 인프라 탐구 및 실현 가능성 검토 | 04/11 휴강 |
| 04/14 ~ 04/20 | CloudWatch, S3, EC2, ECS, NAT, InternetGateway, subnet, Loadbalancer 설계, 아키텍처 완성 | |
| 04/21 ~ 04/27 | 아키텍처 구축 | |
| 04/28 ~ 05/31 | 3티어 구성, CloudWatch Agent, slack 연동, CI/CD | 1차 배포 |
| 06/01 ~ 06/30 | 테라폼, ECS/EKS 로그 자동 수집, ECS -> EKS 변동 | 2차 배포 |
| 07/01 ~ 07/30 | 그라파나&프로메테우스로 전환, Elastic Search | 3, 4차 배포 |

<br />

## 설계 단계
### [1. Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
1. 현행 배포 방식 분석
2. 배포 프로세스 설계
3. 구성도 및 명세 작성
제출 항목
- 수작업 배포 아키텍처 다이어그램
- 배포 절차 설명서
- 도입 배경 및 한계 분석
- 추가 자료(선택)
### [2. CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-2%EB%8B%A8%EA%B3%84:-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
1. CI 도구 선택 및 필요성
2. CI 파이프라인 설계
3. 파이프라인 구성 명세
제출 항목
- CI 파이프라인 다이어그램
- CI 설계 문서
- 설정 및 스크립트 명세
- 추가 자료(선택)
### [3. CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-3%EB%8B%A8%EA%B3%84:-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
1. CD 적용 범위 및 방식 결정
2. CD 파이프라인 설계
3. 파이프라인 구성 명세
제출 항목
- CD 파이프라인 흐름도
- CD 설계 설명서
- 설정 및 스크립트 명세
- 추가 자료(선택)
### [4. Docker 컨테이너화 배포](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
1. Docker 도입 전략 수립
2. 컨테이너 아키텍처 설계
3. 이미지 관리 및 배포 자동화
4. 모니터링 및 로그 정책 수립
제출 항목
- Docker 기반 인프라 구성도
- Docker 도입 설명서
- Dockerfile, Compose, 배포 스크립트 등 명세

### [5. Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)

### [6. Kubernetes(AWS ECS or EKS)기반 배포 자동화](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud%EC%84%A4%EA%B3%84-6%EB%8B%A8%EA%B3%84:-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)

1. Kubernetes 아키텍처 다이어그램
2. 설계 상세 설명
3. 타당성 보고서
4. Kubernetes 리소스 명세서
