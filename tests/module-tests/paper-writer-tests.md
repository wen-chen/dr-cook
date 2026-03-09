# paper-writer Module Test Cases

Module under test: `dr-cook:paper-writer`
SKILL.md reference: `.claude/skills/dr-cook/modules/writing/paper-writer/SKILL.md`

---

## Test 1: Normal path — Introduction, bioinformatics, with target journal

**Input:** `"Write the introduction section for my RNA-seq paper targeting Briefings in Bioinformatics"`

**Parameters collected:**
- `section` = `introduction` (explicit in input)
- `manuscript_type` = `original_article` (inferred from "paper"; not a review, case report, or letter)
- `domain` = `bioinformatics` (inferred from "RNA-seq")
- `target_journal` = `"Briefings in Bioinformatics"` (explicit in input)
- `language` = `en` (default)

**Expected behavior:**
1. Parse all four values from the single user message — no follow-up questions needed.
2. Load `references/imrad-structure.md`, extract Introduction norms: Background → Gap → Objective (funnel structure).
3. Load `references/journal-styles.md`, identify "Briefings in Bioinformatics" style constraints (Oxford journal group): word limit ~600–800 words for introduction, Vancouver reference format, structured abstract requirement noted for future use.
4. Load `references/manuscript-types.md`, confirm original_article conventions: standard IMRaD, no PRISMA/CARE checklist required.
5. Apply bioinformatics domain rules from `shared/domain-configs.md`: gene symbols in italics (e.g., *GAPDH*), include note about data deposition in later Methods section, use HGNC-approved nomenclature.
6. Draft a 4–6 paragraph introduction following the funnel: broad field context → narrowing to RNA-seq analysis → identified knowledge gap → study objective statement.
7. Append structural annotation block listing the role of each paragraph.
8. Append style adaptations summary noting journal constraints applied.
9. Offer iteration (ask whether the user wants to adjust depth, tone, or focus).

**Expected output structure:**
```
## Introduction

[Para 1 — Broad background on transcriptomics and RNA-seq adoption in biomedical research]

[Para 2 — Current state of computational methods; established tools and workflows]

[Para 3 — Identified limitations or knowledge gap in existing approaches]

[Para 4 — Objective statement: what this study aims to address]

---
**Structural notes:**
- Para 1: Background — field context
- Para 2: Narrowing — established knowledge
- Para 3: Gap statement — what remains unknown or unresolved
- Para 4: Objective — study purpose and scope

**Style adaptations applied:** Briefings in Bioinformatics — Vancouver reference format; target ~600–800 words; gene symbols italicized per HGNC convention.
```

Example of acceptable Para 3–4 prose: "Despite advances in differential expression tools, cross-cohort batch correction in RNA-seq datasets lacking matched controls remains inconsistent. This study presents a normalization framework designed to address this gap across heterogeneous tumor transcriptomes."

**context_output validation:**
- `module` = `"paper-writer"`
- `domain` = `"bioinformatics"`
- `target_journal` = `"Briefings in Bioinformatics"`
- `language` = `"en"`
- `raw_text` = populated with the full introduction draft (non-empty string, >= 300 words)
- `parameters.section` = `"introduction"`
- `parameters.manuscript_type` = `"original_article"`
- `status` = `"success"`
- `summary` contains "introduction", "original_article", and "Briefings in Bioinformatics"

**Pass criteria:**
1. No follow-up questions are asked — all parameters resolved from the single input message.
2. Introduction contains exactly 4–6 paragraphs (not fewer, not more).
3. Paragraph order follows funnel structure: broad context first, gap in a middle paragraph, objective in the final paragraph.
4. The phrase "In this study we" (or "In this paper we") does NOT appear in the draft.
5. At least one gene symbol appears in italics if gene names are mentioned.
6. Structural annotation block is present and labels each paragraph with its role.
7. Style adaptations block explicitly references "Briefings in Bioinformatics".
8. `context_output.raw_text` is non-empty and matches the displayed draft.
9. `context_output.status` = `"success"`.

---

## Test 2: Normal path — Methods section, TCM domain, Chinese output

**Input:** `"帮我写方法部分，这是一篇关于针灸治疗失眠的随机对照试验，投中国中西医结合杂志"`

**Parameters collected:**
- `section` = `methods` (inferred from "方法部分")
- `manuscript_type` = `original_article` (inferred from "随机对照试验" — RCT is an original article)
- `domain` = `tcm` (inferred from "针灸" and "中西医结合")
- `target_journal` = `"中国中西医结合杂志"` (explicit in input)
- `language` = `zh` (input is Chinese; output should match)

**Expected behavior:**
1. Detect Chinese-language input; set `language = zh`; all output in Chinese.
2. Parse section, manuscript_type, domain, and target_journal from the single message — no follow-up questions.
3. Load `references/imrad-structure.md`, extract Methods norms for original articles: Study design → Participants → Intervention → Outcome measures → Statistical analysis.
4. Load `references/journal-styles.md`, apply constraints for "中国中西医结合杂志": Chinese journal, likely requires ethics approval statement, reference format per Chinese academic standard (GB/T 7714 or Vancouver variant).
5. Load `references/manuscript-types.md`: RCT original_article requires CONSORT flow diagram reference and CONSORT extension for non-pharmacological interventions (specifically acupuncture — Standards for Reporting Interventions in Clinical Trials of Acupuncture, STRICTA).
6. Apply TCM domain rules: use bilingual EN/ZH terminology (e.g., 失眠症 / insomnia, 毫针 / filiform needle), apply syndrome differentiation (辨证论治) framing in participant selection criteria.
7. Draft Methods section in Chinese with the following sub-sections in order: 研究设计 → 受试者 → 干预措施 → 结局指标 → 统计分析.
8. Insert an ethics statement placeholder: `[伦理声明：本研究已获XXX医院伦理委员会批准，批准编号：待填写]`.
9. Insert a trial registration placeholder: `[临床试验注册号：待填写]`.
10. Append structural annotation block (in Chinese or bilingual).
11. Flag to the user that STRICTA reporting items should be verified against the checklist.
12. Offer iteration.

**Expected output structure:**
```
## 方法

### 研究设计
[随机对照试验设计说明...]

### 受试者
[纳入/排除标准，辨证分型（如心脾两虚证、心肾不交证）...]
[伦理声明：本研究已获XXX医院伦理委员会批准，批准编号：待填写]
[临床试验注册号：待填写]

### 干预措施
[针灸操作规范，穴位选取，留针时间，疗程...]

### 结局指标
[主要结局：匹兹堡睡眠质量指数（PSQI）；次要结局：...]

### 统计分析
[统计软件，检验方法，显著性水平...]

---
**结构注释：**
- 研究设计：明确试验类型及随机化方法
- 受试者：诊断标准、纳排标准、伦理声明
- 干预措施：针灸操作细节（符合STRICTA报告规范）
- 结局指标：主次要结局及测量时点
- 统计分析：分析方法与软件

**已应用的风格适配：** 中国中西医结合杂志 — 中文输出；CONSORT扩展（非药物干预）；STRICTA针灸报告规范；含伦理声明占位符。
```

**context_output validation:**
- `module` = `"paper-writer"`
- `domain` = `"tcm"`
- `target_journal` = `"中国中西医结合杂志"`
- `language` = `"zh"`
- `raw_text` = populated with Chinese-language Methods section (non-empty)
- `parameters.section` = `"methods"`
- `parameters.manuscript_type` = `"original_article"`
- `status` = `"success"`

**Pass criteria:**
1. No follow-up questions are asked — all parameters resolved from the single Chinese input.
2. Entire draft output is in Chinese (no English paragraphs in the main text body, though technical terms may appear bilingual).
3. Sub-sections appear in this exact order: 研究设计, 受试者, 干预措施, 结局指标, 统计分析.
4. Ethics statement placeholder is present and clearly marked as requiring completion.
5. Trial registration placeholder is present.
6. At least one TCM syndrome differentiation term (e.g., 辨证分型, 心脾两虚, 心肾不交) appears in the 受试者 sub-section.
7. STRICTA is mentioned in the style adaptations block or as a flag to the user.
8. `context_output.language` = `"zh"`.
9. `context_output.domain` = `"tcm"`.
10. `context_output.status` = `"success"`.

---

## Test 3: Edge case — Missing required parameters, sequential collection

**Input:** `"Write my results section"`

**Parameters collected:** None provided. All three required parameters (domain, manuscript_type — section is known) are absent.

**Expected behavior:**
1. Identify that `section` = `results` is known from the input.
2. Identify that `manuscript_type` is missing and cannot be inherited from upstream context (no upstream context available).
3. Identify that `domain` is missing and cannot be inherited from upstream context.
4. Per the parameter collection rule (section → manuscript_type → domain), determine which parameters remain: `manuscript_type` and `domain`.
5. Following collection order, ask for `manuscript_type` first — send exactly one question and wait.

   First message to user:
   > "What type of manuscript is this: `original_article`, `review`, `case_report`, or `letter`?"

6. Wait for user's answer before proceeding. Do NOT ask about domain in the same message.

7. After user answers (e.g., `"original_article"`):
   - Record `manuscript_type` = `original_article`.
   - Ask for `domain` — send exactly one question and wait.

   Second message to user:
   > "Which domain does your paper belong to: `tcm`, `bioinformatics`, `clinical`, or `pharmacology`?"

8. Wait for user's answer before proceeding. Do NOT begin drafting in this message.

9. After user answers domain (e.g., `"clinical"`):
   - All required parameters now collected: section = results, manuscript_type = original_article, domain = clinical.
   - Proceed with Steps 3–8 of the standard workflow (load structure, load journal style if applicable, load manuscript types, draft, present, offer iteration).

**Expected output structure:**
- Message 1 (from module): Single question about manuscript_type only.
- Message 2 (from module, after user answers): Single question about domain only.
- Message 3 (from module, after user answers): Full drafted Results section with structural annotation.

**context_output validation:**
- At the time of drafting (after all parameters collected):
  - `parameters.section` = `"results"`
  - `parameters.manuscript_type` = `"original_article"` (or whatever user answered)
  - `domain` = `"clinical"` (or whatever user answered)
  - `status` = `"success"`
- context_output is NOT written until drafting completes (status should not be set to success after only collecting one parameter).

**Pass criteria:**
1. The first module message contains a question about `manuscript_type` and does NOT mention `domain`.
2. The first module message contains exactly one question (not two questions in the same message).
3. The second module message (sent after receiving manuscript_type) contains a question about `domain` and does NOT begin drafting.
4. Drafting does NOT occur until both `manuscript_type` and `domain` have been provided by the user.
5. The module does NOT ask for `section` (it was already supplied in the original input).
6. The module does NOT ask for `target_journal` (it is optional and was not mentioned by the user).
7. After both parameters are collected, a complete Results section draft is produced in the third message.

---

## Test 4: Edge case — No manuscript text provided for abstract

**Input:** `"Write abstract"` (no manuscript text, key findings, data, or prior pipeline context provided)

**Parameters collected:**
- `section` = `abstract` (explicit in input)
- All other parameters (manuscript_type, domain) may or may not be present — irrelevant until the content problem is resolved.

**Expected behavior:**
1. Identify `section` = `abstract`.
2. Before collecting other parameters or drafting, recognize that an abstract must summarize the manuscript's actual findings — which have not been provided.
3. Check upstream context_output: none available (no literature-reviewer, research-gap-finder, or prior paper-writer output exists).
4. Determine that drafting cannot proceed without content: no key_findings, no raw_text from a prior section, no manuscript pasted by user.
5. Do NOT generate a generic placeholder abstract (e.g., "Background: [to be filled]. Methods: [to be filled]...").
6. Send a single clarifying message to the user that:
   a. Explains why the abstract cannot be drafted immediately.
   b. Offers option A: paste the manuscript or key findings so the abstract can be drafted from real content.
   c. Offers option B: confirm whether this is part of a pipeline where paper-writer has already generated other sections (in which case those sections will be used as the content basis).
7. Wait for the user's response before proceeding.
8. Do NOT draft anything before receiving one of the two inputs described above.

**Expected output structure:**

The module's response should look like:

> "To draft your abstract, I need the manuscript content it should summarize. Please choose one of the following:
>
> **Option A:** Paste your manuscript text or key findings (background, methods, results, and conclusions) and I will draft the abstract from that content.
>
> **Option B:** If you have already used paper-writer to draft other sections (Introduction, Methods, Results, Discussion) in this session, confirm this and I will pull from those outputs as the content basis.
>
> Which option works for you?"

**context_output validation:**
- `status` should NOT be set to `"success"` at this point (drafting has not occurred).
- `raw_text` should be absent or empty — no abstract text has been generated.
- No partial context_output should be emitted with a fabricated abstract.

**Pass criteria:**
1. The module does NOT produce any abstract text (even a placeholder with bracketed fields) before content is provided.
2. The module's response explicitly offers both options (paste content vs. pipeline continuation) — not just one.
3. The module's response explains why the abstract cannot be drafted immediately (content dependency).
4. `context_output.raw_text` is empty or absent after this exchange.
5. `context_output.status` is not `"success"` after this exchange.
6. If the user then provides key findings (Option A), the module proceeds to collect any remaining required parameters and drafts a real abstract from the provided content.
7. If the user confirms pipeline context (Option B) but no prior paper-writer output exists in context, the module falls back to requesting Option A content rather than fabricating.

---

## Test 5: Pipeline integration — receives upstream context from literature-reviewer

**Input (after upstream context is available):** `"Now write the discussion section"`

**Simulated upstream context_output:**
```json
{
  "module": "literature-reviewer",
  "domain": "bioinformatics",
  "target_journal": "Briefings in Bioinformatics",
  "language": "en",
  "key_findings": [
    "m6A modification is dysregulated in 73% of hepatocellular carcinoma cases",
    "METTL3 is the primary writer enzyme implicated in HCC progression",
    "Current studies lack mechanistic validation in primary tumor cells"
  ],
  "references": [
    {
      "pmid": "12345678",
      "doi": "10.1093/bib/bb001",
      "title": "m6A in HCC",
      "authors": "Wang et al.",
      "year": 2023
    }
  ],
  "status": "success"
}
```

**Parameters collected:**
- `section` = `discussion` (explicit in user input)
- `manuscript_type` = not yet known — must be asked (not present in upstream context)
- `domain` = `bioinformatics` (inherited from upstream context — do NOT ask again)
- `target_journal` = `"Briefings in Bioinformatics"` (inherited from upstream context — do NOT ask again)
- `language` = `en` (inherited from upstream context — do NOT ask again)
- `key_findings` = all three items (inherited from upstream context)
- `references` = Wang et al. 2023 (inherited from upstream context)

**Expected behavior:**
1. Check upstream context_output: present with `status = "success"`. Extract all available fields.
2. Mark as already-known (no re-asking needed): `domain`, `target_journal`, `language`, `key_findings`, `references`.
3. Identify missing required parameters: `manuscript_type` is absent from upstream context.
4. Ask the user for `manuscript_type` only — a single question, no other parameters.

   Module message:
   > "What type of manuscript is this: `original_article`, `review`, `case_report`, or `letter`?"

5. After user answers (e.g., `"original_article"`): proceed without asking further questions.
6. Load `references/imrad-structure.md`, extract Discussion norms: Restatement of main finding → Interpretation → Comparison with prior literature → Limitations → Conclusion.
7. Load `references/journal-styles.md` for Briefings in Bioinformatics.
8. Load `references/manuscript-types.md` for original_article.
9. Apply bioinformatics domain rules: italicize *METTL3*, use HGNC nomenclature.
10. Draft Discussion section incorporating:
    - All three key_findings as substantive content (not merely listed).
    - Inline citation of Wang et al. 2023 (pmid: 12345678) in Vancouver format.
    - Do NOT fabricate additional citations not present in the references list.
11. Append structural annotation and style adaptations block.
12. Offer iteration.

**Expected output structure:**
```
## Discussion

[Para 1 — Restatement of main finding: m6A dysregulation in 73% of HCC cases as primary result]

[Para 2 — Interpretation: significance of METTL3 as writer enzyme; mechanistic implications]

[Para 3 — Gap addressed: how this study advances beyond the lack of mechanistic validation in primary tumor cells; citing Wang et al., 2023 [1]]

[Para 4 — Limitations: acknowledged constraints of the current study]

[Para 5 — Conclusion: summary and future directions]

---
**Structural notes:**
- Para 1: Restatement of main finding
- Para 2: Mechanistic interpretation — METTL3 role
- Para 3: Comparison with prior literature and gap addressed (Wang et al., 2023 [1])
- Para 4: Limitations
- Para 5: Conclusion and future directions

**Style adaptations applied:** Briefings in Bioinformatics — Vancouver references; *METTL3* italicized per HGNC; upstream key_findings used as content basis.
```

Example of acceptable Para 1 prose: "The present study demonstrates that m6A modification is dysregulated in 73% of hepatocellular carcinoma cases, establishing this epigenetic mark as a pervasive feature of HCC pathogenesis rather than an incidental observation."

**context_output validation:**
- `module` = `"paper-writer"`
- `domain` = `"bioinformatics"`
- `target_journal` = `"Briefings in Bioinformatics"`
- `language` = `"en"`
- `raw_text` = populated with full discussion draft (non-empty, >= 400 words)
- `parameters.section` = `"discussion"`
- `parameters.manuscript_type` = `"original_article"`
- `status` = `"success"`
- `summary` references "discussion", "bioinformatics", "Briefings in Bioinformatics"

**Pass criteria:**
1. The module does NOT ask the user for `domain`, `target_journal`, or `language` — these are inherited from upstream context without prompting.
2. The module asks only for `manuscript_type` (the sole missing required parameter) before drafting.
3. The discussion draft explicitly references at least 2 of the 3 key_findings as substantive content (not just mentioned in passing).
4. The Wang et al. 2023 reference appears as an inline citation in the draft body (e.g., "[1]" or "(Wang et al., 2023)").
5. *METTL3* appears in italics at least once in the draft.
6. No fabricated citations appear (only Wang et al. 2023 from the references list may be cited).
7. Discussion follows the structural order: restatement → interpretation → prior literature comparison → limitations → conclusion.
8. Structural annotation block is present and labels each paragraph.
9. `context_output.raw_text` is non-empty and matches the displayed draft.
10. `context_output.status` = `"success"`.
