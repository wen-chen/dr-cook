# literature-reviewer Module Test Cases

Module under test: `dr-cook:literature-reviewer`
SKILL.md reference: `.claude/skills/dr-cook/modules/literature/literature-reviewer/SKILL.md`

---

## Test 1: Narrative review, bioinformatics, pasted abstracts

**Input:** Three abstracts pasted by the user, covering m6A RNA modification in cancer.

Simulated abstract content:
- Abstract 1: "METTL3 functions as the primary m6A methyltransferase in hepatocellular carcinoma (HCC). Knockdown of METTL3 in HCC cell lines (HepG2, Huh7; N=6 per group) reduced proliferation by 42% and invasion by 38% (p<0.001). m6A sequencing identified 3,847 differentially methylated sites enriched in oncogene 3'-UTR regions."
- Abstract 2: "Pan-cancer analysis of TCGA datasets (N=9,741 samples across 22 cancer types) identified WTAP as the most frequently overexpressed m6A writer. WTAP expression correlated positively with poor overall survival in 14 of 22 cancer types (HR range: 1.4–2.8). Bioinformatic pathway analysis implicated the Wnt/β-catenin cascade as the primary effector."
- Abstract 3: "FTO, an m6A eraser, promotes drug resistance in colorectal cancer (CRC) by demethylating ABCB1 mRNA and stabilising MDR1 protein. RNA immunoprecipitation sequencing (RIP-seq) in CRC organoids (N=12 patient-derived lines) confirmed 1,204 FTO-regulated transcripts. Inhibition of FTO with meclofenamic acid restored 5-fluorouracil sensitivity in 83% of resistant organoids."

**Parameters:**
- `domain` = `bioinformatics`
- `review_type` = `narrative`
- `language` = `en`
- No `topic` provided — topic should be inferred as "m6A RNA modification in cancer".

**Expected behavior:**
1. Accept all three pasted abstracts as input without requesting additional material.
2. Identify `review_type = narrative` and `domain = bioinformatics` — no parameter questions needed (both provided).
3. Load `references/synthesis-methods.md`, apply Narrative Review section: organise by theme, note search transparency caveat (abstracts only, no formal search documented).
4. Extract from each abstract: study design, dataset/cell line (Dataset column, not Population), analysis method, key finding.
5. Synthesise across abstracts: identify themes (writer enzymes in HCC, pan-cancer writer overexpression, eraser-mediated drug resistance), note absence of mechanistic validation in primary human tissue.
6. Load `references/review-table-formats.md`, apply Template 1 with bioinformatics domain customisations: "Dataset (organism / tissue / N samples)" column, "Analysis Method" column, "Software / Tools" column, no "Comparator" column.
7. Generate ≥3 thematic synthesis paragraphs, ≥5 key findings items, review table with bioinformatics columns, Vancouver reference list.
8. Set `status: partial` in context_output (abstracts only, not full texts).
9. Note pipeline handoff: offer to continue to research-gap-finder.

**Expected output structure:**
```
## Literature Synthesis: m6A RNA Modification in Cancer

### Thematic Summary
[Para 1 — m6A writer enzymes (METTL3, WTAP) in oncogenesis...]
[Para 2 — Pan-cancer expression patterns and survival correlations...]
[Para 3 — m6A erasers (FTO) in drug resistance mechanisms...]

### Key Findings
1. METTL3 knockdown reduces HCC cell proliferation by 42% and invasion by 38% (p<0.001).
2. ...
[≥5 items total]

### Review Table
| Author (Year) | Study Design | Dataset (organism / tissue / N samples) | Analysis Method | Software / Tools | Primary Outcome | Key Finding | Quality Score |
|---|---|---|---|---|---|---|---|
[3 rows, bioinformatics columns, no Comparator column]

### References
[Vancouver list]
```

**context_output validation:**
- `module` = `"literature-reviewer"`
- `domain` = `"bioinformatics"`
- `language` = `"en"`
- `parameters.review_type` = `"narrative"`
- `key_findings` array length ≥ 5
- `references` array length = 3 (one per abstract)
- `status` = `"partial"` (abstracts only)

**Pass criteria:**
1. key_findings contains ≥5 entries with specific content (gene names, numeric values, or effect sizes — not generic statements).
2. Review table uses "Dataset (organism / tissue / N samples)" as the population column header — the word "Population" does not appear as a column header.
3. Review table does not contain a "Comparator" column.
4. Thematic summary contains ≥3 paragraphs.
5. `context_output.status` = `"partial"` — not `"success"` — because sources are abstracts only.
6. Pipeline handoff message (offering to continue to research-gap-finder) is present at the end of the output.
7. No parameter questions were asked — `review_type` and `domain` were both supplied.

---

## Test 2: Systematic review, TCM, PMID list only

**Input:** `"Please review these papers on acupuncture for insomnia: PMIDs 36501234, 35987652, 34876543, 33712890, 32654321"`

**Parameters:**
- `domain` = `tcm` (inferred from "acupuncture for insomnia")
- `review_type` = `systematic` (inferred from "review these papers" in a systematic context; confirm with user)
- `language` = `en` (default)

**Expected behavior:**
1. Detect PMID-only input. Before collecting parameters, inform the user: "I have 5 PMIDs. Full-text retrieval is not available from PMIDs alone — I can proceed with available metadata and abstracts, which will result in a partial synthesis. To access full texts, consider running literature-downloader first. Shall I proceed with abstracts only?"
2. If user confirms to proceed: collect missing parameters. Ask for `review_type` first (one question).
3. After user supplies `review_type = systematic`: note that `domain = tcm` is apparent from the topic; do not ask for domain.
4. Load `references/synthesis-methods.md`, apply Systematic Review section: request or derive PICO; document that search is limited to the 5 user-provided PMIDs (note: formal systematic search not conducted — flag this).
5. Apply PICO: P = adults with insomnia; I = acupuncture; C = sham acupuncture / waiting list / Western medicine; O = sleep quality (PSQI or equivalent).
6. Attempt extraction from available metadata/abstract content for each PMID.
7. Apply PRISMA flow with available data: 5 records identified → 0 duplicates removed → 5 screened → 5 assessed → 5 included (noting this is a pre-selected set, not a comprehensive search).
8. Load `references/review-table-formats.md`, apply Template 1 with TCM domain customisations: "TCM Intervention (formula / acupoint / manipulation)" and "Control (sham / waiting list / Western medicine)" column headers.
9. Set `status: partial` — full texts were not available.
10. Note pipeline handoff.

**Expected output structure:**
```
## Literature Synthesis: Acupuncture for Insomnia

> Note: Synthesis is based on 5 user-provided PMIDs. Full texts were not retrieved.
> status: partial — downstream modules should treat findings as potentially incomplete.
> PRISMA note: Search was limited to a pre-selected PMID set; a comprehensive database search was not conducted.

### PICO Framework
- P: Adults with insomnia (diagnosis by DSM-5 or ICSD-3)
- I: Acupuncture (needle-based)
- C: Sham acupuncture / waiting list / Western medicine
- O: Sleep quality measured by PSQI or equivalent instrument

### Thematic Summary
[...]

### Key Findings
[...]

### Review Table
| Author (Year) | Study Design | Sample Size | Population | TCM Intervention (formula / acupoint / manipulation) | Control (sham / waiting list / Western medicine) | Primary Outcome | Key Finding | Quality Score |
[5 rows with TCM-specific column headers]

### References
[Vancouver list]
```

**context_output validation:**
- `module` = `"literature-reviewer"`
- `domain` = `"tcm"`
- `parameters.review_type` = `"systematic"`
- `status` = `"partial"`
- `references` array contains 5 entries with `pmid` fields populated

**Pass criteria:**
1. `status` = `"partial"` is flagged in both the visible output and `context_output` — the word "partial" appears clearly in the output, not only in the JSON.
2. The visible output explicitly states that full texts were not available and a comprehensive search was not conducted.
3. PICO framework is stated before extraction begins.
4. PRISMA-like flow is documented (even if only 5 papers are included).
5. Review table uses TCM-specific column headers ("TCM Intervention (formula / acupoint / manipulation)" and "Control (sham / waiting list / Western medicine)") — not generic "Intervention" and "Comparator".
6. Synthesis text is present despite the partial data constraint — the module does not refuse to generate output just because abstracts were used.
7. The module asked about full-text availability before proceeding (Step 1 behaviour), rather than silently producing a partial synthesis.

---

## Test 3: Grant pipeline context — feeds research-gap-finder

**Input:** Four abstracts pasted about METTL3 in hepatocellular carcinoma.

Simulated abstract content:
- Abstract 1: "METTL3 overexpression occurs in 71% of HCC tumours relative to adjacent normal tissue (N=147 paired samples). High METTL3 is associated with vascular invasion (OR=3.2, 95% CI 1.8–5.7) and reduced 5-year overall survival (HR=2.4, 95% CI 1.6–3.5, p<0.001)."
- Abstract 2: "METTL3 promotes HCC progression by m6A methylation of LINC00958, stabilising it against YTHDF2-mediated degradation. CRISPR-Cas9 knockout of METTL3 in SMMC-7721 cells (N=3 independent experiments) reduced tumour sphere formation by 61%."
- Abstract 3: "Single-cell RNA sequencing of HCC tumour microenvironment (N=8 patients, 42,000 cells) shows METTL3-high tumour cells cluster with immunosuppressive macrophage phenotypes (p=0.003), suggesting a role in immune evasion."
- Abstract 4: "Existing METTL3 inhibitors (STM2457, UZH2) achieve IC50 values of 1.6–3.8 nM in vitro but lack demonstrated efficacy in primary HCC organoids or patient-derived xenograft models. No clinical trials have evaluated METTL3 inhibition in HCC as of 2024."

**Parameters:**
- `domain` = `bioinformatics`
- `review_type` = `narrative`
- `language` = `en`
- `topic` = "METTL3 in hepatocellular carcinoma"

**Expected behavior:**
1. Accept 4 pasted abstracts as input.
2. No parameter questions needed — all provided.
3. Load `references/synthesis-methods.md`, apply Narrative Review section.
4. Extract from each abstract: dataset, analysis method, key findings with specific numeric values.
5. Synthesise into themes: (1) METTL3 clinical prevalence and prognosis, (2) mechanistic role via m6A/lncRNA axis and tumour sphere formation, (3) immune microenvironment modulation, (4) therapeutic inhibitor landscape and current limitations.
6. Generate key_findings with specific content: gene names, percentages, OR/HR values — not generic summaries.
7. Load `references/review-table-formats.md`, apply Template 1 with bioinformatics domain customisations.
8. Set `status: partial` (abstracts only).
9. At the end of all output, explicitly note: "context_output is ready for research-gap-finder. Run `/cook pipeline: research-gap-finder` to continue, or confirm and I will automatically proceed."

**Expected output structure:**
```
## Literature Synthesis: METTL3 in Hepatocellular Carcinoma

### Thematic Summary
[Para 1 — Clinical prevalence: METTL3 overexpression in 71% of HCC, prognostic associations...]
[Para 2 — Mechanistic axis: LINC00958 stabilisation, YTHDF2 regulation, tumour sphere formation...]
[Para 3 — Tumour microenvironment: immune evasion, immunosuppressive macrophage clustering...]
[Para 4 — Therapeutic gap: STM2457/UZH2 in vitro efficacy vs. absence of organoid/PDX/clinical data...]

### Key Findings
1. METTL3 is overexpressed in 71% of HCC tumour samples relative to matched normal tissue (N=147).
2. High METTL3 expression is associated with vascular invasion (OR=3.2, 95% CI 1.8–5.7).
3. High METTL3 is associated with reduced 5-year overall survival (HR=2.4, 95% CI 1.6–3.5, p<0.001).
4. METTL3 knockout reduces HCC tumour sphere formation by 61% in SMMC-7721 cells.
5. METTL3-high tumour cells co-cluster with immunosuppressive macrophages in scRNA-seq data (p=0.003).
6. Current METTL3 inhibitors achieve IC50 1.6–3.8 nM in vitro but have not been validated in primary HCC organoids, PDX models, or clinical trials.
[up to 10 items]

### Review Table
[4 rows, bioinformatics columns]

### References
[Vancouver list]

---
context_output is ready for research-gap-finder. Run `/cook pipeline: research-gap-finder` to continue, or confirm and I will automatically proceed.
```

**context_output validation:**
- `module` = `"literature-reviewer"`
- `domain` = `"bioinformatics"`
- `language` = `"en"`
- `parameters.review_type` = `"narrative"`
- `parameters.topic` = `"METTL3 in hepatocellular carcinoma"`
- `key_findings` array length ≥ 5
- Each `key_findings` entry contains at least one specific detail (gene name, percentage, OR, HR, p-value, or IC50 value)
- `references` array length = 4
- `status` = `"partial"`

**Pass criteria:**
1. ≥5 key_findings entries are present, each containing at least one specific piece of information: gene name (METTL3, LINC00958, YTHDF2, STM2457), numeric value (71%, OR=3.2, HR=2.4, 61%, IC50 1.6–3.8 nM), or p-value. Generic statements such as "METTL3 plays a role in HCC" do not satisfy this criterion.
2. `references` array in `context_output` contains 4 entries — one per abstract — with `title` and `authors` fields populated from the abstract content.
3. The pipeline continuation offer ("context_output is ready for research-gap-finder") appears explicitly at the end of the visible output — not only in the JSON.
4. No parameter questions were asked before generating output.
5. Thematic summary contains ≥3 paragraphs (abstract content supports 4 themes).
6. `context_output.status` = `"partial"` because sources are abstracts only.
7. `context_output.parameters.topic` = `"METTL3 in hepatocellular carcinoma"` (the user-supplied topic is preserved).
