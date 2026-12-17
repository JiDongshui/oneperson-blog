---
title: "Simple Analytics Every Solo Founder Should Track"
date: "2026-12-17T09:42:22.042Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# Simple Analytics Every Solo Founder Should Track

Most solo founders fall into one of two traps: they install a heavyweight analytics stack and never look at it, or they track nothing and steer by gut feel. Both are expensive. You don't need a data warehouse to run a one-person company — you need five or six numbers you actually check every week, plus the discipline to ignore everything else.

Here's a minimal, practical setup you can build in an afternoon.

## Start With the Funnel, Not the Dashboard

Analytics only earns its keep when it answers a question you're already asking. For a solo founder, those questions are almost always about the funnel:

1. **Acquisition** — where did people come from?
2. **Activation** — did they reach the moment of value?
3. **Retention** — did they come back?
4. **Revenue** — did they pay, and how much?
5. **Referral** — did they bring others?

Pick one metric per stage and make it the only thing you review on Monday morning. A dashboard with 40 charts is a way of avoiding decisions. A dashboard with five numbers forces them.

## The Five Numbers That Matter

**1. Qualified visitors per week.** Not raw sessions. If you run a SaaS, count visitors who hit your pricing or docs pages. If you sell a product, count visitors who viewed a product page. This filters out the noise from bots, bounces, and accidental traffic, and it tells you whether your distribution work is compounding.

**2. Activation rate.** Define the single action that means a user "got it" — created a first project, imported data, sent a first message. Then measure the percentage of signups who complete it within 7 days. This is the highest-leverage number you have. A 10-point improvement in activation usually beats a month of marketing.

**3. Week-4 retention.** Of the users who activated this week four weeks ago, how many are still active? Cohort retention is the honest signal of product-market fit. If the curve flattens, you have something. If it decays to zero, no amount of acquisition will save you.

**4. Revenue per active user (or MRR per cohort).** For subscription products, track MRR by signup cohort. It tells you whether newer users are worth more or less than older ones — the clearest early warning of a positioning problem.

**5. Time to first value.** Median hours (or days) between signup and activation. Solo founders consistently underestimate friction here. If it's measured in days, it's probably measured in lost users.

If you're pre-revenue, swap #4 for **weekly active users** and add **support requests per 100 users** — a rising ratio is a leading indicator of churn.

## How to Collect It Without a Data Team

You don't need a CDP. A workable stack looks like this:

- **Product analytics:** PostHog, Plausible, or Umami. PostHog's free tier covers most solo projects and includes funnels and cohorts out of the box.
- **Event naming:** Use a strict `object_action` convention (`project_created`, `invoice_sent`). Ten well-named events beat a hundred ad-hoc ones.
- **A single `identify` call** on signup so you can join anonymous traffic to user records later.
- **A weekly SQL query or saved report** that writes the five numbers into a spreadsheet. Review it on the same day each week.

Two rules that save you pain later: never track anything you can't name a decision for, and never let event definitions drift. Write them down in a `METRICS.md` file in your repo.

## Read the Numbers in Context

A single week of data is noise. Look at four-week rolling averages and always compare cohorts rather than totals. A few patterns worth watching for:

- **Traffic up, activation flat** — your landing page is promising something the product doesn't deliver quickly.
- **Activation up, retention flat** — you're onboarding people into a product they don't need yet.
- **Retention flat, revenue down** — pricing or packaging problem, not a product problem.
- **Time to first value rising** — you've added friction, usually in the form of a setup step.

When a number moves, write one sentence explaining why before you change anything. That sentence is the actual output of your analytics.

## What to Ignore

Skip pageviews, bounce rate, average session duration, and social follower counts. They feel like progress and rarely change a decision. Also skip anything you can't act on within a month — a 12-month LTV projection built on three weeks of data is fiction.

## Next Steps

1. **Write down your activation event** and the exact definition of a qualified visitor. Put both in `METRICS.md`.
2. **Instrument the funnel** with 5–8 events. Ship it this week; perfect tracking is a trap.
3. **Build a one-page weekly report** with the five numbers and a four-week rolling average.
4. **Schedule a 30-minute Monday review.** Read the numbers, write one sentence per movement, pick one experiment for the week.
5. **Revisit definitions monthly.** As the product changes, your activation event probably should too.

The goal isn't to become a data person. It's to make sure every week you're working on the constraint that actually matters — and to know, with evidence, when you've fixed it.