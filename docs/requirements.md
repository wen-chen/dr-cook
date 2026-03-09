# Dr. Cook — Requirements Document

**Version:** 1.0.0
**Date:** 2026-03-09
**Status:** Implemented
**Author:** W. Harold Chen

---

## 1. Product Overview

Dr. Cook is a modular research intelligence skill suite deployed as a `.claude/skills/` collection. It provides end-to-end academic research support for scholars in TCM, bioinformatics, clinical medicine, and pharmacology — spanning the full lifecycle from literature review and gap analysis through manuscript writing, analysis, peer review, and grant applications.

### 1.1 Delivery Target

A pure `.claude/skills/` collection placed at `.claude/skills/dr-cook/`. No plugin packaging. Invoked via the `Skill` tool (main router) or directly by sub-skill name.

### 1.2 Primary Audience

Academic researchers, graduate students, and postdocs who need AI-assisted support for scientific writing and analysis, with particular emphasis on TCM and Chinese-language academic contexts.

### 1.3 Design Principles

- **Modular, not monolithic.** Each capability is a discrete sub-skill with its own SKILL.md and `references/` directory. Modules can run independently or chain together.
- **Context-preserving pipelines.** A standardized `context_output` JSON schema passes parameters and text between modules so users never re-paste content or re-state known parameters across pipeline stages.
- **Dual entry.** Every sub-skill has its own `name: dr-cook:<module>` frontmatter and can be invoked directly via the Skill tool, bypassing the main router.
- **Domain-aware defaults.** Four research domains (`tcm`, `bioinformatics`, `clinical`, `pharmacology`) drive terminology, citation format, and special considerations automatically.
- **Bilingual.** All modules handle English and Chinese inputs, and the router intent table contains both EN and ZH trigger keywords.

---

## 2. System Architecture

### 2.1 Directory Structure

```
.claude/skills/dr-cook/
├── SKILL.md                          # Main router (<600 words)
├── shared/
│   ├── context-schema.md             # Standardized context_output JSON schema
│   └── domain-configs.md             # Per-domain defaults table
└── modules/
    ├── writing/
    │   ├── paper-writer/
    │   ├── grant-writer/
    │   ├── rebuttal-writer/
    │   └── cover-letter-writer/
    ├── literature/
    │   ├── literature-reviewer/
    │   ├── research-gap-finder/
    │   ├── citation-checker/
    │   └── literature-downloader/
    ├── language/
    │   ├── english-polisher/
    │   ├── chinese-polisher/
    │   ├── en-to-zh/
    │   └── zh-to-en/
    ├── review/
    │   └── paper-reviewer/
    └── analysis/
        ├── bioinformatics-assistant/
        ├── data-visualizer/
        └── method-designer/
```

Each module directory contains `SKILL.md` (800–1200 words) and a `references/` subdirectory with domain-specific knowledge files (each ≤800 words).

### 2.2 Entry Points

**Router entry:** User invokes `dr-cook` skill. The router classifies intent and loads the matched sub-skill SKILL.md via the Read tool.

**Direct entry:** User invokes `dr-cook:<module-name>` directly (e.g., `dr-cook:paper-writer`). The sub-skill runs independently with no router involvement.

### 2.3 Context Output Schema

All modules read from and write to a standardized `context_output` JSON structure (defined in `shared/context-schema.md`):

```json
{
  "module": "string",
  "timestamp": "ISO-8601",
  "domain": "tcm | bioinformatics | clinical | pharmacology",
  "target_journal": "string | null",
  "language": "en | zh",
  "output_format": "text | markdown | latex | docx",
  "summary": "string",
  "key_findings": ["string"],
  "references": [
    { "pmid": "string | null", "doi": "string | null", "title": "string",
      "authors": "string", "year": "integer" }
  ],
  "raw_text": "string",
  "artifacts": ["filepath"],
  "parameters": {},
  "status": "success | partial | failed",
  "error_message": "string | null"
}
```

**Context transfer rules:**
1. Downstream modules read `context_output.parameters` first. If a parameter is already present, do not re-ask.
2. `raw_text` and `key_findings` from upstream are treated as "known material" in downstream modules.
3. If upstream `status: failed`, the pipeline pauses and prompts the user to fix or skip before continuing.

---

## 3. Main Router Requirements

**File:** `.claude/skills/dr-cook/SKILL.md`
**Word limit:** <600 words (body, excluding YAML frontmatter)
**Version:** 1.0.0

### 3.1 Help Menu

On first invocation or `/cook help`, the router displays:

```
/cook grant           Grant writing pipeline
/cook submit          Manuscript submission pipeline
/cook review self     Pre-submission self-check
/cook review peer     Generate referee report
/cook pipeline: A → B Custom pipeline
/cook help            Show this menu
```

### 3.2 Intent Classification

The router maps user input to a module using a trigger table (Section 1 of SKILL.md). Each module has both English and Chinese trigger keywords. When intent is ambiguous, the router presents the top 2–3 candidate modules and asks the user to choose. For completely off-topic inputs, the router declines.

### 3.3 Preset Pipelines

| Command | Module Sequence |
|---|---|
| `/cook grant` | literature-reviewer → research-gap-finder → grant-writer |
| `/cook submit` | paper-writer → citation-checker → english-polisher → cover-letter-writer |
| `/cook review self` | paper-reviewer(self) → english-polisher → citation-checker |
| `/cook review peer` | paper-reviewer(peer) |

**Pipeline execution model:**
- Announce `[Dr. Cook Pipeline: <name> — Step N of N]` before each module loads.
- After each module completes, present output and automatically proceed to the next step.
- On `status: failed`: stop and display `[Pipeline paused at <module>. Fix issue or type "skip" to continue.]`
- User may type "skip" to bypass a failed step (propagating `status: partial` forward).
- On completion: `[Pipeline complete. N modules run.]`

### 3.4 Free Composition

```
/cook pipeline: module-a → module-b → module-c
```

Parse by splitting on `→`. Match each token against the module registry. Execute sequentially. Parenthetical modes are supported: `paper-reviewer(self)`, `paper-reviewer(peer)`.

### 3.5 Layer 3 Auto-Continuation

If a follow-up message references the previous module's output — through pronouns ("it", "this", "the text"), implicit actions ("now translate", "polish it", "check it"), or continuation phrases ("also", "next") — carry forward `context_output` without asking the user to re-paste. Do not auto-carry if the user provides new text, issues a new `/cook` command, or switches topic. When ambiguous, ask: "Should I continue working on [previous module]'s output?"

### 3.6 Error Handling

| Situation | Response |
|---|---|
| Module not found | `[Dr. Cook] Module "X" not available. / 模块 "X" 暂不可用.` Offer general assistance. |
| Ambiguous intent | Present top 2–3 candidate modules; ask user to choose. |
| Context overflow (4+ modules) | Summarize intermediate `context_output` before passing forward; alert user. |

---

## 4. Domain Configuration

**File:** `shared/domain-configs.md`

| Domain | Typical Journals | Citation Format | Terminology Standard | Special Requirements |
|---|---|---|---|---|
| `tcm` | JCIM, Chinese Medicine, ECAM | Vancouver | Bilingual EN/ZH terms; syndrome naming rules | Jun-Chen-Zuo-Shi framework; syndrome differentiation |
| `bioinformatics` | Briefings Bioinformatics, NAR, BMC Bioinformatics | Vancouver / APA | HGNC gene names; UniProt IDs | Code availability; data deposition (GEO/SRA) |
| `clinical` | NEJM, Lancet, JAMA, BMJ | Vancouver | CONSORT/STROBE/PRISMA | Ethics statement; trial registration number |
| `pharmacology` | J Pharmacol Exp Ther, ATVB, BJP | APA | IUPHAR nomenclature; WHO INN drug names | Dose units; in vitro vs in vivo distinction |

When `domain` is not provided and cannot be inferred, modules must ask explicitly.

---

## 5. Module Specifications

### 5.1 Writing Modules

#### 5.1.1 paper-writer

**Path:** `modules/writing/paper-writer/`
**Trigger:** write paper, draft manuscript, IMRaD / 写论文, 稿件起草

Produces academic manuscript sections (full paper or individual sections) following IMRaD structure. Supports TCM, bioinformatics, clinical, and pharmacology domains. Section-by-section mode asks which section to draft next; full-paper mode outputs all sections in sequence. Applies domain-appropriate terminology, reporting standards (CONSORT, STROBE, etc.), and citation format. Inherits `domain`, `target_journal`, and `language` from upstream context.

**References:** `imrad-structure.md`, `journal-styles.md`, `manuscript-types.md`

---

#### 5.1.2 grant-writer

**Path:** `modules/writing/grant-writer/`
**Trigger:** grant, proposal, NSFC, funding / 基金, 申请书

Produces NSFC grant application sections in Chinese. Supports three grant types: 面上项目 (580K RMB / 4 years), 青年科学基金 (300K RMB / 3 years), 重点项目 (2–3M RMB / 5 years). Two modes:
- **Full mode:** Generates all four sections (立项依据, 研究方案, 研究基础, 研究团队) in one response.
- **Review mode:** Takes an existing draft and checks for structural deficiencies (missing gap statement, insufficient references, absent innovation points, missing contingency plans).

Applies NSFC review criteria weights: 科学意义 20%, 创新性 30%, 研究方案可行性 30%, 研究基础 20%. Outputs complete 立项依据 following the 5-paragraph structure from `significance-innovation.md`.

**References:** `nsfc-format.md`, `significance-innovation.md`, `budget-guidelines.md`

---

#### 5.1.3 rebuttal-writer

**Path:** `modules/writing/rebuttal-writer/`
**Trigger:** rebuttal, response to reviewers / 回复审稿

Drafts point-by-point reviewer response letters. Three revision types:
- **Minor revision:** collegial, concise acknowledgment tone
- **Major revision:** respectful-assertive (top journals require assertiveness for legitimate scientific disagreements)
- **Rejection appeal:** measured-assertive; always uses Template 3 regardless of `mode` setting

Two output modes: Full (all reviewer comments) or Single (one reviewer/comment at a time). Tone spectrum defined in `tone-calibration.md`. Response templates in `response-templates.md` cover common scenarios including methodological mischaracterization ("do not use the word 'misunderstood'").

**References:** `tone-calibration.md`, `response-templates.md`

---

#### 5.1.4 cover-letter-writer

**Path:** `modules/writing/cover-letter-writer/`
**Trigger:** cover letter, submission letter / 投稿信

Produces professional journal cover letters. Two modes:
- **Standard (4 paragraphs):** Submission declaration; key findings and significance; novelty; compliance declarations (exclusivity, author approval, COI, ethics)
- **Revision (3 paragraphs):** Shorter format for resubmission; references manuscript ID and key changes

Output is a real letter (no module header). Ethics gate: for `research_article` or `case_report` manuscript types involving human or animal subjects (any domain including `tcm`), the module scans `context_output.raw_text` for ethics approval information before prompting the user. Drafting is blocked until ethics info is provided.

Language override: inherited `language: zh` is overridden to `en` unless the user explicitly specifies `language: zh`.

**References:** `journal-submission-norms.md`

---

### 5.2 Literature Modules

#### 5.2.1 literature-reviewer

**Path:** `modules/literature/literature-reviewer/`
**Trigger:** review literature, summarize papers / 文献综述

Synthesizes literature on a given topic using PubMed MCP tools (`search_articles`, `get_article_metadata`, `get_full_text_article`). Produces a structured literature review with a summary table, thematic synthesis, and key findings. Supports narrative review, scoping review, and systematic review formats. Outputs `key_findings` and `references` for downstream modules.

**References:** `synthesis-methods.md`, `review-table-formats.md`

---

#### 5.2.2 research-gap-finder

**Path:** `modules/literature/research-gap-finder/`
**Trigger:** research gap, what's missing / 研究空白

Analyzes a body of literature (from upstream `key_findings` or user-pasted text) to identify methodological, population, mechanistic, and applied research gaps. Applies gap-analysis frameworks from `gap-analysis-frameworks.md`. Outputs 2–5 actionable gap statements ranked by significance, which are passed as `key_findings` to downstream grant-writer or paper-writer.

**References:** `gap-analysis-frameworks.md`

---

#### 5.2.3 citation-checker

**Path:** `modules/literature/citation-checker/`
**Trigger:** check citations, verify references / 引用核查

Validates in-text citations against the reference list and checks formatting. Supports Vancouver, APA 7th, and GB/T 7714-2015 (Chinese national standard). Detects: uncited references, unmatched in-text markers, format errors, and self-citation rate. Self-citation thresholds:

| Article type | Alert threshold |
|---|---|
| Research article | >20% |
| Review | >30% |

When `article_type` is known, applies the type-specific threshold; falls back to 20%/30% defaults otherwise. APA in-text matching uses surname-year key construction; Vancouver uses numeric marker tracking.

**References:** `citation-formats.md`, `self-citation-norms.md`

---

#### 5.2.4 literature-downloader

**Path:** `modules/literature/literature-downloader/`
**Trigger:** download paper, get full text / 下载文献

Retrieves full-text articles using the PubMed MCP integration. Accepts PMID, DOI, or title search. Workflow: search → retrieve metadata → attempt full-text retrieval (open-access first via `mcp__claude_ai_PubMed__get_full_text_article`). If full text is unavailable, returns structured metadata and suggests open-access alternatives (PubMed Central, Unpaywall, preprint servers). Outputs retrieved text to `raw_text` for downstream processing.

**References:** `pubmed-mcp-guide.md`, `oa-sources.md`

---

### 5.3 Language Modules

#### 5.3.1 english-polisher

**Path:** `modules/language/english-polisher/`
**Trigger:** polish English, improve writing / 英文润色

Refines English academic text in three sequential passes:
1. **Pass 1 — Grammar and syntax:** Subject-verb agreement, article usage, tense consistency, dangling modifiers
2. **Pass 2 — Vocabulary and register:** Colloquial → academic vocabulary; informal → formal connectors; domain-specific terminology standardization
3. **Pass 3 — Sentence fluency:** Vary sentence length; improve paragraph cohesion; align logical connectors to actual relationships

Three polish levels: `light` (Pass 1 only), `standard` (all three passes), `deep` (all passes + alternative phrasing suggestions). Output format: `tracked_changes` (original/revised pairs), `clean` (polished text only), or `both` (default).

**References:** `academic-style-guide.md`, `discipline-terminology.md`

---

#### 5.3.2 chinese-polisher

**Path:** `modules/language/chinese-polisher/`
**Trigger:** polish Chinese, 中文润色 / 学术写作润色

Refines Chinese academic text in three sequential passes:
1. **Pass 1 — Grammar and syntax:** Misplaced modifiers; redundant subjects; "的" chain overuse (≤3 layers); dangling subordinate clauses
2. **Pass 2 — Vocabulary and register:** Colloquial → academic vocabulary (用→采用, 做→进行); informal connectors → formal (但是→然而, 还有→此外, 然后→进而); TCM term standardization when `domain: tcm`
3. **Pass 3 — Sentence fluency:** Sentence length variation (target 10–40 characters; break sentences >60 characters without internal comma); logical connector audit (因此/然而/此外/进而/综上所述)

Language gate: if CJK characters comprise <20% of total non-whitespace, non-punctuation characters (excluding Latin technical terms, gene names, and numeric notation from denominator), redirect to english-polisher.

TCM domain applies `tcm-terminology-zh.md`: syndrome naming ([病位]+[病性]+证), full formula names, 六淫 standardization (风寒暑湿燥火).

**References:** `tcm-terminology-zh.md`, `academic-chinese-style.md`

---

#### 5.3.3 en-to-zh / zh-to-en

**Paths:** `modules/language/en-to-zh/`, `modules/language/zh-to-en/`
**Triggers:** translate to Chinese, 英译中 / translate to English, 中译英

Bidirectional academic translation with domain-appropriate terminology. Both modules share a `term-mapping.md` reference file containing bilingual EN↔ZH term equivalences for all four domains. zh-to-en applies HGNC gene naming conventions and standard EN academic register; en-to-zh applies TCM terminology rules when `domain: tcm`.

**References:** `term-mapping.md` (both modules)

---

### 5.4 Review Module

#### 5.4.1 paper-reviewer

**Path:** `modules/review/paper-reviewer/`
**Trigger:** review paper, referee report, self-check / 审稿, 自查

Two modes:

**Self mode:** Pre-submission self-check. Evaluates the manuscript against a structured checklist (IMRAD completeness, methods reproducibility, statistical reporting, citation quality, language register). Produces a prioritized list of issues with specific line-level suggestions. Outputs `raw_text` = original manuscript (not the review report) for downstream english-polisher.

**Peer mode:** Referee report generation. Structures feedback as a formal peer review with: summary paragraph, major concerns (numbered), minor concerns (numbered), and a recommendation (accept / minor revision / major revision / reject). Applies journal-tier-appropriate standards from `journal-tier-criteria.md`.

**References:** `self-review-checklist.md`, `peer-review-standards.md`, `journal-tier-criteria.md`

---

### 5.5 Analysis Modules

#### 5.5.1 bioinformatics-assistant

**Path:** `modules/analysis/bioinformatics-assistant/`
**Trigger:** bioinformatics, DEG, enrichment / 生信, 差异基因, 富集分析

Three analysis tracks:

**DEG track:** Tool selection (DESeq2 for raw counts; limma for normalized/microarray; DESeq2 pseudobulk for single-cell). Provides complete R code with QC checklist including batch-aware PCA. Default thresholds: FDR <0.05, |log2FC| >1.5. Gene naming: human genes italic ALL-CAPS (*TP53*), mouse italic sentence-case (*Tp53*), protein products non-italic (p53).

**Enrichment track:** Input type determines method — unranked gene list → ORA (enrichGO/enrichKEGG); ranked list → GSEA (gseGO/fgsea). GSEA ranking uses signed log2FC (not |log2FC| — critical pitfall). Organism codes: hsa (human), mmu (mouse), rno (rat); org.Hs.eg.db / org.Mm.eg.db / org.Rn.eg.db.

**Network pharmacology track:** Five-stage pipeline — target prediction (TCMSP: OB ≥30%, DL ≥0.18) → disease target retrieval → intersection → PPI construction (STRING, confidence ≥0.4) → hub gene identification (degree, betweenness, closeness via igraph).

**References:** `deg-pipeline.md`, `enrichment-analysis.md`, `network-pharmacology.md`

---

#### 5.5.2 data-visualizer

**Path:** `modules/analysis/data-visualizer/`
**Trigger:** plot, chart, visualization / 作图, 可视化

Generates complete, runnable ggplot2 or matplotlib code for publication-quality figures. Figure types: volcano plot, heatmap, PCA/UMAP, boxplot, violin plot, Kaplan-Meier survival curve, forest plot, PPI network, enrichment bubble chart, custom.

**Publication settings (required in all output):** `theme_classic(base_size = 10)`, 300 dpi minimum, ggsave with explicit `width`, `height`, `dpi`, `units = "mm"`.

**Color palettes:** `default` (NPG), `colorblind_safe` (Wong 2011), `tcm_palette` (earth tones), `journal_bw` (grayscale). Nature/Science/Cell → auto-suggest `journal_bw` with note on color figure fees. Chinese journals → `default`.

**Custom figure logic:** omics data → volcano/heatmap; group distributions → boxplot/violin; time-to-event → survival; effect sizes → forest plot.

**References:** `plot-templates.md`, `color-palettes.md`

---

#### 5.5.3 method-designer

**Path:** `modules/analysis/method-designer/`
**Trigger:** experimental design, protocol / 实验设计

Designs experimental protocols across three tracks:

**CRISPR design:** sgRNA design (SpCas9: NGG PAM; SaCas9: NNGRRT PAM) using Doench Rule Set 2 / CRISPOR. Delivery method recommendations by model type (RNP preferred for cell lines; AAV9/zygote electroporation for mouse). Validation sequence: Surveyor/T7E1 → Sanger → Western blot.

**Multi-omics integration:** Platform selection; integration strategy (early: MOFA2; late: manual; intermediate: iCluster; network: DIABLO). MOFA2 API: `create_mofa() → prepare_mofa() → run_mofa()`. Matched samples required for integration.

**Network pharmacology workflow:** Study design (distinct from bioinformatics-assistant's computational execution) — database selection, compound-target-disease intersection planning, validation strategy.

**Sample size calculation:** Two-sample t-test formula `n = 2×(Zα/2+Zβ)²×σ²/δ²`; R `power.t.test()`. Survival trials: event-driven formula `4×(Zα/2+Zβ)²/log(HR)²`. Budget constraints inform method track selection (low budget → CRISPR RNP preferred; transcriptomics before multi-omics).

**References:** `crispr-design.md`, `multi-omics-integration.md`, `network-pharmacology-workflow.md`, `sample-size-calculation.md`

---

## 6. Quality Standards

### 6.1 Word Count Limits

| File type | Limit |
|---|---|
| Main router SKILL.md | <600 words (body only) |
| Module SKILL.md | 800–1200 words |
| Reference files | ≤800 words each |

### 6.2 context_output Requirements

All modules must output all required fields: `module`, `summary`, `raw_text`, `parameters`, `status`, `error_message`. Omission of any field violates the `shared/context-schema.md` contract and prevents reliable pipeline composition.

### 6.3 Bilingual Support

Each module's `description` field must contain both EN and ZH trigger keywords. The router intent table must list ZH triggers for all 16 modules.

### 6.4 Test Coverage

- **Router tests:** ≥30 prompts; ≥90% routing accuracy; includes direct, vague, pipeline, ambiguous, and rejection types; bilingual mix; Layer 3 and pipeline execution model cases
- **Module tests:** 3–5 cases per module; covers normal path, edge inputs (missing params, short text, mixed language), context inheritance, bilingual scenarios

### 6.5 Reference File Standards

- One-paragraph purpose header explaining when and why the file is loaded
- Structured content (tables, checklists, examples) preferred over prose
- No content duplication across files; cross-module shared content lives in `shared/`

---

## 7. Test Assets

| File | Coverage |
|---|---|
| `tests/router-test-cases.md` | 40 cases: routing, Layer 3, pipeline execution, ambiguity, rejection |
| `tests/pipeline-integration-tests.md` | 3 end-to-end pipeline scenarios with context trace |
| `tests/module-tests/<module>-tests.md` | 3–5 cases per module (16 files) |

---

## 8. Version History

| Version | Milestone |
|---|---|
| v0.1.0 | Main router + shared/ + 16 module stubs; help menu; intent table |
| v0.2.0 | Batch 1: paper-writer, english-polisher, zh-to-en, en-to-zh |
| v0.3.0 | Batch 2+3: literature modules + review modules |
| v0.4.0 | Batch 4+5: analysis + remaining writing modules |
| v0.5.0 | Three preset pipelines + free composition; pipeline execution model |
| v1.0.0 | Layer 3 auto-continuation; 40-case router tests; complete documentation; all quality gates pass |
