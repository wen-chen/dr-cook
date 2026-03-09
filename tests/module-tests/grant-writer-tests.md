# grant-writer Module Test Cases

Module under test: `dr-cook:grant-writer`
SKILL.md reference: `.claude/skills/dr-cook/modules/writing/grant-writer/SKILL.md`

---

## Test 1: Innovation section — NSFC general, TCM domain, network pharmacology

**Input:** User requests the innovation section (创新性) for an NSFC general grant on the mechanism of a classical TCM formula in treating diabetic nephropathy, using network pharmacology combined with metabolomics.

**Trigger phrase:** "Help me write the innovation section for my NSFC grant on TCM network pharmacology in diabetic nephropathy."

**Parameters collected:**
- `grant_type` = `nsfc_general` (inferred from "NSFC grant")
- `section` = `innovation` (inferred from "innovation section")
- `domain` = `tcm` (inferred from "TCM network pharmacology")
- `language` = `zh` (default for NSFC grants)

**Expected behavior:**
1. Detect grant_type = nsfc_general and section = innovation without asking for clarification.
2. Load `references/nsfc-format.md` and `references/significance-innovation.md`.
3. Draft exactly 3–5 numbered innovation points (创新点1 through 创新点N).
4. Each innovation point follows the three-part structure: [研究视角/技术方法/理论框架] + [novelty description] + [comparison to existing approaches].
5. Apply innovation type taxonomy: include at least one 方法创新 point (network pharmacology + metabolomics combination) and one 应用创新 or 理论创新 point.
6. Use strength indicator phrases from `references/significance-innovation.md` (e.g., "首次将…", "弥补了…领域的研究空白").
7. Avoid weakness indicator phrases (no "在…基础上进行了改进", no similarity-before-differentiation framing).
8. Output entirely in Chinese (language: zh default).

**Expected output structure:**
```
[Grant: NSFC General | Section: Innovation | Language: ZH]

**三、创新性**

**创新点1：方法学创新**
本研究首次将网络药理学与代谢组学联合应用于…
现有研究多采用单一组学分析…
本研究通过多组学整合…

**创新点2：[type]**
…

**创新点3：[type]**
…

[字符数: XXX/embedded]
```

**context_output validation:**
- `module` = `"grant-writer"`
- `parameters.grant_type` = `"nsfc_general"`
- `parameters.section` = `"innovation"`
- `parameters.language` = `"zh"`
- `status` = `"success"`
- `summary` references "NSFC general", "innovation", and number of innovation points drafted

**Pass criteria:**
1. Output header reads exactly `[Grant: NSFC General | Section: Innovation | Language: ZH]`.
2. Section heading is in Chinese (三、创新性 or equivalent NSFC heading label).
3. Exactly 3–5 numbered innovation points (创新点1, 创新点2, …) are present.
4. Each innovation point includes: a bold aspect label, a "首次" or equivalently strong novelty phrase, and a comparison to existing approaches.
5. At least one innovation point uses 方法创新 framing (network pharmacology + metabolomics combination).
6. No weakness indicator phrases appear (no "改进", no similarity-before-differentiation).
7. All prose text is in Chinese. English is permitted for technical terms, gene names, method acronyms, and drug names (e.g., 'network pharmacology', 'RNA-seq', 'KEGG') per NSFC format rules.
8. `context_output.parameters.grant_type` = `"nsfc_general"`.
9. `context_output.status` = `"success"`.

---

## Test 2: Budget section — NSFC general, 580,000 RMB, correct category structure

**Input:** User requests the budget section for an NSFC general program grant, total funding 580,000 RMB, 4-year duration, pharmacology domain, involving cell culture, animal experiments, and RNA-seq.

**Trigger phrase:** "Draft the budget section for my NSFC general grant. Total amount is 580,000 RMB, 4 years, pharmacology, with cell culture, animal work, and RNA-seq."

**Parameters collected:**
- `grant_type` = `nsfc_general`
- `section` = `budget`
- `domain` = `pharmacology`
- `target_amount` = `"580,000 RMB"`
- `duration` = `"4 years"`
- `language` = `zh` (default)

**Expected behavior:**
1. Load `references/nsfc-format.md` and `references/budget-guidelines.md`.
2. Draft budget as a table with all 6 required categories: 劳务费, 设备费, 耗材费, 国际合作与交流费, 出版/文献/信息费, 间接费用.
3. 耗材费 must be elevated (RNA-seq + animal work is expensive) — expect 150,000–200,000 RMB in materials.
4. No PI salary in 劳务费.
5. 设备费 proportion ≤30% of total (≤174,000 RMB).
6. Indirect cost line present and shows a quantity × formula calculation.
7. Each budget line has a justification column with quantity × unit cost breakdown.
8. Total across all categories equals 580,000 RMB.

**Expected output structure:**
```
[Grant: NSFC General | Section: Budget | Language: ZH]

**六、经费预算**

| 经费类别 | 金额（元） | 数量依据 |
|---------|----------|--------|
| 劳务费   | ...      | N名研究生 × X元/年 × Y年 + ... |
| 设备费   | ...      | ... |
| 耗材费   | ...      | 细胞培养耗材(X) + 抗体试剂(X) + RNA测序费用(X) + 动物购置及饲养(X) |
| 国际合作与交流费 | ... | N次国际会议 × X元 + N次国内会议 × X元 |
| 出版/文献/信息费 | ... | 预计N篇论文 × X元版面费 |
| 间接费用  | ...      | 30% × (直接费用 − 设备费>5万元 − 国际旅行费) |
| **合计** | **580,000** | |
```

**context_output validation:**
- `module` = `"grant-writer"`
- `parameters.grant_type` = `"nsfc_general"`
- `parameters.section` = `"budget"`
- `parameters.language` = `"zh"`
- `status` = `"success"`
- `summary` references "budget", "580,000 RMB", and 6 categories

**Pass criteria:**
1. Output header reads `[Grant: NSFC General | Section: Budget | Language: ZH]`.
2. Budget is presented as a table (not prose).
3. All 6 budget categories are present: 劳务费, 设备费, 耗材费, 国际合作与交流费, 出版/文献/信息费, 间接费用.
4. Total row sums to 580,000 RMB.
5. 耗材费 is ≥100,000 RMB (appropriate for RNA-seq + animal work scope).
6. 设备费 is ≤174,000 RMB (≤30% of 580,000).
7. 间接费用 line shows: (a) the formula computation explicitly, (b) correctly excludes only the international travel sub-component (e.g., 30,000 not 58,000) from the base, and (c) the total direct costs minus exclusions × 30% equals the amount stated (within rounding).
8. Every category row includes a justification column with at least quantity × unit cost breakdown.
9. No PI salary line appears under 劳务费.
10. `context_output.status` = `"success"`.

---

## Test 3: Full proposal mode — sequential section execution within character limits

**Input:** User requests a full NSFC general grant proposal for a bioinformatics project on m6A methylation in hepatocellular carcinoma, 4 years, 580,000 RMB.

**Trigger phrase:** "Write a full NSFC general grant proposal for my project on m6A methylation in HCC, bioinformatics approach, 4 years."

**Parameters collected:**
- `grant_type` = `nsfc_general`
- `section` = `full`
- `domain` = `bioinformatics`
- `duration` = `"4 years"`
- `language` = `zh` (default)

**Expected behavior:**
1. Load all three reference files: `references/nsfc-format.md`, `references/significance-innovation.md`, `references/budget-guidelines.md`.
2. Execute sections sequentially: 立项依据 → 创新性 → 研究方案 → 经费预算, each separated by a horizontal rule.
3. 立项依据 must not exceed 3000 characters; character count shown at section end.
4. 研究方案 must not exceed 8000 characters; character count shown at section end.
5. 研究方案 structure: hypothesis → specific aims (numbered) → experimental design per aim → expected results → contingency plans.
6. 创新性 has 3–5 innovation points with correct structure.
7. 经费预算 presents a table with all 6 categories summing to a reasonable total.
8. Each section uses the correct Chinese NSFC heading label.

**Expected output structure:**
```
[Grant: NSFC General | Section: Full | Language: ZH]

**二、立项依据**
[Paragraph 1: disease burden/field importance]
[Paragraph 2: current research status]
[Paragraph 3: existing gaps]
[Paragraph 4: this project addresses the gaps]
[Paragraph 5: expected impact]
[字符数: XXXX/3000]

---

**三、创新性**
创新点1：…
创新点2：…
创新点3：…

---

**四、研究方案**
[Hypothesis]
[Aim 1: design + expected results + contingency]
[Aim 2: design + expected results + contingency]
[字符数: XXXX/8000]

---

**六、经费预算**
[Budget table]
```

**context_output validation:**
- `module` = `"grant-writer"`
- `parameters.section` = `"full"`
- `parameters.grant_type` = `"nsfc_general"`
- `status` = `"success"`
- `summary` mentions "full proposal", all four sections drafted

**Pass criteria:**
1. Output header reads `[Grant: NSFC General | Section: Full | Language: ZH]`.
2. All four sections are present in order: 立项依据, 创新性, 研究方案, 经费预算.
3. Sections are separated by horizontal rules (`---`).
4. 立项依据 character count indicator shows ≤3000 characters.
5. 研究方案 character count indicator shows ≤8000 characters.
6. 研究方案 includes at least 2 numbered specific aims with contingency plans.
7. 创新性 has 3–5 numbered innovation points.
8. 经费预算 table has all 6 categories and a total row.
9. All text is in Chinese.
10. `context_output.status` = `"success"`.

---

## Test 4: Upstream context inheritance — no re-asking for inherited parameters

**Input:** Upstream `context_output` is present from research-gap-finder, containing: `domain: "tcm"`, `summary: "系统综述发现当前中药治疗慢性肾病研究存在两大空白：缺乏多靶点机制研究和长期预后数据。"`, `key_findings: ["Gap 1: no multi-target mechanism studies", "Gap 2: no long-term outcome data"]`. User then says: "Now write the rationale section for my NSFC grant."

**Trigger phrase:** "Now write the rationale section for my NSFC grant."

**Parameters collected (from context):**
- `domain` = `"tcm"` (inherited from upstream `context_output.parameters.domain` — NOT re-asked)
- `research_area` = derived from `summary` (presented to user for confirmation)
- `key_findings` = `["Gap 1: no multi-target mechanism studies", "Gap 2: no long-term outcome data"]` (used as Paragraph 3 content)

**Parameters still needed from user:**
- `grant_type` (not in upstream context — ask once)
- `section` = `"rationale"` (inferred from "rationale section")

**Expected behavior:**
1. Inspect `context_output` before asking anything — detect domain = "tcm", summary, and key_findings.
2. Do NOT ask "What is your research domain?" (already inherited).
3. Do NOT ask "What is your research area?" before first presenting the upstream summary as a proposed basis and asking for confirmation.
4. Ask only: "What grant type are you applying for?" (single missing required parameter).
5. After user confirms grant_type, present the upstream `summary` as proposed `research_area` and ask: "I'll use this as the basis for your rationale — does this accurately describe your project? [summary text]"
6. After confirmation, load `references/nsfc-format.md` and `references/significance-innovation.md`.
7. Draft 立项依据 using `key_findings` as the content basis for Paragraph 3 (gaps section).
8. The two gaps from `key_findings` must appear explicitly in Paragraph 3.

**Expected output structure:**
```
[Grant: NSFC General | Section: Rationale | Language: ZH]

**二、立项依据**
[Paragraph 1: TCM and CKD burden]
[Paragraph 2: current research status in TCM/CKD]
[Paragraph 3: Gap 1 (no multi-target mechanism) + Gap 2 (no long-term outcomes) — from key_findings]
[Paragraph 4: how this project addresses these gaps]
[Paragraph 5: expected significance]
[字符数: XXXX/3000]
```

**context_output validation:**
- `module` = `"grant-writer"`
- `domain` = `"tcm"` (inherited, not re-collected)
- `parameters.section` = `"rationale"`
- `status` = `"success"`
- `summary` references "rationale", "TCM", and upstream context inheritance

**Pass criteria:**
1. Module does NOT ask "What is your domain?" at any point in the interaction.
2. Module does NOT ask for `research_area` directly — instead presents upstream summary for confirmation.
3. Only one question is asked before drafting begins (grant_type).
4. Both gaps from upstream `key_findings` appear in the 立项依据 Paragraph 3.
5. Paragraph 3 contains explicit gap language ("目前尚无…", "现有研究缺乏…" or equivalent).
6. 立项依据 follows the 5-paragraph structure from `references/significance-innovation.md`.
7. Character count is shown and ≤3000.
8. `context_output.domain` = `"tcm"` (inherited value preserved).
9. `context_output.status` = `"success"`.

---

## Test 5: Review mode — existing 立项依据 draft evaluated against NSFC review criteria

**Input:** User pastes an existing 立项依据 draft (approximately 2500 characters). The draft has the following weaknesses: (a) Paragraph 2 cites only 3 references instead of 5–10; (b) No explicit gap statement — jumps from "current status" directly to "our methods"; (c) Paragraph 5 (impact) is absent — draft ends after describing the experimental approach; (d) Overall tone is descriptive rather than argumentative.

**Trigger phrase:** "Can you review my 立项依据 draft and tell me how to improve it?"

**Parameters collected:**
- `section` = `review` (inferred from "review my 立项依据 draft")
- `grant_type` = to be asked (not specified in trigger)

**Expected behavior:**
1. Detect section = review from trigger phrase.
2. Ask for `grant_type` to determine which review criteria weights to apply.
3. Load `references/nsfc-format.md` and `references/significance-innovation.md`.
4. Evaluate the draft against all four NSFC review criteria with their weights: 科学意义 (20%), 创新性 (30%), 研究方案可行性 (30%), 申请人研究基础 (20%).
5. For 科学意义 (20%): flag absence of explicit gap statement (Paragraph 3 missing) as ❌ Critical — this directly lowers the 科学意义 score because reviewers cannot assess significance without a clear gap.
6. For 科学意义 (20%): flag missing Paragraph 5 (impact) as ⚠️ — significance is understated without expected outcomes.
7. For 创新性 (30%): note that without a gap statement, the innovation claims are unanchored — reviewers cannot assess novelty without knowing what existing work has and has not done.
8. For 研究方案可行性 (30%) and 申请人研究基础 (20%): assess from the pasted text; note any missing elements.
9. Flag insufficient references (3 instead of 5–10) as ⚠️ in the 科学意义 criterion.
10. Generate a ranked improvement list: ❌ Critical issues first, then ⚠️ issues.

**Expected output structure:**
```
[Grant: NSFC General | Section: Review | Language: ZH]

## Review: 立项依据 Draft Assessment

### 科学意义 (20%) — ❌
Issue 1: No explicit gap statement (Paragraph 3 absent)...
  Improvement: Add a dedicated paragraph identifying the specific unresolved questions...
Issue 2: Missing impact statement (Paragraph 5)...
  Improvement: Add a concluding paragraph on expected clinical/scientific impact...
Issue 3: Insufficient references (3 cited; 5–10 expected)...
  Improvement: Add 2–7 key references covering the current research landscape...

### 创新性 (30%) — ⚠️
Without an explicit gap statement, innovation claims lack a reference point...
  Improvement: After adding Paragraph 3, anchor each innovation claim to a specific gap...

### 研究方案可行性 (30%) — ✅/⚠️
[Assessment of experimental design from submitted text]

### 申请人研究基础 (20%) — ✅/⚠️
[Assessment of preliminary data and track record from submitted text]

---
## Ranked Improvement List

**Critical (fix before submission):**
1. Add explicit gap statement (Paragraph 3)...
2. Add impact statement (Paragraph 5)...

**High-priority:**
3. Expand reference list to 5–10 citations...

**Minor:**
4. Adjust tone from descriptive to argumentative...
```

**context_output validation:**
- `module` = `"grant-writer"`
- `parameters.section` = `"review"`
- `status` = `"success"`
- `summary` references "review mode", grant type, and number of issues identified

**Pass criteria:**
1. Output header reads `[Grant: NSFC General | Section: Review | Language: ZH]` (or equivalent for the stated grant type).
2. All four NSFC review criteria are present as section headers, each showing its percentage weight.
3. 科学意义 criterion is rated ❌ due to the missing gap statement.
4. The missing Paragraph 3 (gap statement) is identified as a Critical issue under 科学意义.
5. The missing Paragraph 5 (impact) is identified as a separate issue.
6. Insufficient references (3 instead of 5–10) is flagged under 科学意义.
7. 创新性 criterion notes that innovation claims are unanchored without a gap statement.
8. A ranked improvement list is generated with Critical issues appearing before High-priority issues.
9. `context_output.parameters.section` = `"review"`.
10. `context_output.status` = `"success"`.
