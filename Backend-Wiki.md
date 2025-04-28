![header](https://capsule-render.vercel.app/api?type=wave&color=FDFAF7&height=300&section=header&text=🍊Tamnara%20BE🍊&fontSize=70)

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

# 목차
> ### 일정
> - [개발 일정](#일정)
> ### 설계
> 1. [ERD 설계](#ERD-설계)
> 2. [API 설계](#API-설계)
> 3. [기술 검토 및 선정](#기술-검토-및-선정)
> 4. [도메인 테스스펙](#도메인-테크스펙)
> 5. 인증/인가 설계
> 6. 비동기 아키텍처 흐름 테크스펙
> ### 개발
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />
<br />

# 일정
| 기간 | 주요 작업 | 비고 |
|------|-------------|-------------|
| 03/31 ~ 04/06 | 서비스 기획: 린 캔버스 | |
| 04/07 ~ 04/13 | 서비스 기획: 화면 설계서, 기능 정의서 작성 및 피드백| 04/11 휴강 |
| 04/14 ~ 04/20 | 설계: DB 구조 설계 및 ERD 작성, API 명세서 작성| |
| 04/21 ~ 04/27 | 설계: 기술 검토 및 선정, 도메인 테크스펙 작성 | |
| 04/28 ~ 05/06 | MVP 개발: 파일 구조 및 컨벤션 정의, 개발 환경 구축, 개발 및 테스트 | 05/05 ~ 05/06 휴강 |
| 05/07 ~ 05/11 | MVP 개발: API 통신 테스트 및 오류 해결 | 프론트엔드 개발 기간 |
| 05/12 ~ 05/18 | 1차 배포 및 출시 | |
| 05/19 ~ 06/01 | 홍보 및 유지보수 | |
| 06/02 ~ 06/29 | 사건 여론 통계, 태그(소분류), 검색, 소셜 로그인 기능, 투표 기능 추가 구현 | 2차 업데이트 및 배포 |
| 06/30 ~ 07/20 | 북마크 기능, 북마크 업데이트에 대한 알람 기능 추가 구현 | 3차 업데이트 및 배포 |
| 07/21 ~ 08/01 | 성능 개선 및 고도화| 4차 업데이트 및 배포 |

<br />
<br />
<br />

# 설계

## 1. ERD 설계
![ERD Image](https://github.com/user-attachments/assets/64ed42a0-9ca8-4b50-842a-8647bb312f50)

ERD ⬇️ <br />
<a href="https://www.erdcloud.com/d/XXy5H4nRssFLLNprk">
  <img src="https://img.shields.io/badge/erdcloud 바로가기-black?style=for-the-badge&logo=mysql&logoColor=yellow">
</a>

테이블 정의서 ⬇️ <br />
<a href="https://incongruous-soil-3de.notion.site/18-_ERD-1d561094f68980fc9f26f4b8098e844d?pvs=4">
  <img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow">
</a>

<br />
<br />

## 2. API 설계
<!-- 1. [API 인증 흐름](API 인증 흐름 링크) -->
<!-- 2. [API 응답 규격](응답 규격 링크) -->
<!-- 3. [에러 메세지 목록](에러 목록 링크) -->

API 명세서 ⬇️ <br />
<a href="https://docs.google.com/spreadsheets/d/1igP9JajoZO6TfKZO6gsBdjbvkaK8mHlD7vKtxnnJPrw/edit?gid=0#gid=0">
  <img src="https://img.shields.io/badge/Google Sheet 바로가기-black?style=for-the-badge&logo=googlesheets&logoColor=yellow">
</a>

REST API Best Practice 문서 ⬇️ <br />
<a href="https://www.notion.so/REST-API-Best-Practice-1d96db0ef40c809b8dd9c8ca021611a8?pvs=4">
  <img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow">
</a>

<br />
<br />

## 3. 기술 검토 및 선정

역할 | 기술 스택 | 설명
-- | -- | --
서버 개발 | Java(JDK 21)<br/>Spring<br/>Spring Boot | - 최신 LTS 버전으로, 장기적인 안정성과 보안 패치가 보장<br/>- Java 기반 프레임워크로, POJO 프로그래밍을 통해 변화와 확장에 유연하게 대처<br/>- Spring 설정과 배포를 간편하게 하는 프레임워크
인증/인가 | Spring Security<br/>JWT<br/>OAuth2 | - 보안 아키텍처 기본 제공 및 JWT와 OAuth2 기반 인증을 유연하게 확장 가능 <br/>- 세션 인증과 달리 별도 DB 저장이 필요하지 않으므로 수평 확장에 유리<br/>- 카카오 소셜 로그인
SMTP 서버 | Google Gmail<br/>AWS SES | - 하루 500건 무료 발송, 간단한 설정과 풍부한 가이드 기반 낮은 연동 난이도<br/>- 매월 62,000건 무료 발송, AWS 인프라와의 높은 통합성
정적 파일 저장 | AWS S3 | - 데이터 손실 위험이 낮고, AWS 인프라와의 높은 통합성
DB | JPA<br/>MySQL<br/>Redis | - 데이터 구조가 고정되어 있는 상태에서 테이블 간 관계를 나타내기 유리하고, JPA 및 Spring Boot와의 호환성이 높음<br/>- JWT의 Refresh Token을 저장하여 보안성 향상
이벤트 스트리밍 | Apache Kafka | - 관심사 분리 관점에서 기능을 모듈화하고 분산서버 구조를 설계<br/>- 비동기적 이벤트 처리를 통한 서비스 응답 속도 개선 및 시스템 성능 향상
API 문서화 도구 | Goolge Sheet<br/>Swagger | - API 설계 단계에서 실시간 협업에 유리, 표 형식을 통해 직관적 이해 가능<br/>- 개발 단계에서 API 문서를 자동 생성하여 변경 사항을 빠르게 확인 및 공유<br/>- 테스트 UI를 통해 단위 API 테스트를 수행
자동화 스크립트 | Spring Scheduler<br/>Spring Batch<br/>WebClient<br/>Jackson | - 주기적 실행 로직<br/>- 사용자의 직접 요청 없이, 스케줄링에 따라 데이터 가공 작업을 자동 처리<br/>- API 호출을 통한 HTTP 요청 처리<br/>- JSON 응답 파싱
배포 | Docker<br/>AWS EC2<br/>CI/CD |  [클라우드 Wiki](https://github.com/100-hours-a-week/18-team-timeline-wiki/wiki/Cloud-Wiki)

<br/>

기술 스택 문서 ⬇️ <br />
<a href="https://www.notion.so/1db6db0ef40c807d9966e6271cd53de4?pvs=4">
  <img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow">
</a>

<br />
<br />

## 4. 도메인 테크스펙

도메인 타입 | 도메인 네임 | 문서
-- | -- | --
회원 | `/users` |<a href="https://incongruous-soil-3de.notion.site/1dc61094f68980f5879dcf917443038a?pvs=4"><img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow"></a>
인증/인가| `/auth` |<a href="https://incongruous-soil-3de.notion.site/1dd61094f68980f88202d0bab65a7a63?pvs=4"><img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow"></a>
타임라인 | `/news` |<a href="https://incongruous-soil-3de.notion.site/1dd61094f68980f88202d0bab65a7a63?pvs=4"><img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow"></a>
투표 | `/polls` | <a href="https://incongruous-soil-3de.notion.site/1df61094f689804190e8e343a4c1b584?pvs=4"><img src="https://img.shields.io/badge/Notion 바로가기-black?style=for-the-badge&logo=notion&logoColor=yellow"></a>

<br />
<br />

## 5. 인증/인가 설계

<br />
<br />

## 6. 비동기 아키텍처 흐름 테크스펙

<br />
<br />
<br />

# 개발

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
<br />

**커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다.**  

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
<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />
<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />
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