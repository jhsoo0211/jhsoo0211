[English](./README.md) · [한국어](./README.ko.md)

# JEONGHYEONSU | Backend & Data Engineer

Computer Science & Engineering at Konkuk University · Seoul, Korea

I'm a student developer who builds backend systems and AI integrations, and I try to keep their structure simple. Right now I build and run [IfSave](https://www.ifsave.com), a service that compares what you spent with what the same money would be worth somewhere else.

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[Live Portfolio](https://jhsoo0211.github.io/) · [Portfolio · English](https://app.notion.com/p/3d18a4915b16814886e2d840e3c6e322) · [포트폴리오 · 한국어](https://app.notion.com/p/3c38a4915b1681819072c9ac96dbc358) · [Email](mailto:jhsoo0211@naver.com)

## Projects

### IfSave 🔒

[ifsave.com](https://ifsave.com/en) · [Case study](https://jhsoo0211.github.io/projects/ifsave.html) · Backend, data, AI, product planning and infrastructure in a team of two

IfSave compares past spending with hypothetical stock and deposit alternatives. Users can reflect on the circumstances of spending and save their own rules and goals. The current service includes profile-based AI explanations grounded in server calculations, receipt OCR with user confirmation, and a My Graph view linking survey answers, rules, and goals.

<img src="https://ifsave.com/art/light/graph-wide-en.webp" alt="Current English My Graph public example, showing links among profile answers, personal rules and goals" width="440"/>

[Current public demo](https://ifsave.com/en) · [75-second English explainer (repository access required)](https://github.com/jhsoo0211/IfSave/blob/main/marketing/export/motion-v5-graph/IfSave_motion_graph_EN.mp4)

Java 21 · Spring Boot 3 · PostgreSQL 16 · private repository

### DJ Bank · Transaction Battery

`2026.10–12` · Didim team, DOUZONE Bizon × Jeju Bank (Shinhan Financial Group) work-experience project · Excellence Award, 21 Dec 2026

As team lead, I helped translate accounting and treasury users' needs into a transaction-history-based web PoC. I proposed a counterparty status indicator after reviewing the cost and licensing constraints of an intermediary model. The team implemented a three-level battery for prioritizing counterparties and reviewing the reasons for changes. I contributed to feature/data planning, web prototyping, and the final presentation. The demo uses synthetic data, not live banking integration or a credit score.

<img src="https://jhsoo0211.github.io/img/evidence/didim-dashboard.webp" alt="Transaction Battery prototype dashboard with synthetic data" width="560"/>

[Interactive PoC](https://jhsoo0211.github.io/projects/didim.html)

[Award coverage (Korean)](https://www.etnews.com/20261222000345)

### MyCo-Kit

Mycelium-based circular-economy STEAM education kit · CTO and product development, Enactus Konkuk

After testing the feasibility of an acoustic-material concept, the team pivoted toward a kit that lets children grow and shape mycelium. I contributed to product development, web, business planning, and marketing. The team raised KRW 845,900 on WADIZ (169% of target; 87 backers), successfully closed on October 7, 2026. Selected for U300 Growth Track and 모두의 창업 cohort 2.

<img src="https://jhsoo0211.github.io/img/evidence/mycokit-wadiz-20261228.webp" alt="Public WADIZ product image and final crowdfunding result" width="660"/>

[Case study](https://jhsoo0211.github.io/projects/mycokit.html) · [WADIZ result](https://www.wadiz.io/web/campaign/detail/414305) · [Website](https://ornate-beignet-ae6be6.netlify.app/)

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

`2025.03–2025.08` · Android project, team of eleven

We built MORU, an app for sharing routines. 16 of my pull requests were merged into the original team repository ([contribution log](https://github.com/jhsoo0211/KUIT_Refactory/blob/main/docs/CONTRIBUTIONS.md)). I mainly worked on My Routine, Routine Feed, search, profiles and follows, navigation, API integration and FCM notifications. In 2026 I went back to my own copy and improved its network boundaries, failure-state handling, tests, CI and documentation.

## Other work

- [cv-panorama-stitching](https://github.com/jhsoo0211/cv-panorama-stitching): an OpenCV panorama-stitching pipeline with a 10-million-pixel memory budget and regression tests
- [MyCo-Kit source](https://github.com/jhsoo0211/Myco-Kit): project website and source code
- [Business Planner Skills](https://github.com/jhsoo0211/bussiness-planner-skills): 18 skills for writing Korean startup-support business plans in the PSST format (Problem, Solution, Scale-up, Team). They install in Claude Code and Codex ([English guide](https://github.com/jhsoo0211/bussiness-planner-skills/blob/main/README.en.md))

## Stack

- **Backend**: Java, Spring Boot, JPA, REST API, Python, FastAPI
- **Data**: PostgreSQL, SQLite, Flyway, FAISS, OpenCLIP
- **Reliability**: JUnit, pytest, Vitest, Playwright, GitHub Actions, lint/typecheck
- **Client integration**: TypeScript, Next.js, React, Kotlin, Jetpack Compose

## Education & activities

- `2025.03–Present` B.S. in Computer Science & Engineering, Konkuk University (transfer)
- 2026: DJ Bank team Excellence Award; two AX Talent War Top 10% results (July multi-company prelim, November Samil PwC FDE online round); IfSave Dream Semester; ReGrip Gyeonggi Youth Gap Year; MyCo-Kit U300 Growth Track, The Waffle cohort 4, Hana Social Venture University cohort 5, and 모두의 창업 cohort 2.
- 2025: KT·ENA WeENA supporters cohort 1; Modern Buddhist Newspaper AI content contest encouragement award; KUIT hackathon Excellence Award.
- [Full awards and external activities](https://jhsoo0211.github.io/#history)

> Project status and test scope follow each project's repository and documents. Where production, clinical or legal performance hasn't been verified, I keep it separate from what's implemented.
