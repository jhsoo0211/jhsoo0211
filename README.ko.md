[English](./README.md) · [한국어](./README.ko.md)

# 정현수 | Backend & Data Engineer

건국대학교 컴퓨터공학부 · Seoul

백엔드와 AI 연동을 만드는 학생 개발자입니다. 구조를 단순하게 유지하려고 신경 씁니다. 요즘은 쓴 돈을 다른 선택과 비교해 보여 주는 [IfSave](https://www.ifsave.com)를 만들고 운영합니다.

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[실제 프로젝트 포트폴리오](https://jhsoo0211.github.io/) · [포트폴리오 · 한국어](https://app.notion.com/p/3c38a4915b1681819072c9ac96dbc358) · [Portfolio · English](https://app.notion.com/p/3d18a4915b16814886e2d840e3c6e322) · [Email](mailto:jhsoo0211@naver.com)

## 프로젝트

### IfSave 🔒

[ifsave.com](https://ifsave.com/) · [상세 프로젝트](https://jhsoo0211.github.io/projects/ifsave.html) · 2인 팀에서 백엔드·데이터·AI·인프라·기획

과거 소비에 쓴 돈을 주식이나 예금에 두었다면 지금 얼마가 됐을지 비교하면서 자신의 소비 이유와 기준을 돌아보는 금융 서비스입니다. 사용자 성향에 맞춘 AI 설명은 서버 계산값을 바탕으로 제공하며 영수증 OCR 결과는 확인 후 저장합니다. 내 그래프에서는 설문 답변과 개인 기준·목표를 연결해서 볼 수 있습니다.

<img src="https://ifsave.com/art/light/graph-wide-ko.webp" alt="현재 공개 내 그래프 예시 화면: 설문 답변, 개인 기준과 목표 연결" width="440"/>

[서비스 체험](https://ifsave.com/) · [1분 15초 최신 소개 영상 (저장소 접근권한 필요)](https://github.com/jhsoo0211/IfSave/blob/main/marketing/export/motion-v5-graph/IfSave_motion_graph_KO.mp4)

Java 21 · Spring Boot 3 · PostgreSQL 16 · 비공개 저장소

### DJ Bank · 거래배터리 (디딤)

`2026.10–12` · 더존비즈온 × 신한금융그룹 제주은행 미래내일 일경험 프로젝트 · 성과공유회 우수상 (12/21)

4인 팀장으로 기업 간 중개 모델의 라이선스·비용 제약을 검토하고, 당근마켓 매너온도에서 착안해 거래처 온도를 제안했습니다. 회계·자금 실무자 인터뷰를 거쳐 회수·지급일수, 거래 규모와 빈도로 거래처의 관리 우선순위를 판단하는 거래배터리 웹 PoC를 기획·구현하고 발표했습니다. 합성 거래 기록으로 시연하며 실제 은행·ERP 운영 연동이나 신용평가를 뜻하지 않습니다.

<img src="https://jhsoo0211.github.io/img/evidence/didim-dashboard.webp" alt="실제 거래배터리 PoC의 첫 화면, 합성 데이터" width="560"/>

[실제 PoC와 상세 화면](https://jhsoo0211.github.io/projects/didim.html)

[수상 기사](https://www.etnews.com/20261222000345)

### MyCo-Kit

균사체 기반 자원순환 STEAM 교육 키트 · Enactus Konkuk CTO·상품개발

흡음재 사업화 과정에서 성능시험·시공 실적의 제약을 확인하고 균사체 성장 경험을 교육 키트로 전환했습니다. 상품개발, 웹사이트, 사업계획서, 홍보와 판매에 참여했습니다. 팀은 와디즈 펀딩 845,900원(169%, 후원 87명)을 달성해 2026.10.07 성공 종료했습니다. U300 성장트랙과 모두의 창업 2기 등 선정.

<img src="https://jhsoo0211.github.io/img/evidence/mycokit-wadiz-20261228.webp" alt="와디즈 공개 대표 이미지와 최종 펀딩 성과" width="660"/>

[상세 프로젝트](https://jhsoo0211.github.io/projects/mycokit.html) · [와디즈 결과](https://www.wadiz.io/web/campaign/detail/414305) · [웹사이트](https://ornate-beignet-ae6be6.netlify.app/)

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

`2025.03–2025.08` · Android 11인 팀 프로젝트

루틴을 공유하는 앱 MORU를 만들었습니다. 제 PR 16개가 원본 팀 저장소에 병합됐습니다([기여 기록](https://github.com/jhsoo0211/KUIT_Refactory/blob/main/docs/CONTRIBUTIONS.md)). My Routine, Routine Feed, 검색, 프로필·팔로우, Navigation, 서버 API 연결, FCM 알림을 주로 맡았습니다. 2026년에는 개인 사본에서 네트워크 경계, 실패 상태 보존, 테스트, CI, 문서를 따로 보강했습니다.

## 그 밖의 작업

- [cv-panorama-stitching](https://github.com/jhsoo0211/cv-panorama-stitching): 1,000만 픽셀 메모리 예산을 둔 OpenCV 파노라마 스티칭 파이프라인과 회귀 테스트
- [MyCo-Kit 소스](https://github.com/jhsoo0211/Myco-Kit): 프로젝트 웹사이트 소스
- [Business Planner Skills](https://github.com/jhsoo0211/bussiness-planner-skills): 한국 창업지원사업의 PSST(Problem·Solution·Scale-up·Team) 사업계획서 작성을 돕는 스킬 18종. Claude Code와 Codex에 설치해 씁니다 ([English guide](https://github.com/jhsoo0211/bussiness-planner-skills/blob/main/README.en.md))

## 기술

- **Backend**: Java, Spring Boot, JPA, REST API, Python, FastAPI
- **Data**: PostgreSQL, SQLite, Flyway, FAISS, OpenCLIP
- **Reliability**: JUnit, pytest, Vitest, Playwright, GitHub Actions, lint/typecheck
- **Client integration**: TypeScript, Next.js, React, Kotlin, Jetpack Compose

## 학력

- `2025.03–현재` 건국대학교 컴퓨터공학부 (편입)

## 활동 기록

### 수상·인증

- `2026.12` **미래내일 일경험 성과공유회 우수상** — 더존비즈온 × 제주은행 DJ Bank 디딤팀 (팀장)
- `2026.11` **AX인재전쟁 상위 10% 인증** — 온라인 1회차 삼일PwC FDE 트랙
- `2026.07` **AX인재전쟁 1기 예선 상위 약 10% AI 인재 선정** — 6개 기업 공동 출제
- `2025.09` **현대불교신문 생성형 AI 콘텐츠 공모전 장려상**
- `2025.06` **KUIT 5기 해커톤 우수상** — KUmmiT 팀
- `2023.08` **부대 표창** — 군 복무 중 선박 업무 기록 관리 시스템 개발·운영

### 창업·사업화

- `2025.09–현재` **MyCo-Kit** (이전 Hush!Room) — CTO·상품개발, Enactus Konkuk
  - `2026.10` 와디즈 펀딩 **845,900원 달성(목표 169%, 후원 87명)**
  - `2026` 모두의 창업 2기 선정
  - `2026.07` 하나 소셜벤처 유니버시티 5기 수료
  - `2026.06` 학생 창업유망팀 U300+ 성장트랙·THE 와플 4기 선정
  - `2026.06–현재` 제품 웹사이트 제작·유지보수
  - `2026.04–06` Learning & Sharing 학습공동체
  - `2026.02` KU 창업클럽 5기
  - `2025.09–2026.02` KU 창업클럽 4기

### AI·개발 프로젝트

- `2026.12` **개인 온톨로지** — 경험·근거·맥락 연결 및 로컬 AI 업무 자동화
- `2026.10–12` **디딤 · DJ Bank** — 회계·자금 실무자 인터뷰 기반 거래배터리 웹 PoC
- `2026.09–12` **IfSave** — 건국대 드림학기, 금융 AI 서비스 기획·백엔드·AI·배포
- `2026.07` **BizPlan** — PSST 사업계획서 AI 스킬 [공개](https://github.com/jhsoo0211/bussiness-planner-skills) (최신 18개)
- `2026.06–11` **ReGrip** — 경기청년 갭이어, 스마트 손 재활 보조 기구
- `2026.06` **파노라마 스티칭** — OpenCV 이미지 처리 파이프라인
- `2026.05–06` **분산 공유 편집 프로그램** — 분산 상호배제·WebSocket 동기화
- `2026.03–현재` **MarkLens** — 졸업프로젝트, 상표 이미지 데이터 정제·유사도 검색
- `2026.03–06` **SleepCare** — 웨어러블 기반 적응형 수면 알람 IoT
- `2026.02–03` **업무 자동화** — Claude Code 기반 Excel 정리·문자 전송 도구
- `2025.03–08` **MORU** — KUIT Android 루틴 공유 앱, 팀 원본 PR 16개 병합

### 조직·교육·대외활동

- `2026.08` **KU 글로벌 스타트업 프런티어(GSF) 3기 선발**
- `2026.08` **Enactus HR AI·OKR 내부교육** — BizPlan 사용법·원출처 검증 시연
- `2026.05` **서울동아리 ON 선정** — Enactus Konkuk
- `2025.09–현재` **Enactus Konkuk HR** — 리크루팅·신입 교육 및 조직 운영
- `2025.08–12` **KT·ENA WeENA 서포터즈 1기** — 생성형 AI 영상 마케팅·웹예능 기획
- `2025.08–12` **건국대 인권서포터즈** — 포스터·SNS 콘텐츠 기획

[수상 및 대외활동 전체](https://jhsoo0211.github.io/#history)

> 프로젝트 상태와 검증 범위는 각 저장소와 프로젝트 문서를 따릅니다. 아직 검증하지 않은 운영·임상·법률 성능은 구현한 기능과 구분해 적었습니다.
