# Current Pricing Copy: TrustFill (Security Questionnaire Tool)

**Source:** [Pricing page URL + capture date / pasted copy]
**Prepared by:** [Name]
**Date collected:** [YYYY-MM-DD]
**ICP reference:** `context/icp-segments.md`

> **Fidelity note:** the tier copy below is preserved exactly as published. Any interpretation, gap flag, or segment mapping is in the extraction sections, not the copy itself.

---

## Our current tiers

### Starter — $149/month (billed annually)
- Includes 2 user seats ($49/mo per extra seat)
- Up to 5 security questionnaires per month
- PDF & Excel export
- Email support

### Growth — $499/month (billed annually)
- Includes 5 user seats ($49/mo per extra seat)
- Up to 20 security questionnaires per month
- Slack notifications & approval routing
- CRM integration (Salesforce / HubSpot)

### Enterprise — Custom pricing (starts at $36,000/year)
- Unlimited questionnaires & seats
- SSO / SAML & Role-Based Access Control (RBAC)
- Dedicated Slack channel & custom security review SLA

---

## Extraction: value metrics and price structure

| Tier | Price | Billing | Value metric | Seats included | Questionnaires/mo | Annual floor |
|---|---|---|---|---|---|---|
| Starter | $149/mo | Annual | Per seat + questionnaire cap | 2 | 5 | $1,788/yr |
| Growth | $499/mo | Annual | Per seat + questionnaire cap | 5 | 20 | $5,988/yr |
| Enterprise | Custom, starts $36,000/yr | Annual | Flat (unlimited) | Unlimited | Unlimited | $36,000/yr |

- **Extra seat price:** $49/mo — consistent across Starter and Growth.
- **Value metric conflict:** the product charges on **two metrics at once** (seats *and* questionnaires). A buyer hitting a seat limit and a buyer hitting a questionnaire limit face different upgrade decisions. `[FLAG: dual metric]`
- **Annual-only billing** — no monthly option published. `[VERIFY: is monthly available on request?]`
- **Growth → Enterprise price jump:** $5,988/yr → $36,000/yr = **6.0×**.
- **Starter → Growth price jump:** $1,788/yr → $5,988/yr = **3.3×**.

## Segment mapping

| Tier | Segment served | Fits? | Why |
|---|---|---|---|
| Starter | Segment 1 (10–50) | Yes | Self-serve price, but the questionnaire cap and Slack gate cause month-2 churn |
| Growth | Segment 2 (50–300) | **Partly** | Price fits mid-market (~$6K/yr), but RBAC and reviewer seats force a 6× jump |
| Enterprise | Segment 3 (300+) | Yes | SSO, RBAC, SLA all correctly placed for enterprise |

- **Segment 2 is the swing segment, and the packaging breaks there.** Growth is priced for mid-market but gated for enterprise — the buyer who needs RBAC must jump 6× to get it.
- **No tier serves a 250-person team that needs RBAC but not unlimited everything.**

## Known sales & churn friction (from PM)
- **Mid-market teams (100–250 employees)** love Growth at ~$6K/yr, but refuse to jump to $36K/yr Enterprise just to get **RBAC** or add **10 occasional engineering reviewers**.
  - *Root cause:* RBAC and reviewer seats are **activation gates** for Segment 2, not expansion features.
  - *Source:* `[CUSTOMER INPUT: sales call notes — confirm date and count]`
- **Starter users churn in month 2** because **Slack notifications** are locked behind Growth, so reviewers forget to approve answers.
  - *Root cause:* Slack approval routing is an **activation gate** — without it the product doesn't deliver its core value.
  - *Source:* `[CUSTOMER INPUT: churn reasons — confirm count and date]`

## Competitor pricing notes (as provided)

### ShieldVault (enterprise rival)
- **Pricing:** No public pricing; starts around $42,000/year
- **Onboarding:** 10-week paid onboarding fee
- **Value metric:** per workspace, **unlimited reviewers**
- *Tag:* `[VERIFY: exact starting price and onboarding fee — no public source given]`
- *Relevance:* their unlimited-reviewer model is the exact feature TrustFill charges $49/mo for. A mid-market buyer comparing the two sees per-reviewer pricing as a penalty.

### QuickComply (PLG rival)
- **Free tier:** up to 2 questionnaires/month
- **Pro:** $299/month **flat** for unlimited seats and 15 questionnaires/month
- **Enterprise:** $18,000/year with SSO
- *Tag:* `[VERIFY: capture date — PLG pricing changes frequently]`
- *Relevance:* QuickComply's Pro tier is the dead-zone bridge TrustFill lacks — $3,588/yr, unlimited seats, mid-market price. And their Enterprise at $18K sits **halfway** between TrustFill's Growth and Enterprise.

## Competitive gap, in one view

| Dimension | TrustFill | ShieldVault | QuickComply |
|---|---|---|---|
| Entry price | $149/mo | ~$42K/yr | Free |
| Mid-market anchor | $499/mo | None (enterprise only) | $299/mo |
| Self-serve path to mid-market | Yes (but gated) | No | Yes |
| Reviewer seats | $49/mo each | Unlimited | Unlimited |
| RBAC | Enterprise only | `[VERIFY]` | `[VERIFY]` |
| SSO | Enterprise only | `[VERIFY]` | Enterprise ($18K/yr) |
| Price jump to enterprise | 6.0× | — | ~5.0× (from $299 to $18K/yr) |

## Flags for the audit

- **`[FLAG: dual value metric]`** — seats *and* questionnaires both gate. Buyers hit whichever comes first, and the two limits create different upgrade stories.
- **`[FLAG: RBAC is an activation gate for Segment 2]`** — it's Enterprise-only, but mid-market buyers require it. That's the 6× jump the sales team says buyers refuse.
- **`[FLAG: reviewer seats are an activation gate for Segment 2]`** — $49/mo per occasional reviewer punishes the collaboration that makes the product useful. ShieldVault and QuickComply both include unlimited reviewers.
- **`[FLAG: Slack approval routing is an activation gate for Segment 1]`** — it's the mechanism by which the product delivers value, and it's behind Growth. This is the stated cause of month-2 churn.
- **`[FLAG: no mid-market bridge]`** — the $6K → $36K jump is the dead zone. QuickComply's $3.6K Pro and $18K Enterprise bracket it.

## Open items
- `[VERIFY: is monthly billing available on request?]`
- `[VERIFY: ShieldVault exact starting price and onboarding fee]`
- `[VERIFY: QuickComply pricing capture date]`
- `[VERIFY: does QuickComply offer RBAC, and at which tier?]`
- `[CONFIRM: sales call count and date for the mid-market friction claim]`
- `[CONFIRM: churn count and date for the Starter month-2 claim]`
