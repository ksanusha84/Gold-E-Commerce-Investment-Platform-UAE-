# Gold E-Commerce & Investment Platform (UAE)

> A consumer-facing gold and silver e-commerce platform for the UAE market, with real-time market rate integration, a recurring savings scheme for monthly gold investment, and a mobile-first purchase experience.

---

## Context

Gold is not just jewelry in the Gulf and Indian markets — it's a financial instrument. Customers buy gold the way investors buy stocks, with attention to daily price movements, monthly accumulation strategies, and long-term holdings. Existing gold retailer apps in the UAE didn't handle this well. They showed prices once, didn't update with market rates, and didn't support recurring purchase schemes.

Our client wanted a platform that treated gold as both a luxury good (for one-time purchases) and a financial product (for monthly savings). Real-time rates. Recurring purchase scheme. Customer-friendly transparency. UAE market-specific regulatory and tax handling.

---

## My Role

**Director & Chief Technology Officer** — Vriksha Techno Solutions Pvt. Ltd.

- Owned the architectural decision for real-time market rate handling (poll vs. webhook vs. WebSocket)
- Designed the recurring savings scheme — monthly debit, gold accumulation, withdrawal flow
- Specified the rate-locking logic that protects customers when prices move during a checkout
- Coordinated UAE-specific payment gateway integration and tax/VAT compliance
- Led the engineering team through the high-trust UX requirements (financial products demand visible reliability)

---

## Architecture (high level)

```mermaid
flowchart TD
    A[Customer Mobile App] --> G[NestJS API]
    B[Customer Web App] --> G

    G --> H[Auth + KYC Service]
    G --> I[Catalog Service]
    G --> J[Order Service]
    G --> K[Recurring Investment Service]

    L[Market Rate Service] --> M[External Rate API Integration]
    L --> N[Rate Cache - Redis]
    I --> L
    J --> L
    K --> L

    J --> O[Rate Lock Service]
    O --> P[Payment Gateway - UAE]
    P --> Q[Order Confirmation]

    K --> R[Auto-Debit Scheduler]
    R --> S[Monthly Investment Processor]
    S --> T[Gold Holding Ledger]

    U[Admin Dashboard] --> G
    V[Inventory Management] --> U

    style L fill:#1f3864,color:#fff
    style O fill:#1f3864,color:#fff
    style T fill:#1f3864,color:#fff
```

---

## Tech Stack

- **Backend:** NestJS, TypeScript, Node.js
- **Database:** MySQL (orders, customer holdings, transaction ledger)
- **Caching:** Redis (real-time rate cache, session state)
- **Mobile:** Native or hybrid mobile app for UAE customers
- **Integrations:** UAE payment gateway, real-time gold/silver rate APIs, KYC verification services
- **Infrastructure:** AWS EC2 + RDS for application tier

---

## Key Technical Decisions

**Real-time market rates with multi-second cache.**
Gold prices fluctuate continuously. We could have polled rates every minute (cheap, but stale-by-the-second) or built a true real-time stream (expensive and complex for the scale). We chose a middle path: cache rates for 30 seconds, refresh from external API every 30 seconds, and apply small "buffer percentages" on customer-facing rates to absorb intra-cache movements. Customers always saw current rates within tolerance, costs stayed predictable.

**Rate-locking at checkout.**
The hardest UX problem in real-time-priced products: if the price changes between "add to cart" and "complete payment," customer trust collapses. We implemented rate-locking — when a customer initiates checkout, the rate is locked for 5 minutes. If they complete within that window, they get the locked price even if the market moved. If they don't, they're shown the new rate transparently. Trust preserved.

**Recurring investment as a separate service.**
Monthly recurring purchases have different concerns than one-time purchases: failure handling, retry logic, customer notification of skipped months, holding ledger updates. We built this as its own service rather than wedging it into the order service. Separation of concerns paid off when we needed to add features specific to recurring (pause, resume, change amount) without touching the one-time purchase flow.

**Gold holding ledger as append-only.**
For financial integrity, we treated the customer's gold holdings as an append-only ledger. Every deposit, withdrawal, and adjustment is a journaled entry. The current balance is calculated, not stored. This made auditing trivial and protected against data corruption — exactly what financial products require.

**KYC verification before high-value transactions.**
UAE regulations require KYC for transactions above certain thresholds. We integrated KYC verification at the right friction point: asking for it the first time a customer crosses the threshold, not at signup (which would have killed conversion). Compliance achieved without UX collapse.

---

## Scale & Outcomes

- Real-time gold/silver rate integration with 30-second cache
- Recurring monthly investment scheme delivered for UAE customers
- Rate-locking at checkout to prevent customer confusion during price movement
- Gold holding ledger with append-only integrity model
- UAE-compliant KYC and payment integration

(Specific transaction volumes, customer counts, and gold accumulation figures are confidential to the client.)

---

## What I'd Do Differently

- **Build the price-alert feature in v1, not v2.** Customers wanted "notify me when gold drops below X" from day one. We added alerts in v2. Should have been a v1 feature given how price-sensitive this audience is.
- **Spend more time on onboarding UX.** UAE customers from various backgrounds (locals, expats from India, expats from other countries) have different mental models for gold investing. A more localized onboarding flow per cultural context would have improved early conversion.
- **Add silver and other commodities earlier.** We launched with gold first, added silver later. Customers wanted both options from the start. Should have launched both together.

---

## Note

This is a sanitized case study of production work delivered to a private client in the UAE market. Source code is not included due to confidentiality. Architectural decisions, technology choices, and lessons described here are original and reflect my direct engineering leadership on the project.
