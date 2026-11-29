# Mehedi IT Solution — Enterprise Cloud SaaS & Full-Stack Engineering Studio

> **High-Speed, Offline-First Edge SaaS & Commercial Web Platforms** — Chattogram & Dhaka, Bangladesh | **[mehediit.com](https://mehediit.com)** | Hotline / WhatsApp: **`01788326333`**

[![Website](https://img.shields.io/badge/Website-mehediit.com-7C3AED?style=flat-square)](https://mehediit.com)
[![Cloudflare Workers](https://img.shields.io/badge/Edge-Cloudflare%20Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![Offline-First PWA](https://img.shields.io/badge/Architecture-Offline--First%20PWA-7C3AED?style=flat-square)](https://web.dev/progressive-web-apps/)
[![Lead Architect](https://img.shields.io/badge/Lead%20Engineer-Md%20Mehedi%20Sheikh-0F172A?style=flat-square&logo=github)](https://github.com/mdmehedisheikh)

---

## Flagship Cloud SaaS Suite (Public Source & Live Production Demos)

All 4 flagship products share a unified **Royal Purple (`#7C3AED`)** light-mode design system, **`16px+` Bangla/English typography** (`Noto Serif Bengali` + `Inter`), **1-Click HR Demo Login** at `/`, and **$0 Cloudflare Free-Tier Offline-First PWA** architecture:

| Product | Target Audience | Core Capabilities | Unique Differentiator | Tech Stack | Live Demo & Public Source | 1-Click HR Demo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MediDesk HDMS** | Hospitals, Clinics & Diagnostic Labs | OPD/IPD registry, diagnostic billing, lab reports, pharmacy POS, commissions & cash handover | **100% Offline PWA** + `<1ms` RAM search + `db.batch()` sync | React 19, TS, Vite 8, Tailwind v4, Dexie, Hono, Workers, D1 | **[Live App](https://medidesk-hdms.mehedi-it-solution.workers.dev/)** · **[Source](https://github.com/mehedi-it/medidesk-hdms)** | `admin`, `reception1`, `lab1`, `pharmacy1` |
| **Doctor Serial Rx** | Specialist Physicians & Chambers | Serial queue, family mobile directory, 28k+ BD medicine Rx builder, pad calibrator & Waiting TV | **5–10s Keyboard Rx** + household mobile grouping | React 19, TS, Vite 8, Tailwind v4, Dexie, Hono, Workers, D1 | **[Live App](https://doctorserialrx.mehedi-it-solution.workers.dev/)** · **[Source](https://github.com/mehedi-it/prescription-chamber-management)** | 1-Click Doctor / Assistant / Admin |
| **EduAngon (এডুঅঙ্গন)** | Schools, Madrasahs & Coaching Centers | Admissions, routines, attendance, GPA marksheets, OMR scanner, tuition fees & payroll | **3 Isolated Editions** (`School`, `Madrasa`, `Coaching`) + Bangla-first UI | Next.js 16, React 19, TS, Tailwind v4, OpenNext, Dexie, D1 | **[Live App](https://eduangon.mehedi-it-solution.workers.dev/)** · **[Source](https://github.com/mehedi-it/eduangon)** | 1-Click Principal / Teacher / Accountant |
| **PharmaDesk Rx** | Retail Pharmacies & Dispensaries | Mouse-free POS, 33.3k+ BD medicines, FEFO expiry alerts, Baki ledger & 58mm/80mm receipts | **5s POS Checkout** + canonical duplicate guard across 224 mfg | React 19, TS, Vite 8, Tailwind v4, Dexie, Hono, Workers, D1 | **[Live App](https://pharmadesk-rx.mehedi-it-solution.workers.dev/)** · **[Source](https://github.com/mehedi-it/pharmadesk-rx)** | 1-Click Owner (PIN `1234`) / Staff |

---

## Unified Offline-First Architecture & CI/CD Pipeline

```mermaid
flowchart LR
    UI["Unified Royal Purple UI (React 19 / Next.js 16)"] <--> RAM["<1ms In-Memory RAM Search Index"]
    RAM <--> IDB["Dexie.js IndexedDB Mirror + sync_queue Outbox"]
    SW["Workbox / Custom Service Worker"] --> UI
    IDB -- "5-Min Batched Flush / Online Event" --> EDGE["Cloudflare Edge Worker (Hono / OpenNext)"]
    EDGE --> D1["Single-Transaction db.batch() -> Cloudflare D1 SQLite"]
    GH["GitHub Actions (Node 22 Typecheck + Build + D1 Migrate)"] -. "Automated Deploy" .-> EDGE
```

---

## Commercial Engineering Capabilities

Beyond our open-source flagship SaaS suite, **Mehedi IT Solution** delivers proprietary commercial systems for clients (kept in private repositories):
- **Custom WordPress Enterprise Themes & WooCommerce Plugins** (Furniture, Clinic, Electronics, News, Real Estate, BD Checkout & Payment Gateways)
- **Laravel & Next.js E-Commerce Platforms** with bKash / Nagad / SSLCommerz integrations
- **Edge Serverless Migrations** moving legacy VPS workloads onto Cloudflare Workers + D1

---

### Contact & Source Governance
- **Website:** [https://mehediit.com](https://mehediit.com) | **Hotline / WhatsApp:** `01788326333`
- **Lead Architect:** [Md Mehedi Sheikh](https://github.com/mdmehedisheikh)
- *Proprietary Notice: The 4 SaaS repositories linked above are Public for HR and technical review; all commercial WordPress themes and plugins remain strictly Private.*
