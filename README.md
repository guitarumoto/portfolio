# Portfolio — Guilherme Tarumoto

Full stack developer (~5 years, remote) — **PHP / Laravel** back-ends and modern **React / TypeScript / Next.js** front-ends, with a strong focus on **AI-assisted development** (MCP servers and agent workflows, always behind human review and automated tests).

Most of my strongest work lives in private/company repositories. This page documents those projects — **scope, architecture and decisions**, no proprietary code shared — so the work is visible without exposing client code.

📫 [LinkedIn](https://www.linkedin.com/in/guilherme-tarumoto) · [guitarumoto@gmail.com](mailto:guitarumoto@gmail.com) · [github.com/guitarumoto](https://github.com/guitarumoto)

---

## 🏥 Integra — ERP (in production)

A multi-module ERP for **technical assistance of medical equipment** — service orders, inventory, clients and invoices — built end to end and **running in production**.

- **Role:** end-to-end ownership — requirements, back-end, front-end, deploy and maintenance.
- **Back-end:** Laravel 11 / PHP 8.2 — JWT auth, repository pattern, file storage on AWS S3.
- **Front-end:** React + TypeScript — Redux for state, TanStack Query for server state.
- **Quality:** end-to-end test coverage with Playwright.
- **Key decisions / trade-offs:**
  - Repository pattern to isolate domain logic from Eloquent — keeps the multi-module domain (service orders, inventory, billing) testable and swappable.
  - JWT over session auth so the React SPA and potential future clients share one stateless API.
  - TanStack Query to push caching/invalidation to the client and keep the API thin.

```mermaid
flowchart LR
  U[User] --> SPA[React + TypeScript SPA<br/>Redux · TanStack Query]
  SPA -->|JWT / REST| API[Laravel 11 API<br/>Repository pattern]
  API --> DB[(MySQL)]
  API --> S3[(AWS S3<br/>files & documents)]
  API -. Playwright E2E .-> SPA
```

---

## 🎛️ 3D Configurator

A **real-time, in-browser 3D product configurator** — customers configure products visually and see the result rendered live.

- **Role:** built from scratch.
- **Front-end / 3D:** Next.js + React + **Three.js (WebGL)**.
- **Infra:** deployed on the **edge** with Cloudflare Workers + D1.
- **AI pipeline:** the 3D models themselves are produced by an **agent pipeline** — automating asset generation that would otherwise require manual 3D modeling.
- **Key decisions / trade-offs:**
  - Edge deploy (Workers + D1) to keep configuration state and assets close to the user — low latency for an interactive 3D experience.
  - An agent pipeline for model generation so the catalog scales without a manual modeling bottleneck (human review gates the output).

```mermaid
flowchart LR
  C[Customer] --> APP[Next.js + React<br/>Three.js / WebGL]
  APP -->|edge| CF[Cloudflare Workers + D1]
  subgraph AI[AI asset pipeline]
    AG[Agent orchestration] --> MOD[3D models]
  end
  MOD --> APP
  AG -. human review .-> MOD
```

---

## 🛒 Sales Hub

A **multi-client sales platform** that centralizes and streamlines the sales process for different kinds of commerce. (Engenheiro de Software II @ Before)

- **Role:** back-end APIs — new features, integrations with client APIs and AWS services, unit tests, with a focus on performance.
- **Stack:** PHP / Laravel · MySQL · Redis · MongoDB · AWS · Docker · Vue.js.
- **Key decisions / trade-offs:** Redis caching and a polyglot data layer (MySQL + MongoDB) to keep a multi-tenant sales flow responsive under load.

---

## 🌍 Instala — Leroy Merlin (DevelCode)

Integration of the **Brazilian back-end with an international front-end** on the "Convergência" project, working with **Capgemini (France)** — with **English in daily use**.

- **Role:** back-end developer.
- **Stack:** Java / Spring Boot · React · MySQL · microservices architecture · CI/CD on GitLab.
- **Highlight:** day-to-day work in English across a distributed international team.

---

## 🧪 Preven (Concordia Labs)

Evolution of the **Preven** web application as a freelancer.

- **Stack:** Python / Django.

---

## ⚙️ Tech Stack

**Languages:** PHP · TypeScript · JavaScript · Java · Python
**Frameworks:** Laravel · React · Next.js · Vue · Spring Boot · Node.js · Django
**Data:** MySQL · MongoDB · Redis
**DevOps / Cloud:** Docker · AWS · Cloudflare (Workers / D1) · Git · Linux
**AI / Automation:** MCP (Model Context Protocol) servers · agent orchestration · LLM-assisted development (human review + automated tests as guardrails)

---

<sub>🎓 Technologist in Systems Analysis and Development (ADS) — UTFPR, 2023–2026 · 💼 Full Stack Developer &amp; Co-founder @ HaruCode · Open to remote roles (Brazil &amp; international, fluent English).</sub>
