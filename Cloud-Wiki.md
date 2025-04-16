# 프로젝트 이름 Cloud Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Cloud Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [설계 단계](#설계-단계)
>   - [1. 수작업 배포 설계](./Cloud Wiki/bigbang-manual-deploy.md)
>   - [2. CI 파이프라인 설계](./ci-pipeline-design.md)
>   - [3. CD 파이프라인 설계](./cd-pipeline-design.md)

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
