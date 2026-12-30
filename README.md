[English](./README.md) · [한국어](./README.ko.md)

# JEONGHYEONSU | Backend & Data Engineer

Computer Science & Engineering at Konkuk University · Seoul, Korea

I'm a student developer who builds backend systems and AI integrations, and I try to keep their structure simple. Right now I build and run [IfSave](https://www.ifsave.com), a service that compares what you spent with what the same money would be worth somewhere else.

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[Portfolio · English](https://app.notion.com/p/3d18a4915b16814886e2d840e3c6e322) · [포트폴리오 · 한국어](https://app.notion.com/p/3c38a4915b1681819072c9ac96dbc358) · [Email](mailto:jhsoo0211@naver.com)

## Projects

### IfSave 🔒

[ifsave.com](https://www.ifsave.com) · [Case Study](https://app.notion.com/p/3b78a4915b16814c8ed3fcb9389ae8a4) · Backend, data, AI and infrastructure in a team of two

IfSave shows what a purchase would be worth today if the money had gone into another asset. When you save a purchase, the server fixes how much of each asset it could have bought, then uses later prices to work out the opportunity cost. You can compare against 60 assets (30 Korean, 30 US) and enter purchases by hand, by CSV or from a receipt photo. Six AI personas explain the result, but the LLM never calculates the numbers.

Java 21 · Spring Boot 3 · PostgreSQL 16 · private repository

### DJ Bank · Transaction Battery

`2026.10–12` · Didim team, DOUZONE Bizon × Jeju Bank (Shinhan Financial Group) work-experience project · Excellence Award, 21 Dec 2026

I helped translate accounting and treasury users' needs into an ERP transaction-history-based account management web PoC. I worked on feature/data planning, HTML prototyping, and the final presentation. The three-level battery helps staff prioritize counterparties, review changes and their reasons, and prepare follow-up actions. This is a prototype, not a deployed banking integration or credit score.

[Award coverage (Korean)](https://www.etnews.com/20261222000345)

### [MarkLens](https://github.com/davinida/marklens/tree/develop)

Graduation project · Data infrastructure and backend in a team of three

MarkLens is an educational and research web service that rates how easily a trademark could be confused with existing ones, based on appearance, sound, meaning and goods. I collected and cleaned the KIPRIS data and connected OpenCLIP embeddings (512D) and FAISS Top-K search to PostgreSQL and FastAPI.

Python 3.11 · FastAPI · OpenCLIP · FAISS · PostgreSQL

### [Distributed Shared Editor](https://github.com/jhsoo0211/distributed-systems-team7)

[Demo](https://www.youtube.com/watch?v=CVRLt1_CdIM) · Distributed systems course project, team of two

An editor where several people work on the same document. I implemented Ricart–Agrawala mutual exclusion, with Lamport clocks deciding the order of requests, along with REQUEST/REPLY/HELD/RELEASE handling and WebSocket sync. People who join late get the current session.

Java 17 · Spring Boot · JPA · H2 · STOMP/SockJS

### [ReGrip](https://github.com/jhsoo0211/ReGrip)

A web prototype that turns hand rehabilitation exercises into games. I connected four Canvas games to a `DataService` layer that can switch between `localStorage` and REST. Sessions and XP are saved on the device first, so records survive when you're offline.

FastAPI · SQLAlchemy · Vanilla JS · Canvas 2D · software/simulation validation

### [KUIT Android Portfolio](https://github.com/jhsoo0211/KUIT_Refactory)

`2025.03–2025.08` · Android project, team of four

We built MORU, an app for sharing routines. 16 of my pull requests were merged into the original team repository ([contribution log](https://github.com/jhsoo0211/KUIT_Refactory/blob/main/docs/CONTRIBUTIONS.md)). I mainly worked on My Routine, Routine Feed, search, profiles and follows, navigation, API integration and FCM notifications. In 2026 I went back to my own copy and improved its network boundaries, failure-state handling, tests, CI and documentation.

## Other work

- [cv-panorama-stitching](https://github.com/jhsoo0211/cv-panorama-stitching): an OpenCV panorama-stitching pipeline with a 10-million-pixel memory budget and regression tests
- [MyCo-Kit](https://github.com/jhsoo0211/Myco-Kit): a React/TypeScript website for a circular-economy STEAM kit made from used mushroom substrate ([Live](https://ornate-beignet-ae6be6.netlify.app/))
- [Business Planner Skills](https://github.com/jhsoo0211/bussiness-planner-skills): 18 skills for writing Korean startup-support business plans in the PSST format (Problem, Solution, Scale-up, Team). They install in Claude Code and Codex ([English guide](https://github.com/jhsoo0211/bussiness-planner-skills/blob/main/README.en.md))

## Stack

- **Backend**: Java, Spring Boot, JPA, REST API, Python, FastAPI
- **Data**: PostgreSQL, SQLite, Flyway, FAISS, OpenCLIP
- **Reliability**: JUnit, pytest, Vitest, Playwright, GitHub Actions, lint/typecheck
- **Client integration**: TypeScript, Next.js, React, Kotlin, Jetpack Compose

## Education & activities

### Education

- B.S. in Computer Science & Engineering, Konkuk University (senior, in progress)

### Awards

- `2026.12` **Excellence Award, Future Work Experience project showcase** (team) · DOUZONE Bizon next-generation finance track, leader of the Didim team ([coverage, Korean](https://www.etnews.com/20261222000345))
- `2025.09` **Encouragement Prize, Hyundae Bulgyo Newspaper Generative AI Content Contest**
- `2025.06` **Excellence Award, KUIT 5th Hackathon** (team) · KUmmiT
- `2023` **Commendation during military service** · built and ran a record-keeping system with a colleague

### Selections & recognition

- `2026.11` Certified top 10%, AX Talent War Online Round 1 (Samil PwC)
- `2026.08` Selected for the KU Global Startup Frontier (GSF) · CES 2027 visit planned
- `2026.08` Selected for Konkuk University's Dream Semester · IfSave
- `2026.07` Top 10% in the AX Talent War 1st edition preliminaries, named an "AI Talent"
- `2026.06` Selected for the Gyeonggi Youth Gap Year program · ReGrip
- `2026.06` Selected for the U300 Growth Track and THE Waffle 4th cohort (team) · MyCo-Kit

### Activities

- `2025.09–Present` MyCo-Kit, CTO and product development · the team's Wadiz crowdfunding closed at KRW 845,900, 169% of its goal, with 87 backers ([campaign](https://www.wadiz.io/web/campaign/detail/414305))
- `2025.09–Present` Enactus Konkuk, HR division lead · recruiting, onboarding, and in-house training on AI and OKRs
- `2025.09–2026` KU Startup Club, 4th and 5th cohorts
- `2026.07` Completed Hana Social Venture University, 5th cohort
- `2025.08–2025.12` KT·ENA supporters WeENA, 1st cohort · web variety show planning and a generative AI teaser
- `2025.08–2025.12` Konkuk University Human Rights Supporters · safety training manual, posters and social media content
- `2025.03–2025.08` KUIT, Android · MORU

### Certification

- Engineer Information Processing (정보처리기사), Korean national technical qualification

> Project status and test scope follow each project's repository and documents. Where production, clinical or legal performance hasn't been verified, I keep it separate from what's implemented.
