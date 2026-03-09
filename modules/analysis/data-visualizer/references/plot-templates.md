# Plot Templates

This file provides ready-to-use code templates for the most common publication-quality figure types requested in academic manuscripts. Each template is complete and runnable; substitute your data object name where indicated and adjust axis labels to match your study context before use.

---

## Template 1 — Volcano Plot (ggplot2 + ggrepel)

```r
library(ggplot2)
library(ggrepel)

# Expected input: data frame with columns: gene (character), log2FoldChange (numeric), padj (numeric)
# Example: res_df <- as.data.frame(results(dds)) with rownames moved to a 'gene' column

volcano_data <- res_df  # substitute your DESeq2 / edgeR result data frame

# Classify each gene
volcano_data$significance <- ifelse(
  volcano_data$padj < 0.05 & abs(volcano_data$log2FoldChange) > 1.5,
  ifelse(volcano_data$log2FoldChange > 0, "Up", "Down"),
  "NS"
)

p <- ggplot(volcano_data, aes(x = log2FoldChange, y = -log10(padj),
                               color = significance)) +
  geom_point(alpha = 0.6, size = 1.5) +
  geom_text_repel(data = subset(volcano_data, significance != "NS"),
                  aes(label = gene), size = 3, max.overlaps = 20) +
  scale_color_manual(values = c("Up" = "#E64B35", "Down" = "#4DBBD5", "NS" = "grey70")) +
  geom_vline(xintercept = c(-1.5, 1.5), linetype = "dashed", color = "grey50") +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "grey50") +
  theme_classic(base_size = 10) +
  labs(x = "log\u2082 Fold Change", y = "-log\u2081\u2080(adjusted p-value)", color = "")

ggsave("volcano_plot.pdf", p, width = 178, height = 127, units = "mm", dpi = 300)
```

---

## Template 2 — Heatmap (pheatmap)

```r
library(pheatmap)

# Expected input: numeric matrix with genes as rows and samples as columns
# Values should be normalized counts or TPM; z-score scaling is applied by pheatmap (scale = "row")
# Example: mat <- assay(vst(dds))[top_genes, ]

# Optional: sample group annotations (recommended for multi-group experiments)
annotation_col <- data.frame(Group = factor(c("Control","Control","Treatment","Treatment")))
rownames(annotation_col) <- colnames(mat)

pheatmap(mat,
         scale       = "row",          # z-score normalize across samples per gene
         color       = colorRampPalette(c("#4575B4", "white", "#D73027"))(100),
         cluster_rows = TRUE,
         cluster_cols = TRUE,
         annotation_col = annotation_col,
         show_rownames = TRUE,
         show_colnames = TRUE,
         fontsize      = 8,            # axis label font (8 pt for publication)
         fontsize_row  = 7,
         fontsize_col  = 8,
         border_color  = NA,
         filename    = "heatmap.pdf",
         width = 8, height = 6)        # inches; adjust for gene count
```

---

## Template 3 — Kaplan-Meier Survival Curve (survminer)

```r
library(survival)
library(survminer)

# Expected input: data frame with columns:
#   time   — numeric, follow-up time in days (or months)
#   status — integer 0/1 (0 = censored, 1 = event occurred)
#   group  — factor, exactly two levels (e.g., "High" and "Low")
# Example: surv_data <- clinical_df[, c("time", "status", "group")]

fit <- survfit(Surv(time, status) ~ group, data = surv_data)

p <- ggsurvplot(fit,
                data        = surv_data,
                pval        = TRUE,           # log-rank p-value on plot
                conf.int    = TRUE,           # 95% CI ribbon
                risk.table  = TRUE,           # at-risk numbers below plot
                palette     = c("#E64B35", "#4DBBD5"),
                xlab        = "Time (days)",
                ylab        = "Survival probability",
                legend.labs = levels(surv_data$group),
                ggtheme     = theme_classic(base_size = 10))

ggsave("survival_curve.pdf", p$plot, width = 178, height = 127, units = "mm", dpi = 300)
```

---

## Template 4 — Forest Plot (meta-analysis, forestplot package)

```r
library(forestplot)

# Expected input: data frame with columns:
#   study  — character, study label
#   OR     — numeric, odds ratio (or relative risk, hazard ratio)
#   CI_low — numeric, lower bound of 95% CI
#   CI_high — numeric, upper bound of 95% CI
# Example: forest_data <- meta_results[, c("study", "OR", "CI_low", "CI_high")]

pdf("forest_plot.pdf", width = 8, height = 5)
forestplot(
  labeltext = cbind(forest_data$study),
  mean      = forest_data$OR,
  lower     = forest_data$CI_low,
  upper     = forest_data$CI_high,
  zero      = 1,                              # reference line at OR = 1
  xlog      = TRUE,                           # log scale for OR/RR
  col       = fpColors(box = "#E64B35", line = "black", summary = "#3C5488"),
  txt_gp    = fpTxtGp(label = gpar(fontsize = 9),
                      ticks = gpar(fontsize = 8),
                      xlab  = gpar(fontsize = 9)),
  xlab      = "Odds Ratio (95% CI)"
)
dev.off()
```

---

## Publication Size Guidelines

| Journal | Max width (mm) | Max height (mm) | Resolution | Preferred format |
|---|---|---|---|---|
| Nature / Science | 89 (single) / 180 (double) | 247 | 300 dpi min | PDF or TIFF |
| Cell | 85 (single) / 178 (double) | 214 | 300 dpi min | EPS or PDF |
| Chinese Medicine / JCIM | 160 | 220 | 300 dpi | TIFF or JPG |
| Frontiers / PLOS ONE | 85 (single) / 180 (double) | 225 | 300 dpi | PDF or TIFF |
| Most others | 190 | 250 | 300 dpi | PDF |

**Width rule of thumb:** Use single-column (85–89 mm) for simple two-panel figures; double-column (178–180 mm) for heatmaps and multi-panel composites. Always set `units = "mm"` in `ggsave()` to avoid confusion with default inch units.
