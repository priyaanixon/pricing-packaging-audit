# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Competitor pricing accuracy
- **No invented competitor pricing.** Base every comparison strictly on provided pricing copy, sales notes, or public data in the input.
- **Mark gaps `[VERIFY: what to check]`** — not just `[VERIFY]`. Name the missing tier, limit, or add-on, e.g., `[VERIFY: Enterprise tier price]`.
- **Distinguish list price from effective price.** Published pricing is list. The price a buyer actually pays after annual discounts, overage, and add-ons is effective. Don't compare our list to their effective, or vice versa.
- **Don't infer limits from absence.** "Their pricing page doesn't mention an API cap" is not "they have no API cap." Tag it.
- **Quote competitor pricing verbatim** when it's in the input. Paraphrased pricing is how a number drifts.

## Critique mechanics, not just numbers
- **Explain the mechanism, not just the prescription.** Do not say "raise prices 20%." Say which value metric, usage cap, or feature gate blocks conversion or expansion, and *how*.
- **Every critique names the buyer behavior it changes.** "This gate blocks activation" is a mechanism; "this gate is bad" is an opinion.
- **One critique, one lever.** A finding that mixes pricing level, packaging, and gating is three findings wearing a trench coat.
- **Rank by revenue impact, not by how wrong it looks.** The ugliest gate isn't always the most expensive one.
- **Separate observation from recommendation.** What the pricing does today is an observation. What to change is ours — label it `[RECOMMENDATION]`.

## Buyer psychology grounded in evidence
- **Flag gates that block initial activation.** Hiding core integrations, basic SSO, or permissions behind Enterprise when mid-market buyers require them is an activation tax, not an upsell.
- **Name the buyer segment affected.** A gate that's fine for enterprise is a dealbreaker for mid-market. Say which segment, at what size.
- **Distinguish expansion gates from activation gates.** A gate that blocks first value is worse than one that blocks scale — and the two need different fixes.
- **Don't psychologize without evidence.** "Buyers will feel nickel-and-dimed" needs a call note, a review, or a churn reason behind it. Otherwise it's `[HYPOTHESIS]`.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/pricing-teardown/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[slug]/`.
- **Always include the audit/checklist** when the skill defines one — saved as a numbered file in Code/Cowork, or a final section in chat.

## When rules conflict
- **Accuracy beats completeness.** If a tier price is unknown, leave it `[VERIFY]` rather than estimating.
- **Mechanism beats prescription.** A critique that explains *why* beats one that just says *what*.
- **Activation beats expansion.** When two gates compete for attention, fix the one blocking first value first.
- **Evidence beats intuition.** A grounded hypothesis with a call note beats a confident claim with none.
