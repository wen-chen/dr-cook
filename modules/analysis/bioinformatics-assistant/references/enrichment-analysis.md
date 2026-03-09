# Enrichment Analysis Reference

This reference provides method selection guidance, core workflow code, and visualization instructions for GO and KEGG enrichment analysis. Loaded by bioinformatics-assistant when `analysis_type = enrichment`. Apply the method selection table first to determine ORA or GSEA, then use the corresponding workflow code. Gene names follow HGNC conventions: human symbols italic all-caps (*TP53*), protein products non-italic.

---

## Method Selection

| Input | Method | Package | When to Use |
|-------|--------|---------|-------------|
| Unranked gene list (DEG cutoff applied) | ORA (over-representation analysis) | clusterProfiler | Have a defined significant DEG list |
| Ranked gene list (all genes with log2FC or -log10p scores) | GSEA | clusterProfiler / fgsea | Want to use the full expression ranking |
| Gene list + expression matrix | ssGSEA | GSVA | Single-sample or patient-level pathway scoring |

**Decision rule:** If the user provides a list of genes already filtered by significance threshold, use ORA. If the user provides scores for all detected genes (e.g., the full DESeq2 results table), use GSEA. If fewer than 20 significant genes are available, recommend GSEA over ORA.

---

## ORA Core Workflow (R, clusterProfiler)

```r
library(clusterProfiler)
library(org.Hs.eg.db)   # change to org.Mm.eg.db (mouse) or org.Rn.eg.db (rat)

# Convert gene symbols to Entrez IDs (required for most clusterProfiler functions)
gene_ids <- bitr(sig_genes$gene,
                 fromType = "SYMBOL",
                 toType = "ENTREZID",
                 OrgDb = org.Hs.eg.db)

# GO enrichment — Biological Process (BP)
ego_bp <- enrichGO(gene          = gene_ids$ENTREZID,
                   OrgDb         = org.Hs.eg.db,
                   ont           = "BP",        # "CC" or "MF" for other ontologies
                   pAdjustMethod = "BH",
                   pvalueCutoff  = 0.05,
                   qvalueCutoff  = 0.2,
                   readable      = TRUE)        # converts Entrez IDs back to symbols in output

# Remove redundant GO terms before visualization
ego_bp <- simplify(ego_bp, cutoff = 0.7, by = "p.adjust")

# KEGG pathway enrichment
ekegg <- enrichKEGG(gene         = gene_ids$ENTREZID,
                    organism     = "hsa",       # "mmu" for mouse, "rno" for rat
                    pvalueCutoff = 0.05,
                    pAdjustMethod = "BH")

# Export results
write.csv(as.data.frame(ego_bp), "GO_BP_enrichment.csv")
write.csv(as.data.frame(ekegg), "KEGG_enrichment.csv")
```

---

## GSEA Workflow (R, clusterProfiler)

```r
library(clusterProfiler)
library(org.Hs.eg.db)

# Build ranked gene list from DESeq2 full results
# Use log2FoldChange as ranking metric; sort descending
ranked_list <- res_df$log2FoldChange
names(ranked_list) <- rownames(res_df)
ranked_list <- sort(ranked_list, decreasing = TRUE)

# Convert gene symbols to Entrez IDs and rebuild ranked list
gene_df <- bitr(names(ranked_list),
                fromType = "SYMBOL",
                toType = "ENTREZID",
                OrgDb = org.Hs.eg.db)
ranked_entrez <- ranked_list[gene_df$SYMBOL]
names(ranked_entrez) <- gene_df$ENTREZID
ranked_entrez <- sort(ranked_entrez, decreasing = TRUE)

# GSEA with GO gene sets
gse_go <- gseGO(geneList      = ranked_entrez,
                OrgDb         = org.Hs.eg.db,
                ont           = "BP",
                minGSSize     = 10,
                maxGSSize     = 500,
                pvalueCutoff  = 0.05,
                pAdjustMethod = "BH",
                verbose       = FALSE)

# GSEA with KEGG gene sets
gse_kegg <- gseKEGG(geneList     = ranked_entrez,
                    organism     = "hsa",
                    minGSSize    = 10,
                    pvalueCutoff = 0.05,
                    pAdjustMethod = "BH",
                    verbose      = FALSE)
```

---

## Visualization

```r
library(enrichplot)

# Dotplot: top enriched terms, point size = gene count, color = p.adjust
dotplot(ego_bp, showCategory = 20, title = "GO Biological Process")

# Bubble/bar chart for KEGG
barplot(ekegg, showCategory = 15, title = "KEGG Pathway Enrichment")

# GSEA enrichment plot for top terms
gseaplot2(gse_go, geneSetID = 1:3, title = "Top 3 Enriched GO Terms")

# Network plot: gene-concept network
cnetplot(ego_bp, foldChange = ranked_list, showCategory = 5)
```

---

## KEGG Organism Codes

| Organism | KEGG Code | OrgDb Package |
|----------|-----------|---------------|
| Human (*Homo sapiens*) | `hsa` | org.Hs.eg.db |
| Mouse (*Mus musculus*) | `mmu` | org.Mm.eg.db |
| Rat (*Rattus norvegicus*) | `rno` | org.Rn.eg.db |

---

## Common Pitfalls

> **Common pitfalls:**
> - **Organism code mismatch:** KEGG uses `hsa`/`mmu`/`rno`; OrgDb uses `org.Hs.eg.db`/`org.Mm.eg.db`/`org.Rn.eg.db`. Always match both to the same organism.
> - **Skipping ID conversion:** Using gene symbols directly in enrichKEGG will silently fail — always run `bitr()` first and check the unmapped rate. If > 20% unmapped, verify gene symbol format (e.g., no version suffixes like `.1`).
> - **Over-filtering for ORA:** Fewer than 20 significant genes produces unreliable ORA results. Switch to GSEA with the full ranked list.
> - **GO redundancy:** Without `simplify()`, the top GO terms often repeat the same biological concept. Apply `simplify(cutoff = 0.7)` before visualization.
> - **GSEA ranking metric — avoid `abs(log2FC)` or raw p-value:** `abs(log2FC)` collapses up- and down-regulated genes to the same direction, destroying directional enrichment detection. Raw p-value alone also loses directionality. Always use signed log2FC or `-log10(padj) * sign(log2FC)` as the ranking score.

---

## Key Outputs to Expect

| Object / File | Description |
|---------------|-------------|
| `ego_bp` | enrichResult object; access with `as.data.frame(ego_bp)` |
| `GO_BP_enrichment.csv` | GO-BP results: ID, Description, GeneRatio, BgRatio, p.adjust, geneID |
| `KEGG_enrichment.csv` | KEGG results: pathway ID, description, gene count, p.adjust |
| `gse_go` | gseaResult object; NES (normalized enrichment score) and p.adjust are key columns |
| `dotplot.pdf` | Top 20 enriched terms; point area = count, color = adjusted p-value |
