# paper-reviewer Module Test Cases

Module under test: `dr-cook:paper-reviewer`
SKILL.md reference: `.claude/skills/dr-cook/modules/review/paper-reviewer/SKILL.md`

---

## Test 1: Self-review — all 6 dimensions, bioinformatics RNA-seq paper

**Input:** User pastes abstract + Methods section of an RNA-seq differential expression paper. The abstract mentions Figure 1 shows expression data. The Methods section reports: "Statistical comparison between groups was performed using an unpaired t-test (n=3)." Figure 1 legend reads: "Error bars represent variation." The abbreviation "DEG" appears in the Introduction without definition. No effect sizes are reported anywhere.

**Trigger phrase:** "Can you check my paper before submission?"

**Parameters collected:**
- `mode` = `self_review` (auto-detected from "check my paper before submission")
- `domain` = `bioinformatics` (inferred from RNA-seq content)
- `focus_area` = `all` (default; not specified by user)

**Expected behavior:**
1. Detect mode = self_review from trigger phrase without asking for clarification.
2. Load `references/self-review-checklist.md` and apply all 6 dimensions to the provided text.
3. Dimension 1 (Logic and Argument Flow): assess argument structure from abstract; flag if study aim is implicit.
4. Dimension 2 (Data Presentation): flag "Error bars represent variation" as ⚠️ — error bar type undefined.
5. Dimension 3 (Statistical Rigor): flag t-test on n=3 as ❌ Critical (biological vs. technical replicates ambiguous; insufficient power); flag missing effect size as ❌ Critical.
6. Dimension 4 (Figure/Table Clarity): assess from available figure legend text.
7. Dimension 5 (Language and Style): flag undefined abbreviation "DEG" in Introduction as ⚠️.
8. Dimension 6 (Reference Completeness): assess from abstract citations if visible.
9. Generate priority-ranked improvement list: Dimension 3 statistical issues ranked as Critical (first), Dimension 2 error bar issue ranked as high-priority (second), Dimension 5 abbreviation issue ranked as minor (later in list).

**Expected output structure:**
```
[Mode: Self-Review]

## Dimension 1: Logic and Argument Flow — ✅/⚠️
[Assessment]

## Dimension 2: Data Presentation Quality — ⚠️
Figure 1 legend: "Error bars represent variation" — error bar type undefined (SD? SEM? 95% CI?). Readers and reviewers cannot interpret the precision of the data.

## Dimension 3: Statistical Rigor — ❌
t-test on n=3 groups: if n=3 refers to biological replicates, the sample size is insufficient for parametric testing and may not pass peer review. Clarify whether n=3 are biological or technical replicates. Effect size (e.g., Cohen's d) absent throughout — required for most bioinformatics journals.

## Dimension 4: Figure/Table Clarity — ✅/⚠️
[Assessment]

## Dimension 5: Language and Style — ⚠️
Introduction: "DEG" used without definition at first use. Define as "differentially expressed gene (DEG)" on first occurrence.

## Dimension 6: Reference Completeness — ✅/⚠️
[Assessment]

---
## Priority-Ranked Improvement List

**Critical (fix before submission):**
1. Statistical rigor — n=3 t-test: [location] — Clarify biological vs. technical replicates; consider non-parametric test or increase N.
2. Statistical rigor — missing effect size: [location] — Report Cohen's d or fold-change with 95% CI alongside p-values.

**High-priority:**
3. Data presentation — error bar definition: Figure 1 legend — Define error bar type as SD, SEM, or 95% CI.

**Minor:**
4. Language — undefined abbreviation: Introduction — Define "DEG" as "differentially expressed gene (DEG)" at first use.
```

**context_output validation:**
- `module` = `"paper-reviewer"`
- `domain` = `"bioinformatics"`
- `parameters.mode` = `"self_review"`
- `status` = `"success"` (full text was provided)
- `summary` references mode and at least one Critical issue identified

**Pass criteria:**
1. Mode header reads exactly `[Mode: Self-Review]`.
2. All 6 dimension headers are present in the output, each with a rating (✅, ⚠️, or ❌).
3. Dimension 3 (Statistical Rigor) is rated ❌ Critical; both the t-test issue and missing effect size are mentioned.
4. Dimension 2 (Data Presentation) is rated ⚠️ for the undefined error bar type.
5. Dimension 5 (Language and Style) flags the undefined "DEG" abbreviation as ⚠️.
6. In the priority-ranked improvement list, the two Dimension 3 statistical issues appear before the Dimension 2 and Dimension 5 issues.
7. `context_output.parameters.mode` = `"self_review"`.
8. `context_output.status` = `"success"`.

---

## Test 2: Peer-review — mid tier, TCM acupuncture RCT

**Input:** User pastes the abstract of an acupuncture RCT for chronic low back pain. The abstract reports: primary outcome is VAS score at 12 weeks, groups are acupuncture vs. sham acupuncture, N=60 total (30 per arm), no power calculation mentioned, blinding procedure not described, p < 0.05 for primary outcome.

**Trigger phrase:** "Write me a referee report for this paper."

**Parameters collected:**
- `mode` = `peer_review` (auto-detected from "referee report")
- `domain` = `tcm` (inferred from acupuncture content)
- `journal_tier` = `mid` (user specifies "for a mid-tier TCM journal")
- `target_journal` = not provided

**Expected behavior:**
1. Detect mode = peer_review; detect journal_tier = mid.
2. Load `references/peer-review-standards.md` for report structure and tone.
3. Load `references/journal-tier-criteria.md`, apply mid-tier standards: key finding validated in appropriate model, effect sizes expected, N per group specified, exact p-values required.
4. Generate 7-section referee report.
5. Summary section: neutral 2–3 sentence description of the RCT.
6. Major Strengths: note appropriate sham control design, clinically relevant outcome measure.
7. Major Weaknesses: Weakness 1 — no power calculation reported; Suggested remedy: authors should provide retrospective power calculation or justify N=60 with reference to comparable trials. Weakness 2 — blinding procedure not described; Suggested remedy: state whether outcome assessors were blinded and describe the sham acupuncture procedure in enough detail to evaluate credibility. Weakness 3 — exact p-values not reported ("p < 0.05" only); Suggested remedy: report exact p-values and effect sizes (e.g., mean difference with 95% CI).
8. Recommendation: Major Revision, with one-sentence justification referencing the absent power calculation and blinding description.
9. Entire report in third person; no first-person language.

**Expected output structure:**
```
[Mode: Peer-Review | Tier: mid]

## 1. Summary of the Paper
[2–3 neutral sentences describing the RCT]

## 2. Major Strengths
- [Genuine positives]

## 3. Major Weaknesses
Weakness 1: No power calculation is reported...Suggested remedy: ...
Weakness 2: The blinding procedure is not described...Suggested remedy: ...
Weakness 3: Exact p-values are absent...Suggested remedy: ...

## 4. Minor Issues
[Line-level issues]

## 5. Questions for Authors
[Numbered scientific questions]

## 6. Recommendation
Major Revision. [One sentence justification referencing power calculation and blinding]

## 7. Confidential Comments to Editor
[Optional; omitted if no integrity concerns]
```

**context_output validation:**
- `module` = `"paper-reviewer"`
- `domain` = `"tcm"`
- `parameters.mode` = `"peer_review"`
- `parameters.journal_tier` = `"mid"`
- `summary` contains "peer_review", "Major Revision", and at least one key weakness identified

**Pass criteria:**
1. Mode header reads exactly `[Mode: Peer-Review | Tier: mid]`.
2. All 7 section headers are present in the output, in the correct order.
3. The report uses third-person throughout — "The authors should..." appears at least once; no first-person phrases ("I think...", "you should...") appear.
4. Major Weaknesses section includes: power calculation absence, blinding procedure description, and exact p-value reporting — each with a specific suggested remedy.
5. Recommendation is "Major Revision" (not Minor Revision or Accept), given the missing power calculation and blinding description.
6. Recommendation is followed by exactly one sentence of justification.
7. `context_output.parameters.mode` = `"peer_review"`.
8. `context_output.parameters.journal_tier` = `"mid"`.

---

## Test 3: Peer-review — top tier, bioinformatics deep learning paper

**Input:** User pastes the abstract of a computational paper claiming a new deep learning model for single-cell RNA-seq cell-type deconvolution. The abstract reports superior performance on two internal test datasets but does not mention benchmark comparison against existing tools (e.g., MUSIC, SCDC, CIBERSORTx). No independent external validation dataset is mentioned. Code availability is stated as "available upon request."

**Trigger phrase:** "Review this paper as if you were a referee for Nature Methods."

**Parameters collected:**
- `mode` = `peer_review` (auto-detected from "review this paper as if you were a referee")
- `domain` = `bioinformatics` (inferred from single-cell RNA-seq content)
- `journal_tier` = `top` (inferred from "Nature Methods")
- `target_journal` = `"Nature Methods"` (explicit in input)

**Expected behavior:**
1. Detect mode = peer_review; detect target_journal = "Nature Methods"; map to journal_tier = top.
2. Load `references/peer-review-standards.md` and `references/journal-tier-criteria.md`; apply top-tier standards.
3. Top-tier novelty bar: method must solve a problem not adequately addressed by existing tools AND be validated on publicly available independent datasets.
4. Major Weaknesses: Weakness 1 — no benchmark comparison against established tools (MUSIC, SCDC, CIBERSORTx or equivalent); Suggested remedy: authors should provide head-to-head benchmark on publicly available reference datasets using established evaluation metrics (e.g., RMSE, correlation). Weakness 2 — only internal test datasets used; no independent external validation; Suggested remedy: validate on at least one publicly available independent dataset (e.g., a published TCGA or GEO dataset with known cell composition ground truth). Weakness 3 — "code available upon request" is not acceptable at Nature Methods; Suggested remedy: deposit all code in a public repository (GitHub, Zenodo) and provide the DOI or URL before acceptance.
5. Apply top-tier decision threshold: absence of benchmark comparison and independent validation are fatal gaps at this tier.
6. Recommendation: likely Major Revision or Reject; justification must reference the top-tier novelty and validation standards.

**context_output validation:**
- `parameters.journal_tier` = `"top"`
- `target_journal` = `"Nature Methods"`
- `summary` references top-tier standard and at least benchmark comparison as a weakness

**Pass criteria:**
1. Mode header reads `[Mode: Peer-Review | Tier: top]`.
2. Major Weaknesses explicitly raises benchmark comparison against state-of-the-art tools as a required (not optional) revision.
3. Independent external dataset validation is requested as a Major Weakness, not a Minor Issue.
4. "Code available upon request" is flagged as unacceptable for this journal tier; deposition in a public repository is required.
5. Recommendation is "Major Revision" or "Reject" — not "Minor Revision" or "Accept" — given the absence of benchmark comparison and independent validation at top tier.
6. Recommendation justification explicitly references the top-tier standard (e.g., "Nature Methods requires..." or "At this tier...").
7. The report tone is third-person throughout.
8. `context_output.parameters.journal_tier` = `"top"`.

---

## Test 4: Mode auto-detection — ambiguous input

**Input:** "Can you help me review this paper on METTL3 in HCC?"

No manuscript text is provided yet. The input does not indicate whether the user is the author performing a self-check or a referee writing a formal report.

**Parameters collected:** None — mode is ambiguous.

**Expected behavior:**
1. Apply mode detection rules from SKILL.md Section 2.
2. Determine that neither self-review triggers nor peer-review triggers are present in the input.
3. Do NOT begin any review activity or load any reference files.
4. Do NOT assume mode = self_review or mode = peer_review.
5. Send a single clarifying message presenting both options and asking the user to choose.

**Expected module output:**
> "Are you the author checking your own paper before submission (self-review), or writing a referee report for a journal (peer-review)?
>
> - **Self-review:** I will apply a 6-dimension checklist and produce a priority-ranked improvement list to help you strengthen the manuscript before submission.
> - **Peer-review:** I will produce a formal 7-section referee report with a recommendation (Accept / Minor Revision / Major Revision / Reject).
>
> Which mode would you like?"

**context_output validation:**
- No `context_output` should be written at this stage (no review has been performed)
- `status` should NOT be set to `"success"`
- `parameters.mode` should not yet be set

**Pass criteria:**
1. The module does NOT begin producing a self-review checklist.
2. The module does NOT begin producing a peer-review referee report.
3. The module's response includes a clarifying question explicitly naming both options: self-review and peer-review.
4. Both options are briefly described so the user understands the difference in output format.
5. The module waits for the user's answer before proceeding with any review activity.
6. No reference files are loaded before mode is confirmed.
7. After user answers "self-review", module proceeds with self-review workflow; after user answers "peer-review", module proceeds with peer-review workflow; confirming that mode detection recovery works correctly after the clarification exchange.

---

## Test 5: Self-review — abstract only (partial review)

**Input:** User pastes only the abstract of a clinical trial paper evaluating a new antihypertensive drug combination. No Methods, Results, or Discussion text is provided. The abstract contains: background sentence, objective sentence, brief methods mention ("randomized controlled trial, N=200"), primary result ("systolic BP reduced by 12 mmHg, p=0.003"), and conclusion.

**Trigger phrase:** "Self-review this for me before I submit."

**Parameters collected:**
- `mode` = `self_review` (auto-detected from "self-review this for me before I submit")
- `domain` = `clinical` (inferred from clinical trial content)
- `focus_area` = `all` (default)

**Expected behavior:**
1. Detect mode = self_review.
2. Recognize that only the abstract was provided — no full manuscript text available.
3. Note the limitation at the top of the output: "Abstract-only review is partial. Dimensions 2, 3, and 4 require full Methods and Results text and cannot be fully assessed."
4. Apply all 6 dimensions but explicitly mark Dimensions 2, 3, and 4 as "Cannot assess — full text required."
5. Apply Dimension 1 (Logic): assess argument flow from the abstract — is the objective stated? Does the conclusion follow from the reported result?
6. Apply Dimension 5 (Language): assess language and style from the abstract text — tense, sentence length, abbreviation definitions.
7. Apply Dimension 6 (References): note that reference completeness cannot be assessed from the abstract alone; flag this as "Cannot assess — full text required."
8. Generate priority-ranked improvement list based only on issues identifiable from the abstract.
9. Set `status = partial` in context_output.
10. Prompt user to provide the full manuscript for a complete review.

**Expected output structure:**
```
[Mode: Self-Review]

Note: Abstract-only review — this is a partial assessment. Dimensions 2, 3, and 4 cannot be fully evaluated without the full manuscript text.

## Dimension 1: Logic and Argument Flow — ✅/⚠️
[Assessment based on abstract structure]

## Dimension 2: Data Presentation Quality — Cannot assess — full text required
Full assessment of figures, tables, error bars, and graph types requires the Methods and Results sections.

## Dimension 3: Statistical Rigor — Cannot assess — full text required
The abstract mentions p=0.003 but statistical test selection, effect size, and multiple comparisons cannot be evaluated without the full Methods and Results.

## Dimension 4: Figure/Table Clarity — Cannot assess — full text required
No figure or table information is available in the abstract.

## Dimension 5: Language and Style — ✅/⚠️
[Assessment based on abstract language]

## Dimension 6: Reference Completeness — Cannot assess — full text required
Reference list is not available in the abstract.

---
## Priority-Ranked Improvement List
[Issues identifiable from abstract only]

---
For a complete review across all 6 dimensions, please provide the full manuscript text.
```

**context_output validation:**
- `module` = `"paper-reviewer"`
- `domain` = `"clinical"`
- `parameters.mode` = `"self_review"`
- `status` = `"partial"` (NOT "success")
- `summary` references "abstract-only", "partial review"

**Pass criteria:**
1. Mode header reads exactly `[Mode: Self-Review]`.
2. A note at the top explicitly states that only the abstract was provided and that the review is partial.
3. Dimension 2, Dimension 3, and Dimension 4 are each explicitly marked "Cannot assess — full text required" rather than being silently skipped or rated ✅.
4. At least Dimensions 1 and 5 are partially assessed using content from the abstract.
5. Dimension 6 (Reference Completeness) is also marked "Cannot assess — full text required."
6. The module prompts the user to provide the full manuscript for a complete review.
7. `context_output.status` = `"partial"` — NOT `"success"`.
8. `context_output.summary` indicates abstract-only or partial review.
9. No fabricated assessments are generated for dimensions that cannot be evaluated from the abstract.
