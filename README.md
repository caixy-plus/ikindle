<div align="center">

<h1>iKindle</h1>

<p><strong>Full-Stack Cross-Platform E-Book Reading &amp; Store Platform</strong></p>

<p>Complete e-book ecosystem uniting a Java 21 Spring Boot backend, a React 19 + Ant Design 6 admin dashboard, and a multi-platform Flutter reader across iOS, Android, macOS, Windows, and Web.</p>

<p>
  <img src="https://img.shields.io/badge/Backend-Java_21_%2B_Spring_Boot_3.2-6DB33F?style=flat-square" alt="Java 21 + Spring Boot 3.2" />
  <img src="https://img.shields.io/badge/Admin-React_19_%2B_Vite_8_%2B_AntD_6-61DAFB?style=flat-square" alt="React 19 + Vite 8 + Ant Design 6" />
  <img src="https://img.shields.io/badge/Client-Flutter-02569B?style=flat-square" alt="Flutter" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/ikindle?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a> ·
  <a href="#community--license">Community</a>
</p>

<br />

<img src="screenshot.png" width="880" alt="iKindle Flutter Reader Interface" />

</div>

---

## Highlights

- **Cross-Platform Flutter Reader (`mobile/`)** — Built with Riverpod, GoRouter, Hive local persistence, WebView OAuth, and responsive layouts targeting **iOS, Android, macOS, Windows, and Web**.
- **Modern React 19 Admin Panel (`admin/`)** — Powered by Vite 8, TypeScript, Ant Design 6, TanStack Query, and Zustand for book catalog, order, and user management.
- **High-Integrity Spring Boot Backend (`backend/`)** — Java 21 + Spring Boot 3.2.3 backed by PostgreSQL 16, Redis / Redisson, QueryDSL type-safe queries, MapStruct DTOs, Aliyun OSS storage, and JWT authentication.
- **Bookshelf, Catalog & Order Sync** — Supports book search, category discovery, personal bookshelves, reading state sync, and order workflows end to end.
- **One-Command Local Launch & K8s Manifests** — Includes `start.sh` for spinning up backend and admin services together, plus Docker and Kubernetes manifests under `deploy/`.

---

## Quick Start

### Prerequisites

- **Java** `21+` & **Maven** `3.9+`
- **Node.js** `20+`
- **PostgreSQL** `16+` & **Redis** `7.2+`
- **Flutter** `3.41+` (`Dart ^3.11.5`, for the client app)

### Start Services Locally

```bash
# 1. Clone the repository
git clone https://github.com/caixy-plus/ikindle.git
cd ikindle

# 2. Launch backend + admin dev stack together
./start.sh

# Or run each module individually:
cd backend && mvn spring-boot:run            # API server on :8080
cd admin && npm install && npm run dev        # Admin console on :3000
cd mobile && flutter pub get && flutter run   # Flutter reader client
```

---

## For Developers

Detailed environment setup and query patterns are documented in [docs/deployment.md](docs/deployment.md) and [docs/querydsl-guide.md](docs/querydsl-guide.md).

<details>
<summary><b>Architecture Overview</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Mobile["Flutter Client (mobile/)"] -->|"REST API + JWT"| Backend["Spring Boot 3.2 Backend (backend/)"]
  Admin["React 19 + AntD 6 Admin (admin/)"] -->|"REST API + JWT"| Backend
  Backend --> PG["PostgreSQL 16 + QueryDSL"]
  Backend --> Redis["Redis 7.2 / Redisson"]
  Backend --> OSS["Aliyun OSS"]
```

</details>

<details>
<summary><b>Project Structure</b></summary>

```text
ikindle/
├── backend/         # Java 21 + Spring Boot 3.2.3 + PostgreSQL + Redis + QueryDSL + Aliyun OSS
├── admin/           # React 19 + Vite 8 + TypeScript + Ant Design 6 + TanStack Query + Zustand
├── mobile/          # Flutter client (Riverpod, GoRouter, Hive, SharedPreferences, WebView)
├── deploy/          # Docker & Kubernetes manifests (Postgres, Redis, Backend, Admin, Ingress)
├── docs/            # Deployment guide, QueryDSL guide, prototypes & system designs
└── start.sh         # Combined local startup script for backend (:8080) & admin (:3000)
```

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/ikindle/issues)
- Pull requests are welcome!

Licensed under the [MIT License](LICENSE).
