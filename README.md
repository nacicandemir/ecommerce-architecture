# ecommerce-architecture

Architecture & security overview of a live B2B/B2C e-commerce platform built with Next.js, NestJS, Prisma, and PostgreSQL.  
*(Source code is private due to commercial production use.)*

---

## Tech Stack

* **Frontend:** Next.js (App Router), TypeScript
* **Backend:** NestJS, TypeScript
* **Database & ORM:** PostgreSQL, Prisma (parameterized queries, no raw SQL)
* **Infrastructure:** Ubuntu 24.04 LTS VDS, Nginx, `systemctl`, Cloudflare DNS/WAF
* **Integrations:** iyzico (payment webhooks & idempotency), SenderTR (transactional email)

---

## Security & Architecture Highlights

* **Subdomain-Isolated Admin Panel:** Admin interface is hosted on a dedicated subdomain (`admin.*`) instead of a public path.
* **Bot & Abuse Protection:** Rate limiting and CAPTCHA enforced on authentication and admin endpoints.
* **Payment Reliability:** Idempotent webhook handling for checkout flows to prevent duplicate transactions.
* **Data Safety:** Automated daily PostgreSQL backups synced to off-site storage.
* **Compliance:** Structured around KVKK and ETBİS requirements for commercial operation in Turkey.

---

## Author

**Naci Candemir** — [LinkedIn](https://www.linkedin.com/in/naci-candemir)
