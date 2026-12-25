---
title: "A Minimal Tech Stack for a Solo Software Business"
date: "2026-12-25T10:22:25.544Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# A Minimal Tech Stack for a Solo Software Business

Every extra technology you adopt is a technology you have to patch, monitor, pay for, and remember how to use six months later. For a one-person business, the real constraint isn't compute — it's your attention. A minimal stack isn't about being cheap; it's about keeping the number of things that can wake you up at 3 a.m. as close to zero as possible.

Here's a stack that has survived contact with reality for thousands of solo founders.

## The Core Principle: Fewest Moving Parts

Before choosing tools, adopt one rule: **every component must justify its existence by removing more work than it creates.** A message queue that saves you 10 hours a month is worth it. A Kubernetes cluster that saves you nothing is a liability.

Three questions to ask about any candidate technology:

1. Can I still operate this if I haven't touched it in four months?
2. Does it fail loudly and recover automatically, or silently and painfully?
3. If it disappears tomorrow, how long until I'm back online?

If the answers are "no," "silently," and "days," pick something else.

## Application Layer: One Language, One Framework

Pick **one** language and stick with it across backend, scripts, and tooling. Python, TypeScript, or Go are all fine — the specific choice matters far less than the consistency. Context-switching between languages costs more than any performance difference.

For the web framework, choose something boring with a large ecosystem. A monolithic web app (Rails, Django, Laravel, or Next.js) will carry you from your first customer to your thousandth. You do not need microservices. You do not need a separate API gateway. You need a `POST /signup` route that works.

Structure the app as a single deployable unit with clear internal boundaries:

- `web/` — routes and templates
- `domain/` — business logic, framework-agnostic
- `jobs/` — background work
- `db/` — migrations

If you ever need to extract a service, the boundaries are already there. Until then, you deploy one thing.

## Data and Persistence: Postgres for Everything

A single managed Postgres instance handles relational data, JSON documents, full-text search, and often your job queue. It offers transactions, backups, and a query language you already know.

Use it for:

- **Primary data** — users, subscriptions, orders
- **JSON blobs** — flexible fields via `jsonb`
- **Search** — `tsvector` and GIN indexes cover most small-scale needs
- **Queues** — a `jobs` table with `SELECT ... FOR UPDATE SKIP LOCKED` is a legitimate queue for solo-scale workloads

Skip Redis until you can articulate exactly what it's solving. Skip a separate search cluster until Postgres search is measurably too slow. Skip document databases unless your data is genuinely a tree of unrelated documents — and even then, `jsonb` usually wins.

Backups are non-negotiable: enable automated daily snapshots with point-in-time recovery, and **test a restore once a quarter**. An untested backup is a hope, not a backup.

## Hosting and Deployment: One Platform, One Pipeline

Choose a platform that handles TLS, load balancing, and rolling deploys for you. Options like Fly.io, Render, Railway, or a single small VPS with Docker Compose all work. The criteria:

- **Push-to-deploy** from your main branch
- **Automatic HTTPS** and health checks
- **Managed database** in the same region
- **Predictable pricing** you can forecast at 10x traffic

Keep deployment boring. A GitHub Actions workflow that runs tests, builds an image, and deploys is enough. Resist adding staging environments until a real incident justifies one — instead, develop against a local database and use feature flags for risky changes.

For observability, you need exactly three things:

1. **Structured logs** shipped to one place (even a hosted log service at $0–20/month)
2. **Error tracking** with stack traces and alerting (Sentry or similar)
3. **One uptime check** hitting your health endpoint every minute

That's it. Dashboards with 40 panels are for teams with a dedicated SRE. You need an email when something breaks.

## Payments, Auth, and the Boring Stuff

Never build these yourself:

- **Payments** — Stripe (or Paddle/Lemon Squeezy for merchant-of-record tax handling). Use hosted checkout and their customer portal. You'll spend weeks on tax compliance otherwise.
- **Auth** — a managed provider, or a well-maintained library with email magic links. Password reset flows and session security are a swamp.
- **Email** — a transactional provider with good deliverability (Postmark, Resend). Don't send from your VPS.
- **Analytics** — one privacy-friendly tool. You need to know which pages convert, not build a data warehouse.

Each of these is a place where "just building it myself" turns into a compliance and security project. Pay the $20/month.

## Cost and Complexity Budget

A realistic monthly bill for this stack at early scale:

| Component | Typical cost |
|---|---|
| App hosting | $5–25 |
| Managed Postgres | $10–25 |
| Error tracking | $0–26 |
| Transactional email | $0–15 |
| Payments | 2.9% + fixed fee |
| Domain + DNS | ~$2 |

Roughly **$40–90/month** before revenue. Compare that to the engineering hours a self-managed stack consumes — at any reasonable hourly rate, the managed option wins immediately.

Track complexity the same way you track cost. Keep a running list of every external dependency and every service you operate. Review it quarterly and delete anything you haven't touched. The stack that scales with a solo business is the one you can hold entirely in your head.

## Next Steps

1. **Audit your current stack** against the three questions above. List every component and mark it "keep," "replace," or "delete."
2. **Consolidate to one language and one framework** this month. Migrate scripts and side projects incrementally.
3. **Move your primary data to managed Postgres** if it isn't already, and verify a restore from backup end-to-end.
4. **Set up the three observability basics** — logs, error tracking, uptime check — before your next deploy.
5. **Replace any homegrown auth or payment code** with a hosted provider. Start with the highest-risk one.
6. **Schedule a quarterly dependency review** on your calendar. Delete what you don't use; the goal is a stack you can still understand after a long vacation.