# Review Table Formats Reference

Loaded by literature-reviewer during Step 6. Provides table templates for different review types and domains. Select the template matching `review_type`. Apply domain-specific column customizations where indicated. Never combine Templates 2 and 3 in the same output.

---

## Template Selection Guide

| Condition | Template(s) to use |
|---|---|
| Any review type, ≤5 papers | Template 1 only |
| Systematic review, 6–20 papers with extractable outcome data | Template 1 + Template 2 |
| Scoping review, any number of papers | Template 3 only |
| Narrative review, any number of papers | Template 1 only |

---

## Template 1 — Study Characteristics Table (all review types)

Default columns:

| Author (Year) | Study Design | Sample Size | Population | Intervention/Exposure | Comparator | Primary Outcome | Key Finding | Quality Score |

**Column descriptions:**
- **Author (Year):** First author surname and publication year. For ≥4 authors, use "First Author et al."
- **Study Design:** RCT, cohort, cross-sectional, case-control, in vitro experiment, bioinformatics analysis, systematic review, etc.
- **Sample Size:** N for the total study. For multi-arm trials, list per arm (e.g., n=50/n=48).
- **Population:** Human patients, animal model (species/strain), cell line, or dataset identifier.
- **Intervention/Exposure:** The independent variable or treatment applied.
- **Comparator:** The control condition or reference group.
- **Primary Outcome:** The main endpoint measured.
- **Key Finding:** One-sentence summary of the primary result.
- **Quality Score:** Abbreviated tool result (e.g., RoB 2.0: Low/High/Some concerns; ROBINS-I: Moderate/Serious). Write "N/A" for narrative and scoping reviews.

### Domain customizations for Template 1

**`tcm` domain:**
- Replace "Intervention/Exposure" column header with: `TCM Intervention (formula / acupoint / manipulation)`
- Replace "Comparator" column header with: `Control (sham / waiting list / Western medicine)`
- In the Population column, include syndrome differentiation category (辨证分型) where reported.

**`bioinformatics` domain:**
- Replace "Population" column header with: `Dataset (organism / tissue / N samples)`
- Replace "Intervention/Exposure" column header with: `Analysis Method`
- Remove the "Comparator" column entirely.
- Add a new column after "Analysis Method": `Software / Tools`
- In the Key Finding column, include specific numeric outputs (e.g., AUC values, number of differentially expressed genes, p-value thresholds) where available.

**`clinical` domain:**
- Add a `Follow-up Duration` column after "Sample Size".
- In the Primary Outcome column, specify measurement type: primary endpoint, secondary endpoint, safety endpoint.

**`pharmacology` domain:**
- In the Intervention/Exposure column, specify compound name, dose, and administration route (e.g., oral, i.p., i.v.).
- In the Population column, distinguish in vitro (cell line name) from in vivo (animal species/strain) from ex vivo (tissue source).

---

## Template 2 — Outcome Summary Table (systematic reviews only)

Use when ≥6 papers with homogeneous, numerically extractable outcomes are available under a systematic review.

| Outcome | N Studies | Total N | Effect Direction | Effect Size (95% CI) | Heterogeneity (I²) | Certainty (GRADE) |

**Column descriptions:**
- **Outcome:** Name of the outcome measure (e.g., Pittsburgh Sleep Quality Index score, overall survival, tumour volume reduction).
- **N Studies:** Number of studies contributing data for this outcome.
- **Total N:** Combined participant or sample count across all contributing studies.
- **Effect Direction:** Favours intervention / Favours control / No difference / Mixed.
- **Effect Size (95% CI):** Pooled estimate if meta-analysis is appropriate; otherwise range of reported effect sizes. Specify the metric (e.g., SMD, OR, HR, MD).
- **Heterogeneity (I²):** Classify: Low <25%, Moderate 25–75%, High >75%. If meta-analysis was not conducted, write "Not pooled — narrative synthesis".
- **Certainty (GRADE):** High / Moderate / Low / Very Low. Apply GRADE criteria: risk of bias, inconsistency, indirectness, imprecision, publication bias. RCTs start at High certainty; observational studies start at Low. Downgrade one level per serious concern in any of the five domains (risk of bias, inconsistency, indirectness, imprecision, publication bias); downgrade two levels for very serious concerns.

---

## Template 3 — Evidence Map (scoping reviews only)

| Variable 1 | Variable 2 | Variable 3 | N Studies | Key References |

**Variable selection:** Choose three variables that best represent the scope of the review. Common choices:

- Population type (e.g., paediatric / adult / elderly; cancer subtype; species)
- Intervention or exposure type (e.g., TCM formula type; RNA modification; drug class)
- Outcome domain (e.g., efficacy; safety; mechanistic; diagnostic)
- Geographic region or setting
- Publication decade (temporal distribution)

Each row represents a unique combination of the three variables. Zero-study cells must still appear as rows (write "0" in N Studies; leave Key References blank) to make evidence gaps visible.

**Example header (bioinformatics scoping review):**

| RNA Modification Type | Cancer Type | Analysis Method | N Studies | Key References |

**Example header (TCM scoping review):**

| TCM Intervention Category | Target Condition | Outcome Domain | N Studies | Key References |
