# Sarvar Urinboyev

### Senior Full-Stack & AI Engineer

`Java / Spring Boot` · `Python / AI` · `React / Next.js` · `React Native / Expo` · `PostgreSQL` · `Docker`

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-72f6b1?style=for-the-badge&logo=github)](https://sarvarurinboyev.github.io/portfolio/)
[![Portfolio CI](https://img.shields.io/github/actions/workflow/status/SarvarUrinboyev/portfolio/quality.yml?branch=main&style=for-the-badge&label=Portfolio%20CI)](https://github.com/SarvarUrinboyev/portfolio/actions)
[![SavdoPRO CI](https://img.shields.io/github/actions/workflow/status/SarvarUrinboyev/savdopro/ci.yml?branch=main&style=for-the-badge&label=SavdoPRO%20CI)](https://github.com/SarvarUrinboyev/savdopro/actions)
[![TezGo CI](https://img.shields.io/github/actions/workflow/status/SarvarUrinboyev/tezgo-backend/ci.yml?branch=main&style=for-the-badge&label=TezGo%20CI)](https://github.com/SarvarUrinboyev/tezgo-backend/actions)
[![Mobile CI](https://img.shields.io/github/actions/workflow/status/SarvarUrinboyev/savdopro-mobile/quality.yml?branch=master&style=for-the-badge&label=Mobile%20CI)](https://github.com/SarvarUrinboyev/savdopro-mobile/actions)
[![SlopGuard CI](https://img.shields.io/github/actions/workflow/status/SarvarUrinboyev/slopguard/slopguard.yml?branch=main&style=for-the-badge&label=SlopGuard%20CI)](https://github.com/SarvarUrinboyev/slopguard/actions)

## Qisqacha

Men backend, web, mobil ilova, AI va infratuzilmani yagona mahsulot sifatida loyihalab, productiongacha olib boradigan full-stack muhandisman. Asosiy ishlarim O‘zbekiston bozori uchun yaratilgan retail/POS, transport, ta’lim va AI platformalaridir.

Muhandislik yondashuvim:

- xavfsizlik va tenant isolation — arxitekturaning birinchi qismi;
- test, migration, CI va observability — mahsulotning majburiy qismi;
- biznes talabini API, ma’lumotlar modeli va foydalanish tajribasiga to‘liq bog‘lash;
- proprietary kod va real foydalanuvchi ma’lumotlarini public portfoliodan ajratish.

**Portfolio:** [sarvarurinboyev.github.io/portfolio](https://sarvarurinboyev.github.io/portfolio/)

---

## Engineering profile

| Yo‘nalish | Amaliy tajriba |
|---|---|
| Backend | Java 17/21, Spring Boot 3, FastAPI, REST, WebSocket/STOMP, JWT, RBAC |
| Data | PostgreSQL, Flyway, Hibernate/JPA, pgvector, Redis, multi-tenancy |
| Web | Next.js, React, TypeScript, Vite, Electron |
| Mobile | React Native, Expo, Flutter/Dart, offline-aware API clients |
| AI | LLM orchestration, RAG, embeddings, multimodal flows, trust-weighted retrieval |
| DevOps | Docker, Nginx, GitHub Actions, VPS deployment, backups, Prometheus, Sentry |
| Quality | Unit/integration/security tests, type checking, linting, CI quality gates |

---

## Flagship systems

### SavdoPRO — multi-tenant retail/POS platform

Retail bizneslari uchun savdo, kassa, ombor, qarzdorlik, IMEI/device lifecycle, hisobot va fiskal integratsiyalarni birlashtirgan platforma.

- Spring Boot 3 / Java 21 backend, React web, Electron desktop va mobil client
- Hibernate filter + fail-closed AOP orqali database-level tenant isolation
- Flyway migratsiyalari, audit log, API-key auth, JWT, rate limiting
- Click/Payme, Telegram, SMS va public API/webhook integratsiyalari
- backend va licensing service uchun avtomatlashtirilgan testlar va CI

**Public evidence:** [full-stack repository](https://github.com/SarvarUrinboyev/savdopro) · [mobile client](https://github.com/SarvarUrinboyev/savdopro-mobile)

### TezGo / TezYol — real-time mobility platform

Yo‘lovchi va haydovchi mobil ilovalari, operator/admin dispatch panel hamda bitta real-time backendni bog‘laydigan transport platformasi.

- Spring Boot REST API va WebSocket/STOMP live tracking
- matching/pricing engine, trip state machine va taximeter lifecycle
- JWT access/refresh, role isolation, Redis-backed OTP/rate limiting
- PostgreSQL/Flyway, Docker, monitoring va CI
- passenger, driver, operator va admin oqimlari

**Public evidence:** [backend repository](https://github.com/SarvarUrinboyev/tezgo-backend)

### MexanikAI — AI vehicle diagnostics

O‘zbekiston bozoridagi avtomobillar uchun ko‘p tilli diagnostika yordamchisi. Simptom, DTC va media asosida ehtimoliy sabablar, tekshirish tartibi va manbalarni beradi.

- Python 3.12, FastAPI, aiogram, LangGraph, PostgreSQL/pgvector, Redis
- RAG, multimodal input va trust-weighted knowledge retrieval
- **826 unit tests**, **11/11 offline smoke checks**, Ruff va mypy quality gates
- source code proprietary va private; portfolio’da faqat sanitizatsiya qilingan case study berilgan

### ChemAcademy — education and certification platform

13 tilli web/mobile kimyo ta’limi, real 3D molekulalar, server-side baholash, imtihon va tekshiriladigan sertifikatlar platformasi.

- Next.js 15, Spring Boot 3 / Java 21, Expo/React Native
- Python chemistry engine with RDKit/Open Babel
- curriculum-agnostic canonical topic model
- IGCSE, AP, IB, DTM va IChO yo‘nalishlari

---

## Public code for technical review

| Repository | Nima ko‘rsatadi |
|---|---|
| [SlopGuard](https://github.com/SarvarUrinboyev/slopguard) | Security-focused Node.js CLI + GitHub Action, tests va CI |
| [SavdoPRO](https://github.com/SarvarUrinboyev/savdopro) | Full-stack Java/React/Electron retail platform |
| [SavdoPRO Mobile](https://github.com/SarvarUrinboyev/savdopro-mobile) | React Native mobile architecture va API integration |
| [TezGo Backend](https://github.com/SarvarUrinboyev/tezgo-backend) | Spring Boot backend, auth, dispatch va real-time architecture |
| [Portfolio](https://github.com/SarvarUrinboyev/portfolio) | Secure public case studies va responsive frontend |

---

## Selected engineering decisions

- **Fail-closed multi-tenancy:** tenant context bo‘lmasa query bajarilmaydi.
- **Concurrency-safe state transitions:** optimistic locking orqali double-assignment va duplicate finish holatlari bloklanadi.
- **Coalesced token refresh:** parallel `401` javoblari faqat bitta refresh request yaratadi.
- **Versioned data evolution:** production schema o‘zgarishlari Flyway migrations orqali boshqariladi.
- **Security gates:** hardcoded-secret scanning, JWT tamper/IDOR/rate-limit testlari va CI checks.
- **Graceful degradation:** AI provider yoki embedding xizmati ishlamasa, mahsulot nazoratli fallback bilan davom etadi.

---

## Secure disclosure

Public repolarda production credential, private key, customer data va ichki deployment konfiguratsiyasi saqlanmaydi. Tijoriy yoki proprietary loyihalar source kodi private qoladi; texnik baholash uchun sanitizatsiya qilingan arxitektura, test natijalari va nazoratli access taqdim etiladi.

---

## English summary

Senior full-stack and applied-AI engineer building production-minded systems across backend, web, mobile, data, and infrastructure. My work emphasizes secure architecture, automated tests, versioned database evolution, observability, and reliable delivery—not isolated demos.

**Location:** Uzbekistan

**Languages:** Uzbek, English

**Contact:** [GitHub profile](https://github.com/SarvarUrinboyev)
