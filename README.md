# Rustam Khan

**Full-Stack Developer** - payments, SaaS and platforms where being wrong costs money.

[rustamdev.in](https://rustamdev.in) | [Resume (PDF)](https://rustamdev.in/Rustam_Khan_Resume.pdf) | [LinkedIn](https://www.linkedin.com/in/khan-rustam/) | khanrustam2809@gmail.com

---

I build production systems end to end: Next.js on the front, NestJS and FastAPI behind, PostgreSQL underneath, Flutter apps on Android, macOS and Windows, and the servers, CI and backups that keep them running.

26 platforms shipped in 4+ years. Most of them handle money or identity: a mobile-money platform on live MTN and Orange rails, a WhatsApp Business SaaS, an HR and payroll platform, a six-vertical booking super-app.

**Currently** Full Stack Developer at Aashita Technosoft, taking selected freelance work alongside it.

## Flagship work

### [QuataPay](https://quatapay.com) - Mobile money and card payments, Cameroon

Wallets, agent cash-in/out, merchant payments, invoicing with hosted checkout, fundraising. Live on MTN MoMo and Orange Money.

~2,100 endpoints | ~417 tables | 3 Flutter apps on Google Play

**The hard problem.** On these networks a timed-out request has an unknown outcome, so retries are the normal case. Balances derive from an append-only ledger where every entry carries a database-unique idempotency key. A replayed transfer hits a constraint and returns the original result instead of moving money twice.

### [BaatZo](https://baatzo.com) - WhatsApp Business SaaS, India

Campaigns, a shared team inbox, AI replies, payment links and a public API, built on the Meta Cloud API as a direct Tech Provider. Sole developer.

~890 endpoints | ~200 tables | 2,600+ backend tests

**The hard problem.** One missing WHERE clause would show a client's chats to a competitor. So Postgres enforces the tenant boundary: every tenant table has a row-level security policy, a query with no workspace set returns no rows, and a test fails the build on any tenant table without a policy.

### [Huddle](https://huddle.aashita.ai) - HR, payroll and work platform

Attendance with face and location punch, leave, payroll with TDS, tasks, chat and video calls. FastAPI, Next.js and one Flutter app on macOS, Windows and Android.

601 endpoints | 107 tables | ~2,900 backend tests | 100+ app releases

**The hard problem.** Making sure a convenient new feature never widens who can see pay. AI assistants connect through an MCP server with a short, fixed list of work tools. Pay, bank details and identity papers have no tool at all, so no setting can expose them to a model.

### [Abaqwa](https://abaqwa.com) - Six-vertical booking super-app, Cameroon

Hotels, rides, parcels, intercity bus, car rental and errands on one backend.

~1,260 endpoints | ~245 tables | 3 Flutter apps

**The hard problem.** Keeping six unrelated booking types on one schema. Each vertical has its own tables and state machine; only money, identity, notifications and support are shared.

### [QuataFood](https://quatafood.com) - Delivery marketplace, Cameroon

Customer, partner and rider apps on one backend, with real-time dispatch and QuataPay checkout.

709 endpoints | 147 tables | 2,577 end-to-end tests | 3 Flutter apps

**The hard problem.** Getting a live order to three parties on three devices, on networks where push delivery genuinely fails. Acceptance resolves server-side, so two riders tapping at once produces one winner rather than a race.

### [CRUIZE Skincare](https://cruizeskincare.com) - Bilingual e-commerce, Cameroon

Storefront and admin in English and French, paid in XAF through QuataPay.

351 endpoints | 97 tables | 640+ tests

**The hard problem.** Never selling stock that isn't there. Only one service may touch stock quantities, and an invariant ties stock on hand to the sum of every movement and batch.

## Open source

- **[system-design-skill](https://github.com/khan-rustam/system-design-skill)** - a Claude Code skill that audits a codebase's system design and ranks every finding with file:line evidence and a fix.
- **[web-security](https://github.com/khan-rustam/web-security)** - a 20-control web security baseline with a scanner that checks 11 of the controls in about 5 seconds.

## Also built

| Project | What it is |
|---|---|
| **[Impex Info](https://impexinfo.com)**, **[SCM Insights](https://scminsights.org)**, **[SCM Info](https://scm-info.com)** | Trade-data platform for India: a 21.9M-company index, customs duty and landed-cost tools, and the Python pipeline behind them. |
| **Indian Cultura** | Heritage e-commerce with two payment gateways, cash-on-delivery settlement, and GST recomputed per line on returns. |
| **Quata Digital** | Corporate site plus the internal HR, hiring and CMS system behind it. |
| **BellaBliss** | Bilingual jewellery and perfume shop with mobile money and statutory TVA invoices. |
| **India 99s** | Members' portal for India's women pilots' organisation. |
| **EByAi** | Exam-prep platform (co-developed): billing, five-language interface, database failover. |

## Stack

**Frontend** React 19, Next.js 16 (App Router), TypeScript, TanStack Query, Redux Toolkit, Tailwind CSS v4, shadcn/ui

**Backend** NestJS, FastAPI, Flask, Express, SQLAlchemy 2, Prisma 7, WebSockets / SSE, MCP servers

**Data** PostgreSQL (row-level security, pgvector, pgbouncer, point-in-time recovery), Redis, MongoDB

**Mobile and desktop** Flutter (Android, macOS, Windows), Riverpod, FCM

**Payments and messaging** Razorpay, MTN MoMo, Orange Money, PhonePe, PayGlocal, Stripe, Meta WhatsApp Cloud API

**Infra** Docker, nginx, PM2, systemd, self-hosted GitHub Actions, Cloudflare, k6 + Grafana

**AI** Claude Code agents and skills, Model Context Protocol, RAG, LLM vision

---

Most repositories here are private client work. Happy to walk through architecture on request.
