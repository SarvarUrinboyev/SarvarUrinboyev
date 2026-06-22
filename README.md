# Sarvar Urinboyev

**Senior Full-Stack Engineer — Java/Spring Boot · React Native · Next.js · DevOps**

I design, build, and operate production systems end to end. My flagship work is two **live, production** platforms for the Uzbekistan market — a four-client ride-hailing platform and a multi-tenant POS SaaS — each backed by a hardened Spring Boot service, a real test suite, versioned database migrations, and full observability. I work across the entire stack: backend (Java 17/21, Spring Boot 3), mobile (React Native/Expo, Flutter), web (Next.js 14, React, Vite), and DevOps (Docker, Nginx, GitHub Actions, VPS).

> Most of my code comments and commit messages are in Uzbek (my product language); architecture and APIs below are described in English.

---

## Flagship Production Systems

### TEZGO / TEZYOL — Ride-Hailing Platform (live)
A full ride-hailing platform for the Uzbek market, built as a monorepo with **four coordinated clients on one backend**: a passenger app and a driver app (React Native / Expo SDK 54), plus a combined admin + operator dispatch panel (Next.js 14 App Router). Passengers book and track rides live; drivers accept trips and run a taximeter; human operators dispatch from a web panel; admins manage tariffs, promos, withdrawals, and analytics.

**Backend (Spring Boot 3 / Java 17):**
- ~16K LOC across **11 controllers exposing 138 REST endpoints**, 37 services, 15 JPA entities/repositories
- **35+ Flyway migrations** — real, evolving production schema
- Custom **matching + pricing engine**: weighted proximity/activity scoring, surge pricing, timezone-aware automatic night-fare windows, and a full taximeter lifecycle (pause/resume waiting-fee, idempotent finish)
- Real-time dispatch and live location over **WebSocket / STOMP**
- **227 tests across 50 suites**, including a JWT penetration test, an operator privilege-isolation test, and trip-ownership guards — run in CI against real PostgreSQL + Redis containers
- Hardened: stateless JWT (access + refresh), Redis-backed OTP + IP rate limiting (Bucket4j), fail-closed token blacklist, full OWASP security-header set, role-segregated authorization (DRIVER / PASSENGER / ADMIN / OPERATOR)
- Observability: Sentry, Prometheus/Micrometer, Actuator health, correlation-id filter; k6 load tests scripted for 1000–2000 req/s
- **Multi-job GitHub Actions CI**: backend tests on Postgres 16 + Redis 7 service containers, frontend `tsc` checks, hardcoded-secret scan, and docker-compose validation

**Tech:** Java 17 · Spring Boot 3 (Web, Security, Data JPA, WebSocket, Redis) · PostgreSQL · Flyway · Redis · Kafka · Next.js 14 · React 18 + TypeScript · React Native 0.81 / Expo SDK 54 · Docker · Nginx · GitHub Actions · k6 · Payme/Click + Eskiz SMS

---

### SavdoPRO — Multi-Tenant POS SaaS (live at savdopro.uz)
A production cloud point-of-sale platform for Uzbek retail shops (sales/kassa, inventory, customer-debt, IMEI/device lifecycle, fiscalization, reporting), delivered across **web, Electron desktop kiosk, and a mobile app** on a shared Spring Boot 3 / Java 21 backend, with a **separate licensing/billing microservice** (Click/Payme).

- ~68K LOC; **324 backend Java files** (33 controllers, 95 services, 57 entities) plus a 59-file license server
- **307 automated tests** (215 backend + 92 license-server), gated in CI on every push/PR
- **47 Flyway migrations**; **35 tagged releases** (v1.4 → v2.3) over 145 conventional commits
- **Database-layer multi-tenancy done right:** Hibernate `@Filter` row-level security auto-activated by a **fail-closed AOP aspect** that refuses to run a query unscoped rather than risk leaking cross-tenant data — plus a consolidated multi-shop view mode
- Security: `JwtService` refuses to boot on a weak/placeholder secret; API-key auth filter for the public API; per-tenant rate limiting; WebSocket auth interceptor; admin audit log; all secrets externalized via `${ENV}`
- Public REST API with **API keys + OpenAPI docs + webhooks**, AI sales-anomaly detection, national-catalogue (MXIK) barcode auto-fill
- Ops maturity: docker-compose deploy, scripted VPS provisioning, Postgres backup cron + restore drill, Prometheus/Sentry

**Tech:** Java 21 · Spring Boot 3.3 · PostgreSQL · Flyway · Hibernate `@Filter` multi-tenancy · React 18 + Vite · Electron 33 (auto-update) · Flutter/Dart + React Native/Expo mobile · Docker · GitHub Actions · Click/Payme + Telegram + Eskiz SMS

---

## Selected Engineering Highlights

- **Concurrency-safe dispatch** — JPA optimistic locking (`@Version`) on the trip state machine eliminates the double-assign race that breaks most taxi-dispatch implementations.
- **Senior mobile architecture** — the SavdoPRO mobile client (React Native 0.85 / Expo SDK 56, ~8.3K LOC, 36 screens) uses **coalesced refresh-token concurrency control** (N parallel 401s trigger one refresh), per-request AbortController timeouts tuned for real Uzbekistan→Frankfurt latency, automatic HTTP→HTTPS migration, and a from-scratch ESC/POS Bluetooth thermal-receipt engine.
- **Security as a first-class concern** — BCrypt(12), OWASP response headers, stateless JWT with refresh, multi-layer Redis/Bucket4j rate limiting, fail-closed token blacklist, and automated penetration tests (brute-force, IDOR, JWT-tamper, SQL-injection, rate-limit) across both flagship backends.
- **Regulatory awareness** — UZ personal-data-law (Buyruq No. 3478) consent-record logging built into both platforms.

---

## Breadth

Beyond the two flagships, I build across domains: **AI / quantitative trading systems** (ai-trading-bot, atlas-kvant-tahlilchi, stock_cognition_os, alpha_nexus), a **chemistry-education app** (ChemAcademy / Kimyo), and several **Telegram bots** — 20+ repositories in total.

---

## Tech Stack

**Backend:** Java 17/21 · Spring Boot 3 (Web, Security, Data JPA, WebSocket, AOP) · PostgreSQL · Flyway · Redis · Kafka · Hibernate
**Mobile:** React Native · Expo (SDK 54/56) · Flutter / Dart · EAS Build + OTA
**Web:** Next.js 14 · React 18 · TypeScript · Vite · Electron
**Security / Infra:** JWT · BCrypt · OWASP headers · Bucket4j · Docker · Nginx · GitHub Actions · k6 · Prometheus · Sentry
**Integrations:** Payme · Click · Eskiz SMS · Telegram Bot · FCM

---

## Contact

- GitHub: [@SarvarUrinboyev](https://github.com/SarvarUrinboyev)
- Email: _add your preferred contact email_
- Location: Uzbekistan · Languages: Uzbek, English

*Open to senior full-stack and backend engineering roles.*
