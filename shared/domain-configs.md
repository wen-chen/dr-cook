# Dr. Cook Domain Configurations

## Purpose

This file is loaded by sub-skills at parameter collection time. It provides defaults and context for the four supported research domains — `tcm`, `bioinformatics`, `clinical`, and `pharmacology` — so modules can auto-populate sensible defaults without asking the user every time. When a sub-skill receives a `domain` parameter, it reads the relevant row below to determine citation format, terminology standard, typical target journals, and any special considerations that must be checked before producing output.

## Domain Configuration Table

| Domain | Typical Journals | Citation Format | Terminology Standard | Special Considerations |
|---|---|---|---|---|
| `tcm` | Journal of Chinese Integrative Medicine (JCIM); Chinese Medicine (BioMed Central); Evidence-Based Complementary and Alternative Medicine (ECAM) | Vancouver | Bilingual EN/ZH terms required; see `term-mapping.md` for canonical mappings | Syndrome differentiation (辨证论治) framework; Jun-Chen-Zuo-Shi (君臣佐使) prescription structure; classical Chinese medical theory integration |
| `bioinformatics` | Briefings in Bioinformatics; Nucleic Acids Research (NAR); BMC Bioinformatics; PLOS Computational Biology | Vancouver / APA (journal-dependent) | HGNC-approved gene symbols (italicized); UniProt IDs for proteins; GO/KEGG term identifiers | Code availability statement required; data deposition (GEO/SRA/Zenodo) expected; reproducibility section in Methods |
| `clinical` | New England Journal of Medicine (NEJM); The Lancet; JAMA; BMJ | Vancouver | CONSORT (RCT), STROBE (observational), PRISMA (systematic review) reporting standards | Ethics committee approval statement; clinical trial registration number; patient consent declaration |
| `pharmacology` | Journal of Pharmacology and Experimental Therapeutics; Arteriosclerosis Thrombosis and Vascular Biology (ATVB); British Journal of Pharmacology | APA | IUPHAR/BPS Guide to Pharmacology nomenclature; WHO INN drug names | Dose units (mg/kg, μM, nM); administration route; in vitro vs in vivo distinction |

## How Sub-Skills Should Use This File

- When a sub-skill receives `domain` as a parameter, read the matching row above to load citation format, terminology standard, and special considerations for that domain.
- **Citation format defaults:** If `target_journal` is not specified, use the domain default citation format. When a journal is specified, verify whether it overrides the domain default (e.g., some bioinformatics journals prefer APA).
- **Terminology:** The domain's terminology standard guides word choice throughout output. For `tcm`, also load `term-mapping.md` to resolve bilingual EN/ZH term equivalences before writing.
- **Special considerations:** If any item in the Special Considerations column appears to have been overlooked — for example, a `clinical` domain paper missing an ethics statement, or a `bioinformatics` paper with no data deposition plan — flag the gap to the user before finalizing output.
- **Domain not provided:** If `domain` is absent from both the user's request and `context_output.parameters`, ask the user explicitly. Do not guess from context clues alone.

## Domain Detection Hints

Use the table below only as an aid when the user has not explicitly stated a domain. When clues are ambiguous or absent, always ask.

| Clue in user input | Likely domain |
|---|---|
| 中药, 针灸, 方剂, 证候, TCM, herbal medicine | `tcm` |
| RNA-seq, DEG, GSEA, single-cell, pipeline, genome | `bioinformatics` |
| RCT, clinical trial, patients, CONSORT, intervention | `clinical` |
| IC50, EC50, receptor, drug, pharmacokinetics | `pharmacology` |
