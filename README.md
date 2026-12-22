# Hi, I'm Ahmed Alrubaiee 👋

Computer Science student specializing in **Backend Engineering**, **System Architecture**, and **System Design**—building reliable, well-tested, and production-ready systems end-to-end across web, mobile, desktop, and applied computer vision.

---

## About Me

- 🏗️ **Backend & Systems First:** I focus on designing clean domain boundaries, relational data models, concurrency-safe transactions, and predictable REST APIs—primarily with **Laravel 13 (PHP 8)**, **CodeIgniter**, and **PostgreSQL 18**.
- 🧩 **System Design & Reliability:** Comfortable taking a complex business workflow from requirements and **ADRs** through schema design, state machines, immutable records, background workers, caching/security boundaries, and operational runbooks.
- 🐳 **Infrastructure & Quality Engineering:** Experienced with **Docker Compose**, **Nginx**, **Linux deployment templates (`systemd`, `Supervisor`, `PHP-FPM`, `logrotate`)**, automated testing, and strict **GitHub Actions** CI quality gates.
- 🌐 **Full-Stack Delivery When Needed:** Shipping accessible, responsive frontends (**Nuxt 4 / Vue 3**, plain JavaScript, native CSS tokens, RTL/BiDi), cross-platform mobile apps (**Flutter & Dart** + **Supabase**), desktop systems (**C# WinForms** + **SQL Server**), and applied CV (**Python**, **PyTorch**, **YOLO11**).

---

## 🌟 Flagship Project

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/maeen-logo-inverse.svg">
    <img src="./assets/maeen-logo.svg" alt="Maeen — Yemeni Freelancing Platform" width="240">
  </picture>
</p>

### Maeen (مَعين) — Full-Stack Freelancing Platform *(Private repository)*

My flagship system: a production-style, **Arabic RTL-first** marketplace engineered around real-world multi-role workflows, strict invariants, and operational readiness. *(Source code and proprietary feature details remain private; below is the architectural and engineering overview.)*

| Desktop — Dark Theme | Desktop — Light Theme |
| :---: | :---: |
| <img src="./assets/maeen-home-dark.png" alt="Maeen Desktop Homepage — Dark Theme" width="100%"> | <img src="./assets/maeen-home-light.png" alt="Maeen Desktop Homepage — Light Theme" width="100%"> |

| Mobile RTL — Dark Theme | Mobile RTL — Light Theme |
| :---: | :---: |
| <img src="./assets/maeen-mobile-dark.png" alt="Maeen Mobile Homepage — Dark Theme" width="230"> | <img src="./assets/maeen-mobile-light.png" alt="Maeen Mobile Homepage — Light Theme" width="230"> |

**Core Stack:** `Laravel 13` · `PHP 8.3+/8.4` · `PostgreSQL 18` · `Nuxt 4` · `Vue 3 (JavaScript)` · `Docker Compose` · `Nginx` · `GitHub Actions`

| Backend PHP Files | Frontend Files | PG Migrations | Backend Test Suites | Frontend Test Files | E2E Browser Scripts | Markdown Docs | Docker Services |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **352** | **385** | **55** | **52** | **46** | **11** | **114** | **7** |

#### High-Level Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/maeen-architecture-dark.svg">
    <img src="./assets/maeen-architecture-light.svg" alt="Maeen High-Level System Architecture" width="100%">
  </picture>
</p>

#### System Design & Architecture
- **Layered Modular Monolith:** Enforces strict unidirectional boundaries on the backend (`Request Validation → Controller → Domain Action/Service → Model → API Resource`) and frontend (`Pages → Feature Modules → Composables → API Client`), keeping business rules isolated, auditable, and testable.
- **Database Engineering & Invariants:** **55 incremental PostgreSQL migrations** built around normalized relational modeling, explicit constraints, row-level locking strategies for concurrency safety, and integer minor-unit financial modeling to eliminate floating-point drift.
- **Stateful Workflows & Immutability:** Multi-stage lifecycle transitions backed by policy snapshotting—ensuring historical agreements remain immutable even when platform rules evolve later.
- **Security by Design:** Stateful session authentication with CSRF protection (Laravel Sanctum), strict server-side RBAC, least-privilege account provisioning, 5 custom HTTP middleware layers, and isolated private file handling.
- **Zero-Bloat Frontend & BiDi Craft:** Deliberate **Nuxt 4 / Vue 3** SPA using plain JavaScript and native CSS design tokens (no unnecessary runtime/framework overhead), dark/light themes, mobile-first Arabic RTL layout, proper BiDi isolation for mixed Arabic/English content, and explicit loading/empty/error states.
- **Engineering Governance (`AGENTS.md`):** Formal repository rules and automated guardrails enforcing stack discipline, PostgreSQL migration safety, documentation sync, and RTL/UX standards for consistent AI-assisted delivery without sacrificing quality.

#### Production Operations & Reliability
- **Containerized Topology:** **7-container Docker Compose** setup isolating the reverse proxy, frontend, API, migration runner, background queue worker, and scheduled jobs—each wired with explicit healthchecks.
- **Linux Deployment Templates (`deploy/`):** Production-ready templates for **`systemd` services & timers** (web, queue worker, scheduler, **automated backups**, **monitoring**, and **failure alerting**), **`Supervisor`**, **`Nginx`**, **`PHP-FPM` / `php.ini` tuning**, **`logrotate`**, and PostgreSQL (`pg_service`, `pgpass`) configs.
- **Operational Tooling:** **13 custom CLI (`Artisan`) commands** supporting administration, maintenance, and controlled provisioning outside public HTTP endpoints.

#### Testing Strategy & CI Quality Gates
Every push and pull request is gated by a multi-job **GitHub Actions** pipeline verifying correctness across code, UI, infrastructure scripts, and documentation:
- **Backend & Isolated DB Testing:** **52 PHPUnit test suites** verifying authorization boundaries, workflow transitions, and invariants (including isolated PostgreSQL verification), plus repo-wide PHP syntax linting.
- **Frontend, SSR & Browser E2E Checks:** **46 Node unit test files**, **11 automated Python browser quality scripts** covering layout/dialogs/access/journeys, a dedicated **public SSR verification check**, Prettier formatting, JS/Vue source rules, and Nuxt production bundle builds.
- **Contract Document Renderer Tests:** Automated renderer test suite executed in CI with Chromium installed.
- **Code & Ops Hygiene:** Automated **PHPDoc, JSDoc, and Vue `@component` coverage gates**, unit tests for **operations scripts**, and unit tests for the **Markdown documentation link checker** itself.

#### Documentation-First Engineering (`114` CI-Verified Docs)
Documentation is treated as a first-class engineering deliverable governed by a written documentation policy and automated link/sync checks in CI:

| Documentation Area | Count | Focus |
| :--- | :---: | :--- |
| **Central Guides (`docs/`)** | **61** *(7,400+ lines)* | Architecture, API specs, database conventions, security, SEO, ADRs, product specs & operational runbooks *(plus 7 SRS artifacts)* |
| **Frontend Feature Guides** | **28** | Co-located READMEs per feature/layer explaining UI responsibilities, flows & tests |
| **Backend Module Guides** | **22** | Co-located READMEs per domain module covering boundaries, request paths & invariants |
| **Root Engineering Guides** | **3** | Onboarding, setup & mandatory engineering standards |
| **Total Markdown Docs** | **114** | Verified automatically in CI (`documentation-and-scripts` job) |

---

## Featured Public Projects

### [RentRide — Car Rental App](https://github.com/Abo-7omaid/car_rental)
Cross-platform **Flutter & Dart** mobile application built as a final-year CS project with a **Supabase (PostgreSQL)** backend.
- Email/password, Google OAuth 2.0, and biometric authentication (`local_auth`)
- Live catalog, booking workflow with relational queries, and local push notifications
- Offline favorites (**SQLite / `sqflite`**), cached profile state (**Hive**), and PostgreSQL Row Level Security (RLS)

### [Automated Road Damage Detection (YOLO11)](https://github.com/Abo-7omaid/Road-Damage-Detection-YOLO11)
Applied computer vision project using **YOLO11s** (**PyTorch** / Ultralytics) to classify 5 types of road damage on a US-filtered subset of **RDD2022**, exported to **ONNX** for edge deployment. *(Overview & benchmark write-up.)*
- Reported validation metrics (Epoch 49): **mAP@50: `0.5489`** · **mAP@50-95: `0.3054`** · **Precision: `0.6085`** · **Recall: `0.5170`**

### [SlotMaster — Appointment Booking System](https://github.com/Abo-7omaid/slotmaster)
**PHP 8 & MySQL** appointment booking platform with a normalized 6-table schema and OOP service classes.
- Booking wizard, dynamic slot availability, **Chart.js** analytics, customer CRM, notifications polling API, and report export
- `password_hash()` / `password_verify()`, session-guarded endpoints, and PDO access layer

### [Clinic Management System](https://github.com/Abo-7omaid/clinic_system2)
Multi-role **PHP & MySQL** clinic operations platform covering Admin, Doctor, Reception, and Patient portals over a **26-table** relational schema.

### Other Public Repositories
- **[Flower.](https://github.com/Abo-7omaid/Flowers)** — Responsive floral boutique landing page built purely with HTML5 & CSS3 (zero JS).
- **[NeonTodo](https://github.com/Abo-7omaid/NeonTodo)** — Lightweight task manager with neon glassmorphism UI and `localStorage` persistence.
- **[EcommerceApp](https://github.com/Abo-7omaid/EccomerceApp)** — Early C# WinForms (`.NET Framework 4.7.2`) + LocalDB lab starter.

---

## Other Private & Academic Projects

- **Electronics Inventory Management System** *(Private — team project)* — Desktop application built with **C# WinForms**, **SQL Server LocalDB**, **Guna.UI2**, and **CuoreUI**, featuring product management, sales/invoicing, suppliers, real-time stock tracking, and SQL triggers.
- **Training Management System** *(Private — collaborative)* — **CodeIgniter (PHP)** system with database-backed permission architecture and multi-language support.
- **Clinic Management System — CodeIgniter Edition** *(Private)* — Structured **CodeIgniter (PHP)** rebuild of clinic management workflows.
- **Yemenia Airways Online Booking System (YAOBS)** *(Academic / unlinked)* — Multi-role system design covering Passengers, Managers, CSRs, Admin, and CAA (flight search, booking, seat selection, payment, complaints).
- **Coffee Shop Website** *(Earlier web project / unlinked)* — Clean, theme-focused responsive website built with HTML, CSS, and JavaScript.

---

## Tech & Tools

- **Backend & Architecture:** PHP 8, Laravel 13, Sanctum, CodeIgniter, REST API Design, Modular Monoliths, RBAC, Background Queues & Scheduling
- **Databases & Data Integrity:** PostgreSQL 18, MySQL, SQL Server, Oracle APEX, Supabase, SQLite, Hive
- **Operations, Testing & CI/CD:** Docker, Docker Compose, Nginx, Linux (`systemd`, `Supervisor`, `PHP-FPM`, `logrotate`), Git, GitHub Actions, PHPUnit, Node Test Runner, Browser E2E Checks
- **Frontend & Mobile:** JavaScript, Nuxt 4, Vue 3, HTML5, CSS3 (RTL/BiDi Design Tokens), Flutter, Dart
- **Desktop & Systems Languages:** C#, C# WinForms (Guna.UI2, CuoreUI), C, C++, Python
- **AI / Computer Vision:** PyTorch, Ultralytics YOLO11, ONNX

---

## Connect with Me

- **GitHub:** [github.com/Abo-7omaid](https://github.com/Abo-7omaid)
- **Email:** aalrubaiee19@gmail.com

---

*“Code is like coffee — it keeps me awake and makes life better.”*
