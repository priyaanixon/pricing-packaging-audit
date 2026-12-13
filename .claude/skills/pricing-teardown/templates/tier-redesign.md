# Recommended Tier Structure & Validation Plan

**Based on:** [`01-packaging-audit.md`](01-packaging-audit.md) and [`02-competitor-benchmark.md`](02-competitor-benchmark.md)
**Tiers changed:** [N of N] · **Gates moved:** [N] · **Segments affected:** [List]
**Overall recommendation:** [One sentence — the single change that matters most]

> **Rules before you fill this in:**
> - **Every change names the ICP segment it helps** and the conversion or expansion risk it creates.
> - **Every proposed change is tagged `[RECOMMENDATION]`** — never presented as what the pricing "should obviously" be.
> - **No invented competitor prices.** Any comparison references `02-competitor-benchmark.md` or `[VERIFY]`.
> - **Grandfathering is not optional.** Any change to an existing tier needs a migration note.

---

## 1. Proposed packaging adjustments

| Tier & target buyer | Proposed price & metric | Key included capabilities | Primary upgrade trigger | Segment served | Change from today |
|---|---|---|---|---|---|
| **[Starter]** — Solo / small team | [$X/mo] | [Core workflow + 1–2 integrations] | [Volume cap or team approvals] | Segment 1 | [e.g., "No change"] or `[RECOMMENDATION]` [what moved] |
| **[Growth]** — Mid-market team | [$X/mo or $/yr] | [Team workflows, Slack/CRM sync, unlimited viewer seats] | [SSO, custom roles, multi-workspace] | Segment 2 | `[RECOMMENDATION]` [e.g., "Free viewer seats moved down from Enterprise"] |
| **[Enterprise]** — Large org | [Custom] | [SSO/SAML, audit logs, SLA, dedicated onboarding] | — | Segment 3 | [e.g., "No change — gates are correctly placed"] |

**Change rationale:**
- **[Change 1]:** [What moved, from where to where, and the mechanism it fixes — e.g., "Reviewer seats are now free on Growth because per-seat pricing was driving reviewers to CSV exports."]
- **[Change 2]:** [same]
- **What we deliberately did not change:** [Which gate stays where, and why — e.g., "Audit logs stay on Enterprise; governance buyers in Segment 3 pay for this, and moving it down would cost expansion revenue without unlocking a blocked segment."]

## 2. Gate moves (from the audit's Activation / Expansion classification)

| Gate | Current tier | Proposed tier | Type | Segment unblocked | Expansion revenue at risk |
|---|---|---|---|---|---|
| [e.g., Viewer seats] | Growth (paid) | Growth (free) | Activation | Segment 2 | [e.g., Low — viewers weren't paying] |
| [e.g., SSO] | Enterprise | Growth | Activation | Segment 2 | [e.g., Medium — some SMBs upgrade for SSO] |
| [e.g., Audit logs] | Enterprise | Enterprise | Expansion | None — correctly gated | [None] |

- **Every Activation gate moved down** is listed here, with the segment it unblocks.
- **Every Expansion gate left in place** is listed with the expansion revenue it protects.
- **If an Activation gate stays put**, say why — there should be a named reason, not a default.

## 3. Low-risk validation experiments

Each experiment needs a hypothesis, a success metric, a sample, a duration, and a rollback. "Low-risk" means the rollback is real.

### Experiment 1 — Packaging / gate test
- **Hypothesis:** [e.g., "Free viewer seats on Growth will increase seat expansion and reduce CSV exports."]
- **Change tested:** [Exactly what's offered, to whom]
- **Success metric:** [e.g., "Viewer seats per account +30%; CSV exports −25%"]
- **Sample:** [e.g., "New Growth deals only, 30 days, ~15 accounts"]
- **Duration:** [30 days]
- **Rollback plan:** [e.g., "Revert to paid viewer seats for new deals; existing deals grandfathered"]
- **What would prove the hypothesis wrong:** [e.g., "No change in CSV exports — viewers aren't the bottleneck"]

### Experiment 2 — Price / anchor test
- **Hypothesis:** [e.g., "Annual-only billing on Growth speeds payback by locking in commitment."]
- **Change tested:** [e.g., "Annual-only with a 2-month discount vs. monthly"]
- **Success metric:** [e.g., "Payback period under 6 months; annual close rate within 5 points of monthly"]
- **Sample:** [e.g., "New inbound Growth leads, split 50/50"]
- **Duration:** [60 days]
- **Rollback plan:** [e.g., "Restore monthly option; honor annual deals already signed"]
- **What would prove the hypothesis wrong:** [e.g., "Close rate drops more than 10 points — buyers need monthly flexibility"]

## 4. Migration & grandfathering

| Existing customer group | Current price / limits | Change | Grandfathering policy | Migration trigger |
|---|---|---|---|---|
| [Legacy Growth subscribers] | [$X/mo, N seats] | [What changes] | [e.g., "Lock current rate for 12 months"] | [Renewal date, or opt-in on upgrade] |
| [Enterprise contracts] | [Custom] | [What changes] | [e.g., "Honor current contract term"] | [Next renewal] |
| [Trial users in flight] | [Trial terms] | [What changes] | [e.g., "Convert under new terms"] | [Trial end] |

- **Revenue impact of grandfathering:** [Estimated dollar cost of the legacy cohort, and for how long]
- **Internal communication:** [Who needs to know before launch — CS, sales, support, finance]
- **Customer communication:** [Who gets told, when, and by whom]
- **What happens if a legacy customer is unhappy:** [The escalation path]

## 5. What this redesign does not fix

Honest scope limits — the problems this plan leaves for later.

- **[Problem not addressed]:** [Why it's out of scope, and what would be needed to fix it]
- **[Problem not addressed]:** [same]

## 6. Next steps
1. **Fastest packaging fix to ship this quarter:** [The single change, and the activation gate it unblocks]
2. **Riskiest assumption to validate with customers:** [The hypothesis most likely to be wrong, and how to test it cheaply]
3. **Willingness-to-pay questions for discovery calls** (ask verbatim):
   - [WTP question 1 — e.g., "At what team size would paying per reviewer become a problem for you?"]
   - [WTP question 2 — e.g., "If SSO were only on the enterprise plan, what would that mean for your buying process?"]
