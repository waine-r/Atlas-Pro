<div align="center">

<img src="assets/logo_atlas_pro.png" alt="Atlas Pro" width="320" />

### Professional quotes, contracts & finances — without the headache

**Atlas Pro** is a web-based SaaS that helps Brazilian service providers and small businesses create quotes, contracts and receipts, and manage their finances — all in one place.

🌐 **[atlaspro.grupowainer.com.br](https://atlaspro.grupowainer.com.br)**

[![Live](https://img.shields.io/badge/status-live%20in%20production-16a34a?style=flat-square)](https://atlaspro.grupowainer.com.br)
![React](https://img.shields.io/badge/React-19-1B4FBF?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-3c873a?style=flat-square&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?style=flat-square&logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-payments-635bff?style=flat-square&logo=stripe&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8?style=flat-square)

**🇧🇷 [Leia em Português](README.pt-BR.md)** · 🇺🇸 English

</div>

---

> **Note:** This is a public showcase of a real, in-production product. The source code is proprietary and kept in a private repository.

## ✨ What it does

Atlas Pro turns the messy, spreadsheet-and-Word workflow of small service businesses into a clean, guided flow: register your company once, add clients and services, and generate professional documents in seconds — with the financial side tracked automatically.

### Documents
- **Quotes** with automatic annual numbering, itemized services and status pipeline (pending → won → cancelled)
- **Contracts** linked to quotes
- **Receipts** linked to quotes and contracts
- **Expense reports** (prestação de contas) and **materials lists**
- Every document exports as a **professional, branded PDF**

### Finance
- Cash-flow, income statement (DRE) and profit-per-contract views
- Expenses by category, extra revenues, and revenue by acquisition channel
- Real-time dashboards and exportable reports

### Business management
- Client registry with CPF/CNPJ validation and acquisition-channel tracking
- Service catalog with suggested pricing
- Company profile with logo and signature on every PDF

### Growth & platform
- **Referral system** with per-user codes and automatic bonuses
- **Promotions & coupons** — grant free days on subscription ("pay first, free days after")
- **7-day free trial** → monthly/annual plans via **Stripe**
- **Admin panel**: users, subscriptions, announcements, promotions
- **Installable PWA**, works great on mobile
- **LGPD-compliant** (Brazil's data-protection law): consent, privacy policy, data-removal flow

## 🛠️ Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite, deployed on Vercel |
| Backend | Node.js + Express, deployed on Render |
| Database | Supabase (PostgreSQL) with Row-Level Security |
| Auth | Supabase Auth (email + password, email confirmation, JWT with auto-refresh) |
| Payments | Stripe (subscriptions, webhooks, customer portal) |
| Email | Brevo (transactional emails) |
| PDF | React-PDF, code-split for a lean initial bundle |
| PWA | Service Worker + Web App Manifest |

## 🏗️ Architecture at a glance

```
React (Vercel)  ──►  Express API (Render)  ──►  Supabase (PostgreSQL + Auth)
                          │
                          ├──►  Stripe        (subscriptions & webhooks)
                          └──►  Brevo         (transactional email)
```

- **Multi-tenant & secure by design:** every request is JWT-authenticated and every query is scoped to its owner, with PostgreSQL Row-Level Security as a second layer — no cross-account data access.
- **Resilient payments:** Stripe webhooks drive subscription state, with retries and grace periods to survive cold starts.

## 📸 Screenshots

> _Add your screenshots to the `assets/` folder and they'll show up here._

| Dashboard | Quote PDF | Finance |
|-----------|-----------|---------|
| ![Dashboard](assets/screenshot-dashboard.png) | ![Quote](assets/screenshot-quote.png) | ![Finance](assets/screenshot-finance.png) |

## 👤 Author

Built end-to-end by **Herik Lima** — [Wainer Engenharia e Automação](https://atlaspro.grupowainer.com.br).
From a Python desktop tool to a full web SaaS (React + Node + Supabase + Stripe).

---

<div align="center">
<sub>© Atlas Pro — All rights reserved. Showcase repository; source code is private.</sub>
</div>
