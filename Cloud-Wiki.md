# 프로젝트 이름 Cloud Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Cloud Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [설계 단계](#설계-단계)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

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
### 1. Big Bang 방식 수작업 배포 설계
1. 현행 배포 방식 분석
2. 배포 프로세스 설계
3. 구성도 및 명세 작성
제출 항목
- 수작업 배포 아키텍처 다이어그램
- 배포 절차 설명서
- 도입 배경 및 한계 분석
- 추가 자료(선택)
### 2. CI(지속적 통합) 파이프라인 구축 설계
1. CI 도구 선택 및 필요성
2. CI 파이프라인 설계
3. 파이프라인 구성 명세
제출 항목
- CI 파이프라인 다이어그램
- CI 설계 문서
- 설정 및 스크립트 명세
- 추가 자료(선택)
### 3. CD(지속적 배포) 파이프라인 구축
1. CD 적용 범위 및 방식 결정
2. CD 파이프라인 설계
3. 파이프라인 구성 명세
제출 항목
- CD 파이프라인 흐름도
- CD 설계 설명서
- 설정 및 스크립트 명세
- 추가 자료(선택)

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD_cloud](https://app.diagrams.net/#G1_ShA7ZD2W9PVB5Ufzrb0RiqsFiKmOTEq#%7B%22pageId%22%3A%22l4m6HhqSB6jjyAyGtgIZ%22%7D)

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |