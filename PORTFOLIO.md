# Portfolio: Shivani Bitla

Full-stack developer in Hyderabad, India (open to relocation and remote). This page walks through the work on my GitHub in depth: what each project does, how it is built, the decisions behind it, and what I would do next. Each section links to the code.

**Contents**

1. [Professional experience](#professional-experience)
2. [Nx Angular + NestJS + Prisma starter](#1-nx-angular--nestjs--prisma-starter)
3. [75 Hard Tracker](#2-75-hard-tracker)
4. [Keys Music: Drive media queue player (React)](#3-keys-music-drive-media-queue-player-react)
5. [Spring Boot implementations](#4-spring-boot-implementations)
6. [Spark implementations](#5-spark-implementations)
7. [Google Auth Login](#6-google-auth-login)
8. [Angular mini apps: photo to PDF](#7-angular-mini-apps-photo-to-pdf)
9. [Signal-based forms](#8-signal-based-forms)
10. [Google Form + Analytics on a custom domain](#9-google-form--analytics-on-a-custom-domain)
11. [Certifications](#certifications)
12. [Skills matrix](#skills-matrix)

---

## Professional experience

### Software Developer, Cognizant (remote), 2021–2024

Client work for Google teams, mostly Angular frontends backed by Spring Boot and Google Cloud.

**Internship training**: joined through Cognizant's internship program, with training focused on **React**.

**Google Operations Center** (Sep 2023 – Apr 2024)
- Refactored a set of Angular mini-apps into enterprise-grade applications, working around legacy limitations.
- Replaced spreadsheet formulas with Google Apps Script, cutting a data-processing run from **4 minutes to 28 seconds**.
- Improved the ticket-tracking UI for real-time issue resolution and prioritisation.
- Presented best practices for Angular, Spring Boot and GCP adoption to the team.

**Google Ads** (May – Jun 2023)
- Scaled an internal project-management system from **1K to 100K users**, automating workflows and permissions.
- Built an **Ads Disapproval Tracker** that cut manual ad review time by **80%**.
- Analysed **20K+ ad reports** through the Ads API to guide budget allocation.

**Across projects**
- OAuth sign-in (Google, GitHub) and role-based access control.
- Chart.js dashboards for usage analytics and KPIs; WebSocket-driven live updates.
- Sentry and browser logging for faster frontend issue resolution.
- Agile delivery with product managers; mentored junior developers on code and documentation.

### Operations and technical consulting, MK Design Studios, Hyderabad

A management role at an early-stage design startup.
- Ran the company's LinkedIn presence end to end.
- Managed the company website and its web interface.
- Made the major decisions on technical consulting and on management at the company's early stage.

---

## 1. Nx Angular + NestJS + Prisma starter

**Repo:** [nx-angular-nest-starter](https://github.com/shivani-bitla/nx-angular-nest-starter) · **Status:** proof of concept

**What it is.** A reusable starting point for small full-stack apps: one Nx monorepo with an Angular 21 frontend, a NestJS 11 API, a shared types library, and PostgreSQL through Prisma, deployable with one Docker Compose command.

**Architecture**

```
web/      Angular 21 app            ─┐
api/      NestJS 11, /api prefix     ├─ share DTOs from shared/
shared/   DTOs and models           ─┘
prisma/   schema + migrations
infra/    Dockerfiles, Caddy config, Cloudflare Tunnel config

Production: Cloudflare Tunnel → Caddy :80 → web (static)
                                         → api :3000 → Postgres
```

**Decisions and why**
- **Monorepo with a shared library** so the API and UI compile against the same DTOs; a changed field breaks the build instead of failing at runtime.
- **Prisma** for typed queries and versioned migrations.
- **Caddy + Cloudflare Tunnel** to publish a home-hosted server with HTTPS and no open inbound ports.
- **Separate dev and prod Compose files**: dev runs Postgres in Docker with hot-reload apps; prod runs everything in containers.

**What I learned.** Ordering Prisma client generation before the API build in Docker, keeping secrets out of Compose files, and the Nx generator workflow for adding resources.

**Next.** JWT auth, CI (lint and test on push), and moving the remaining Postgres password into environment variables.

---

## 2. 75 Hard Tracker

**Repo:** [75Hard-angular-basic](https://github.com/shivani-bitla/75Hard-angular-basic) · **Live:** [75-hard-angular-basic.vercel.app](https://75-hard-angular-basic.vercel.app)

**What it is.** A habit-challenge tracker. Users sign in with Google, pick a start date and a task list, tick tasks off each day, and add friends to see each other's progress.

**Stack.** Angular 20 (standalone components, lazy routes, functional guard), AngularFire (Auth + Firestore), Firestore security rules, Vercel.

**How it works**
- One Firestore document per user (`users/{uid}`) holds the start date, task config and a `logs[date][taskId]` map, so a whole challenge loads in one read.
- New users get six default tasks and an onboarding step.
- Friends use sub-collections: a request is written to `users/{target}/friendRequests/{me}`; accepting writes both `friends` entries, making the link mutual, and clears the request.
- A functional route guard blocks `/dashboard` and `/friends` when signed out.

**Trade-offs.** Signed-in users can read all profiles so friend search works without a backend; a production version would add a search index and narrower rules.

**Deployment.** Vercel builds the Angular app with SPA rewrites so deep links like `/dashboard` survive a refresh.

---

## 3. Keys Music: Drive media queue player (React)

**Repo:** [keys-music](https://github.com/shivani-bitla/keys-music) · **Stack:** React 19, TypeScript, Vite, Vitest, Google Identity Services, Drive API v3, Service Worker

**What it is.** Link a Google Drive folder and every audio and video file in it becomes a queue that plays in one player. The focus is interaction quality: custom controls built to feel smooth.

**The custom controls.**
- **Logarithmic speed slider**, 0.25x to 4x: `rate = 0.25 * 16^t`, so 1x sits in the centre and equal distances are equal ratios. Soft detents at common speeds, fine keyboard steps (about 9% per press), and a frame-rate independent glide in log space so speed changes never click.
- **Step back / forward** (1/5/10/30 s): hold to scrub with x2/x4/x8 acceleration, frame stepping when paused. A seek scheduler keeps one seek in flight and always jumps to the latest target, so rapid steps stay smooth on streamed files and add up exactly.

**Architecture.**
- No backend. Google sign-in uses the GIS token model; the client ID lives in `.env.local`, never in the repo.
- `<video>` can't send an auth header, and Drive rejects tokens in URLs, so a **service worker** adds the Bearer header and forwards the browser's `Range` header. Drive answers 206 and native streaming and seeking keep working.
- A `PlayerController` class owns the media element and publishes snapshots to React through `useSyncExternalStore`; the playhead is drawn by an animation-frame loop writing transforms, outside React.
- Queue as a pure reducer (repeat, shuffle that keeps the current track, reorder), Media Session for OS media keys, full keyboard and screen reader support.

**Testing.** 63 Vitest + Testing Library tests (scale maths, ramp with a fake clock, seek scheduler with a fake media element, queue, Drive API with mocked fetch, slider and step button behaviour). The Drive streaming path was checked end to end in Chrome with Playwright, using a stubbed sign-in and routed Drive responses.

**Trade-offs.** Listing a folder needs the restricted `drive.readonly` scope, which is fine in Testing mode but needs Google verification for a public launch; the Google Picker (`drive.file`) path is the planned alternative.

**Docs.** Written design-first: [product, design, UX, accessibility, snippets and interview notes](https://github.com/shivani-bitla/keys-music/tree/main/docs).

---

## 4. Spring Boot implementations

**Repo:** [spring-boot-implementations](https://github.com/shivani-bitla/spring-boot-implementations) · **Status:** active

**What it is.** A series of small, tested Spring Boot projects in Java 21, one concept per folder.

**task-api (done).** A REST CRUD API with Spring Boot 4.2, Spring Data JPA, Bean Validation and H2.
- `GET/POST/PUT/DELETE /api/tasks`, request validation (blank title → 400), and a custom exception for missing ids (→ 404).
- A request record (`TaskRequest`) keeps the API contract separate from the JPA entity.
- MockMvc integration tests cover create/read, validation and not-found paths.

**Roadmap.** JWT security with roles, PostgreSQL with Flyway and Docker Compose, and event publishing with Spring for Apache Kafka.

---

## 5. Spark implementations

**Repo:** [spark-implementations](https://github.com/shivani-bitla/spark-implementations) · **Status:** active

**What it is.** Apache Spark projects in PySpark 4.3, written so the transformations can be unit-tested.

**sales-analytics (done).** A batch job over a sales CSV.
- Reads with an explicit schema instead of inference, for predictable types.
- Pure transformation functions (`transforms.py`) are kept apart from I/O (`job.py`).
- Reports: revenue by region; revenue per month and category with each category's **share of the month** (window function); top products ranked with **`dense_rank`**.
- Writes each report as Parquet. pytest runs against a `local[1]` SparkSession.

**Roadmap.** Structured Streaming with watermarks, Spark SQL ETL over a star schema, and Delta Lake upserts.

---

## 6. Google Auth Login

**Repo:** [google-auth-login](https://github.com/shivani-bitla/google-auth-login)

A minimal, readable reference for Google sign-in in a standalone Angular 20 app with AngularFire: a login page that opens the Google popup, a dashboard that shows `currentUser$`, sign-out, and a guard that redirects to `/login` when signed out. It is the pattern I reused in the 75 Hard Tracker.

---

## 7. Angular mini apps: photo to PDF

**Repo:** [angular-mini-apps](https://github.com/shivani-bitla/angular-mini-apps)

Small single-purpose Angular 21 apps. The first converts an image to a PDF in the browser with jsPDF: it scales the image to fit an A4 page while keeping its aspect ratio, centres it, and lets the user name the file. No server involved.

---

## 8. Signal-based forms

**Repo:** [advance-form-signals](https://github.com/shivani-bitla/advance-form-signals) · **Status:** in progress

Practice with Angular 21's signal-based forms using a typed animal dataset. The typed model (enums for diet, social structure, conservation status) and the data-loading service are done; the form and dashboard UI are next. Tests run on Vitest.

---

## 9. Google Form + Analytics on a custom domain

**Repo:** [google-form-and-google-analytics-custom-domain](https://github.com/shivani-bitla/google-form-and-google-analytics-custom-domain)

A static survey page that embeds a Google Form, tracks visits with Google Analytics 4, and deploys to GitHub Pages on a custom domain through a GitHub Actions workflow.

---

## Certifications

Udemy courses completed alongside work.

| Course | Instructor | Completed | |
|---|---|---|---|
| Complete Angular 11 Ultimate Guide | Harsha Vardhan | Oct 2023 | [verify](https://ude.my/UC-39b71cba-9ae3-41fc-8986-8a549231855c) |
| Microservices: Designing Highly Scalable Systems | Sean Campbell | Oct 2023 | [verify](https://ude.my/UC-b2bc8edf-2e0b-4c5d-ac75-4023dfa3f055) |
| Design Microservices Architecture with Patterns & Principles | Mehmet Ozkaya | Oct 2023 | [verify](https://ude.my/UC-f4a94b96-5ad0-416d-a8f2-5fbded680efd) |
| Modern Java (Learn Java 8 features) | Pragmatic Code School | Sep 2022 | [verify](https://ude.my/UC-d2e4c6fe-b641-449f-95d4-56a75d10553e) |
| Relational Database Design | Ben Brumm | Jun 2022 | [verify](https://ude.my/UC-4f2d6204-bd07-4e20-adac-efd1a65e8668) |

---

## Skills matrix

| Area | Tools | Where to see it |
|---|---|---|
| Frontend | Angular 20/21 (standalone, signals, guards), React 19 (hooks, useSyncExternalStore), TypeScript, RxJS, SCSS/Less, Chart.js | 75 Hard Tracker, mini apps, signal forms; React: Keys Music |
| Backend | Spring Boot 4, Spring Data JPA, NestJS 11, Prisma, REST design, validation | spring-boot-implementations, nx starter |
| Data | Apache Spark (PySpark), window functions, Parquet, Google Apps Script, Ads API | spark-implementations; Cognizant |
| Auth | Firebase Auth, Google/GitHub OAuth, route guards, RBAC | google-auth-login, 75 Hard; Cognizant |
| Databases | PostgreSQL, Firestore, H2 | nx starter, 75 Hard, task-api |
| DevOps | Docker Compose, Caddy, Cloudflare Tunnel, Vercel, GitHub Actions/Pages, GCP, Firebase Hosting | nx starter, 75 Hard, custom-domain site |
| Testing | JUnit 5 + MockMvc, pytest, Vitest + Testing Library, Playwright, Karma/Jasmine | task-api, sales-analytics, Keys Music, signal forms |

**Contact:** [LinkedIn](https://www.linkedin.com/in/bitlashivani/)
