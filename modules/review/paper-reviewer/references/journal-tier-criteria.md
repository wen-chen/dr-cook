# Journal Tier Criteria

Loaded by paper-reviewer during Step 5b (peer-review mode). Apply the column matching the `journal_tier` parameter to calibrate novelty threshold, methodology expectations, statistical standards, impact requirements, writing standard, and decision threshold. When `target_journal` is specified, identify the journal's scope and impact factor, then map to the nearest tier.

---

## Tier Definitions

**top** — Flagship generalist and elite domain journals. Examples: Nature, Cell, Science, NEJM, Lancet, Nature Medicine, Nature Methods.

**mid** — Leading domain-specific journals. Examples: Briefings in Bioinformatics, Nucleic Acids Research, Genome Biology, ATVB, Circulation Research, Phytomedicine.

**general** — Sound-science open-access and broad-scope journals. Examples: PLOS ONE, BMC series, Frontiers series, Chinese Medicine, Scientific Reports.

---

## Evaluation Standards by Tier

| Dimension | top | mid | general |
|---|---|---|---|
| **Novelty threshold** | Paradigm-shifting finding OR fundamentally new method adopted across the field. Incremental advances, even rigorous ones, are insufficient. Work must reframe how the field conceptualizes the problem. | Meaningful advancement within the sub-field. Clear contribution beyond existing literature. Solid incremental advances with strong mechanistic support acceptable if the gap is well-defined. | Sound science with adequate novelty. Not previously published. Does not need to be field-changing; reproducible, complete, hypothesis-driven studies are sufficient. |
| **Methodology** | State-of-the-art. Multi-level validation required (e.g., in vitro + in vivo + clinical, or computational + experimental). Negative and isogenic controls mandatory. Independent replication across fully independent systems required. | Rigorous and appropriate for the question. Key finding validated in ≥2 independent systems or datasets. Standard positive and negative controls expected. | Scientifically sound and internally consistent. Appropriate controls for the study design. Single-model studies acceptable if the model is appropriate. Emphasis on completeness and reproducibility. |
| **Statistical standard** | N per group specified everywhere. Power calculation provided or justified with reference to comparable effect sizes. Effect sizes + 95% CI for all primary outcomes. Pre-registration preferred. Raw data deposition required. | N per group specified. Effect sizes expected for primary outcomes. Multiple testing correction applied. Exact p-values required. Raw data or analysis scripts strongly encouraged. | N per group specified. Appropriate test selected and named. Exact p-values required. Effect sizes encouraged. Basic reporting standards (test statistic, p-value, variance measure) met. |
| **Impact requirement** | Field-defining: changes treatment guidelines, establishes new mechanistic paradigm, or introduces technology adopted across disciplines. Must matter beyond the immediate sub-field. | Sub-field significant: cited by active domain researchers. Addresses a genuine open question recognized as important within the field. | Contributes to the literature: useful to a specific research community. Answers a defined, bounded question. Advances reproducibility or provides a practical resource. |
| **Writing standard** | Exceptionally precise and tight. No vague hedging or redundancy. Abstract compelling to a non-specialist reader. | Clear and complete. Minimal unnecessary hedging. Logical structure. Technical language appropriate for specialists. | Clear and complete. Free of major grammatical errors. Understandable to researchers in adjacent fields. |
| **Decision threshold** | A paper acceptable at mid-tier should receive Major Revision or Reject here unless it meets the paradigm-shifting novelty bar. Expect multi-model validation before accepting. | Apply the standard of a strong domain-specific journal. Request missing controls and effect sizes. Accept solid mechanistic work even without multi-model validation if the primary model is the field's established standard. | Do not reject for insufficient novelty if science is sound and work is complete. Focus on reproducibility, appropriate controls, and complete reporting. |

---

## Applying `target_journal` to Tier Mapping

1. Identify the journal's current impact factor range and editorial scope.
2. Map to nearest tier using approximate thresholds (indicative, not definitive):
   - IF > 20 and broad scope → `top`
   - IF 5–20 and domain-specific → `mid`
   - IF < 5 or broad open-access mandate → `general`
3. If the journal sits at a tier boundary, apply the lower tier's standards as baseline and note this in the review.
4. Respect the journal's stated scope: a technically sound paper outside scope should be flagged regardless of tier.

---

## Special Cases

**Review articles and meta-analyses:** Apply tier standards for novelty and impact; substitute methodology standards with synthesis quality criteria (PRISMA compliance, search completeness, risk-of-bias assessment).

**Methods papers (all tiers):** Primary novelty criterion — does this method solve a problem not adequately addressed by existing tools, validated on benchmark datasets with public code and data availability?

**Data resource papers:** At `general`: well-curated publicly deposited dataset with adequate metadata meets the bar. At `mid`: dataset must enable previously impossible analyses. At `top`: dataset must represent a community resource of transformative scale.
