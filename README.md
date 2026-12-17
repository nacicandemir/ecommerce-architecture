# ecommerce-architecture

Architecture & security overview of a live B2B/B2C e-commerce platform built with Next.js, NestJS, Prisma, and PostgreSQL.  
*(Source code is private due to commercial production use.)*

**Live Site:** [candemirticaret.com.tr](https://candemirticaret.com.tr)

---

## Preview


<img width="1906" height="912" alt="anasayfa" src="https://github.com/user-attachments/assets/a10259ac-a45d-4242-a65a-6ea9ef04c4c7" />
<img width="1900" height="804" alt="bayi-giris" src="https://github.com/user-attachments/assets/d427122c-ae85-44ff-b60e-32944f4d7ef6" />





---

## Tech Stack

- **Frontend:** Next.js (App Router), TypeScript
- **Backend:** NestJS, TypeScript
- **Database & ORM:** PostgreSQL, Prisma (parameterized queries, no raw SQL)
- **Infrastructure:** Linux Server, Reverse Proxy, Cloudflare (DNS/WAF), Automated Off-site Backups
- **Integrations:** iyzico (payment webhooks & idempotency), Transactional Email Service

---

## System Architecture

```mermaid
flowchart LR
    User[Customer / Browser] --> CF[Cloudflare DNS & WAF]
    Admin[Admin User] --> CF
    
    CF --> Proxy[Reverse Proxy]
    
    subgraph VDS[Application Server]
        Proxy -->|/| Next[Next.js Storefront]
        Proxy -->|Isolated Subdomain| AdminPanel[Admin Panel]
        Proxy -->|/api| Nest[NestJS API]
        Nest --> Prisma[Prisma ORM]
        Prisma --> PG[(PostgreSQL)]
    end
    
    Nest --> Iyzico[Payment Gateway]
    Nest --> Mail[Email Service]
```

---

## Security & Architecture Highlights

- **Subdomain-Isolated Admin Panel:** Admin interface is hosted on a dedicated, isolated subdomain instead of a public path.
- **Bot & Abuse Protection:** Rate limiting and CAPTCHA enforced on authentication and admin endpoints.
- **Payment Reliability:** Idempotent webhook handling for checkout flows to prevent duplicate transactions.
- **Data Safety:** Automated daily PostgreSQL backups synced to off-site storage.
- **Compliance:** Structured around KVKK (including cookie consent preferences) and ETBİS requirements for commercial operation in Turkey.

---

## Author

**Naci Candemir** — [LinkedIn](https://www.linkedin.com/in/naci-candemir)
