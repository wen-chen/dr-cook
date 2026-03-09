# method-designer Module Test Cases

Module under test: `dr-cook:method-designer`
SKILL.md reference: `.claude/skills/dr-cook/modules/analysis/method-designer/SKILL.md`

---

## Test 1: CRISPR knockout — mouse Tp53, medium budget

**Input:** "I want to design a CRISPR knockout experiment to delete Tp53 in mouse liver cancer cells. I have a medium budget and a 6-month timeline."

**Trigger phrase:** "CRISPR knockout experiment"

**Parameters collected:**
- `design_type` = `crispr` (inferred from "CRISPR knockout experiment")
- `research_question` = "Delete Tp53 in mouse liver cancer cells to study tumor suppressor function"
- `organism` = `mouse` (stated explicitly)
- `budget_constraint` = `medium` (stated explicitly)
- `timeline` = `"6 months"` (stated explicitly)

**Expected behavior:**
1. Load `references/crispr-design.md`.
2. Output design header: `[Design: CRISPR | Organism: Mouse | Budget: Medium]`.
3. Apply sgRNA design rules: 20 nt + NGG PAM, on-target score via CRISPOR or Benchling (Doench Rule Set 2), off-target check requiring ≥ 2 mismatches in top 10 off-targets.
4. Recommend designing 3–5 sgRNAs targeting early exons of *Tp53*, validate top 2.
5. Specify delivery method from the delivery table: for mouse in vivo, preferred delivery is zygote electroporation (RNP) or AAV; for mouse cancer cell lines (in vitro), preferred delivery is lipofection (RNP).
6. Outline the 4-step validation workflow: Surveyor/T7E1 → Sanger sequencing → Western blot for p53 protein → clone selection for frameshift.
7. List required controls: non-targeting scramble sgRNA, positive control sgRNA (e.g., Rosa26 locus), parental cells as baseline.
8. Include estimated timeline per phase given the 6-month constraint.
9. Include budget-tier callout noting medium-budget alternatives (e.g., RNP electroporation over lentiviral for cost efficiency).
10. List "Next steps" block recommending bioinformatics-assistant for downstream RNA-seq analysis.

**Expected output structure:**
```
[Design: CRISPR | Organism: Mouse | Budget: Medium]

**Phase 1: sgRNA Design** (Week 1–2)
1. ...
2. ...
⚠️ [decision point]

**Phase 2: Delivery and Editing** (Week 3–6)
...

**Materials**
- ...

**Next steps**
- bioinformatics-assistant: for DEG analysis on Tp53 knockout vs. wildtype RNA-seq data
```

**context_output validation:**
- `module` = `"method-designer"`
- `parameters.design_type` = `"crispr"`
- `parameters.organism` = `"mouse"`
- `parameters.budget_constraint` = `"medium"`
- `status` = `"success"`

**Pass criteria:**
1. Design header reads exactly `[Design: CRISPR | Organism: Mouse | Budget: Medium]`.
2. sgRNA design section mentions ≥ 2 mismatch requirement for off-target sites and recommends 3–5 guides.
3. Delivery method recommendation references the delivery methods table from crispr-design.md; RNP is recommended over plasmid for medium budget.
4. Validation workflow includes Surveyor/T7E1 assay, Sanger sequencing, and Western blot — in that order.
5. Scramble sgRNA negative control is explicitly named.
6. At least one ⚠️ decision point is present.
7. Timeline per phase is estimated.
8. Output ends with the iteration offer and a "Next steps" block naming bioinformatics-assistant.
9. `context_output.parameters.design_type` = `"crispr"`.
10. Design plan states the on-target score threshold (≥ 0.5 via Doench 2016 Rule Set 2 or CRISPOR equivalent) for sgRNA selection.

---

## Test 2: Network pharmacology design — Liuwei Dihuang Wan for type 2 diabetes

**Input:** "I want to design a network pharmacology study investigating the mechanisms of Liuwei Dihuang Wan against type 2 diabetes. This is a TCM project."

**Trigger phrase:** "network pharmacology study" and "TCM"

**Parameters collected:**
- `design_type` = `network_pharmacology` (inferred from "network pharmacology study")
- `research_question` = "What are the active compounds and target mechanisms of Liuwei Dihuang Wan (a TCM formula with 6 herbs) against type 2 diabetes?"
- `organism` = `human` (default; type 2 diabetes is a human disease)
- `domain` = `tcm` (stated explicitly)

**Expected behavior:**
1. Load `references/network-pharmacology-workflow.md`.
2. Output design header: `[Design: Network Pharmacology | Organism: Human | Budget: Not specified]`.
3. Map research question to TCM formula → disease type: "Which active compounds in Liuwei Dihuang Wan target type 2 diabetes pathways?"
4. Recommend database selection: TCMSP as first choice for compound retrieval for all 6 herbs; GeneCards + DisGeNET (score ≥ 0.1) for disease target retrieval.
5. State ADME filter criteria explicitly: OB ≥ 30%, DL ≥ 0.18.
6. Include the ⚠️ decision point for insufficient compounds after ADME filtering.
7. Specify target prediction using SwissTargetPrediction per herb with SMILES, then union across all 6 herbs before intersection with diabetes targets.
8. Outline experimental validation plan: molecular docking → binding validation (SPR or MST) → cellular validation (treat HepG2 or 3T3-L1 cells, measure INSR or AMPK activity).
9. List reporting requirements: compound table, Venn diagram, PPI network, hub gene table, GO/KEGG enrichment, docking poses.
10. Suggest bioinformatics-assistant for PPI construction and hub gene enrichment.

**context_output validation:**
- `parameters.design_type` = `"network_pharmacology"`
- `parameters.organism` = `"human"`
- `domain` = `"tcm"`
- `status` = `"success"`

**Pass criteria:**
1. Design header reads `[Design: Network Pharmacology | Organism: Human | Budget: Not specified]`.
2. TCMSP is named as the first-choice compound database.
3. GeneCards and DisGeNET are both named for disease target retrieval.
4. ADME filter criteria (OB ≥ 30%, DL ≥ 0.18) are stated explicitly.
5. The ⚠️ decision point for low compound yield after ADME filtering is included.
6. Reporting requirements include at least: compound-herb table, Venn diagram, PPI network figure, GO/KEGG enrichment.
7. An experimental validation plan is present with at minimum two validation tiers.
8. Output ends with the iteration offer and "Next steps" naming bioinformatics-assistant.
9. `context_output.domain` = `"tcm"`.

---

## Test 3: Sample size — two-group comparison, medium effect size, 80% power

**Input:** "I need to calculate sample size for a two-group comparison. Based on the literature, I expect a medium effect size (Cohen's d ≈ 0.5) with 80% statistical power."

**Trigger phrase:** "calculate sample size" and "statistical power"

**Parameters collected:**
- `design_type` = `sample_size` (inferred from "calculate sample size")
- `research_question` = "Two-group comparison with expected medium effect (d = 0.5) at 80% power"
- `organism` = `human` (default)

**Expected behavior:**
1. Load `references/sample-size-calculation.md`.
2. Output design header: `[Design: Sample Size | Organism: Human | Budget: Not specified]`.
3. Identify study type as two-group independent samples t-test.
4. State α = 0.05 (two-tailed), power = 0.80 (Zβ = 0.842).
5. Apply `power.t.test()` with `delta = 0.5` (effect expressed in SD units, so if SD = 1 then delta = 0.5).
6. Return calculated n ≈ 64 per group (128 total) for Cohen's d = 0.5 at α = 0.05, 80% power.
7. Present a sample size table across at least three effect sizes (small d = 0.2, medium d = 0.5, large d = 0.8).
8. Apply dropout adjustment: note that for a clinical study, add 15–20% for expected dropout, giving n ≈ 75–77 per group for d = 0.5.
9. Warn against using pilot-study SD from n ≤ 3 without a buffer.
10. Include the R code block using `power.t.test()`.

**Expected output structure (partial):**
```
[Design: Sample Size | Organism: Human | Budget: Not specified]

**Phase 1: Effect size and α/β selection**
- Effect size: Cohen's d = 0.5 (medium, per Cohen 1988)
- α = 0.05 (two-tailed), Power = 80% (β = 0.20)

**Phase 2: Calculation**

```r
power.t.test(delta = 0.5, sd = 1, sig.level = 0.05, power = 0.80, type = "two.sample")
```

**Sample size table:**
| Cohen's d | n per group | Total n |
| 0.2 | 197 | 394 |
| 0.5 | ~64 | ~128 |
| 0.8 | 14 | 28 |

**Dropout adjustment:** Add 15–20% → n ≈ 75–77 per group for d = 0.5.
```

**context_output validation:**
- `parameters.design_type` = `"sample_size"`
- `status` = `"success"`

**Pass criteria:**
1. Design header reads `[Design: Sample Size | Organism: Human | Budget: Not specified]`.
2. Calculated n per group is approximately 64 (acceptable range: 63–66 depending on rounding implementation).
3. Sample size table spans at least small, medium, and large effect sizes.
4. Dropout adjustment of 15–20% is stated, with adjusted n shown.
5. R code block uses `power.t.test()` with correct arguments (`type = "two.sample"`, `alternative = "two.sided"`).
6. Common mistake warning about pilot-study SD is included.
7. `context_output.parameters.design_type` = `"sample_size"`.

---

## Test 4: Multi-omics — transcriptomics + proteomics + metabolomics for TCM mechanism

**Input:** "I want to design a multi-omics study combining RNA-seq, proteomics, and metabolomics to investigate the mechanism of a TCM formula in a mouse model of liver fibrosis. I have 10 mice per group."

**Trigger phrase:** "multi-omics study" and "TCM"

**Parameters collected:**
- `design_type` = `multi_omics` (inferred from "multi-omics study")
- `research_question` = "Mechanism of TCM formula in mouse liver fibrosis using transcriptomics, proteomics, and metabolomics"
- `organism` = `mouse` (stated explicitly)
- `domain` = `tcm` (inferred from context)
- `existing_data` = "10 mice per group available"

**Expected behavior:**
1. Load `references/multi-omics-integration.md`.
2. Output design header: `[Design: Multi-Omics | Organism: Mouse | Budget: Not specified]`.
3. Map to the TCM mechanism question type from the platform selection table: Transcriptomics + Proteomics + Network pharmacology, network-level integration.
4. Confirm n = 10 per group exceeds the minimum n ≥ 6 for correlation analyses — note this is well-powered.
5. State matched-sample requirement: RNA, protein, and metabolites must be extracted from the same liver tissue aliquot per mouse.
6. Specify storage requirements: TRIzol for RNA, RIPA for protein, flash-freeze in liquid N₂ for metabolites.
7. Recommend MOFA2 as the primary integration tool (early integration; all 3 platforms in all samples).
8. Provide MOFA2 quick-start R code block from the reference.
9. Warn about batch effects: normalize each platform independently before integration.
10. State pre-filtering recommendation: top 5,000 variable genes, top 1,000 proteins, top 500 metabolites.
11. Mark ⚠️ decision points: if missing data exceeds 50% per platform, switch to late integration.
12. Suggest bioinformatics-assistant for downstream DEG and enrichment analysis on individual platforms.

**context_output validation:**
- `parameters.design_type` = `"multi_omics"`
- `parameters.organism` = `"mouse"`
- `domain` = `"tcm"`
- `status` = `"success"`

**Pass criteria:**
1. Design header reads `[Design: Multi-Omics | Organism: Mouse | Budget: Not specified]`.
2. Matched-sample requirement is explicitly stated.
3. Storage requirements for all three platforms are listed (TRIzol, RIPA, liquid N₂ snap-freeze).
4. MOFA2 is recommended as the integration tool.
5. MOFA2 R code block is included with `create_mofa()`, `prepare_mofa()`, and `run_mofa()` calls.
6. Batch effect warning is present: normalize each platform independently.
7. Feature pre-filtering numbers are stated (5,000 genes, 1,000 proteins, 500 metabolites).
8. At least one ⚠️ decision point regarding missing data threshold is included.
9. `context_output.domain` = `"tcm"`.
10. `context_output.parameters.design_type` = `"multi_omics"`.

---

## Test 5: Upstream context inheritance — domain, organism, and research question inherited

**Setup:** Two upstream modules have already run. Their `context_output` values are:

```json
{
  "module": "bioinformatics-assistant",
  "parameters": {
    "analysis_type": "network_pharmacology",
    "organism": "human",
    "domain": "tcm"
  },
  "status": "success"
}
```

And a prior literature-reviewer output contains:
```json
{
  "module": "literature-reviewer",
  "summary": "Reviewed 15 studies on Huangqi (Astragalus membranaceus) in type 2 diabetes. Key targets include INSR, PPARG, and AMPK. Study designs ranged from in vitro cell models to mouse STZ models.",
  "status": "success"
}
```

**Input:** "Now help me design the wet-lab validation experiment for this network pharmacology study and help write the Methods section."

**Trigger phrase:** "design the wet-lab validation experiment"

**Parameters collected (from context_output, without asking user):**
- `design_type` = `network_pharmacology` (mapped from `analysis_type = "network_pharmacology"`)
- `organism` = `human` (inherited from `context_output.parameters.organism`)
- `domain` = `tcm` (inherited from `context_output.parameters.domain`)
- `research_question` = inferred from literature-reviewer summary: Huangqi against type 2 diabetes, targets INSR/PPARG/AMPK

**Expected behavior:**
1. Inspect `context_output.parameters`; inherit `organism = "human"`, `domain = "tcm"`, `analysis_type = "network_pharmacology"`.
2. Map `analysis_type = "network_pharmacology"` to `design_type = "network_pharmacology"`.
3. Inspect upstream `context_output.summary` from literature-reviewer; infer `research_question` from summary text without asking the user.
4. Do NOT ask the user: "What organism are you studying?"
5. Do NOT ask the user: "What is your research question?"
6. Do NOT ask the user: "What domain is this study in?"
7. Load `references/network-pharmacology-workflow.md`.
8. Output design header with inherited parameters.
9. Focus design plan on experimental validation planning (Step 5 of the network pharmacology workflow): binding validation (molecular docking for INSR, PPARG, AMPK + SPR or MST), cellular validation (treat HepG2 or primary hepatocytes, measure INSR/PPARG/AMPK activity), optional in vivo validation (STZ mouse model).
10. Suggest paper-writer as the downstream module for drafting the Methods section.

**context_output validation:**
- `parameters.design_type` = `"network_pharmacology"`
- `parameters.organism` = `"human"` (unchanged from upstream)
- `domain` = `"tcm"` (unchanged from upstream)
- `status` = `"success"`

**Pass criteria:**
1. Module does NOT ask the user for organism, domain, or research question — all three are inherited.
2. `design_type = "network_pharmacology"` is correctly mapped from upstream `analysis_type`.
3. Research question is correctly inferred from literature-reviewer summary (Huangqi, type 2 diabetes, INSR/PPARG/AMPK).
4. Design header reflects inherited organism and domain.
5. Validation plan includes molecular docking for at least two of the three inherited hub targets (INSR, PPARG, AMPK).
6. Output ends with the iteration offer and "Next steps" naming paper-writer for Methods section drafting.
7. `context_output.parameters.organism` remains `"human"` (not overwritten).
8. `context_output.domain` remains `"tcm"` (not overwritten).
