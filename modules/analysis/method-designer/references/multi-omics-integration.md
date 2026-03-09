# Multi-Omics Integration Design Reference

This file guides the design of multi-omics studies that combine two or more molecular profiling platforms (transcriptomics, proteomics, metabolomics, epigenomics). It is loaded by method-designer when `design_type = multi_omics`. Use this reference to select the right platforms for a given research question, specify sample requirements, choose an integration strategy, and anticipate common experimental pitfalls before data collection begins.

## Platform Selection by Research Question

| Research question | Primary omics | Secondary omics | Integration level |
|---|---|---|---|
| Gene regulation mechanisms | Transcriptomics (RNA-seq) | Epigenomics (ATAC-seq or ChIP-seq for H3K27ac/H3K4me3) | Feature-level (co-accessibility, chromatin-expression correlation) |
| Protein-gene expression correlation | Transcriptomics (RNA-seq) | Proteomics (mass spectrometry, label-free or TMT) | Sample-level (correlation across matched samples) |
| Metabolic pathway activity | Metabolomics (LC-MS/MS or NMR) | Transcriptomics (RNA-seq) | Pathway-level (joint pathway enrichment) |
| TCM mechanism (multi-target) | Transcriptomics + Proteomics | Network pharmacology target list | Network-level (overlay DEGs/DEPs on compound-target network) |
| Cancer subtype characterization | Transcriptomics + Genomics (WES/SNP) | Proteomics or Epigenomics | Multi-layer clustering |

⚠️ **Decision point:** If budget allows only two platforms, prioritize transcriptomics as the primary platform (lowest cost, richest feature space) and select one secondary platform based on the research question above.

## Sample Requirements

- **Matched samples are mandatory:** The same biological specimens must be measured across all omics platforms. For tissue, use serial sections or split aliquots from the same biopsy. Do not combine samples from different animals across platforms.
- **Minimum n per group:** n ≥ 6 per group for correlation-based analyses (MOFA2 factor analysis, cross-platform correlation). n ≥ 3 is the absolute minimum for discovery-mode studies, but statistical power will be limited.
- **Sample storage by platform:**
  - RNA (transcriptomics): Homogenize in TRIzol immediately; store at −80 °C; avoid freeze-thaw cycles.
  - Protein (proteomics): Lyse in RIPA buffer; aliquot and store at −80 °C.
  - Metabolites (metabolomics): Flash-freeze in liquid nitrogen within 30 seconds of collection; do not use standard −80 °C freezing without snap-freezing first.
- **Critical constraint:** RNA and protein must be extracted from the same sample or adjacent sections of the same biopsy. Do not mix tumor core and margin samples across platforms.

## Integration Strategies

| Strategy | Method | Tool | When to use |
|---|---|---|---|
| Early integration | Concatenate feature matrices before analysis | MOFA2 (R/Python) | All platforms measured in all samples; unsupervised exploration |
| Late integration | Integrate results (gene lists, pathway sets) after separate analyses | Manual overlap or MetaboAnalyst | Platforms have different sample sets or were generated at different times |
| Intermediate (factor analysis) | Jointly decompose variance across platforms | MOFA2, iCluster+ | Exploratory unsupervised analysis; no predefined outcome |
| Network-based (supervised) | Build multi-layer predictive model with known outcome | DIABLO (mixOmics R package) | Supervised classification; outcome variable known (e.g., responder vs. non-responder) |

**Recommendation for most TCM mechanism studies:** Use late integration (overlay significant genes/proteins/metabolites on network pharmacology target lists) supplemented by pathway-level joint enrichment (MetaboAnalyst pathway analysis).

## MOFA2 Quick-Start

```r
library(MOFA2)
mofa <- create_mofa(list(rna = rna_mat, protein = prot_mat, metabolite = met_mat))
mofa <- prepare_mofa(mofa)   # uses sensible defaults
mofa <- run_mofa(mofa)
plot_variance_explained(mofa)
```

Key outputs: MOFA2 factors (latent variables capturing shared variance), per-factor feature weights per platform (identify top drivers), and variance explained per view (identifies which platform contributes most to each factor).

## Common Pitfalls

- **Batch effects across platforms:** Each platform should be normalized independently before integration. Do not apply a single normalization across raw counts, protein intensities, and metabolite peak areas simultaneously. Use platform-specific normalization (DESeq2/TMM for RNA, median centering for proteomics, PQN or CUBIC for metabolomics).
- **Missing data:** MOFA2 tolerates up to ~50% missing features per platform without imputation. If missing data exceeds 50% for any platform, impute first (KNN imputation or minimum value for metabolomics) or use late integration instead.
- **Feature overload:** Pre-filter to top variable features before integration to reduce noise and computation time: top 5,000 most variable genes (by variance or MAD), top 1,000 most variable proteins, top 500 most variable metabolites. Do not integrate all detected features without filtering.
- **Unequal sample sizes across platforms:** If some platforms lack data for certain samples, use MOFA2's missing data handling rather than excluding those samples from all platforms.
