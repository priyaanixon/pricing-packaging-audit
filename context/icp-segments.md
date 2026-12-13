# Target ICP Segments & Buying Behavior

Read on every run by the pricing-teardown skill. Every finding in the audit must name which segment it affects — a gate that's fine for one segment is a dealbreaker for another.

## Segment 1: Small / Early-stage Teams (10–50 employees)
- **Buyer:** Founder or Ops Lead
- **Budget & motion:** Credit card, self-serve, under $300/mo
- **Primary need:** Fast setup, zero sales calls, immediate relief from manual work
- **Buying trigger:** [e.g., First customer asking for a security questionnaire]
- **What they will not do:** Sit through a demo, sign an annual contract, or talk to procurement
- **Gate tolerance:** Very low — any gate that requires a sales call or an upgrade before first value loses the deal
- **Willingness-to-pay driver:** Time saved in week one
- **Common churn trigger:** Hitting a cap before they've proven value

## Segment 2: Mid-Market Growth Teams (50–300 employees)
- **Buyer:** Department Head / VP (economic buyer) + Team Lead (champion)
- **Budget & motion:** $10K–$30K/yr, expects transparent pricing and a 14-day pilot
- **Primary need:** Cross-team collaboration, Slack/CRM integrations, clear audit trail
- **Buying trigger:** [e.g., A stalled enterprise deal, a failed audit, or headcount crossing a reporting threshold]
- **What they will not do:** Buy without a pilot, or accept a price they can't forecast
- **Gate tolerance:** Low for activation features (SSO, integrations, permissions), moderate for scale features
- **Willingness-to-pay driver:** Predictable cost at their team size — per-seat for a 40-person team is a budgeting problem
- **Common churn trigger:** A price cliff between self-serve and enterprise, or a required feature locked above their tier
- **This is the segment most often lost to a dead zone** — see `context/pricing-principles.md`

## Segment 3: Enterprise (300+ employees)
- **Buyer:** Director / VP + InfoSec & Procurement
- **Budget & motion:** $40K+/yr annual contract, security review required
- **Primary need:** SSO/SAML, role-based permissions, custom SLAs, dedicated support
- **Buying trigger:** [e.g., Compliance deadline, vendor consolidation, or a failed security review]
- **What they will not do:** Buy without a security review, or accept a contract without an SLA
- **Gate tolerance:** High for price, zero for security gaps — SSO and RBAC are table stakes, not upsells
- **Willingness-to-pay driver:** Risk reduction and audit defensibility
- **Common churn trigger:** A security or compliance gap discovered post-sale

## Segment comparison

| Dimension | Segment 1 (10–50) | Segment 2 (50–300) | Segment 3 (300+) |
|---|---|---|---|
| **Buying motion** | Self-serve | Pilot + sales | Procurement + security review |
| **Price sensitivity** | High | Medium | Low (but scrutiny is high) |
| **Activation blockers** | Sales call required, upgrade before first value | Missing SSO, missing integration, unpredictable cost | Security gaps, no SLA |
| **Legitimate expansion gates** | Usage caps, advanced automation | Advanced reporting, governance, audit depth | Custom SLAs, dedicated support, custom branding |
| **Dead-zone risk** | N/A | **High** | Low |
| **Time to value expectation** | Same day | Under 14 days (pilot) | 30–90 days |

## Cross-segment rules
- **A gate is not universally good or bad — it's segment-specific.** The same SSO gate is an activation mistake for mid-market and a legitimate enterprise feature. Always name the segment before calling a gate a mistake.
- **The mid-market is the swing segment.** It's the one most often lost, the one most sensitive to dead zones, and the one where pricing packaging decisions have the highest revenue leverage.
- **Segment sizes overlap at the edges.** A 45-person team can buy like mid-market, a 350-person team can buy self-serve. Segment is a buying behavior, not just a headcount band.
- **Don't average across segments.** A finding that affects only Segment 2 is a Segment 2 finding — not "a customer problem."

## What this file does not decide
- **Actual prices and tiers** — those come from the pricing page input.
- **Feature inventory** — that comes from the pricing page and product docs.
- **Competitive positioning per segment** — that's the competitor benchmark's job.

## Last validated
- **Date:** [YYYY-MM-DD]
- **Source:** [e.g., win/loss data, sales call review, customer interviews]
- **Confidence:** [High / Medium / Low — and why]
