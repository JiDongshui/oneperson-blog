---
title: "How Solo Developers Can Accept International Payments Without High Fees"
date: "2026-12-26T09:49:41.280Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# How Solo Developers Can Accept International Payments Without High Fees

If you sell software, freelance work, or digital products to a global audience, payment processing is one of your largest hidden costs. A 4.4% + $0.30 fee on a $20 subscription eats 6% of revenue before you pay a cent in tax. For a one-person business, that margin matters. Here's a practical breakdown of what actually works.

## Understand Where the Fees Come From

Payment costs stack in layers, and most developers only look at the first one:

- **Interchange** — paid to the card issuer (typically 1.5–2.5% for international cards)
- **Assessment fees** — Visa/Mastercard network fees (~0.13–0.15%)
- **Processor markup** — what Stripe, PayPal, or Paddle charge on top
- **Currency conversion** — usually 1–3% when the buyer's currency differs from yours
- **Payout fees** — moving money to your local bank account

Stripe's standard 2.9% + $0.30 becomes roughly 4.5%+ for cross-border transactions once you add the 1% international card fee and 1% currency conversion. Paddle and Lemon Squeezy charge around 5% + $0.50 but bundle in merchant-of-record tax handling — which is genuinely valuable if you sell to the EU.

## Pick the Right Stack for Your Volume

There's no universal winner. Match the tool to your revenue and customer geography.

**Under ~$2k/month, mostly one country:** Stripe or Paddle is fine. The fee difference is $20–40/month. Don't optimize pennies at this stage.

**$2k–$20k/month, global customers:** Consider splitting payment methods. Card fees are the worst offender. Offering local rails cuts costs dramatically:

- **SEPA transfers** (EU) — near-zero cost via Stripe or Wise, but slow
- **iDEAL, Bancontact, BLIK** — local bank methods at 0.3–1% instead of 3%
- **Pix** (Brazil), **UPI** (India) — cheap and expected by local buyers
- **Alipay/WeChat Pay** (China) — required if you want that market at all

Stripe supports many of these natively. Enabling them is often a 10-minute configuration change that saves 2%+ on a meaningful share of transactions.

**High volume or price-sensitive markets:** Look at **Paddle** or **Lemon Squeezy** as merchant of record. You pay ~5%, but they handle VAT, sales tax, and compliance across dozens of jurisdictions. For a solo dev, that's often cheaper than hiring an accountant.

## Reduce Currency Conversion Losses

This is where solo developers quietly bleed money. Two rules:

1. **Price in local currencies.** Stripe's Adaptive Pricing or manual multi-currency pricing lets EU customers pay in EUR and US customers in USD. Conversion happens at checkout, not on your side, and buyers convert better when they see their own currency.

2. **Hold balances in multiple currencies.** Stripe and Wise both let you keep USD, EUR, and GBP balances. Convert in bulk when rates are favorable rather than paying per-transaction conversion on every sale. Wise's mid-market rate plus a small fixed fee is typically 0.4–0.6% versus Stripe's 1%+.

If you receive payouts to a country with capital controls or unstable currency, use Wise or Payoneer as an intermediary rather than direct bank settlement.

## Don't Ignore the Hidden Costs

Processing fees are visible. These aren't:

- **Chargebacks** — $15–25 per dispute plus the refunded amount. High-risk digital goods see 0.5–1% dispute rates. Use Stripe Radar or 3D Secure on high-value transactions.
- **Failed payments** — involuntary churn from expired cards runs 5–10% of subscriptions. Dunning emails and card updater services recover most of it.
- **Refund fees** — many processors keep the original transaction fee on refunds. On a $100 refund you lose ~$3.
- **Payout minimums and holds** — new accounts often face 7–14 day rolling reserves. Budget for cash flow gaps.

## A Workable Default Setup

For most solo developers selling globally, this stack balances cost and simplicity:

- **Stripe** as primary processor with local payment methods enabled
- **Multi-currency pricing** in your top 3–5 markets
- **Wise Business** for payouts and currency holding
- **Paddle** as a fallback for EU-heavy B2C sales where VAT compliance is painful
- **Stripe Tax** or Paddle's MoR to avoid registration thresholds

Expect blended fees of 3–3.5% instead of 4.5–5%. On $10k/month, that's $1,500–2,000 saved annually — real money for a one-person company.

## Next Steps

1. Pull your last 3 months of payment data and calculate your **actual blended fee rate** — most developers are surprised.
2. Enable at least two local payment methods in your top non-domestic market this week.
3. Open a multi-currency balance (Stripe or Wise) and stop converting on every transaction.
4. Check whether your sales volume crosses EU/UK VAT thresholds — if so, evaluate a merchant-of-record provider.
5. Set up dunning emails and 3D Secure rules to cut failed payments and chargebacks.

Small percentage points compound. Fix the leaks before you chase more customers.