---
title: "Using GitHub Actions to Run a One-Person Business on Autopilot"
date: "2026-12-08T14:17:06.612Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# Using GitHub Actions to Run a One-Person Business on Autopilot

As a one-person company, your scarcest resource isn't money—it's attention. Every minute spent on repetitive chores is a minute not spent on the work only you can do. GitHub Actions is often dismissed as "just CI/CD," but it's actually a general-purpose cron scheduler with a generous free tier, a built-in secrets store, and an enormous marketplace of prebuilt actions. That makes it a surprisingly capable autopilot for a solo business.

Here's how I use it to automate the unglamorous infrastructure of running a company.

## Why GitHub Actions for a Solo Business

The free tier gives you 2,000 minutes per month on private repos (and unlimited minutes on public ones). For most solo operations—a handful of scheduled jobs per day—that's plenty. More importantly, you get:

- **Cron scheduling** via `schedule` triggers
- **Encrypted secrets** scoped to the repo
- **A marketplace** with thousands of actions you can drop in
- **Audit logs** and run history for free
- **No servers to maintain**

The mental model is simple: a workflow is a YAML file that runs on a schedule or an event. If you can write a shell command or a small script, you can automate it.

## Automate the Recurring Business Chores

Start with the tasks that recur on a fixed cadence. A single workflow file can hold multiple jobs, each with its own schedule.

```yaml
name: business-autopilot
on:
  schedule:
    - cron: '0 8 * * *'    # daily at 08:00 UTC
    - cron: '0 9 * * 1'    # weekly on Monday
  workflow_dispatch:        # manual trigger for testing

jobs:
  send-weekly-digest:
    if: github.event.schedule == '0 9 * * 1'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Email subscribers
        env:
          MAIL_API_KEY: ${{ secrets.MAIL_API_KEY }}
        run: ./scripts/send-digest.sh

  daily-invoice-check:
    if: github.event.schedule == '0 8 * * *'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Reconcile payments
        env:
          STRIPE_KEY: ${{ secrets.STRIPE_KEY }}
        run: ./scripts/reconcile.sh
```

The `if:` guards let you keep related jobs in one file while giving each its own schedule. The `workflow_dispatch` trigger is essential—you'll want to run jobs manually while debugging.

Good candidates for this pattern: sending newsletters, reconciling payments, generating weekly reports, rotating API keys, backing up databases, and posting to social media.

## Keep Secrets Out of Your Scripts

The most common mistake is hardcoding credentials. Put everything in **Settings → Secrets and variables → Actions**, then reference it as `${{ secrets.NAME }}`. Pass secrets into scripts as environment variables, never as command-line arguments (they leak into process listings).

A few rules I follow:

- **Scope narrowly.** Use a dedicated API key per automation with the minimum permissions.
- **Rotate on a schedule.** Add a job that rotates keys quarterly and notifies you.
- **Never echo secrets.** GitHub masks known secrets in logs, but derived values can still leak.

If you need to run untrusted code (e.g., processing user submissions), be aware that `pull_request_target` and similar triggers have security pitfalls. For a solo business, prefer `workflow_dispatch` and `schedule` triggers over anything that fires on external input.

## Build a Small Automation Toolkit

The real leverage comes from writing small, reusable scripts in your repo and letting Actions orchestrate them. Keep them in a `scripts/` directory, make them idempotent, and have them exit non-zero on failure so GitHub surfaces the problem.

A few patterns worth stealing:

- **Health checks:** a daily job that pings your site and opens an issue if it's down.
- **Content pipelines:** a job that pulls from your CMS and regenerates a static site.
- **Lead capture:** a job that reads a form submission webhook and appends to your CRM.
- **Dependency updates:** Dependabot is built in—enable it in one click.
- **Backups:** a weekly job that dumps your database to object storage.

For notifications, the `slackapi/slack-github-action` or a simple `curl` to a webhook is usually enough. Don't over-engineer—a failed run emailing you is often sufficient.

## Monitor Your Autopilot

Automation you don't watch is automation that silently breaks. GitHub sends failure notifications by default, but you should also:

- **Pin action versions** to a major tag (e.g., `@v4`) rather than `@main` to avoid surprise breakage.
- **Check run history weekly.** Look for jobs that have been failing quietly.
- **Add a heartbeat.** A weekly job that reports "all systems normal" gives you confidence the scheduler itself is running.
- **Keep workflows small.** One workflow per concern is easier to debug than a monolith.

Remember that scheduled workflows on GitHub can be delayed during high load and are **disabled automatically after 60 days of repo inactivity**. If your repo is otherwise quiet, add a trivial commit or a manual run to keep the scheduler alive—or use a heartbeat job that touches a file.

## Next Steps

Pick one manual task you did this week and automate it before the week ends. Start with a single `workflow_dispatch`-triggered job that runs a script you already have, then convert it to a `schedule` once it works. Over a few months, you'll build a portfolio of small automations that collectively reclaim hours of attention every week—which, for a one-person business, is the whole point.