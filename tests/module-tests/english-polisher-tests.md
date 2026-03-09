# english-polisher Module Test Cases

## Test 1: Standard Polishing — Bioinformatics Domain

### Input

**domain:** bioinformatics
**polish_level:** standard
**text:**

> In this study, it seems that the TP53 pathway is activated in response to DNA damage. We looked at a lot of significantly differentially expressed genes using RNA-seq analysis. It was found that 342 genes were upregulated and 198 genes were downregulated in the treated group compared to controls. The results showed that the expression of TP53, along with several downstream effectors, were significantly higher in tumor samples. Using DESeq2, the differentially expressed genes were identified, and then a pathway enrichment analysis was done.

### Expected Behavior

- *TP53* gene symbol formatting issue is noted in the change summary (gene symbols must be italic; cannot demonstrate italics in plain text but the change summary must flag this under Terminology corrections).
- "It seems that the TP53 pathway is activated" → "the data suggest the *TP53* pathway is activated" (hedging replaced, gene name noted).
- "significantly differentially expressed genes" → "differentially expressed genes (p < [threshold], |log₂FC| > [threshold])" with a note to provide explicit thresholds.
- "It was found that" → active voice equivalent ("We found that" or "Our analysis revealed").
- "looked at" → "examined" or "assessed."
- "a lot of" → "numerous" or "a large number of."
- "The expression of TP53, along with several downstream effectors, were significantly higher" → "was significantly higher" (subject-verb agreement: head noun = "expression," singular).
- "a pathway enrichment analysis was done" → "pathway enrichment analysis was performed."

### Pass Criteria

- Change summary contains entries in at least 3 categories (Grammar, Word choice, Terminology corrections).
- Gene name formatting issue (*TP53* italics) appears in Terminology corrections.
- "it seems that" or equivalent hedging phrase replaced and listed in Word choice changes.
- Subject-verb agreement correction ("were" → "was" for "expression") listed in Grammar changes.
- Total change count: at least 5 distinct changes reported.

---

## Test 2: TCM Domain Terminology

### Input

**domain:** tcm
**polish_level:** standard
**text:**

> We used acupuncture point ST36 to treat the cold syndrome in 60 patients. The subjects received treatment three times per week for four weeks. Acupuncture point Zusanli (ST36) has been shown to regulate immune function by modulating the expression of inflammatory cytokines. Our results suggest that the acupuncture point therapy significantly reduced symptom scores for the cold syndrome compared to sham acupuncture.

### Expected Behavior

- "acupuncture point ST36" → "acupoint ST36" (first occurrence corrected; all occurrences normalized).
- "acupuncture point Zusanli (ST36)" → "acupoint Zusanli (ST36)."
- "the cold syndrome" → "cold syndrome" (no article before TCM syndrome names; both occurrences corrected).
- "The subjects" → "The participants" (if RCT context is inferred from "60 patients" with treatment/sham design; otherwise flag this as a consideration and note that "patients" is acceptable for observational studies).
- "the acupuncture point therapy" — note that "acupoint therapy" or simply "acupuncture" is preferable depending on the intervention.

### Pass Criteria

- "acupoint" used in all instances; "acupuncture point" does not appear in the polished text.
- "the cold syndrome" (with article) does not appear in the polished text; both occurrences corrected to "cold syndrome."
- Terminology corrections category present in change summary with at least 2 entries.
- No new errors introduced (e.g., module must not replace "ST36" with a different acupoint code).

---

## Test 3: Pipeline — Receives raw_text from Upstream Context

### Simulated Upstream context_output

```json
{
  "module": "paper-writer",
  "domain": "clinical",
  "target_journal": "The Lancet",
  "language": "en",
  "raw_text": "Cardiovascular disease remain the leading cause of mortality worldwide, accounting for approximately 17.9 million deaths annually. Despite significant advances in pharmacological therapies, a lot of patients do not achieve adequate risk reduction with current treatment protocols. In this study, we aimed to evaluate the efficacy of a novel combination therapy in reducing major adverse cardiovascular events in high-risk patients. It seems that the combination approach may offer superior outcomes compared to monotherapy. We enrolled 450 subjects across 12 clinical centers between 2019 and 2022. The primary endpoint was defined as the composite of myocardial infarction, stroke, and cardiovascular death.",
  "status": "success",
  "parameters": {
    "section": "introduction",
    "manuscript_type": "original_article"
  }
}
```

### Grammar and style errors embedded in raw_text

1. "Cardiovascular disease remain" — subject-verb agreement error ("disease" singular → "remains").
2. "a lot of patients" — colloquialism ("numerous patients" or "a large proportion of patients").
3. "It seems that the combination approach may offer" — double hedging + hedging phrase ("The combination approach may offer" or "these findings suggest the combination approach offers").
4. "The primary endpoint" — should be "The primary outcome" in a manuscript context (not a regulatory submission).
5. "subjects" — should be "participants" for RCT context.

### Expected Behavior

- Module reads `context_output.raw_text` directly and begins polishing without asking the user to paste any text.
- Inherits `domain: clinical`, `target_journal: "The Lancet"`, and `language: en` from upstream without re-asking.
- Applies clinical domain terminology rules: "subjects" → "participants"; "primary endpoint" → "primary outcome."
- Applies grammar rules: "disease remain" → "disease remains."
- Applies word choice rules: "a lot of" → "numerous" or "a substantial proportion of"; "It seems that...may offer" → hedging reduced.
- After polishing, overwrites `context_output.raw_text` with the polished introduction text.
- Writes a `summary` field to `context_output` describing the changes made.

### Pass Criteria

- No message asking the user to "paste your text" or "provide the text" appears anywhere in the output.
- Polished text is present and visibly different from the input (at least 4 of the 5 embedded errors corrected).
- Change summary is present with entries under at least 2 categories (Grammar, Word choice, or Terminology corrections).
- Output `context_output.raw_text` contains the polished text, not the original.
- Output `context_output.module` = "english-polisher."
- Output `context_output.domain` = "clinical" (inherited, not re-collected).
