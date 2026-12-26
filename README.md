# Hi, I'm Luigi Fernández 👋

**Full Stack Developer · DevOps & CI/CD · Systems Engineering (USFX)**  
📍 Bolivia — Open to Remote & Relocation

I build maintainable web applications, modular backends, and automated deployment pipelines with **TypeScript, NestJS, PostgreSQL, Angular, Vue.js, Docker, and CI/CD**. I care deeply about **Clean Architecture, automated testing, and application security** (OAuth 2.0/PKCE, HttpOnly JWT, API hardening, least-privilege database design).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luigi-fernandez-cabrera)
[![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)](https://gitlab.com/4lefernandezc)
[![Email](https://img.shields.io/badge/Email-luigiferca%40gmail.com-1A365D?style=flat-square&logo=gmail&logoColor=white)](mailto:luigiferca@gmail.com)

---

### Featured Open Source

#### 🎵 [mirlo](https://github.com/4lefernandezc/mirlo) — Lightweight Desktop Client for YouTube Music (`12★`)
> **Stack:** Tauri · Rust · JavaScript · WebView2 / WebKitGTK · GitHub Actions CI/CD
- Cross-platform desktop client without a Node.js runtime, shipping native OS media integrations (**Windows SMTC** & **Linux MPRIS**), Discord Rich Presence, **20 modular extensions** (5-band audio equalizer, synced lyrics, custom themes), and a verified built-in auto-updater.
- Automated multi-platform release pipeline via **GitHub Actions** producing `.exe`, `.msi`, `.zip`, `.AppImage`, and `.deb` artifacts.

---

### Selected Production & Architectural Case Studies
*(Client and enterprise repositories are private; architectural highlights below)*

| Project | Domain & Role | Architecture, DevOps & Security Highlights |
|---|---|---|
| **10Minds E-Learning Platform** | Full Stack Developer *(Jul–Dec 2026)* | NestJS 12 modular monolith + Angular 22; PostgreSQL 17 (**10 domain schemas**, `btree_gist`, SHA-256 file metadata); Clean Architecture Identity & Auth (**Google OAuth 2.0 state+PKCE**, HttpOnly JWT, atomic tokens); **231 backend + 70 frontend tests** running on **Docker Compose & GitLab CI**. |
| **Routly SaaS** | Personal R&D *(Microservices)* | Multi-tenant fleet, routes & reservations platform using **NestJS API Gateway + RabbitMQ microservices** + PostgreSQL + Vue 3; **multi-stage Docker**, **Nginx TLS** reverse proxy, and **GitHub Actions CI/CD** publishing to GHCR with automated VPS deploy. |
| **Comercial Franco** | Production Client System | Commercial sales, quoting, overdue credit collections, returns & inventory platform (**NestJS, Vue.js, SQL**) hardened with Helmet, strict CORS whitelist, rate limiting, JWT, and automated security checks. |
| **Multi-Branch POS & Veta Minera** | SaaS Prototypes | Multi-branch POS & mining lot-traceability systems (**Angular 22 / Vue 3 + NestJS + PostgreSQL**) featuring RBAC, least-privilege DB role separation (`db:rol-api`), and CI integration testing. |

---

### Core Tech Stack

- **Backend & Architecture:** TypeScript · Node.js · NestJS · Express · REST · GraphQL (Apollo) · RabbitMQ · Clean Architecture · Python
- **Frontend:** Angular · Vue.js (Pinia) · Astro · Tailwind CSS · Angular Material
- **Databases & Testing:** PostgreSQL · TypeORM · MySQL · Vitest · Supertest · Cypress
- **DevOps, Cloud & Security:** Docker · Docker Compose · GitHub Actions · GitLab CI · Nginx (TLS) · Linux (Ubuntu VPS) · Cloudflare R2 · Vercel · Render · Railway · OAuth 2.0 (PKCE) · HttpOnly JWT · Rust / Tauri

---

### Currently Focused On
- 🎓 Defending my Systems Engineering graduation project (Jan 2027)
- ☁️ Deepening Infrastructure as Code (**Terraform**) & **AWS** cloud fundamentals
- 🔐 Strengthening **AppSec / DevSecOps** practices alongside Full Stack & Backend engineering
