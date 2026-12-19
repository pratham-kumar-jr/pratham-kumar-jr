# Hi, I'm Pratham 👋

Senior Backend Engineer with 5.5 years building cloud-native, multi-tenant SaaS — owning payments, distributed event pipelines, and financially-critical APIs end-to-end.

## 🔧 What I work with

`TypeScript` `Node.js` `PostgreSQL` `MongoDB` `DynamoDB` `Redis` `Kafka` `AWS` `Terraform` `Docker` `Stripe`

## 🚀 Recently

- **Real-time data sharing** — Led a Redshift data-sharing re-architecture for a large US EV charging company: found ~1 billion missing rows, proved the fix with an 86-test POC, and took partner data from 175 days stale to real time (~$13.8K/year avoided).
- **Trust accounting** — Leading phase 1: versioned, admin-configured payout plans where every booking keeps its plan version.
- **AI reporting assistant (POC)** — Claude answers only through fixed read-only tools; data scope comes from the verified login token; 156 tests plus prompt-injection evals.
- **Team lead** — Leading a team of 2–3 engineers; on-call lead for hard incidents.

## 💼 What I've built in production

- **Payments** — Idempotent transaction flows across Stripe + Ascent (multi-gateway), PaymentIntent state machines, signed-webhook processing, immutable audit trails. Zero duplicate charges at scale.
- **Split payments** — Deposit-now, balance-later flow for long lead-time bookings: manual-capture PaymentIntents, Stripe Invoicing with Smart Retries, 3DS re-engagement, and ledger-based reconciliation.
- **Distributed systems** — Re-architected a multi-tenant ingestion pipeline (Redis Streams + async workers) — cut a 7-day onboarding bottleneck to ~3 hours (56× speedup).
- **Observability** — Built a logging + alerting layer (S3, Grafana, OpenSearch) that cut incident debug time from ~6 hours to 10–15 minutes (~95% reduction).
- **Security** — Layered defense on payment/booking endpoints: Cloudflare Turnstile, rate limiting, request signing, zero-trust access controls.
- **Infrastructure** — Terraform IaC across dev/stage/prod, reproducible and drift-free.
- **AI-powered features** — RAG retrieval pipelines and embedding workflows for natural-language search over production data.

## 🎯 Focus areas

Payments infrastructure · Distributed event pipelines · Multi-tenant SaaS architecture · Production reliability & observability

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/pratham-kumar-jr/) · [FeatherPMS team page](https://featherpms.com/about) · pratham.kumar.jr@gmail.com
