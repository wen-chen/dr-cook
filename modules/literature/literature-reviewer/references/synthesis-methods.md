# Synthesis Methods Reference

Loaded by literature-reviewer during Step 3. Provides methodology guidelines for each review type. Apply the section matching the `review_type` parameter to guide extraction, synthesis, and quality assessment throughout Steps 4–5 of the workflow.

---

## Systematic Review

**Framework:** PICO — define all four elements explicitly before extraction.
- **P**opulation: patient group, organism, cell line, or dataset.
- **I**ntervention: the exposure, treatment, or variable of interest.
- **C**omparator: the control or reference against which the intervention is measured.
- **O**utcome: primary and secondary endpoints.

If the user has not stated a PICO, derive it from the papers and confirm before proceeding.

**Search documentation:** Record databases searched (e.g., PubMed, Embase, Cochrane Library, CNKI), date range, and search string. If the user has not provided this, flag it in the output — systematic reviews require transparent search methods.

**Screening (two-stage):**
1. Title and abstract screening: include if potentially eligible; exclude only if clearly out of scope.
2. Full-text assessment: apply inclusion/exclusion criteria; record reason for each exclusion.

**Quality assessment tools:**

| Study Design | Tool | Domains |
|---|---|---|
| Randomised controlled trials | Cochrane RoB 2.0 | Randomisation; deviations from interventions; missing data; outcome measurement; selective reporting |
| Observational studies | ROBINS-I | Confounding; selection; classification; deviations; missing data; outcome measurement; selective reporting |
| Diagnostic accuracy | QUADAS-2 | Patient selection; index test; reference standard; flow and timing |

**Synthesis rule:** If ≥3 studies report a homogeneous outcome with extractable numeric data, flag the potential for meta-analysis. Otherwise, conduct narrative synthesis with explicit discussion of heterogeneity.

**PRISMA 2020 flow:** Records identified → Duplicates removed → Screened → Full texts assessed → Included. State counts at each stage. If counts are unavailable, flag this as a limitation.

---

## Narrative Review

**Scope statement:** Define the topic scope explicitly at the outset. Example: "This review covers published studies on X in Y population from Z period."

**Organisation:** Group by theme rather than chronological order. Identify 3–6 themes; each Thematic Summary paragraph should address one theme.

**Search transparency:** Describe sources used and any date or language limits, even for informal searches.

**Quality assessment:** Not required. When citing findings from methodologically weak studies (small N, no control group, retrospective design), flag the limitation inline.

**Synthesis rule:** Describe the landscape accurately. Include contradictory findings and unresolved debates. Do not selectively cite supporting evidence — this constitutes narrative bias.

---

## Scoping Review

**Purpose:** Map the extent and nature of available evidence. Not designed to answer a specific clinical question — identifies what is known, what is studied, and where evidence is absent.

**Eligibility:** No PICO required. Use broad criteria capturing the full range of study designs, populations, and contexts. Justify any exclusions.

**Quality assessment:** Not required. Include all relevant evidence regardless of quality; the goal is coverage mapping, not effect estimation.

**Output:** Distribute studies across key variables using Template 3 from `review-table-formats.md`.

**Reporting:** Follow PRISMA-ScR (Scoping Review extension). Document the PRISMA flow and note that no quality appraisal was conducted.

---

## Common Pitfalls (all review types)

- **Abstracts as full-text equivalents.** Abstracts omit methods detail and subgroup data. When only abstracts are available, set `status: partial` in `context_output`.
- **Opinion pieces as primary evidence.** Cite commentaries and editorials for context only; do not include them in the review table.
- **Ignoring negative results.** Null findings and failed replications are part of the evidence base.
- **Conflating statistical with clinical significance.** A p-value below 0.05 does not confirm a finding is large or meaningful. Report effect sizes alongside p-values.
- **Undocumented zero-result searches.** If a search returns no results, document the strategy so the claim is verifiable.
