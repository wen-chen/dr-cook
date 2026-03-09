# Discipline Terminology Reference

Loaded by english-polisher during Step 4. Provides domain-specific terminology requirements and common errors for the four supported research domains. Apply the section matching the current `domain` parameter. Do not apply rules from other domain sections to avoid introducing incorrect terminology.

---

## TCM Terminology (domain: tcm)

**Preferred term forms.**
"Acupoint" is the preferred biomedical abbreviation; do not use "acupuncture point." "Syndrome differentiation" (not "syndrome identification") is standard for 辨证论治. "Qi" is lowercase, un-hyphenated. "Yin-yang" is hyphenated. "Chinese herbal medicine" (practice), "Chinese medicinal herbs" (specific plants), and "traditional Chinese medicine" (medical system) are not interchangeable.

**Acupoint notation.**
Cite as "acupoint [Name] ([Code])": "acupoint Zusanli (ST36)." Maintain consistent notation across all instances in a paragraph.

**TCM syndrome names.**
No article before TCM syndrome names. Correct: "cold syndrome," "kidney yang deficiency." Incorrect: "the cold syndrome," "the kidney yang deficiency."

**Molecular biology in TCM papers.**
Standard HGNC gene naming rules still apply to any molecular biology content. Do not relax gene formatting rules because the paper's primary domain is TCM.

**Common errors.**
"Acupuncture point ST36" → "acupoint ST36." "The cold syndrome" → "cold syndrome." "Syndrome identification" → "syndrome differentiation." "Qi-stagnation" → "qi stagnation."

---

## Bioinformatics Terminology (domain: bioinformatics)

**Gene and protein naming.**
Human gene symbols: italic, all-uppercase (*TP53*, *BRCA1*). Mouse gene symbols: italic, sentence-case (*Tp53*, *Brca1*). Protein products are not italicized (p53, TP53 protein). Do not write human gene symbols in sentence-case ("Tp53" is the mouse ortholog).

**Differential expression language.**
Replace "significantly differentially expressed" with "differentially expressed (p < [threshold], |log₂FC| > [threshold])." Always provide explicit thresholds. "Upregulated/downregulated" is preferred over "increased/decreased expression."

**Pathway enrichment language.**
"Enriched pathways" not "enriched in pathways." "GSEA revealed enrichment of the X pathway" not "GSEA found X pathway enriched." "ORA identified X pathway as over-represented" not "X pathway was enriched by ORA."

**Required abbreviation definitions.**
Define on first use: DEG (differentially expressed gene), ORA (over-representation analysis), FDR (false discovery rate), GSEA (gene set enrichment analysis). Use the abbreviation consistently thereafter.

**Common errors.**
"TP53" (non-italic) → "*TP53*." "Significantly differentially expressed" → "differentially expressed (p < 0.05, |log₂FC| > 1)." "GSEA found the pathway enriched" → "GSEA revealed enrichment of the pathway." "uM" → "μM."

---

## Clinical Terminology (domain: clinical)

**Participant labeling.**
RCTs: use "participants" not "subjects" or "patients." "Patients" is appropriate for observational studies of individuals under clinical care. Define the distinction explicitly if both groups appear in one manuscript.

**Outcome vs. endpoint language.**
Use "primary outcome / secondary outcome" in manuscripts. Reserve "primary endpoint" for regulatory submissions. "Statistically significant difference" requires effect size and confidence interval, not p-value alone. Correct: "mean difference 2.3 units, 95% CI 1.1–3.5, p = 0.002." Incorrect: "p = 0.002 (significant)."

**Allocation and randomization verbs.**
"We randomized participants" preferred over "participants were randomized." "Allocated to" reflects allocation concealment; "assigned to" may imply open assignment — use the term matching the study design. Randomization generates the sequence; allocation implements it.

**Required reporting elements.**
Flag if absent: ethics committee approval statement, clinical trial registration number, informed consent declaration. Note their absence under Terminology corrections in the change summary.

**Common errors.**
"Subjects enrolled" (RCT) → "participants enrolled." "Primary endpoint" → "primary outcome." "p = 0.03" without effect size → add effect size and 95% CI. "Patients were randomized" → "we randomized participants."

---

## Pharmacology Terminology (domain: pharmacology)

**Drug nomenclature.**
Use the WHO International Nonproprietary Name (INN) as the primary drug name. First mention: INN followed by trade name in parentheses — "metformin (Glucophage)." Subsequent mentions: INN only. For novel compounds without an INN, use the systematic name or compound code (e.g., "SB-203580").

**Dose and concentration units.**
Mass doses: μg/kg, mg/kg — not "mcg/kg." Molar concentrations: μM, nM, pM — not "uM." Always specify route of administration: "administered intraperitoneally at 10 mg/kg."

**In vitro and in vivo.**
Always italicized: *in vitro*, *in vivo*, *ex vivo*. As adjective before noun, no article: "in vitro study" not "an in vitro study."

**IC₅₀/EC₅₀ notation.**
Use subscript numerals: IC₅₀, EC₅₀ — not "IC50" or "EC50." Report with units and standard error or confidence interval where available.

**Common errors.**
"mcg/kg" → "μg/kg." "uM" → "μM." "IC50" → "IC₅₀." "an in vitro study" → "an *in vitro* study" (italics) or "in vitro study" (no article as adjective).
