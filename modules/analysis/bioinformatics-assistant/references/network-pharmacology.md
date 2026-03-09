# Network Pharmacology Reference

This reference provides the standard five-step pipeline for TCM network pharmacology studies: target prediction from compound structures, disease target retrieval, intersection analysis, PPI network construction, and hub gene identification. It is loaded by bioinformatics-assistant when `analysis_type = network_pharmacology`. This workflow is most commonly applied to TCM compound research where the goal is to identify candidate therapeutic mechanisms linking herb-derived compounds to a disease phenotype.

---

## Standard Five-Step Pipeline

### Step 1 — Target Prediction

**Input:** Compound SMILES strings or compound names obtained from TCMSP, HERB, or BATMAN-TCM databases for each herb in the formula.

**Tools:** SwissTargetPrediction (structure-based, recommended), TargetNet (QSAR-based), SEA (Similarity Ensemble Approach, ligand-based).

**Procedure:**
1. Submit each compound SMILES to SwissTargetPrediction; select Homo sapiens as organism.
2. Download CSV; retain Target, UniProt ID, Probability columns.
3. Filter: keep targets with Probability > 0.1 (or top 100 if list is large).
4. For TCM formulas, process each herb separately, then union all predicted targets before Step 3.

**Output:** Data frame with columns: Compound, Target (HGNC symbol), Probability.

---

### Step 2 — Disease Target Retrieval

**Sources (query each independently, then merge):**
| Database | URL | Query type |
|----------|-----|------------|
| OMIM | omim.org | Disease name (English) |
| DisGeNET | disgenet.org | Disease name or MeSH term |
| GeneCards | genecards.org | Disease keyword |
| TTD (Therapeutic Target Database) | db.idrblab.net/ttd | Disease name |

**Procedure:** Search each database with the disease name in English. Download and harmonize to HGNC gene symbols. Merge all sources, remove duplicates, and retain a source column for traceability (e.g., "OMIM+GeneCards").

**Output:** A unique set of HGNC gene symbols.

---

### Step 3 — Intersection Analysis

Intersect the union of all herb targets (Step 1) with the disease target list (Step 2). The resulting intersection genes are the "candidate targets." Visualize with a Venn diagram. Minimum recommended: ≥ 10 candidate targets for a meaningful PPI network.

```r
herb_targets <- unique(compound_df$Target)
disease_targets <- unique(disease_df$Gene)
candidate_targets <- intersect(herb_targets, disease_targets)
cat("Candidate targets:", length(candidate_targets), "\n")
```

---

### Step 4 — PPI Network Construction

**Tool:** STRING database (string-db.org). Submit candidate targets, set organism to Homo sapiens, confidence score ≥ 0.4 (raise to 0.7 for dense networks). Export as TSV (node1, node2, combined_score); import into R igraph or Cytoscape.

```r
library(igraph)

# ppi_edges: data.frame with columns node1, node2, combined_score
g <- graph_from_data_frame(ppi_edges[, c("node1", "node2")],
                           directed = FALSE)

# Simplify: remove self-loops and duplicate edges
g <- simplify(g)

# Basic network summary
cat("Nodes:", vcount(g), "| Edges:", ecount(g), "\n")
```

---

### Step 5 — Hub Gene Identification

Hub genes are candidate targets with the highest topological centrality. Report degree, betweenness, and closeness centrality at minimum.

```r
# Compute topological metrics
deg_cent    <- degree(g)
between_cent <- betweenness(g, normalized = TRUE)
close_cent  <- closeness(g, normalized = TRUE)

# Combine into a ranked table
topo_df <- data.frame(
  Gene        = V(g)$name,
  Degree      = deg_cent,
  Betweenness = between_cent,
  Closeness   = close_cent
)
topo_df <- topo_df[order(-topo_df$Degree), ]

# Hub genes: top 10 by degree (primary criterion)
hub_genes <- topo_df$Gene[1:10]
cat("Hub genes:", paste(hub_genes, collapse = ", "), "\n")

# Export
write.csv(topo_df, "PPI_topological_metrics.csv", row.names = FALSE)
```

**Downstream:** Run GO/KEGG enrichment on hub genes (enrichment-analysis.md). Construct a Compound–Target–Pathway network in Cytoscape.

---

## Common Issues and Fixes

| Issue | Fix |
|-------|-----|
| Fewer than 10 intersection targets | Lower SwissTargetPrediction threshold to 0.05, or add more herbs from the formula |
| Network is disconnected (many isolated nodes) | Raise STRING confidence score to 0.7 to keep only high-confidence edges |
| Hub genes are dominated by metabolic enzymes | Check for structural similarity artifacts — rerun target prediction excluding structural analogues with non-specific binding |
| Candidate targets differ across disease databases | Report the union; provide a source column to show which databases contributed each target |

---

## TCM-Specific Considerations

- **Formula-level processing:** Process each herb separately through target prediction; union all herb target sets before Step 3.
- **Syndrome-based extension:** Add syndrome-specific genes from literature mining as additional disease targets before Step 3.
- **TCMSP compound filters:** Standard cutoffs are OB% ≥ 30% and DL% ≥ 0.18. Report these thresholds explicitly in the Methods section.
- **Required report elements:** Herb–compound table, Venn diagram (Step 3), PPI network figure (nodes colored by degree), hub gene table with all three topological metrics.

---

## Key Outputs to Expect

| File | Description |
|------|-------------|
| `herb_targets.csv` | Compound, Target, Probability from SwissTargetPrediction |
| `candidate_targets.csv` | Intersection of herb and disease targets |
| `PPI_network.tsv` | STRING export: node1, node2, combined_score |
| `PPI_topological_metrics.csv` | Gene, Degree, Betweenness, Closeness for all network nodes |
| `hub_genes.csv` | Top 10 hub genes with topological metrics |
| Venn diagram figure | Herb targets ∩ Disease targets, as PDF or PNG |
