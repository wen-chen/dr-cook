# CRISPR Design Reference

This file provides design rules, delivery method selection, validation workflows, and troubleshooting guidance for CRISPR/Cas9 gene editing experiments. It is loaded by method-designer when `design_type = crispr`. Use this reference to produce a complete, model-specific CRISPR design plan covering sgRNA selection through founder validation.

## sgRNA Design Rules

- **Target sequence:** 20 nt protospacer + NGG PAM for SpCas9; 21 nt + NNGRRT PAM for SaCas9 — smaller cargo, good for AAV delivery.
- **Avoid:** Stretches of ≥4 consecutive T's (terminates Pol III transcription of the guide RNA); GC content >80% in the protospacer (reduces guide activity and increases non-specific binding).
- **On-target scoring tools:** Doench 2016 Rule Set 2 via Benchling or CRISPOR; Azimuth 2.0 for alternative scoring. Select guides with on-target score ≥ 0.5 (Doench scale).
- **Off-target check:** Run all candidate guides through CRISPOR or Cas-OFFinder. Require ≥ 2 mismatches in the top 10 predicted off-target sites; reject guides with a perfect or single-mismatch off-target in a coding region.
- **Number of guides per target:** Design 3–5 sgRNAs per target gene; validate top 2 in cells before proceeding to animal experiments.
- **Exon targeting:** Target exon 2 or early constitutive exons to ensure frameshift disrupts all isoforms. Avoid targeting within 30 nt of the ATG start codon (may interfere with scoring algorithms).

## Delivery Methods by Model

| Model | Preferred Delivery | Alternative | Notes |
|---|---|---|---|
| Cell line (in vitro) | Lipofection (RNP complex) | Lentiviral (sgRNA + Cas9) | RNP format reduces off-target edits and avoids permanent Cas9 integration; avoid plasmid if off-targets are a concern |
| Mouse (in vivo) | AAV (tissue-specific) or electroporation of zygotes (RNP) | Hydrodynamic tail-vein injection | AAV9 for CNS and systemic; AAV8 for liver; zygote electroporation for germline knockout founders |
| Rat | Microinjection into zygotes (RNP or plasmid) | Lentiviral transduction | Editing efficiency is lower than mouse; increase RNP concentration; validate in F1 offspring |
| iPSC | Electroporation (RNP) via nucleofection | Lentiviral | Nucleofection (Lonza 4D) is preferred for iPSC viability; select clones by single-cell sorting |

## Validation Workflow

1. **Bulk indel screening (all edited cells or founders):** Surveyor assay or T7E1 endonuclease assay on PCR amplicons spanning the cut site. Provides rapid estimate of overall editing efficiency (% indel).
2. **Individual clone confirmation:** Sanger sequencing of PCR amplicons from single-cell-derived clones. Confirm biallelic frameshift (two distinct indel sequences on both alleles) before expanding clones.
3. **Protein-level confirmation:** Western blot to verify knockout of target protein. Required even after confirmed frameshift — some in-frame indels preserve an open reading frame.
4. **Knockin-specific steps (if inserting a sequence):** Confirm correct insert by PCR with insert-spanning primers and Sanger sequencing. Check for random integration by Southern blot or long-range PCR at predicted off-target loci.
5. **Animal founder validation:** Validate F1 offspring rather than mosaic founders. Sequence both alleles from tail-tip DNA of F1 pups; select homozygous or compound heterozygous animals carrying verified frameshift alleles.

## Required Controls

| Control type | Purpose | Notes |
|---|---|---|
| Non-targeting scramble sgRNA | Negative control; distinguishes Cas9 delivery effects from on-target editing effects | Must go through identical transfection or delivery protocol |
| Positive control sgRNA | Confirms Cas9/delivery system is functional; use a validated guide for a housekeeping gene (e.g., AAVS1 safe harbor, Rosa26 for mouse) | Run in parallel with experimental guides |
| Parental or wildtype cells/animals | Baseline for phenotypic assays and Western blot | Do not substitute heterozygous animals as baseline |

## Common Failure Modes

| Problem | Likely cause | Fix |
|---|---|---|
| Low editing efficiency (<10%) | Poor transfection or RNP delivery | Optimize lipofection reagent ratio; switch to electroporation (RNP); confirm Cas9 protein activity with a known-positive guide |
| Off-target cuts detected | Suboptimal sgRNA with insufficient mismatch tolerance | Screen 2–3 additional sgRNAs; switch to high-fidelity Cas9 variant (eSpCas9-1.1 or HiFi Cas9) |
| No protein reduction despite confirmed DNA indel | In-frame indel produces a functional or near-functional protein | Sort clones; select those with frameshift indels creating an early premature stop codon confirmed by translation prediction |
| Mosaic founder mice (mixed editing patterns) | Variable editing across cells in zygote | Increase RNP concentration; validate in F1 offspring rather than founders; consider two-step injection |
| Low efficiency in iPSCs | Nucleofection conditions suboptimal | Use Lonza 4D-Nucleofector with iPSC-certified program (e.g., CA-137); optimize cell density and recovery time |
