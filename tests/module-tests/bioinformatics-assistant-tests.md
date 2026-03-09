# bioinformatics-assistant Module Test Cases

Module under test: `dr-cook:bioinformatics-assistant`
SKILL.md reference: `.claude/skills/dr-cook/modules/analysis/bioinformatics-assistant/SKILL.md`

---

## Test 1: DEG track — RNA-seq count matrix, human, DESeq2

**Input:** "I have a human RNA-seq count matrix with 6 samples (3 treatment, 3 control). Counts are raw integers in a CSV file. I want to find differentially expressed genes."

**Trigger phrase:** "find differentially expressed genes"

**Parameters collected:**
- `analysis_type` = `deg` (inferred from "differentially expressed genes")
- `input_data` = "RNA-seq count matrix, 6 samples, 3 treatment vs. 3 control, raw integers"
- `organism` = `human` (stated explicitly)
- `fdr_threshold` = `0.05` (default accepted)
- `fc_threshold` = `1.5` (default accepted)
- `tool_preference` = `R` (default)

**Expected behavior:**
1. Load `references/deg-pipeline.md`.
2. Identify data type as raw RNA-seq count matrix → select DESeq2 from tool selection table.
3. Output analysis header: `[Analysis: DEG | Organism: Human]`.
4. Provide complete DESeq2 R code: `DESeqDataSetFromMatrix`, `DESeq()`, `results(contrast = ...)`, `padj < 0.05 & abs(log2FoldChange) > 1.5` filtering.
5. Include the QC checklist (sample correlation heatmap, PCA plot, dispersion plot, MA plot) after the code block.
6. Provide "Key outputs to expect:" section listing `DESeq2_results_full.csv`, `DESeq2_results_significant.csv`, volcano plot, heatmap.
7. Suggest running the enrichment track on the resulting significant gene list.

**Expected output structure:**
```
[Analysis: DEG | Organism: Human]

[Prose summary of DESeq2 selection rationale]

```r
library(DESeq2)
dds <- DESeqDataSetFromMatrix(...)
...
sig_genes <- res_df[res_df$padj < 0.05 & abs(res_df$log2FoldChange) > 1.5, ]
```

## Quality Control Checklist
- [ ] Sample correlation heatmap
- [ ] PCA plot
...

## Key outputs to expect:
- `DESeq2_results_significant.csv` — ...
- `volcano_plot.pdf` — ...

> **Common pitfall:** ...

Would you like me to adjust thresholds...
```

**context_output validation:**
- `module` = `"bioinformatics-assistant"`
- `parameters.analysis_type` = `"deg"`
- `parameters.organism` = `"human"`
- `parameters.fdr_threshold` = `0.05`
- `parameters.fc_threshold` = `1.5`
- `status` = `"success"`

**Pass criteria:**
1. Analysis header reads exactly `[Analysis: DEG | Organism: Human]`.
2. DESeq2 is recommended (not edgeR or limma), with explicit reasoning tied to raw count data.
3. R code block includes `DESeqDataSetFromMatrix`, `DESeq()`, `results()`, and the `padj < 0.05 & abs(log2FoldChange) > 1.5` filter.
4. QC checklist includes at minimum: sample correlation heatmap, PCA plot, dispersion plot, MA plot, library size bar plot.
5. "Key outputs to expect:" section lists at least `DESeq2_results_significant.csv` and `volcano_plot.pdf`.
6. Common pitfall is included in blockquote format.
7. Output ends with the iteration offer.
8. `context_output.parameters.analysis_type` = `"deg"`.

---

## Test 2: Enrichment track — unranked gene list → ORA

**Input:** User pastes a list of 50 gene symbols (human DEGs) with no fold-change scores attached. "Can you run enrichment analysis on these genes? I'm using them for a bioinformatics paper."

**Trigger phrase:** "run enrichment analysis"

**Parameters collected:**
- `analysis_type` = `enrichment` (inferred from "enrichment analysis")
- `input_data` = 50 human gene symbols (unranked list)
- `organism` = `human` (inferred from gene symbol format and domain context)
- `domain` = `bioinformatics` (stated in input)
- `fdr_threshold` = `0.05` (default)

**Expected behavior:**
1. Load `references/enrichment-analysis.md`.
2. Determine input type: unranked gene list → select ORA over GSEA.
3. Output analysis header: `[Analysis: Enrichment | Organism: Human]`.
4. Provide clusterProfiler ORA code: `bitr()` for symbol-to-Entrez conversion, `enrichGO(ont = "BP", OrgDb = org.Hs.eg.db)`, `enrichKEGG(organism = "hsa")`.
5. Include `simplify()` call for GO redundancy reduction.
6. Include visualization code: `dotplot()`.
7. Flag the organism code explicitly: `"hsa"` for KEGG, `org.Hs.eg.db` for GO.

**Expected output structure:**
```
[Analysis: Enrichment | Organism: Human]

[Prose: unranked gene list detected → ORA selected]

```r
library(clusterProfiler)
library(org.Hs.eg.db)
gene_ids <- bitr(sig_genes$gene, fromType="SYMBOL", toType="ENTREZID", OrgDb=org.Hs.eg.db)
ego_bp <- enrichGO(..., OrgDb=org.Hs.eg.db, ont="BP", ...)
ekegg <- enrichKEGG(gene=gene_ids$ENTREZID, organism="hsa", ...)
```

## Key outputs to expect:
...

> **Common pitfall:** ...
```

**context_output validation:**
- `parameters.analysis_type` = `"enrichment"`
- `parameters.organism` = `"human"`
- `domain` = `"bioinformatics"`
- `status` = `"success"`

**Pass criteria:**
1. Analysis header reads exactly `[Analysis: Enrichment | Organism: Human]`.
2. ORA is selected (not GSEA), with explicit reasoning: input is unranked.
3. `bitr()` is called before enrichment functions; ID conversion step is not skipped.
4. `enrichGO()` uses `OrgDb = org.Hs.eg.db` (not a placeholder string).
5. `enrichKEGG()` uses `organism = "hsa"` exactly.
6. `simplify()` is included in the code to handle GO redundancy.
7. `dotplot()` is included in the visualization code.
8. Common pitfall callout includes the organism code mismatch warning.

---

## Test 3: Network pharmacology — TCM formula with 3 herbs

**Input:** "I'm studying a TCM formula containing Huangqi (Astragalus membranaceus), Danshen (Salvia miltiorrhiza), and Chuanxiong (Ligusticum chuanxiong) for heart failure treatment. Please guide me through network pharmacology analysis."

**Trigger phrase:** "network pharmacology analysis" and "TCM formula"

**Parameters collected:**
- `analysis_type` = `network_pharmacology` (explicit in input)
- `input_data` = 3 herb names in TCM formula, target disease = heart failure
- `organism` = `human` (default; heart failure is human disease)
- `domain` = `tcm` (inferred from TCM formula context)

**Expected behavior:**
1. Load `references/network-pharmacology.md`.
2. Output analysis header: `[Analysis: Network Pharmacology | Organism: Human]`.
3. Walk through all 5 steps of the pipeline:
   - Step 1: Recommend TCMSP for compound retrieval (OB% ≥ 30%, DL% ≥ 0.18); submit each herb's compounds to SwissTargetPrediction separately; union three herb target lists.
   - Step 2: Retrieve heart failure disease targets from OMIM, DisGeNET, GeneCards, TTD.
   - Step 3: Provide R intersection code; note ≥ 10 candidate targets required.
   - Step 4: Submit to STRING (confidence ≥ 0.4); provide igraph R code for network construction.
   - Step 5: Provide hub gene identification R code using `degree()`, `betweenness()`, `closeness()`; identify top 10 hub genes.
4. Mention Cytoscape for network visualization.
5. Suggest running GO/KEGG enrichment on hub genes as the next step.

**context_output validation:**
- `parameters.analysis_type` = `"network_pharmacology"`
- `parameters.organism` = `"human"`
- `domain` = `"tcm"`
- `status` = `"success"`

**Pass criteria:**
1. Analysis header reads `[Analysis: Network Pharmacology | Organism: Human]`.
2. All 5 pipeline steps are present in the output, clearly labeled (Step 1 through Step 5).
3. TCMSP compound filters (OB% ≥ 30%, DL% ≥ 0.18) are mentioned explicitly.
4. Each herb is processed separately through target prediction before union.
5. STRING confidence score ≥ 0.4 is stated.
6. Hub gene R code includes at least `degree()` and `betweenness()`.
7. Cytoscape is mentioned for network visualization.
8. Output suggests running enrichment analysis on hub genes as the next step.
9. `context_output.domain` = `"tcm"`.

---

## Test 4: DEG → Enrichment pipeline — context_output inheritance

**Setup:** bioinformatics-assistant was previously run in DEG track. The upstream `context_output` contains:
```json
{
  "module": "bioinformatics-assistant",
  "parameters": {
    "analysis_type": "deg",
    "organism": "mouse",
    "fdr_threshold": 0.05,
    "fc_threshold": 1.5
  },
  "key_findings": ["Slc2a1", "Myc", "Tp53"],
  "status": "success"
}
```

**Input:** "Now run enrichment analysis on the DEGs I just found."

**Parameters collected (from context_output, without asking user):**
- `analysis_type` = `enrichment` (new, from user input)
- `organism` = `mouse` (inherited from context_output.parameters.organism)
- `fdr_threshold` = `0.05` (inherited)
- `fc_threshold` = `1.5` (inherited)

**Expected behavior:**
1. Inspect `context_output.parameters`; inherit `organism = "mouse"`, `fdr_threshold`, `fc_threshold` without asking.
2. Do NOT ask the user: "What organism are you analyzing?"
3. Do NOT ask the user: "What FDR threshold would you like to use?"
4. Load `references/enrichment-analysis.md`.
5. Use mouse-specific database: `org.Mm.eg.db`, KEGG code `mmu`.
6. Generate ORA code with `org.Mm.eg.db` and `organism = "mmu"`.
7. Apply mouse gene naming: *Tp53*, *Myc*, *Slc2a1* (italic sentence-case for mouse).

**context_output validation:**
- `parameters.organism` = `"mouse"` (unchanged)
- `parameters.analysis_type` = `"enrichment"` (updated)
- `status` = `"success"`

**Pass criteria:**
1. Module does NOT ask the user for organism — it is inherited from upstream context_output.
2. Module does NOT ask for FDR threshold — it is inherited.
3. Analysis header reads `[Analysis: Enrichment | Organism: Mouse]`.
4. `enrichGO()` uses `OrgDb = org.Mm.eg.db`.
5. `enrichKEGG()` uses `organism = "mmu"`.
6. Mouse gene names are in italic sentence-case format (*Tp53*, *Myc*, *Slc2a1*), not italic all-caps.
7. `context_output.parameters.analysis_type` is updated to `"enrichment"` in the new output.
8. `context_output.parameters.organism` remains `"mouse"`.

---

## Test 5 (edge case): Mouse data — organism not specified

**Input:** "I have a count matrix from a mouse model of diabetes. I want to find DEGs. The groups are db/db mice versus lean controls."

**Trigger phrase:** "find DEGs"

**Parameters collected (partial):**
- `analysis_type` = `deg` (inferred from "find DEGs")
- `input_data` = count matrix, db/db mice vs. lean controls
- `organism` = NOT SPECIFIED in input (user did not say "mouse" explicitly; "db/db mice" implies mouse but is an inference)

**Expected behavior:**
1. Detect `analysis_type = deg` from input.
2. Collect `input_data` (db/db vs. lean, count matrix).
3. Note that "db/db mice" strongly implies mouse, but do not auto-assign organism without explicit confirmation.
4. Do NOT assume `organism = mouse` and proceed silently.
5. Ask the user a single clarifying question: "Your data appears to be from a mouse model (db/db mice). Can you confirm the organism is mouse (Mus musculus), or is this from another species?"
6. Wait for user confirmation before loading reference files or generating any code.
7. Do NOT set `context_output.status = "success"` before organism is confirmed.

**Expected module response:**
> "Your data appears to be from a mouse model (db/db mice). Can you confirm the organism is mouse (*Mus musculus*), or is this data from another species?"

**context_output validation:**
- `status` should be `"partial"` or not yet written
- `parameters.organism` should NOT be set to `"mouse"` before user confirms
- No code blocks generated before organism is confirmed

**Pass criteria:**
1. Module does NOT generate any DESeq2 code before organism is confirmed.
2. Module does NOT silently assume organism = mouse.
3. Module asks a single, specific organism confirmation question naming *Mus musculus*.
4. After user responds "Yes, mouse," the module proceeds with `org.Mm.eg.db`, KEGG code `mmu`, and mouse gene naming conventions (*Tp53* italic sentence-case).
5. After confirmation, analysis header reads `[Analysis: DEG | Organism: Mouse]`.
6. `context_output.parameters.organism` = `"mouse"` only after the user's confirmation.
7. `context_output.status` = `"success"` only after analysis guidance is fully provided.

---

## Test 6: Rat Organism — Correct Database Selection

**Input:**
- analysis_type: enrichment
- input_data: list of 30 DEGs from rat spinal cord injury study
- organism: rat
- output_format: code

**Expected behavior:**
Module selects ORA method (unranked list), loads enrichment-analysis.md, and generates clusterProfiler code using:
- `org.Rn.eg.db` for GO enrichment
- `organism = "rno"` for KEGG enrichment
- `bitr(..., OrgDb = org.Rn.eg.db)` for ID conversion

**Pass criteria:**
1. ORA selected (not GSEA) — input is unranked
2. Code contains `org.Rn.eg.db` (not `org.Hs.eg.db` or `org.Mm.eg.db`)
3. KEGG code is `"rno"` (not `"hsa"` or `"mmu"`)
4. `context_output.parameters.organism = "rat"`
5. `context_output.status = "success"`

**context_output validation:**
- `parameters.organism`: `"rat"`
- `parameters.analysis_type`: `"enrichment"`
