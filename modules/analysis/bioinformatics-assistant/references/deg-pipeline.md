# DEG Pipeline Reference

This reference provides tool selection guidance, core workflow code, quality control checklists, and common error diagnostics for differential expression analysis. It is loaded by bioinformatics-assistant when `analysis_type = deg`. Apply the tool selection table first to determine the appropriate package, then use the corresponding workflow code. Always apply gene naming conventions throughout output: human gene symbols italic all-caps (*TP53*, *BRCA1*), mouse gene symbols italic sentence-case (*Tp53*, *Brca1*), protein products non-italic (p53, TP53 protein).

---

## Tool Selection

| Data Type | Recommended Tool | Alternative | Notes |
|-----------|-----------------|-------------|-------|
| RNA-seq raw counts | DESeq2 | edgeR | Both use negative binomial model |
| Microarray / normalized counts | limma | — | Use limma-voom for count data if preferred |
| Single-cell (pseudobulk) | DESeq2 on pseudobulk | edgeR-LRT | Avoid per-cell testing (inflated n) |
| Low sample size (n < 3/group) | limma with empirical Bayes | — | DESeq2 requires ≥ 2/group minimum |

---

## DESeq2 Core Workflow (R)

```r
library(DESeq2)

# counts: integer matrix, rows = genes, cols = samples
# sample_info: data.frame with 'condition' column matching colnames(counts)
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = sample_info,
                              design = ~ condition)

# Filter low-count genes before fitting
keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep, ]

dds <- DESeq(dds)  # estimate size factors, dispersion, fit NB model

# Extract results: treatment vs. control
res <- results(dds,
               contrast = c("condition", "treatment", "control"),
               alpha = 0.05)

# Clean results
res_df <- as.data.frame(res) |> na.omit()

# Filter by adjusted p-value and fold-change threshold
sig_genes <- res_df[res_df$padj < 0.05 & abs(res_df$log2FoldChange) > 1.5, ]

# Export
write.csv(sig_genes, "DESeq2_results_significant.csv")
write.csv(res_df, "DESeq2_results_full.csv")
```

---

## limma-voom Workflow (R, for normalized or count data)

```r
library(limma)
library(edgeR)

# y: DGEList object built from count matrix
y <- DGEList(counts = counts)
y <- calcNormFactors(y)

# Design matrix
group <- factor(sample_info$condition)
design <- model.matrix(~ 0 + group)
colnames(design) <- levels(group)

# voom transformation (converts counts to log2-CPM with weights)
v <- voom(y, design, plot = TRUE)

# Fit linear model
fit <- lmFit(v, design)

# Define contrast: treatment vs. control
contrast_mat <- makeContrasts(treatment - control, levels = design)
fit2 <- contrasts.fit(fit, contrast_mat)
fit2 <- eBayes(fit2)  # empirical Bayes moderation of standard errors

# Extract results
top_table <- topTable(fit2, coef = 1, number = Inf, adjust = "BH")
sig_genes <- top_table[top_table$adj.P.Val < 0.05 & abs(top_table$logFC) > 1.5, ]
```

---

## Quality Control Checklist

Run these diagnostics before interpreting DEG results:

- [ ] Sample correlation heatmap — samples should cluster by condition, not by sequencing batch or library size
- [ ] PCA plot — PC1/PC2 should separate experimental groups; color points by condition AND separately by batch variable (if batch exists) to visually detect confounding
- [ ] Dispersion plot (DESeq2) — points should follow a decreasing trend with genes converging to the fitted curve
- [ ] MA plot — the bulk of genes should be centered at log2FC = 0; systematic deviation suggests normalization problems
- [ ] Library size bar plot — flag any sample with library size < 50% of the median

If PCA colored by batch shows stronger separation than by condition, add batch to the design formula before running DESeq2.

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `size factor` estimation warning | Extreme outlier samples or zero-inflated counts | Remove outliers or use `estimateSizeFactors(type = "poscounts")` |
| All genes appear significant | Batch effect not in design formula | Add batch to design: `~ batch + condition` |
| Zero DEGs found | Wrong contrast direction | Swap treatment and control in `contrast` argument |
| Convergence warning in DESeq2 | Too few samples or overfitted design | Simplify design formula; remove interaction terms |
| Many NA in `padj` column | Cook's distance outliers removed | Set `cooksCutoff = FALSE` to inspect; investigate flagged samples |

---

## Key Output Files

| Object / File | Description |
|---------------|-------------|
| `DESeq2_results_full.csv` | Full results table: log2FC, lfcSE, stat, pvalue, padj for all genes |
| `DESeq2_results_significant.csv` | Filtered to FDR < threshold and \|log2FC\| > threshold |
| `volcano_plot.pdf` | Significant genes highlighted by color; use EnhancedVolcano package |
| `heatmap_top50.pdf` | Top 50 DEGs by adjusted p-value, z-score normalized across samples |
| `dds` (R object) | DESeqDataSet; save with `saveRDS(dds, "dds.rds")` for downstream reuse |

---

## Batch Effect Handling

If PCA shows samples clustering by batch rather than condition, include batch in the design formula:

```r
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = sample_info,
                              design = ~ batch + condition)
```

For visualization only (not for DESeq2 input), remove batch effects with `limma::removeBatchEffect()` on the variance-stabilized counts.
