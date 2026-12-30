[English](./README.md) · [한국어](./README.ko.md)

# 정현수 | Backend & Data Engineer

건국대학교 컴퓨터공학부 · Seoul

백엔드와 AI 연동을 만드는 학생 개발자입니다. 구조를 단순하게 유지하려고 신경 씁니다. 요즘은 쓴 돈을 다른 선택과 비교해 보여 주는 [IfSave](https://www.ifsave.com)를 만들고 운영합니다.

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[포트폴리오 · 한국어](https://app.notion.com/p/3c38a4915b1681819072c9ac96dbc358) · [Portfolio · English](https://app.notion.com/p/3d18a4915b16814886e2d840e3c6e322) · [Email](mailto:jhsoo0211@naver.com)

## 프로젝트

### IfSave 🔒

[ifsave.com](https://www.ifsave.com) · [Case Study](https://app.notion.com/p/3b78a4915b16814c8ed3fcb9389ae8a4) · 2인 팀에서 백엔드·데이터·AI·인프라 담당

그 돈을 쓰지 않고 다른 자산에 두었다면 지금 얼마일지 보여 주는 서비스입니다. 소비를 저장하는 순간 살 수 있었던 수량을 고정하고 이후 시세로 기회비용을 계산합니다. 비교 자산은 국내 30종과 미국 30종입니다. 소비는 직접 입력, CSV, 영수증 OCR로 받습니다. AI 페르소나 6종이 결과를 설명하지만 금액과 수치는 LLM이 계산하지 않습니다.

Java 21 · Spring Boot 3 · PostgreSQL 16 · 비공개 저장소

### DJ Bank · 거래배터리 (디딤)

`2026.10–12` · 더존비즈온 × 신한금융그룹 제주은행 미래내일 일경험 프로젝트 · 성과공유회 우수상 (12/21)

회계·자금 실무자의 요구를 ERP 거래 이력 기반 거래처 관리 기능으로 구체화했습니다. 기능·데이터 기획, HTML 웹 PoC 구현과 최종 발표를 담당했습니다. 거래처 상태를 3칸 배터리로 보여 주고 우호·주의 대상 선별, 상태 변화 사유 확인, 담당자 문의로 연결합니다. 실제 은행·ERP 운영 연동이나 외부 신용평가가 아닌 PoC입니다.

[수상 기사](https://www.etnews.com/20261222000345)

### [MarkLens](https://github.com/davinida/marklens/tree/develop)

졸업 프로젝트 · 3인 팀에서 데이터 인프라와 백엔드 담당

상표가 기존 상표와 얼마나 헷갈릴지 외관·호칭·관념·상품 네 축으로 보여 주는 교육·연구용 웹 서비스입니다. 저는 KIPRIS 데이터를 모아 정제하고 OpenCLIP 512차원 임베딩과 FAISS Top-K 검색을 PostgreSQL과 FastAPI에 연결했습니다.

Python 3.11 · FastAPI · OpenCLIP · FAISS · PostgreSQL

### [Distributed Shared Editor](https://github.com/jhsoo0211/distributed-systems-team7)

[Demo](https://www.youtube.com/watch?v=CVRLt1_CdIM) · 분산시스템 과목 2인 팀 프로젝트

여러 사람이 한 문서를 함께 고치는 편집기입니다. Ricart–Agrawala 분산 상호배제를 직접 구현했고 요청 순서는 Lamport clock으로 정합니다. REQUEST/REPLY/HELD/RELEASE 처리와 WebSocket 동기화도 만들었습니다. 늦게 들어온 사람에게도 지금 세션 내용이 전달됩니다.

Java 17 · Spring Boot · JPA · H2 · STOMP/SockJS

### [ReGrip](https://github.com/jhsoo0211/ReGrip)

손 재활 훈련을 게임으로 하는 웹 프로토타입입니다. Canvas 게임 4종을 `DataService`에 연결해 저장소를 `localStorage`와 REST 중에서 바꿔 끼울 수 있게 했습니다. 세션과 XP는 기기에 먼저 저장하므로 오프라인에서도 기록이 남습니다.

FastAPI · SQLAlchemy · Vanilla JS · Canvas 2D · 소프트웨어·시뮬레이션 검증 단계

### [KUIT Android Portfolio](https://github.com/jhsoo0211/KUIT_Refactory)

`2025.03–2025.08` · Android 4인 팀 프로젝트

루틴을 공유하는 앱 MORU를 만들었습니다. 제 PR 16개가 원본 팀 저장소에 병합됐습니다([기여 기록](https://github.com/jhsoo0211/KUIT_Refactory/blob/main/docs/CONTRIBUTIONS.md)). My Routine, Routine Feed, 검색, 프로필·팔로우, Navigation, 서버 API 연결, FCM 알림을 주로 맡았습니다. 2026년에는 개인 사본에서 네트워크 경계, 실패 상태 보존, 테스트, CI, 문서를 따로 보강했습니다.

## 그 밖의 작업

- [cv-panorama-stitching](https://github.com/jhsoo0211/cv-panorama-stitching): 1,000만 픽셀 메모리 예산을 둔 OpenCV 파노라마 스티칭 파이프라인과 회귀 테스트
- [MyCo-Kit](https://github.com/jhsoo0211/Myco-Kit): 버섯 폐배지로 만든 자원순환 STEAM 교육 키트의 React/TypeScript 웹사이트 ([Live](https://ornate-beignet-ae6be6.netlify.app/))
- [Business Planner Skills](https://github.com/jhsoo0211/bussiness-planner-skills): 한국 창업지원사업의 PSST(Problem·Solution·Scale-up·Team) 사업계획서 작성을 돕는 스킬 18종. Claude Code와 Codex에 설치해 씁니다 ([English guide](https://github.com/jhsoo0211/bussiness-planner-skills/blob/main/README.en.md))

## 기술

- **Backend**: Java, Spring Boot, JPA, REST API, Python, FastAPI
- **Data**: PostgreSQL, SQLite, Flyway, FAISS, OpenCLIP
- **Reliability**: JUnit, pytest, Vitest, Playwright, GitHub Actions, lint/typecheck
- **Client integration**: TypeScript, Next.js, React, Kotlin, Jetpack Compose

## 학력과 활동

### 학력

- 건국대학교 컴퓨터공학부 4학년 재학

### 수상

- `2026.12` **미래내일 일경험 성과공유회 우수상** (팀) · 더존비즈온 차세대 금융 과제, 디딤팀 팀장 ([기사](https://www.etnews.com/20261222000345))
- `2025.09` **현대불교신문 생성형 AI 콘텐츠 공모전 장려상**
- `2025.06` **KUIT 5기 해커톤 우수상** (팀) · KUmmiT
- `2023` **군 복무 중 표창** · 동료와 기록 관리 시스템을 개발·운영

### 선발·인증

- `2026.11` AX 인재전쟁 온라인 1회차 삼일PwC, 상위 10% 인증
- `2026.08` KU 글로벌 스타트업 프런티어(GSF) 선발 · CES 2027 참가 예정
- `2026.08` 건국대학교 드림학기 선발 · IfSave
- `2026.07` AX 인재전쟁 1기 예선 상위 10% ‘AI 인재’ 선정
- `2026.06` 경기청년 갭이어 선발 · ReGrip
- `2026.06` U300 성장트랙, THE 와플 4기 선정 (팀) · MyCo-Kit

### 활동

- `2025.09–현재` MyCo-Kit CTO·상품개발 · 와디즈 팀 펀딩 845,900원, 목표의 169%, 87명 참여 ([펀딩 결과](https://www.wadiz.io/web/campaign/detail/414305))
- `2025.09–현재` Enactus Konkuk HR 디비전장 · 리크루팅, 신입 교육, AI·OKR 내부 교육
- `2025.09–2026` KU 창업클럽 4기·5기
- `2026.07` 하나 소셜벤처 유니버시티 5기 수료
- `2025.08–2025.12` KT·ENA 서포터즈 WeENA 1기 · 웹예능 기획, 생성형 AI 티저 제작
- `2025.08–2025.12` 건국대학교 인권서포터즈 · 안전교육 매뉴얼, 포스터, SNS 콘텐츠 제작
- `2025.03–2025.08` KUIT Android 파트 · MORU

### 자격

- 정보처리기사

> 프로젝트 상태와 검증 범위는 각 저장소와 프로젝트 문서를 따릅니다. 아직 검증하지 않은 운영·임상·법률 성능은 구현한 기능과 구분해 적었습니다.
