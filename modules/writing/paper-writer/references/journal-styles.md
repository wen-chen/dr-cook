# Journal Styles Reference

This file is loaded by the paper-writer module during Step 4 of its workflow, when `target_journal` has been specified. It provides style constraints by journal group — word limits, abstract type, figure caps, reference limits, and key style requirements. Match the target journal to the appropriate group and apply all constraints listed in that row.

## Style Constraints by Journal Group

| Journal Group | Example Journals | Word Limit (body) | Abstract Type | Max Figures (main) | Reference Limit | Key Style Notes |
|---|---|---|---|---|---|---|
| Nature/Cell family | Nature, Cell, Nature Medicine, Nature Methods | 3,000–5,000 | Unstructured ≤150 w | 6 (+ extended data) | 50–75 | Tight, assertion-forward prose; avoid hedging language; bold claims require strong data to support them |
| Clinical flagships | NEJM, Lancet, JAMA, BMJ | 3,000–4,000 | Structured ≤250 w | 5 | 40–70 | CONSORT/STROBE compliance required; use "participants" not "subjects"; SI units throughout |
| Bioinformatics journals | Briefings in Bioinformatics, NAR, Genome Biology | 5,000–8,000 | Structured ≤250 w | 8–10 | 60–100 | Code and data availability statement required; GitHub/Zenodo links in Methods |
| TCM journals | JCIM, Chinese Medicine, ECAM | 4,000–6,000 | Structured ≤300 w | 6–8 | 40–60 | Bilingual abstract optional; TCM terminology per WHO/ICTM standard; CONSORT extension for herbal interventions |
| Open-access broad | PLOS ONE, BMC series, Frontiers | 4,000–8,000 | Structured ≤300 w | Unlimited | Unlimited | Sound science criterion (not novelty); data availability statement mandatory; article processing charge applies |

## Style Matching Rule

If `target_journal` matches one of the example journals above, apply that group's constraints directly.

If the journal is not listed, infer the group using these signals:

- **Publisher:** Nature Publishing Group → Nature/Cell family; BioMed Central → Open-access broad; Elsevier/Wiley flagship titles → Clinical flagships.
- **Impact factor tier:** IF > 20 → flagship group; IF 5–20 → domain-specific group (bioinformatics or TCM as appropriate); IF < 5 → open-access broad.
- **Scope:** If the journal's scope explicitly covers traditional medicine or herbal interventions → TCM group. If the scope centers on computational biology, genomics, or software → bioinformatics group.

**When in doubt:** Apply the mid-tier domain-specific group's constraints (5,000–8,000 words, structured abstract ≤250 w, up to 8 figures, up to 80 references).
