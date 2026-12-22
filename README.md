# Hi, I'm Ahmed Alrubaiee 👋

Computer Science student and **full-stack software engineer** focused on **system design**, scalable web architecture, database engineering, cross-platform mobile development, desktop software, and applied computer vision.

---

## About Me

- 🎓 Computer Science student passionate about turning complex business workflows into clean, maintainable, and well-documented software.
- 🏗️ Experienced across the full stack: **Frontend (Nuxt 4 / Vue 3, HTML/CSS/JS)**, **Backend (Laravel 13, CodeIgniter, PHP 8)**, and **Databases (PostgreSQL 18, MySQL, SQL Server, Oracle APEX)**.
- 🐳 Hands-on with **containerized architecture** (Docker Compose, Nginx), **automated testing**, and **CI/CD quality gates** (GitHub Actions).
- 📱 Building cross-platform mobile apps with **Flutter & Dart** and **Supabase**.
- 🤖 Applying deep learning and computer vision with **Python**, **PyTorch**, and **YOLO11**.
- 🖥️ Experienced in desktop management applications with **C# WinForms** and **SQL Server**.

---

## 🌟 Flagship Project

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/maeen-logo-inverse.svg">
    <img src="./assets/maeen-logo.svg" alt="Maeen — Yemeni Freelancing Platform" width="240">
  </picture>
</p>

### Maeen (مَعين) — Full-Stack Freelancing Platform *(Private repository)*

My flagship project: a production-style, **Arabic RTL-first** full-stack web platform built around real-world multi-role marketplace workflows. *(Source code and proprietary feature details are kept private; highlights below focus on architecture and engineering practices.)*

| Desktop — Dark Theme | Desktop — Light Theme |
| :---: | :---: |
| <img src="./assets/maeen-home-dark.png" alt="Maeen Desktop Homepage — Dark Theme" width="100%"> | <img src="./assets/maeen-home-light.png" alt="Maeen Desktop Homepage — Light Theme" width="100%"> |

| Mobile RTL — Dark Theme | Mobile RTL — Light Theme |
| :---: | :---: |
| <img src="./assets/maeen-mobile-dark.png" alt="Maeen Mobile Homepage — Dark Theme" width="230"> | <img src="./assets/maeen-mobile-light.png" alt="Maeen Mobile Homepage — Light Theme" width="230"> |

**Core Stack:** `Laravel 13` · `PHP 8.3+/8.4` · `Nuxt 4` · `Vue 3 (JavaScript)` · `PostgreSQL 18` · `Docker Compose` · `Nginx` · `GitHub Actions`

#### High-Level Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/maeen-architecture-dark.svg">
    <img src="./assets/maeen-architecture-light.svg" alt="Maeen High-Level System Architecture" width="100%">
  </picture>
</p>

#### System Design & Engineering Highlights
- **Layered Modular Monolith:** Strict separation of concerns on the backend (`Request Validation → Controller → Domain Action/Service → Model → API Resource`) and frontend (`Pages → Feature Modules → Composables → API Client`), keeping business logic testable and isolated from transport/UI layers.
- **Database Engineering & Data Integrity:** **55 incremental PostgreSQL migrations** designed with normalized relational modeling, explicit constraints, row-level locking strategies for concurrency safety, and integer minor-unit financial modeling to prevent precision errors.
- **Stateful Workflows & Immutability:** Multi-stage approval and lifecycle transitions designed so historical agreements and policy snapshots remain immutable even when system settings evolve over time.
- **Security by Design:** Stateful session authentication with CSRF protection (Laravel Sanctum), strict server-side role-based access control (RBAC), least-privilege account provisioning, and explicit separation of private user artifacts.
- **Decoupled Operations & Deployment:** **7-container Docker Compose** architecture separating the reverse proxy, frontend, API, database migration job, background queue worker, and scheduled tasks—complete with service healthchecks.
- **Frontend Craft & Accessibility:** Component-driven **Nuxt 4 / Vue 3** SPA using native CSS design tokens, responsive mobile-first RTL layouts (dark & light themes), and consistent loading, empty, and error states across every view.

#### Testing, CI/CD & Documentation-First Engineering
- **Automated Testing:** Dedicated **backend (PHPUnit — 50+ test suites)** and **frontend (Node test runner — 45+ test files)** covering authorization boundaries, workflow transitions, data integrity, and UI logic, including isolated PostgreSQL test verification.
- **CI Quality Gates:** **GitHub Actions** pipeline running automated documentation consistency checks, linting/formatting checks, and backend/frontend test suites on every push and pull request.
- **114 Markdown Documentation Files (CI-verified):** Treated as a first-class deliverable alongside code—governed by a formal documentation policy and automated link/sync checks so docs never drift out of date:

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
- Live catalog, date-picker booking flow, booking history, and local push notifications
- Offline favorites (**Hive**), encrypted session caching (`flutter_secure_storage`), and PostgreSQL Row Level Security (RLS)

### [Automated Road Damage Detection (YOLO11)](https://github.com/Abo-7omaid/Road-Damage-Detection-YOLO11)
Applied computer vision project using **YOLO11s** (**PyTorch** / Ultralytics) to classify 5 types of road damage on a US-filtered subset of **RDD2022**, exported to **ONNX** for edge deployment. *(Overview & benchmark write-up.)*
- Reported validation metrics (Epoch 49): **mAP@50: `0.5489`** · **mAP@50-95: `0.3054`** · **Precision: `0.6085`** · **Recall: `0.5170`**

### [SlotMaster — Appointment Booking System](https://github.com/Abo-7omaid/slotmaster)
**PHP 8 & MySQL** appointment booking platform for service businesses.
- Step-by-step booking wizard, dynamic availability calculation, **Chart.js** analytics, **Flatpickr** scheduling, customer CRM, notifications, and CSV export
- PDO prepared statements, bcrypt password hashing, and XSS protection

### [Clinic Management System](https://github.com/Abo-7omaid/clinic_system2)
Multi-role **PHP, MySQL, HTML, CSS, and JavaScript** web system covering admin, doctor, reception, and patient workflows.

### Other Public Repositories
- **[Flower.](https://github.com/Abo-7omaid/Flowers)** — Responsive floral boutique website built with HTML5 & CSS3.
- **[NeonTodo](https://github.com/Abo-7omaid/NeonTodo)** — Minimal Todo web app with a neon glassmorphism UI (HTML, CSS, JS).
- **[EcommerceApp](https://github.com/Abo-7omaid/EccomerceApp)** — Early C# WinForms desktop starter connected to a local database.

---

## Other Private & Academic Projects

- **Electronics Inventory Management System** *(Private — team project)* — Desktop application built with **C# WinForms**, **SQL Server LocalDB**, **Guna.UI2**, and **CuoreUI**, featuring product management, sales/invoicing, suppliers, real-time stock tracking, and SQL triggers.
- **Training Management System** *(Private — collaborative)* — **CodeIgniter (PHP)** system with database-backed permission architecture and multi-language support.
- **Clinic Management System — CodeIgniter Edition** *(Private)* — Structured **CodeIgniter (PHP)** rebuild of clinic management workflows.
- **Yemenia Airways Online Booking System (YAOBS)** *(Academic / unlinked)* — Multi-role system design covering Passengers, Managers, CSRs, Admin, and CAA (flight search, booking, seat selection, payment, complaints).
- **Coffee Shop Website** *(Earlier web project / unlinked)* — Clean, theme-focused responsive website built with HTML, CSS, and JavaScript.

---

## Tech & Tools

- **Languages:** PHP, JavaScript, Dart, Python, C#, C, C++, SQL, HTML, CSS
- **Frameworks & Platforms:** Laravel 13, CodeIgniter, Nuxt 4, Vue 3, Flutter
- **Databases & BaaS:** PostgreSQL 18, MySQL, SQL Server, Oracle APEX, Supabase, Hive
- **AI / Computer Vision:** PyTorch, Ultralytics YOLO11, ONNX
- **Desktop UI:** C# WinForms, Guna.UI2, CuoreUI
- **Architecture, DevOps & Testing:** Docker, Docker Compose, Nginx, Git, GitHub, GitHub Actions, PHPUnit, Node Test Runner

---

## Connect with Me

- **GitHub:** [github.com/Abo-7omaid](https://github.com/Abo-7omaid)
- **Email:** aalrubaiee19@gmail.com

---

*“Code is like coffee — it keeps me awake and makes life better.”*
