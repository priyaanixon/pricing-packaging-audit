---
name: pricing-teardown
description: Evaluate a product's pricing tiers against competitor models and ICP segments to flag upgrade bottlenecks, feature-gating mistakes, and value-metric mismatches.
---

# Pricing & Packaging Tear-Down Simulator

## Step 1: Load monetization principles and audit inputs
1. Read `context/pricing-principles.md` and `context/icp-segments.md` if available. If either is missing, proceed but flag it in the monetization check.
2. Read the user's pricing page copy, tier breakdown, and competitor pricing notes.
   - **Ask up to 2 short questions first if:** current tier prices/limits are missing, or target customer segments are missing.
   - **Do not ask** if the inputs are sufficient — make a reasonable call and tag it `[ASSUMPTION — confirm]`.
3. Map and record before building:
   - **Primary value metric:** per seat, usage volume, active workspaces, revenue/spend, or flat tier — and whether it scales with customer value.
   - **Entry barrier:** free tier, reverse trial, time-limited trial, or demo-gated.
   - **Tier-to-tier jumps:** the price at each boundary, and what triggers an upgrade.
   - **Feature gates:** every gated feature, which tier it sits in, and which segment needs it.
   - **Competitor tier prices and limits:** quoted verbatim where stated. Missing values → `[VERIFY: specific gap]`.

4. **Classify every gate before criticizing it:**
   - **Activation gate** — blocks a buyer from reaching first value (core integration, basic permissions, required SSO).
   - **Expansion gate** — blocks scale or advanced use after value is proven (usage caps, advanced reporting, audit logs).
   - **Rule:** an activation gate is almost always a packaging mistake; an expansion gate is often a legitimate upsell. Never treat them as the same finding.

5. **Tag every claim with its evidence status:**
   - **Stated in input** — pricing copy, sales notes, or public data. State the source.
   - `[VERIFY: what to check]` — a specific missing tier price, limit, or add-on.
   - `[HYPOTHESIS]` — a buyer-behavior claim with no call note, review, or churn reason behind it.
   - `[RECOMMENDATION]` — our proposed change. Never presented as an observation about the current pricing.

## Step 2: Build the 3 core deliverables
Apply `context/pricing-principles.md` and the repo's global rules — especially *no invented competitor pricing*, *critique mechanics*, and *activation beats expansion*.

1. **Packaging & value-metric audit** (`templates/packaging-audit.md`):
   - **Score the value metric:** does it scale with customer value? Does it punish the behavior you want?
   - **Flag every feature gate** with its classification (Activation / Expansion) and the ICP segment it affects.
   - **Identify upgrade bottlenecks and price cliffs** — name the jump, the price, and the buyer behavior it changes.
   - **One critique, one lever.** A finding that mixes price level, packaging, and gating is three findings.
   - **Rank by revenue impact**, not by how egregious the gate looks.

2. **Competitor pricing & packaging benchmark** (`templates/competitor-benchmark.md`):
   - Compare entry friction, scaling metric, and mid-market vs. enterprise fences side by side.
   - **Quote competitor pricing verbatim** where stated. `[VERIFY: specific gap]` where not.
   - **List price vs. effective price:** don't compare our list price to their effective price, or the reverse.
   - **Don't infer limits from absence.** "Their page doesn't mention an API cap" is a fact; "they have no cap" is a conclusion.

3. **Recommended tier redesign & experiments** (`templates/tier-redesign.md`):
   - Specific packaging fixes: which features move between tiers, which caps change, which tier names need clarifying.
   - **Every change names the ICP segment it helps** and the expansion revenue or conversion risk it creates.
   - **Grandfathering impact** stated for any major tier change — existing customers, contracts, and renewal dates.
   - **2 low-risk pricing tests**, each with a hypothesis, a success metric, and a rollback plan.

## Step 3: Output
- **In Claude web / Projects:** Return all 3 deliverables plus the monetization check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-packaging-audit.md`
  - `02-competitor-benchmark.md`
  - `03-tier-redesign.md`
  - `00-monetization-check.md` (the Step 4 check, written to file)

## Step 4: Monetization sanity check
Before finishing, verify and record:
- **Gate classification:** count Activation vs. Expansion gates. List any that were misclassified on first pass.
- **Segment attribution:** every recommendation names an ICP segment. Quote any that don't.
- **Competitor pricing tags:** count `[VERIFY: ...]` items. List any competitor price that appears without a source — there should be none.
- **Buyer-behavior claims:** count `[HYPOTHESIS]` items. If a claim is presented as fact without a call note, review, or churn reason, flag it.
- **Recommendation labels:** confirm every proposed change is tagged `[RECOMMENDATION]` and never described as what the pricing "should obviously" be.
- **Grandfathering:** confirm every major tier change has a migration note. If any is missing, flag it.
- **The 3 next steps:**
  1. **Fastest packaging fix to ship this quarter** — and which activation gate it unblocks.
  2. **Riskiest assumption to validate with customers** — and how to test it cheaply.
  3. **2 willingness-to-pay questions** for upcoming discovery calls — specific enough to ask verbatim.

## Rules
- **No invented competitor pricing.** Base comparisons strictly on provided pricing copy, notes, or public data. Mark gaps `[VERIFY: specific gap]`.
- **Critique mechanics, not just numbers.** Explain *why* a value metric, usage cap, or feature gate blocks conversion or expansion.
- **Keep buyer psychology grounded.** Name the segment; don't psychologize without evidence.
- **Activation beats expansion.** Fix the gate blocking first value before the gate blocking scale.
- **Flag, don't fill.** When a price or limit is unknown, tag it — don't estimate.
