# Network Pharmacology Workflow Design Reference

This file covers the *design* of a network pharmacology study — which databases to choose, which decisions to make at each stage, and how to plan experimental validation. It is loaded by method-designer when `design_type = network_pharmacology`. It is distinct from `bioinformatics-assistant/references/network-pharmacology.md`, which covers computational execution of an already-designed pipeline. Use this reference when a researcher is planning a new network pharmacology study and has not yet collected or analyzed data.

## Study Design Decision Tree

### Step 1 — Define the research question

Map the study to one of three canonical question types before selecting any databases:

- **TCM formula → disease:** "Which active compounds in [formula] target [disease] pathways?" Use when the intervention is a multi-herb formula and the disease has an established gene set.
- **Single herb → disease:** "What are the mechanisms of [herb] against [disease]?" Use when focusing on one botanical source; can use TCMSP compound list directly.
- **Compound class → phenotype:** "How do [compound class] modulate [phenotype]?" Use when studying a chemical class (e.g., flavonoids, alkaloids) rather than a named formula or herb.

### Step 2 — Database selection by use case

| Database | Content | Use case | Access |
|---|---|---|---|
| TCMSP | Compounds + ADME properties + targets for Chinese herbs | First choice for TCM compound retrieval | Free web |
| HERB | Compound-target-disease triples, updated 2021 | Supplement TCMSP; covers additional herbs and compounds | Free web |
| SymMap | Syndrome-based TCM gene mapping | Syndrome-specific or pattern-based TCM studies | Free web |
| GeneCards | Disease gene compendium with relevance scoring | Disease target retrieval (primary) | Free (basic); subscription for full scores |
| DisGeNET | Disease-gene associations with curated and inferred scores | Scored disease targets; filter by score ≥ 0.1 for specificity | Free API and web |
| STRING | Protein-protein interaction network with confidence scores | PPI network construction | Free web + R (STRINGdb package) |

For most TCM formula studies: use TCMSP for compounds + GeneCards and DisGeNET for disease targets + STRING for PPI construction.

### Step 3 — ADME filter criteria

Apply the following filters to all compounds retrieved from TCMSP before proceeding to target prediction:
- **Oral bioavailability (OB) ≥ 30%:** Ensures the compound reaches systemic circulation after oral intake. This is the standard TCMSP default.
- **Drug-likeness (DL) ≥ 0.18:** A Tanimoto coefficient-based measure of structural similarity to known drugs. The 0.18 threshold is derived from the TCMSP reference set.

⚠️ **Decision point:** If fewer than 5 compounds pass ADME filters for a single herb, consider including compounds with OB ≥ 20% as a sensitivity analysis, or supplement with HERB to recover additional active constituents. Document the filter choice explicitly in the Methods section.

### Step 4 — Target prediction strategy

After ADME filtering, predict protein targets for each compound:
- Submit compound SMILES strings to **SwissTargetPrediction** (probability ≥ 0.1 filter) or use **TCMSP built-in targets** if available.
- For multi-herb formulas: retrieve targets for each herb separately, then take the union across all herbs before intersection with disease targets.
- For each compound-target pair, record the prediction probability or evidence level to prioritize later.

### Step 5 — Experimental validation planning

Computational network pharmacology requires wet-lab validation for publication-worthy results. Plan at minimum two of the following three validation tiers:

- **Binding validation:** Perform molecular docking with AutoDock Vina for the top 3 hub gene-compound pairs. For higher confidence, follow with surface plasmon resonance (SPR) or microscale thermophoresis (MST) to confirm binding affinity (Kd or KD).
- **Cellular validation:** Treat disease-relevant cell lines with the herb extract or purified compound. Measure target activity via Western blot, ELISA, or reporter assay. Select endpoints matching the enriched KEGG pathways.
- **In vivo validation:** Use an established animal disease model (e.g., STZ-induced diabetic mouse for type 2 diabetes). Administer the herb/formula by oral gavage. Measure pathway-level endpoints (e.g., glucose tolerance, inflammatory markers, histopathology).

⚠️ **Decision point:** If budget is low, prioritize molecular docking + cellular validation. Reserve in vivo validation for revised manuscripts or follow-up studies.

### Step 6 — Reporting requirements

A complete network pharmacology study must include the following outputs, which should be planned before data collection:
- Compound-herb table (compound name, molecular weight, OB, DL, source herb)
- Venn diagram of herb/formula target set ∩ disease target set
- PPI network figure with hub genes labeled (generated in Cytoscape or igraph)
- Hub gene table with topological metrics (degree, betweenness centrality, closeness centrality)
- GO and KEGG enrichment results for hub genes (bubble or dot plot)
- Molecular docking poses for top 3 hub gene-compound pairs (pymol or UCSF Chimera figure)

Plan figure panels and supplementary tables at the design stage to avoid re-collection later.
