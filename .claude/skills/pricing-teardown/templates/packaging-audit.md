# Pricing & Packaging Tear-Down: [Product Name]

**Pricing page source:** [URL or "pasted copy"]
**Competitor input:** [Provided / `[VERIFY: competitor pricing not supplied]`]
**ICP reference:** `context/icp-segments.md`
**Tiers reviewed:** [e.g., Starter, Growth, Enterprise]
**Current value metric:** [Per seat / Monthly volume / Flat tier]
**Entry motion:** [Free / Reverse trial / Time-limited trial / Demo-only]
**Overall packaging diagnosis:** [2-sentence executive summary of what works and what blocks growth — one sentence on the strength, one on the biggest blocker]

---

## 1. Value-metric scorecard

Rate each criterion using the bands in `context/pricing-principles.md`: **Strong / Workable / Weak / Broken.** A score without a band is an opinion.

| Criterion | Rating | Diagnosis | Segment most affected |
|---|---|---|---|
| **Aligns with customer value** | [Rating] | [Does paying more = getting more value? Name the behavior the metric rewards or punishes.] | [Segment 1 / 2 / 3] |
| **Easy for buyers to predict** | [Rating] | [Can a CFO forecast next year's bill? Name where the forecast breaks.] | [Segment] |
| **Encourages team adoption** | [Rating] | [Does seat pricing punish adding collaborators or reviewers?] | [Segment] |
| **Scales with the customer's growth** | [Rating] | [Does the metric grow when the customer succeeds, or before they do?] | [Segment] |
| **Self-selectable** | [Rating] | [Can a visitor tell which tier is for them from the subtitle and 3 differentiators?] | [Segment] |

**Overall value-metric rating:** [Band] — [One sentence: the strongest criterion and the weakest.]

## 2. Feature-gating & upgrade bottlenecks

Every row names the gate's classification and the segment it affects. An **Activation** gate blocks first value; an **Expansion** gate blocks scale. They need different fixes — never treat them as one finding.

| # | Issue | Gate type | Where it happens | Segment affected | Why it hurts conversion or expansion | Evidence | Recommended fix |
|---|---|---|---|---|---|---|---|
| 1 | [e.g., Seat tax on reviewers] | Activation | [Starter → Growth] | Segment 2 | [Champions export to CSV instead of inviting reviewers] | [Input source / `[HYPOTHESIS]`] | [Include unlimited free reviewer seats] |
| 2 | [e.g., Price cliff] | N/A — pricing | [Growth → Enterprise] | Segment 2 | [3x price jump with no bridge tier; mid-market buyers stall] | [Pricing copy] | [Add usage/volume add-on pack] |
| 3 | [e.g., Misplaced gate] | Activation | [Starter plan] | Segment 2 | [Core integration gated too high, blocking first value] | [Input source / `[HYPOTHESIS]`] | [Move integration down to Starter] |
| 4 | [e.g., Audit log on Enterprise only] | Expansion | [Enterprise] | Segment 3 | [Correctly gated — audit buyers pay for governance] | [Pricing copy] | [No change — legitimate expansion gate] |

**Row rules:**
- **One critique, one lever.** If a row mixes price level, packaging, and gating, split it into separate rows.
- **Rank by revenue impact**, not by how egregious the gate looks. The ugliest gate is often not the most expensive one.
- **Row 4 exists to show the audit can approve a gate**, not just flag one. A table that flags everything isn't an audit.

## 3. Price-cliff & dead-zone analysis

| Tier boundary | Our price | Next tier price | Jump | Buyer segment in the gap | Self-serve path available? |
|---|---|---|---|---|---|
| [Starter → Growth] | $[X]/mo | $[Y]/mo | [X]× | [Segment] | [Yes / No] |
| [Growth → Enterprise] | $[X]/mo | $[Y]/yr | [X]× | [Segment 2] | [No — demo-gated] |

- **Dead zone:** [Name the segment that has no viable tier, or "none identified"]
- **Bridge option:** [What a buyer in the dead zone does today — overpay, downgrade, churn, or stay on a spreadsheet]
- **Competitor comparison for this gap:** [How competitors handle the mid-market path, or `[VERIFY]`]

## 4. Segment impact summary

| Segment | Activation risk | Expansion risk | Net assessment |
|---|---|---|---|
| Segment 1 (10–50) | [e.g., Low — self-serve works] | [e.g., Cap hit before value] | [One-line verdict] |
| Segment 2 (50–300) | [e.g., **High — SSO gated**] | [e.g., **High — dead zone**] | [One-line verdict] |
| Segment 3 (300+) | [e.g., Low — security stack complete] | [e.g., Low — governance gated correctly] | [One-line verdict] |

- **Segment with the most packaging leverage:** [Which one, and why]
- **Segment being lost today:** [Which one, and to what — a competitor, a dead zone, or do-nothing]

## 5. Observations vs. recommendations
Required separation. Observations describe what the pricing does today; recommendations are our proposed changes.

**Observations (from the input):**
- [e.g., "Reviewer seats are billed at full price on all tiers" — pricing copy]

**Recommendations (`[RECOMMENDATION]`):**
- `[RECOMMENDATION]` [e.g., "Make reviewer seats free on all tiers" — rationale + segment]

**Hypotheses (`[HYPOTHESIS]` — need validation):**
- `[HYPOTHESIS]` [e.g., "Mid-market buyers stall at the Growth→Enterprise jump" — no call notes yet]

## 6. What this audit could not determine
- **Missing competitor data:** [`[VERIFY: ...]` items]
- **Missing internal data:** [e.g., no conversion rates by tier, no churn reasons]
- **Assumptions made:** [List anything tagged `[ASSUMPTION — confirm]`]
- **What would change the diagnosis:** [The 1–2 data points that would most move the findings]
