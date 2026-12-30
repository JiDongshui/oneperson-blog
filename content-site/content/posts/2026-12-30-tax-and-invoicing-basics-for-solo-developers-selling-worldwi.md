---
title: "Tax and Invoicing Basics for Solo Developers Selling Worldwide"
date: "2026-12-30T10:38:32.053Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# Tax and Invoicing Basics for Solo Developers Selling Worldwide

Selling software, templates, or freelance services globally is easier than ever. The tax and invoicing side is where most solo developers get stuck. This guide covers the practical minimum you need to stay compliant and get paid without surprises.

## 1. Know Your Tax Obligations Before You Sell

Your tax exposure depends on three things: where you live, where your customer lives, and what you sell.

**Income tax (your home country):** Almost every country taxes worldwide income for residents. Register as a sole proprietor, freelancer, or single-member LLC depending on your jurisdiction, and keep records of every payment received.

**Consumption tax (VAT/GST/sales tax):** This is the tricky one. Digital products and services are increasingly taxed where the *customer* is located, not where you are. Key thresholds to watch:

- **EU:** The OSS (One Stop Shop) scheme lets you register once and file for all EU countries. There's a €10,000/year threshold below which you can charge your local rate.
- **UK:** VAT registration is required above £90,000 in sales; digital services to consumers are taxed at the customer's rate.
- **US:** Economic nexus rules mean marketplaces and some states require collection once you cross state-specific thresholds (often $100,000 or 200 transactions).
- **Australia, Canada, Japan, and others:** Similar registration thresholds for non-resident sellers of digital services.

**The good news:** If you sell through a marketplace (Gumroad, Paddle, Lemon Squeezy, App Store, Google Play), the platform is usually the merchant of record and handles VAT/sales tax collection. If you sell directly via Stripe or your own checkout, you're the merchant of record and it's on you.

## 2. Choose Your Selling Structure Deliberately

Your payment setup determines your invoicing and tax workload.

| Setup | Who handles VAT/sales tax | Best for |
|---|---|---|
| Marketplace / MoR platform | The platform | Solo devs wanting zero tax admin |
| Stripe / PayPal direct | You | Higher margins, more control |
| Stripe Tax / Paddle as MoR | Platform or automated tool | Hybrid: direct sales with compliance help |

If you sell directly, tools like **Stripe Tax**, **Paddle**, or **Lemon Squeezy** can calculate, collect, and remit tax for you. The fees (typically 3–5% plus per-transaction costs) are usually cheaper than the accountant hours and penalty risk of doing it manually.

**Practical rule:** Start with a merchant-of-record platform. Move to direct sales only when volume justifies the overhead.

## 3. Build Invoices That Survive Scrutiny

A valid invoice protects you in audits and gets paid faster. Include these fields:

- Your legal name, address, and tax ID (VAT number if registered)
- Customer name and address (business customers need their VAT ID for reverse-charge)
- Unique sequential invoice number (never reuse or skip numbers)
- Invoice date and due date
- Line items with clear descriptions, quantities, and unit prices
- Subtotal, tax rate and amount, and total
- Currency and payment terms
- For B2B cross-border: a note like "VAT reverse charge — customer to account for VAT"

**Numbering matters.** Use a simple, unbroken sequence like `2025-0001`. Auditors check for gaps. Automate it — don't hand-number invoices in a spreadsheet you'll forget to update.

**Currency:** Invoice in the customer's currency when possible. Record the exchange rate and your home-currency equivalent on the same date for your bookkeeping.

## 4. Keep Records That Make Tax Season Boring

You don't need enterprise accounting. You need consistent, exportable records.

**Minimum viable bookkeeping:**

1. **Income log:** Date, customer, amount, currency, platform fee, net received, tax collected.
2. **Expense log:** Hosting, domains, tools, contractor payments, with receipts.
3. **Tax collected log:** If you collect VAT/sales tax, track it separately per jurisdiction.
4. **Contractor records:** If you pay freelancers, collect their tax IDs and issue required forms (1099 in the US, similar elsewhere).

**Tools that work for solo devs:** Wave (free), Bonsai, or a simple spreadsheet plus your bank's CSV export. Connect Stripe/PayPal to your accounting tool so transactions import automatically — manual entry is where errors and missed deductions happen.

**Retention:** Most jurisdictions require keeping records for 5–7 years. Back them up off your laptop.

## 5. Common Mistakes That Cost Real Money

- **Ignoring the customer's location.** A single EU consumer sale can trigger VAT obligations if you're past the threshold. Collect billing country at checkout.
- **Mixing personal and business money.** Open a separate bank account or use a business account. It makes bookkeeping and audits dramatically simpler.
- **Forgetting platform fees are deductible.** Stripe fees, marketplace commissions, and currency conversion costs are business expenses.
- **No written terms.** Your checkout should state refund policy, license terms, and who bears taxes. This protects you in disputes.
- **Waiting until you're "big enough."** Thresholds are lower than you think, and penalties for late registration often exceed the tax owed.

## Next Steps

1. **Identify your merchant-of-record status** for each sales channel you use today. Write it down.
2. **Check registration thresholds** for your home country and your top three customer countries.
3. **Set up one invoicing template** with sequential numbering and all required fields.
4. **Connect your payment processors** to a bookkeeping tool this week — automate before volume grows.
5. **Book a one-hour consultation** with an accountant familiar with cross-border digital sales. It's the highest-ROI expense you'll make this year.

Tax compliance isn't glamorous, but a clean setup lets you focus on shipping code instead of dreading April.