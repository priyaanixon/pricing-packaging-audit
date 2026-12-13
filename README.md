# pricing-packaging-audit
Claude skill that evaluates SaaS pricing tiers against competitor models and ICP segments to flag upgrade bottlenecks, feature-gating mistakes, and value-metric mismatches.
# Pricing & Packaging Tear-Down Simulator (Claude)

Evaluate your SaaS pricing tiers against competitor models and target customer segments to spot value-metric mismatches, broken upgrade paths, and feature-gating mistakes.

## What you get
- **Packaging & value-metric audit** — a scorecard using Strong/Workable/Weak/Broken bands, every feature gate classified as **Activation** or **Expansion**, and upgrade bottlenecks ranked by revenue impact.
- **Competitor pricing benchmark** — a side-by-side comparison with verbatim price quotes, list-vs-effective discipline, and a pricing-transparency dimension.
- **Tier redesign & validation plan** — specific gate moves with the segment each one unblocks, a grandfathering table, and two experiments with hypotheses, success metrics, and rollback plans.
- **A monetization check** — gate classification counts, segment attribution, `[VERIFY]` and `[HYPOTHESIS]` counts, and three next steps, saved as `00-monetization-check.md`.
- **Evidence discipline** — every competitor price is quoted or tagged `[VERIFY: specific gap]`, and every buyer-behavior claim is an Observation, a `[HYPOTHESIS]`, or a `[RECOMMENDATION]`.

## What this showcases (Product Marketing)
- **Value-metric alignment:** Tests whether pricing scales with the customer value buyers actually experience — or punishes adoption (per-seat pricing for reviewers is the classic failure).
- **Upgrade & expansion mechanics:** Identifies dead zones between tiers and features gated on the wrong plan — with the Activation/Expansion distinction that tells a real mistake from a legitimate upsell.
- **Competitive positioning through pricing:** Compares packaging structure, entry friction, and enterprise fences against real alternatives — including whether competitors publish their prices at all.
- **Segment-grounded critique:** Every finding names the ICP segment it affects. The same SSO gate is an activation mistake for mid-market and table stakes for enterprise, and the audit says which.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/pricing-principles.md` and `context/icp-segments.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Pricing & Packaging Tear-Down`.
2. Open `.claude/skills/pricing-teardown/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/pricing-principles.md`
   - `context/icp-segments.md`
   - All 3 files inside `.claude/skills/pricing-teardown/templates/`
4. Start a chat in that project and paste your pricing tiers + competitor pricing copy (or test with `inputs/example-pricing-page.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the three templates into a normal chat along with your pricing copy — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/pricing-packaging-teardown.git
   cd pricing-packaging-teardown
