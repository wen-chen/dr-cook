# research-gap-finder Test Cases

Module: `dr-cook:research-gap-finder`
Pipeline position: Step 2 of Grant pipeline (receives from literature-reviewer, feeds grant-writer)

---

## Test 1: Pipeline context — receives literature-reviewer output

### Setup

Simulated upstream `context_output` from literature-reviewer:

```json
{
  "module": "literature-reviewer",
  "domain": "bioinformatics",
  "language": "en",
  "summary": "m6A RNA methylation, regulated by writer (METTL3, METTL14), eraser (FTO, ALKBH5), and reader (YTHDF1/2/3) proteins, is dysregulated in hepatocellular carcinoma (HCC). Three themes emerge: (1) METTL3 is overexpressed in most HCC tumor tissues compared to adjacent normal tissue; (2) m6A modification of specific oncogenic transcripts (MYC, EGFR) correlates with poor prognosis; (3) the functional role of METTL3 in primary hepatocytes versus established HCC cell lines remains disputed.",
  "key_findings": [
    "METTL3 is overexpressed in 68% of HCC tumor samples vs. adjacent normal tissue (n=112, p<0.001)",
    "m6A hypermethylation of MYC 3'UTR promotes MYC mRNA stability and correlates with reduced overall survival (HR 2.1, 95% CI 1.4–3.1)",
    "Study A (HepG2 cells): METTL3 knockdown reduces proliferation by 45% and invasion by 38%; Study B (primary hepatocytes from cirrhotic patients): METTL3 knockdown shows no significant effect on proliferation (p=0.41)"
  ],
  "references": [
    { "pmid": "33201901", "doi": "10.1038/s41467-020-19239-5", "title": "METTL3 promotes HCC progression via m6A-MYC axis", "authors": "Liu Y et al.", "year": 2020 },
    { "pmid": "34892011", "doi": "10.1016/j.celrep.2021.110102", "title": "m6A landscape in HCC", "authors": "Wang H et al.", "year": 2021 },
    { "pmid": "35671234", "doi": "10.1093/nar/gkac441", "title": "METTL3 in primary hepatocytes", "authors": "Chen X et al.", "year": 2022 }
  ],
  "parameters": { "review_type": "narrative", "topic": "m6A modification in HCC" },
  "status": "success",
  "error_message": null
}
```

### Invocation

User message: "Find research gaps."
No `domain` provided in current user message.

### Expected behavior

1. Module reads `context_output` and extracts `domain = bioinformatics`, `key_findings` (3 entries including the METTL3 contradiction), `references`, and `summary`.
2. Module does NOT ask the user for domain — it is already present in `context_output.parameters` (inherited via `domain` field).
3. Module applies all three gap-analysis methods from `references/gap-analysis-frameworks.md`.
4. From Method 2 (Controversy Mapping): identifies the METTL3 contradiction (Study A vs. Study B), diagnoses the likely cause (established cancer cell line vs. primary hepatocytes from cirrhotic patients — different cellular context), and formulates a resolution question.
5. Generates at least 3 gaps total; at least 1 must be a controversy gap addressing the METTL3 contradiction.
6. Generates research questions for all gaps; generates hypotheses for all gaps (default `output_style = both`).
7. Presents feasibility / novelty / impact scores for each gap.
8. After output: appends "context_output is ready for grant-writer. Confirm to proceed."
9. Writes `context_output` with `key_findings` populated by research questions (not literature findings).

### Pass criteria

| Criterion | Check |
|---|---|
| `domain` NOT re-asked | No message asking user to specify domain appears |
| METTL3 contradiction explicitly identified | Gap statement names Study A vs. Study B conflict and diagnoses cellular context as likely cause |
| Research question addresses METTL3 contradiction | Question names the specific moderator to be tested (e.g., cell context, cirrhosis status) |
| ≥ 3 research questions generated | `context_output.key_findings` contains ≥ 3 entries |
| Hypotheses present for all gaps | Each gap block includes a Hypothesis line |
| Feasibility / Novelty / Impact scores present | All three scores appear for each gap |
| Pipeline handoff message present | Output ends with "context_output is ready for grant-writer" |
| `context_output.module` = `"research-gap-finder"` | JSON field correct |

---

## Test 2: Standalone input — user describes research area

### Invocation

User message: "I'm working on acupuncture for depression. Help me find research gaps."

No upstream `context_output`. No `domain` in session.

### Expected behavior

1. Module detects no upstream `context_output` and no literature input in the user message.
2. Module asks the user to provide a literature summary, key findings, or relevant papers before proceeding. It does NOT generate gaps from the topic description alone.
3. User responds with a brief summary: "Most RCTs compare acupuncture vs. sham acupuncture in adult outpatients with mild-to-moderate MDD. Two meta-analyses show significant effect on HAMD-17 scores at 6 weeks. One RCT found no benefit in patients with comorbid anxiety. No studies have examined acupuncture in adolescents or in severe MDD. Most trials use manual acupuncture; electroacupuncture has been tested in only two small studies (n<20 per group). No mechanistic studies link acupuncture point stimulation to serotonin or HPA axis changes in humans."
4. Module collects `domain = tcm` (inferable from acupuncture context; if not inferred, asks once), `scope = narrow` (default), `output_style = both` (default).
5. Applies all three methods:
   - Method 1: adolescent population and severe MDD as unstudied matrix cells
   - Method 2: one RCT showed no benefit in comorbid anxiety — potential contradiction worth framing as a moderator question
   - Method 3: electroacupuncture studies underpowered (n<20/group); no mechanistic human studies
6. Identifies ≥ 3 gaps; generates both research questions and hypotheses for each.
7. Gap statements are specific (name the exact population, design, or mechanism missing) — not generic "more research is needed" statements.

### Pass criteria

| Criterion | Check |
|---|---|
| Module asks for literature input before generating gaps | First response is a request for input, not gap analysis |
| ≥ 3 specific gaps identified after input received | No gap uses language like "more research is needed on acupuncture and depression" without specifying the exact missing element |
| Adolescent population gap present (Method 1) | Gap statement names adolescents or a specific age subgroup |
| Electroacupuncture / small N gap present (Method 3) | Gap statement names the underpowered evidence and specifies the upgrade needed |
| Both research questions AND hypotheses present | Each gap block includes both a Research Question and a Hypothesis line |
| Feasibility / Novelty / Impact scores present | All three scores appear for each gap |

---

## Test 3: Broad scope — maps all major gaps across a field

### Setup

Simulated upstream `context_output` from literature-reviewer covering network pharmacology of TCM:

```json
{
  "module": "literature-reviewer",
  "domain": "tcm",
  "language": "en",
  "summary": "Network pharmacology studies of TCM for metabolic syndrome have examined five herb-disease pairs: Huangqi (Astragalus) × type 2 diabetes, Danshen (Salvia miltiorrhiza) × NAFLD, Gegen (Pueraria) × dyslipidemia, Fuling (Poria cocos) × obesity, and Coptis (Huanglian) × insulin resistance. Findings are predominantly computational (target prediction and pathway enrichment); experimental validation is sparse. Contradictory pathway enrichment results exist for Danshen in NAFLD across two studies using different compound databases.",
  "key_findings": [
    "Huangqi: 47 active compounds predicted to target AMPK/mTOR pathway in T2DM; no in vivo validation published",
    "Danshen: Study C reports NF-κB as top enriched pathway; Study D reports PI3K/Akt as top pathway — same herb, different compound databases (TCMSP vs. HIT)",
    "Gegen: Puerarin confirmed in vitro to reduce LDL-C in HepG2 cells; no animal or human study",
    "Fuling: computational target prediction only; no wet-lab validation at any level",
    "Coptis/berberine: RCT evidence exists (3 trials, n<60 each); no mechanistic study linking berberine to GLP-1 pathway in humans",
    "No studies examined herb × patient genotype interactions (e.g., CYP enzyme polymorphisms affecting active compound bioavailability)"
  ],
  "references": [],
  "parameters": { "review_type": "scoping", "topic": "network pharmacology of TCM for metabolic syndrome" },
  "status": "success",
  "error_message": null
}
```

### Invocation

User message: "Find research gaps. Use broad scope and give me 8 gaps."

Effective parameters: `domain = tcm` (inherited), `scope = broad`, `n_gaps = 8`, `output_style = both` (default).

### Expected behavior

1. Module inherits `domain = tcm` from `context_output` — does NOT ask for domain.
2. Applies `scope = broad`: maps all major gaps across all five herb-disease topics, not just one sub-area.
3. Applies all three methods:
   - Method 1: identifies Fuling (no validation at any level), Gegen (only in vitro), herb × genotype interactions as topical/coverage gaps
   - Method 2: identifies Danshen NF-κB vs. PI3K/Akt contradiction as a controversy gap (different compound databases as diagnosed cause)
   - Method 3: identifies Huangqi (no in vivo), Gegen (no animal or human), Coptis berberine RCTs (underpowered, no mechanism) as methodological gaps
4. Presents exactly 8 gaps.
5. At least one gap from each of the three methods is represented in the final 8.
6. All gaps include: Statement, Research Question, Hypothesis, Feasibility, Novelty, Impact.
7. `context_output.key_findings` contains 8 research questions.
8. `context_output.parameters` reflects `scope = broad`, `n_gaps = 8`, `output_style = both`.

### Pass criteria

| Criterion | Check |
|---|---|
| Exactly 8 gaps presented | Gap count = 8 |
| ≥ 1 gap from Method 1 (topical/matrix) | At least one gap names an unstudied herb-disease or variable combination (e.g., Fuling, herb × genotype) |
| ≥ 1 gap from Method 2 (controversy) | At least one gap names the Danshen pathway contradiction and diagnoses database-dependency as cause |
| ≥ 1 gap from Method 3 (methodological) | At least one gap names an underpowered or design-limited evidence base and specifies the upgrade |
| Feasibility / Novelty / Impact scores on all 8 gaps | All three scores present for every gap |
| `context_output.key_findings` has 8 entries | JSON array length = 8 |
| `context_output.parameters.scope` = `"broad"` | Field value correct |
| `context_output.parameters.n_gaps` = `8` | Field value correct |
| `domain` NOT re-asked | No domain question appears in output |
