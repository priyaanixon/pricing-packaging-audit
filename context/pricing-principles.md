# SaaS Pricing & Packaging Principles

Read on every run by the pricing-teardown skill. This file holds **process principles** — how to diagnose pricing and packaging. Product-specific pricing and ICP segments live in `context/icp-segments.md` and the pricing page input.

## Core diagnostic checks

### 1. Value-metric alignment
- **Principle:** The best pricing scales as the customer gets more value (e.g., questionnaires completed, active workflows) — not by penalizing collaboration (charging high per-seat fees for occasional reviewers).
- **Test:** Does the metric grow when the customer succeeds? Does it punish the behavior you want (sharing, inviting reviewers, adopting more seats)?
- **Failure mode:** Per-seat pricing for read-only or occasional users → buyers restrict access to save money → adoption stalls → renewal risk.
- **Segment anchor:** Per-seat works for daily operators; it fights you for occasional approvers and read-only stakeholders.

### 2. Activation vs. monetization gates
- **Principle:** Never lock features required to prove initial value behind higher tiers. Gate scale, governance, custom branding, and advanced automation instead.
- **Test:** Can a buyer reach first value on the entry tier without a sales call or an upgrade?
- **Classification:** Every gate is **Activation** (blocks first value) or **Expansion** (blocks scale after value is proven). They need different fixes — never treat them as one finding.
- **Segment anchor:** SSO, basic permissions, and core integrations are *activation* for mid-market and enterprise; they're legitimate *expansion* gates only for very small teams.

### 3. No "dead zone" price cliffs
- **Principle:** Jumping from $99/mo self-serve straight to "$25,000/yr Talk to Sales" stalls mid-market buyers who want predictable team pricing.
- **Test:** Is there a self-serve or predictable path for every segment between your entry tier and your enterprise contract?
- **Failure mode:** The dead zone forces buyers to either overpay for enterprise or churn down to a competitor with a mid-tier.
- **Segment anchor:** Mid-market (50–500 employees) is the segment most often lost to a dead zone.

### 4. Clear buyer self-selection
- **Principle:** A visitor should know which tier is built for them within 10 seconds by reading the tier subtitle and 3 core differentiators.
- **Test:** Read only the tier names and subtitles. Can you say who each tier is for without reading the feature list?
- **Failure mode:** Tier names that describe *size* ("Pro," "Business") without describing *who* force buyers to compare feature tables — and comparison favors the competitor with the longer list.
- **Segment anchor:** Self-selection matters most for self-serve buyers; enterprise buyers self-select through a sales conversation, not a pricing page.

## Common anti-patterns to flag

| Anti-pattern | Why it fails | What to check instead |
|---|---|---|
| Charging per seat for read-only stakeholders or occasional approvers | Penalizes the collaboration that creates value; buyers restrict access | Is the value metric tied to the person doing the work, or the person reviewing it? |
| Hiding standard security/compliance basics (2FA, basic audit logs) on entry plans | Blocks activation for any buyer with a security review; creates a support escalation and a lost deal | Is this feature required to *start using* the product, or to *scale* it? |
| Bundling unrelated features into a bloated tier to justify a higher price | Buyers can't tell what they're paying for; procurement questions the whole tier | Can each feature in the tier be justified by one buyer need? |
| Usage caps that trigger before the buyer reaches value | The cap becomes the first thing they experience, not the last | Does the free/entry tier allow the customer to *prove* value before hitting the cap? |
| Overage pricing that punishes growth | Customers throttle usage to avoid surprise bills | Is overage priced so growth is welcomed, not feared? |
| Feature parity between tiers that makes upgrading pointless | No reason to upgrade; expansion revenue stalls | Does each tier boundary have a clear trigger the buyer will hit as they grow? |
| Discounting the enterprise tier to close mid-market deals | Blurs the packaging story; trains buyers to negotiate | Is there a mid-tier for this buyer, or are we mis-pricing the enterprise tier? |

## Scoring guidance
When the packaging audit scores a value metric or gate, use these bands so scores are consistent across runs.

- **Strong** — the metric grows with customer value and doesn't punish collaboration.
- **Workable** — the metric is defensible but has a known edge case (e.g., per-seat for a mostly-operator team).
- **Weak** — the metric penalizes the behavior the product needs (e.g., per-seat for a product whose value comes from reviewers).
- **Broken** — the metric actively prevents activation or drives churn.

A score without a band isn't a score — it's an opinion.

## When principles conflict
- **Activation beats expansion.** If a gate blocks first value, fixing it comes before any expansion optimization.
- **Revenue beats elegance.** A slightly messy pricing page that converts beats a clean one that doesn't.
- **Segment clarity beats tier count.** Three tiers a buyer can self-select beats five they have to compare.
- **Evidence beats intuition.** A grounded hypothesis with a call note or churn reason beats a confident claim with none.
