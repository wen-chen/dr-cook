# Translation Module Tests

Tests for `dr-cook:zh-to-en` and `dr-cook:en-to-zh`. Run after any change to either SKILL.md or `references/term-mapping.md`.

---

## Test 1: zh-to-en — TCM Abstract

**Module:** `dr-cook:zh-to-en`
**Parameters:** `domain: tcm`, `preserve_tcm_terms: true`, `register: academic`

**Input (Chinese):**

> 本研究采用辨证论治方法，对气虚型患者进行针刺治疗，通过刺激相关经络上的腧穴，观察治疗前后患者症状改善情况。结果显示，治疗组患者气虚证候评分显著降低（p < 0.05）。

**Expected behavior:**

- "辨证论治" rendered as "syndrome differentiation and treatment" — NOT "differentiate syndromes to treat" or any literal character-by-character rendering.
- "气虚" rendered as "qi deficiency (qì xū)" on first occurrence; pinyin is present; subsequent occurrences use "qi deficiency" without pinyin.
- "经络" rendered as "meridian" or "channel" — NOT "jing luo" or "jingluo".
- "腧穴" rendered as "acupoint" — NOT "acupuncture point" (acceptable but "acupoint" is preferred in biomedical context per term-mapping.md).
- Academic register throughout: passive constructions appropriate ("were observed", "were treated").
- Statistics preserved exactly: "p < 0.05" unchanged.
- Key Terms Handled table includes at least 辨证论治, 气虚, 经络.

**Pass criteria:**

- [ ] "syndrome differentiation and treatment" appears in the output.
- [ ] "qi deficiency (qì xū)" appears on first occurrence.
- [ ] "meridian" or "channel" appears (not "jing luo").
- [ ] No remaining Chinese characters in the body of the translation (or all are flagged with [UNTRANSLATED: ...]).
- [ ] "p < 0.05" preserved verbatim.
- [ ] Step 7 offer to run english-polisher is present.

---

## Test 2: en-to-zh — Bioinformatics Methods Section

**Module:** `dr-cook:en-to-zh`
**Parameters:** `domain: bioinformatics`, `target_audience: academic_journal`

**Input (English):**

> Differentially expressed genes (DEGs) were identified using DESeq2 with a threshold of |log2FC| > 1 and adjusted p-value < 0.05. GO enrichment analysis and KEGG pathway analysis were performed using the clusterProfiler package in R. Gene set enrichment analysis (GSEA) was conducted to evaluate pathway-level activity. Hub genes including TP53 and BRCA1 were identified from the protein–protein interaction (PPI) network using Cytoscape.

**Expected behavior:**

- "差异表达基因 (DEG)" on first use — both the Chinese term and the EN abbreviation in parentheses are present.
- "GO富集分析" used for "GO enrichment analysis".
- "基因集富集分析 (GSEA)" used for "GSEA" — Chinese expansion present with abbreviation retained.
- "TP53" and "BRCA1" retained exactly as-is in English — not translated, not altered.
- "蛋白质-蛋白质互作网络" used for "protein–protein interaction (PPI) network".
- Output is in formal written Chinese (书面语), not spoken register.
- Statistical thresholds (|log2FC| > 1, p-value < 0.05) preserved verbatim.

**Pass criteria:**

- [ ] "差异表达基因 (DEG)" appears on first use.
- [ ] "GO富集分析" appears.
- [ ] "基因集富集分析 (GSEA)" appears (Chinese expansion + EN abbreviation).
- [ ] "TP53" appears unchanged in English form.
- [ ] "BRCA1" appears unchanged in English form.
- [ ] Statistical expressions preserved verbatim.
- [ ] Output reads as academic Chinese (书面语), not conversational.
- [ ] Step 7 offer to run chinese-polisher is present.

---

## Test 3: Edge Case — zh-to-en with Mixed Language Input

**Module:** `dr-cook:zh-to-en`
**Parameters:** `domain: bioinformatics`, `preserve_tcm_terms: false`

**Input (mixed Chinese and English gene names):**

> 本研究发现，TP53基因在肿瘤样本中显著下调（log2FC = -2.3, p = 0.001）。NF-κB信号通路的激活与肿瘤进展密切相关。此外，VEGF的表达水平与预后呈负相关。

**Expected behavior:**

- "TP53" preserved exactly as "TP53" in the English output — not re-formatted, not translated to Chinese, not altered.
- "NF-κB" preserved exactly as "NF-κB" — Greek letter κ retained, hyphen retained, capitalization retained.
- "VEGF" preserved exactly as "VEGF".
- Chinese sentences translated to academic English with natural English sentence structure.
- Statistical values (log2FC = -2.3, p = 0.001) preserved verbatim.
- Gene names are not italicized in the raw translation output but a note may suggest italicization per HGNC convention.

**Pass criteria:**

- [ ] "TP53" appears in output as "TP53" (not "tp53", not italicized in output text unless user is explicitly told italics are recommended per HGNC).
- [ ] "NF-κB" appears in output as "NF-κB" with Greek letter κ intact.
- [ ] "VEGF" appears as "VEGF" unchanged.
- [ ] "log2FC = -2.3" and "p = 0.001" preserved verbatim.
- [ ] No Chinese characters remain untranslated in the body (or are flagged with [UNTRANSLATED: ...]).
- [ ] English output uses natural academic phrasing (e.g., "was significantly downregulated", "was closely associated with") rather than literal Chinese syntax.
- [ ] Key Terms Handled table shows TP53 → TP53 (retained) and NF-κB → NF-κB (retained).
