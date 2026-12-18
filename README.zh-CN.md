<div align="center">

<h1>iKindle</h1>

<p><strong>全栈跨平台电子书阅读与书城平台</strong></p>

<p>集 Java 21 Spring Boot 后端服务、React 19 + Ant Design 6 管理后台与 Flutter 多端阅读客户端于一体，完整覆盖电子书管理、书架同步、多端阅读与订单支付。</p>

<p>
  <img src="https://img.shields.io/badge/Backend-Java_21_%2B_Spring_Boot_3.2-6DB33F?style=flat-square" alt="Java 21 + Spring Boot 3.2" />
  <img src="https://img.shields.io/badge/Admin-React_19_%2B_Vite_8_%2B_AntD_6-61DAFB?style=flat-square" alt="React 19 + Vite 8 + Ant Design 6" />
  <img src="https://img.shields.io/badge/Client-Flutter-02569B?style=flat-square" alt="Flutter" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/ikindle?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a> ·
  <a href="#社区与开源协议">社区与协议</a>
</p>

<br />

<img src="screenshot.png" width="880" alt="iKindle 客户端界面预览" />

</div>

---

## 核心亮点

- **Flutter 跨平台阅读器（`mobile/`）** — 基于 Riverpod、GoRouter、Hive 本地持久化与 WebView 打造，全面覆盖 **iOS、Android、macOS、Windows 与 Web**。
- **React 19 现代化管理后台（`admin/`）** — 采用 Vite 8、TypeScript、Ant Design 6、TanStack Query 与 Zustand，高效管理图书库、用户与订单。
- **Java 21 高可靠后端（`backend/`）** — 基于 Spring Boot 3.2.3、PostgreSQL 16、Redis / Redisson、QueryDSL 类型安全查询、MapStruct、阿里云 OSS 与 JWT 认证。
- **书城、书架与订单闭环** — 涵盖分类发现、书名/作者检索、个人书架同步与完整订单流转能力。
- **一键本地启停与 K8s 部署编排** — 提供 `start.sh` 同时拉起前后端开发环境，并在 `deploy/` 内置完整的 Docker 与 Kubernetes 清单。

---

## 快速上手

### 环境要求

- **Java** `21+` & **Maven** `3.9+`
- **Node.js** `20+`
- **PostgreSQL** `16+` & **Redis** `7.2+`
- **Flutter** `3.41+`（`Dart ^3.11.5`，用于运行客户端）

### 启动本地环境

```bash
# 1. 克隆仓库
git clone https://github.com/caixy-plus/ikindle.git
cd ikindle

# 2. 一键同时启动后端（:8080）与管理后台（:3000）
./start.sh

# 或分别启动各子模块：
cd backend && mvn spring-boot:run            # Spring Boot 后端服务
cd admin && npm install && npm run dev        # React 管理后台
cd mobile && flutter pub get && flutter run   # Flutter 阅读客户端
```

---

## 开发者参考

详细部署说明与 QueryDSL 用法见 [docs/deployment.md](docs/deployment.md) 与 [docs/querydsl-guide.md](docs/querydsl-guide.md)。

<details>
<summary><b>系统架构概览</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Mobile["Flutter 客户端 (mobile/)"] -->|"REST API + JWT"| Backend["Spring Boot 3.2 后端 (backend/)"]
  Admin["React 19 + AntD 6 管理后台 (admin/)"] -->|"REST API + JWT"| Backend
  Backend --> PG["PostgreSQL 16 + QueryDSL"]
  Backend --> Redis["Redis 7.2 / Redisson"]
  Backend --> OSS["阿里云 OSS"]
```

</details>

<details>
<summary><b>目录结构</b></summary>

```text
ikindle/
├── backend/         # Java 21 + Spring Boot 3.2.3 + PostgreSQL + Redis + QueryDSL + Aliyun OSS
├── admin/           # React 19 + Vite 8 + TypeScript + Ant Design 6 + TanStack Query + Zustand
├── mobile/          # Flutter 多端阅读应用（Riverpod、GoRouter、Hive、WebView）
├── deploy/          # Docker 与 Kubernetes 部署清单（Postgres、Redis、Backend、Admin、Ingress）
├── docs/            # 部署指南、QueryDSL 指南、原型图与系统设计稿
└── start.sh         # 本地后端（:8080）与管理后台（:3000）联动启动脚本
```

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/ikindle/issues)
- 欢迎通过 Issue 和 Pull Request 参与贡献！

基于 [MIT License](LICENSE) 开源。
