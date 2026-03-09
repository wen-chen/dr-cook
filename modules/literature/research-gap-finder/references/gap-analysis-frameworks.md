# Gap Analysis Frameworks

Loaded by research-gap-finder during Step 3. Provides three systematic methods for identifying research gaps from a literature corpus. Apply all three methods to each literature set — different methods surface different gap types.

---

## Method 1: Literature Matrix Gap Scan

**What it finds:** Topical coverage gaps — variable combinations that have not been studied or have insufficient evidence to support conclusions.

**How to apply:**

1. Identify the two or three most important variables in the field. Examples by domain:
   - TCM: herb or compound × disease or molecular pathway
   - Bioinformatics: gene or RNA modification × cancer type × regulatory mechanism
   - Clinical: intervention × patient subgroup (age, sex, comorbidity)
   - Pharmacology: molecule × target × model system (in vitro / animal / human)

2. Map which combinations have published evidence: well-studied (≥3 consistent studies), sparse (1–2 small or inconsistent studies), or unstudied (no published evidence).

3. Flag sparse and unstudied combinations as topical gaps. For sparse combinations, note whether replication is needed.

**Output:** A list of unstudied or understudied combinations with rationale explaining why each is scientifically relevant.

---

## Method 2: Controversy Mapping

**What it finds:** Unresolved scientific debates where published evidence contradicts itself and the source of contradiction is unexplained.

**How to apply:**

1. From `key_findings`, list contradictory finding pairs (e.g., Study A: METTL3 knockdown reduces HCC proliferation by 45%; Study B: METTL3 knockdown shows no significant proliferation effect in primary hepatocytes).

2. For each contradiction, diagnose the likely cause:
   - **Model system:** Different cell lines, animal strains, or patient populations
   - **Assay method:** Different detection methods for the same outcome
   - **Dose/exposure:** Dose-dependent effects producing opposite results at different levels
   - **Biological moderator:** A third variable (co-mutation, pathway context) determining effect direction

3. Formulate a resolution question: "Under what conditions does [X] promote versus inhibit [Y]? Does [proposed moderator] determine the direction of the effect?"

**Output:** Contradiction pair + diagnosed cause + resolution question.

---

## Method 3: Methodological Gap Scan

**What it finds:** Topics that exist in the literature but where evidence quality is insufficient to support strong conclusions.

**How to apply:**

1. For each topic area, check for these limitations:

   | Limitation | Flag when |
   |---|---|
   | Small sample size | < 30/group (RCT); < 5 studies (systematic review) |
   | In vitro only | No animal model validation exists |
   | Animal model only | No human translation study |
   | Retrospective only | No prospective cohort or RCT replication |
   | Correlational only | No causal or mechanistic evidence |

2. For each limitation, formulate the methodological upgrade: name the required study design and the inferential gap it closes. Example: "Existing evidence for compound X in NASH is limited to in vitro hepatocyte studies. An in vivo diet-induced mouse model is needed to establish whether the anti-fibrotic effect translates to a whole-organism context."

**Output:** Limitation type + affected topic + specific upgrade recommendation.

---

## Gap Quality Criteria

Before including a gap in the final output, confirm it meets all four criteria:

1. **Specific:** Names the exact unanswered question — not "more research is needed on X." Must specify which variable combination, contradiction, or methodological step is missing.

2. **Novel:** Not already addressed by ongoing trials or recent publications. Check registries where possible: ClinicalTrials.gov for international trials; ChiCTR (chictr.org.cn) for Chinese trials.

3. **Feasible:** Addressable with standard methods and resources within a 3–5 year grant period.

4. **Impactful:** If answered, would meaningfully advance mechanistic understanding, clinical practice, or therapeutic development.

---

## Common Pitfalls

- **Claiming a gap without verifying the search:** "No studies found" may reflect a search limitation. The topic may be studied under different terminology or in adjacent fields. Consider alternative terms before calling it a gap.

- **Infeasible gaps:** Avoid gaps requiring 50-year follow-up, unavailable technology, or resources far beyond typical grant scope.

- **Overlooking trial registries:** A gap that appears unaddressed in the published literature may already be the subject of a registered ongoing trial.

- **Vague methodological gaps:** "Better methods are needed" does not qualify. Specify which design upgrade would close which inferential limitation.
