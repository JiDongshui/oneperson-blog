---
title: "A Minimal Tech Stack for a Solo Software Business"
date: "2026-12-01T20:55:42.891Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# A Minimal Tech Stack for a Solo Software Business

Every tool you add to your stack is a thing that can break, a bill you have to pay, and a dashboard you have to check. When you're a one-person company, your stack isn't a status symbol—it's overhead. The goal isn't to use the fewest tools possible for its own sake, but to keep the number of moving parts low enough that you can hold the whole system in your head and still spend most of your time on the product.

Here's a stack that has worked well for small, focused software businesses, and the reasoning behind each choice.

## One Language, One Runtime

Pick a single language for backend, frontend, scripts, and infrastructure glue. For most solo developers this is TypeScript (Node.js) or Python. The win isn't that one language is objectively better—it's that context switching between languages costs you real hours every week.

If you're building a web product, TypeScript end-to-end is hard to beat: one type system, one package manager, one mental model for async. Share validation logic between client and server. Write your CLI tools in the same language. When something breaks at 11pm, you're debugging in a language you already know cold.

Avoid microservices. A single deployable application—even a monolith with a few background workers—will carry you to thousands of users. Split things out only when a specific component has a proven scaling or reliability need.

## A Boring Database and a Boring Host

Postgres is the correct default for almost every solo business. It handles relational data, JSON documents, full-text search, and even queues (via `SKIP LOCKED`) well enough that you rarely need a second datastore. One database means one backup strategy, one set of credentials, one thing to monitor.

For hosting, choose a platform that handles deploys, TLS, and scaling for you. Managed platforms like Railway, Render, or Fly.io cost a bit more than raw VMs but eliminate the class of problems that eat entire weekends: certificate renewals, OS patching, and load balancer config. Your time is the scarcest resource; pay to conserve it.

Use managed Postgres too. Self-hosting a database is a hobby, not a business decision, unless database operations are literally your product.

## Boring Infrastructure as Code

You don't need Kubernetes, a service mesh, or a multi-account cloud setup. You need reproducible deploys and a way to roll back. A single `Dockerfile`, a platform config file, and environment variables checked into a secrets manager will cover 95% of solo products.

Keep environments to two: production and local. Staging environments rot when one person is maintaining them. If you need to test risky changes, use feature flags and a preview deploy tied to a branch.

For CI, a simple pipeline that runs tests and deploys on merge to `main` is enough. Don't build a release train; build a conveyor belt.

## Payments, Auth, and Email: Buy, Don't Build

Three areas where building from scratch is almost always a mistake:

- **Payments:** Use Stripe (or Paddle/Lemon Squeezy if you want merchant-of-record handling for global tax). You are not going to out-engineer PCI compliance.
- **Auth:** Use a hosted provider or a well-maintained library. Password reset, session management, and OAuth edge cases are a bottomless pit. Auth0, Clerk, Supabase Auth, or Better Auth will save you weeks.
- **Transactional email:** Use a dedicated provider (Postmark, Resend) rather than sending from your app server. Deliverability is its own discipline.

Each of these is a solved problem with a monthly fee. The fee is almost always cheaper than the engineering hours and the support burden of maintaining your own version.

## Observability That Fits One Person

You can't operate what you can't see, but you also can't afford to babysit five dashboards. Keep it to three signals:

1. **Structured logs** shipped to one place (your platform's log viewer is usually fine).
2. **Error tracking** with alerting (Sentry or similar) so you hear about exceptions before customers do.
3. **Uptime checks** hitting your critical endpoints every minute.

Add product analytics only when you have a specific question to answer. A single event table in Postgres plus a weekly query beats a heavyweight analytics platform you never open.

Set up one alert channel—email or a Slack webhook—and route everything there. If an alert fires, it should mean something is actually wrong.

## Next Steps

Audit your current stack against three questions: Does this tool earn its complexity? Could a managed service replace this? Am I the only person who understands how this works?

Then pick one area—likely hosting, auth, or observability—and simplify it this week. Write down the architecture in a single page, including how to deploy, roll back, and restore from backup. If you can't explain your stack to a contractor in ten minutes, it's too complicated for a company of one.