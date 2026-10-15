<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📈 Findex — 개발 문서 안내</span></h1><h2><span>프로젝트 소개</span></h2><p><strong><span>Findex</span></strong><span>는 금융위원회 Open API를 활용하여 주가 지수 데이터를 수집·관리하고, 시계열 차트와 성과 분석 기능을 제공하는 금융 분석 서비스입니다.</span></p><p><span>본 Wiki는 Findex 백엔드 개발 과정에서 필요한 </span><strong><span>협업 규칙, 시스템 설계, API 명세, 개발 기록 및 트러블슈팅</span></strong><span>을 팀원들과 공유하기 위한 공간입니다.</span></p><ul><li><p><strong><span>프로젝트 기간:</span></strong><span> 2026.10.14 ~ 2026.10.23</span></p></li><li><p><strong><span>개발 인원:</span></strong><span> 백엔드 개발자 4명</span></p></li><li><p><strong><span>Framework:</span></strong><span> Spring Boot</span></p></li><li><p><strong><span>Database:</span></strong><span> PostgreSQL, H2</span></p></li><li><p><strong><span>ORM:</span></strong><span> Spring Data JPA, QueryDSL</span></p></li><li><p><strong><span>Documentation:</span></strong><span> Swagger</span></p></li><li><p><strong><span>Collaboration:</span></strong><span> GitHub, Trello</span></p></li><li><p><strong><span>Deployment:</span></strong><span> Railway</span></p></li></ul><div><hr></div><h2><span>📚 개발 문서 목록</span></h2><h3><span>1. 프로젝트 및 협업 관리</span></h3><ul><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8C%80-%ED%98%91%EC%97%85-%EA%B7%9C%EC%B9%99"><span>팀 협업 규칙</span></a><span> — Git 브랜치 전략, 커밋 및 PR 규칙</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98"><span>코딩 컨벤션</span></a><span> — Java, Spring Boot 네이밍 및 코드 작성 규칙</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95"><span>개발 일정</span></a><span> — 프로젝트 마일스톤 및 담당자별 일정</span></p></li></ul><h3><span>2. 시스템 설계</span></h3><ul><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98"><span>시스템 아키텍처</span></a><span> — 백엔드 구성 및 데이터 처리 흐름</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%84%A4%EA%B3%84"><span>데이터베이스 설계</span></a><span> — ERD, Entity 및 연관관계</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8C%A8%ED%82%A4%EC%A7%80-%EA%B5%AC%EC%A1%B0"><span>패키지 구조</span></a><span> — 도메인별 패키지 구성과 역할</span></p></li></ul><h3><span>3. API 개발 문서</span></h3><ul><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/A-%EC%A7%80%EC%88%98-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A6%AC"><span>A — 지수 정보 관리</span></a></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/B-%EC%A7%80%EC%88%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B4%80%EB%A6%AC"><span>B — 지수 데이터 관리</span></a></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/C-%EC%99%B8%EB%B6%80-API-%EC%97%B0%EB%8F%99"><span>C — 외부 Open API 연동</span></a></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/D-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C-%EC%9A%B4%EC%98%81"><span>D — 대시보드 및 운영</span></a></p></li></ul><p><span>API 구현 시 공식 Swagger 명세를 우선적으로 따릅니다.</span></p><h3><span>4. 개발 환경 및 배포</span></h3><ul><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95"><span>개발 환경 설정</span></a><span> — 프로젝트 실행 및 DB 설정</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C"><span>배포 가이드</span></a><span> — Railway 배포 및 환경 변수 관리</span></p></li></ul><h3><span>5. 개발 기록 및 문제 해결</span></h3><ul><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85"><span>트러블슈팅</span></a><span> — 오류 발생 원인과 해결 과정</span></p></li><li><p><a href="https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95"><span>기술적 의사결정</span></a><span> — 주요 기술 선택과 설계 변경 기록</span></p></li></ul><div><hr></div><h2><span>👥 담당자별 개발 영역</span></h2>
담당 | 개발 영역 | API
-- | -- | --
A | 공통 모듈, 지수 정보, 자동 연동 설정 | 8개
B | 지수 데이터 CRUD, 검색·정렬, CSV Export | 5개
C | 외부 Open API 연동, 연동 이력, 자동 배치 | 2개
D | 대시보드, 성과 분석, 연동 이력 조회, 배포 | 4개

<p><strong><span>총 19개 REST API 구현</span></strong></p><div><hr></div><h2><span>📌 문서 관리 원칙</span></h2><ol start="1"><li><p><span>개발 과정에서 확정된 설계와 규칙을 문서에 반영합니다.</span></p></li><li><p><span>다른 담당자에게 영향을 주는 변경 사항은 팀원들과 먼저 협의합니다.</span></p></li><li><p><span>오류 해결 과정은 트러블슈팅 문서에 기록합니다.</span></p></li><li><p><span>API 요청·응답은 공식 Swagger 명세를 기준으로 작성합니다.</span></p></li><li><p><span>README는 프로젝트 소개에 집중하고, 상세 기술 문서는 Wiki에서 관리합니다.</span></p></li></ol><div><hr></div><p><strong><span>최종 목표:</span></strong><span> 10월 22일까지 기능 개발을 완료하고, 10월 23일 통합 테스트 및 수정·보완을 진행합니다.</span></p></body></html><!--EndFragment-->
</body>
</html># 📈 Findex — 개발 문서 안내

## 프로젝트 소개

**Findex**는 금융위원회 Open API를 활용하여 주가 지수 데이터를 수집·관리하고, 시계열 차트와 성과 분석 기능을 제공하는 금융 분석 서비스입니다.

본 Wiki는 Findex 백엔드 개발 과정에서 필요한 **협업 규칙, 시스템 설계, API 명세, 개발 기록 및 트러블슈팅**을 팀원들과 공유하기 위한 공간입니다.

- **프로젝트 기간:** 2026.10.14 ~ 2026.10.23
- **개발 인원:** 백엔드 개발자 4명
- **Framework:** Spring Boot
- **Database:** PostgreSQL, H2
- **ORM:** Spring Data JPA, QueryDSL
- **Documentation:** Swagger
- **Collaboration:** GitHub, Trello
- **Deployment:** Railway

---

## 📚 개발 문서 목록

### 1. 프로젝트 및 협업 관리

- [[팀 협업 규칙](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8C%80-%ED%98%91%EC%97%85-%EA%B7%9C%EC%B9%99)](팀-협업-규칙) — Git 브랜치 전략, 커밋 및 PR 규칙
- [[코딩 컨벤션](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98)](코딩-컨벤션) — Java, Spring Boot 네이밍 및 코드 작성 규칙
- [[개발 일정](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95)](개발-일정) — 프로젝트 마일스톤 및 담당자별 일정

### 2. 시스템 설계

- [[시스템 아키텍처](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](시스템-아키텍처) — 백엔드 구성 및 데이터 처리 흐름
- [[데이터베이스 설계](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%84%A4%EA%B3%84)](데이터베이스-설계) — ERD, Entity 및 연관관계
- [[패키지 구조](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8C%A8%ED%82%A4%EC%A7%80-%EA%B5%AC%EC%A1%B0)](패키지-구조) — 도메인별 패키지 구성과 역할

### 3. API 개발 문서

- [[A — 지수 정보 관리](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/A-%EC%A7%80%EC%88%98-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A6%AC)](A-지수-정보-관리)
- [[B — 지수 데이터 관리](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/B-%EC%A7%80%EC%88%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B4%80%EB%A6%AC)](B-지수-데이터-관리)
- [[C — 외부 Open API 연동](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/C-%EC%99%B8%EB%B6%80-API-%EC%97%B0%EB%8F%99)](C-외부-API-연동)
- [[D — 대시보드 및 운영](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/D-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C-%EC%9A%B4%EC%98%81)](D-대시보드-운영)

API 구현 시 공식 Swagger 명세를 우선적으로 따릅니다.

### 4. 개발 환경 및 배포

- [[개발 환경 설정](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)](개발-환경-설정) — 프로젝트 실행 및 DB 설정
- [[배포 가이드](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)](배포-가이드) — Railway 배포 및 환경 변수 관리

### 5. 개발 기록 및 문제 해결

- [[트러블슈팅](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](트러블슈팅) — 오류 발생 원인과 해결 과정
- [[기술적 의사결정](https://chatgpt.com/g/g-p-6a4b8d5b7b6c8191ac3576bed5b606d3-baegendeu-gongbu/c/%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95)](기술적-의사결정) — 주요 기술 선택과 설계 변경 기록

---

## 👥 담당자별 개발 영역
<img width="680" height="207" alt="image" src="https://github.com/user-attachments/assets/b241f132-23c9-46b3-8ff3-6e475bf1f625" />



**총 19개 REST API 구현**

---

## 📌 문서 관리 원칙

1. 개발 과정에서 확정된 설계와 규칙을 문서에 반영합니다.
2. 다른 담당자에게 영향을 주는 변경 사항은 팀원들과 먼저 협의합니다.
3. 오류 해결 과정은 트러블슈팅 문서에 기록합니다.
4. API 요청·응답은 공식 Swagger 명세를 기준으로 작성합니다.
5. README는 프로젝트 소개에 집중하고, 상세 기술 문서는 Wiki에서 관리합니다.

---

**최종 목표:** 10월 22일까지 기능 개발을 완료하고, 10월 23일 통합 테스트 및 수정·보완을 진행합니다.