# Rustam Khan

**Full-Stack Developer** - payments, marketplaces, and systems where being wrong costs money.

[LinkedIn](https://www.linkedin.com/in/khan-rustam/) | khanrustam2809@gmail.com

---

I build web platforms end to end - React and Next.js on the front, Python/FastAPI and Node/NestJS behind, PostgreSQL underneath, deployed and maintained on real infrastructure.

Most of my work sits in systems where a bug moves money rather than a button: a mobile-money platform on live MTN and Orange rails, a P2P crypto marketplace with escrow, a six-vertical booking super-app, e-commerce with cash-on-delivery settlement.

**Currently** Full Stack Developer at Aashita Technosoft, taking selected freelance work alongside it.

## Flagship work

### QuataPay - Mobile money and card payments, Cameroon

Wallets, agent cash-in/out, merchant POS, bill pay, remittances, virtual cards. Live on MTN MoMo and Orange Money.

272 tables | 1,390 endpoints | 475 pages | 3 Flutter apps | ~687k lines

**The hard problem.** Users are on networks where a timed-out request has an unknown outcome, so retries are the normal case, not the edge case. Balances derive from an append-only ledger where every entry carries a database-unique idempotency key. A replayed transfer hits a constraint and returns the original result instead of moving money twice. Optimistic locking on a balance column would have been simpler to write and impossible to audit.

### Abaqwa - Six-vertical booking super-app, Cameroon

Hotels, ride-hailing, parcels, intercity bus, car rental, errands - one customer app, a driver app, a hotel-staff app and a large admin console.

186 tables | 874 endpoints | 12 roles | 1,276 backend tests | ~404k lines

**The hard problem.** Keeping six unrelated booking types on one schema. Each vertical got its own tables and state machine; only money, identity, notifications and support are shared. A generic bookings table with a type column makes the question "why did this charge the wrong commission" unanswerable.

### QuataFood - Delivery marketplace, Cameroon

Customers, riders, restaurants with a POS, admin. Three native apps and five web portals on one backend.

122 tables | 567 endpoints | 2,577 end-to-end tests | ~370k lines

**The hard problem.** Getting a live order to three parties on three devices in real time, over networks and cheap handsets where push delivery genuinely fails. WebSockets for state, FCM to wake the device, a native full-screen overlay for riders. Acceptance resolves server-side, so two riders tapping at once produces one winner rather than a race.

### QuataTrade - P2P USDT marketplace with escrow

A nine-state trade lifecycle with invariants enforced at the database level, not in application code. Controllers get refactored and migrations get written at 2am; if the database refuses an invalid transition, none of that can quietly release funds. The API and worker hold only an xpub, so a break-in on the web server cannot move a single USDT.

100% branch coverage on ledger, escrow and fees | fault-injection tests for deadlock and serialization paths

### Indian Cultura - Heritage e-commerce, India

Storefront and admin console, two payment gateways, cash-on-delivery settlement, returns, refunds, international shipping.

58 tables | 404 endpoints | 8 roles | 578 backend tests | ~193k lines

**The hard problem.** Refunds. A refund cannot be issued until gateway settlement is confirmed - enforced in code and pinned by a test. Cash on delivery has its own ledger tracking what the courier actually remitted. Returns are append-only events, and GST recomputes per line so partial returns survive an audit.

## Also built

| Project | What it is |
|---|---|
| **EByAi** | AI exam-prep for JEE, NEET, CAT and CLAT. 165k+ question bank, RAG doubt-solver, adaptive practice. Web, Flutter and Expo clients. |
| **SCM Insights** | B2B customs and trade intelligence, India. Six months of continuous development, 24 of 31 pages server-rendered. |
| **ImpexInfo** | Trade-data service with a scraping pipeline and encrypted Excel reports. Consolidated three repositories plus one unversioned service into one monorepo. |
| **QuataDigital** | Corporate site plus HR, hiring, CMS and a WhatsApp platform with an AI agent. 265 endpoints, 908 tests. |
| **QuataSeo** | Multi-tenant SEO engine. Six other products consume it as shared infrastructure. |
| **QuataMaps** | Digital addressing for Cameroon. Permanent codes with a QR and public page per building, immutable by design. |
| **BellaBliss** | Bilingual jewellery and perfume shop. Mobile money, loyalty, gift cards, statutory TVA invoices. |
| **SCM Info** | Directory storefront sharing one backend with SCM Insights and zero frontend code. 16 pages, fully server-rendered. |
| **India 99s** | Members-only portal for India's women pilot organisation. MERN and Firebase with real-time integration. |

## Stack

**Frontend** React 19, Next.js App Router, TypeScript, Redux Toolkit, TanStack Query, Tailwind CSS

**Backend** Python, FastAPI, Flask, Node.js, NestJS, Express, Celery, BullMQ

**Data** PostgreSQL, Alembic, Prisma, Kysely, pgvector, MongoDB, MySQL, Redis

**Mobile** Flutter, React Native

**Payments** MTN MoMo, Orange Money, Razorpay, PhonePe, PayGlocal, Stripe

**Infra** Docker, nginx, Caddy, systemd, PM2, GitHub Actions, VPS, Azure

**AI** RAG pipelines, Ollama, pgvector embeddings, self-hosted inference

---

Most repositories here are private client work. Happy to walk through architecture or share code on request.

**khanrustam2809@gmail.com**
