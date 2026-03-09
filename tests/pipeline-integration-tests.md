# Pipeline Integration Tests — Dr. Cook Skill Suite

These tests verify that the three preset pipelines execute correctly end-to-end: context passes between modules without re-asking the user, and each pipeline produces output that is immediately usable.

**Test environment:** Each test is a simulated run. A "pass" means the pipeline would complete without manual intervention, with all inherited fields present and correct at each step.

---

## Test 1: Grant Pipeline (`/cook grant`)

### Scenario

A TCM researcher triggers `/cook grant`. They provide:
- **topic:** "Effect of acupuncture at LI4 and PC6 on blood pressure regulation via autonomic nervous system modulation"
- **domain:** tcm
- No target journal (grant context, not journal submission)

The pipeline runs: literature-reviewer → research-gap-finder → grant-writer

---

### Step 1 — literature-reviewer

**Receives from user:** topic, domain = tcm

**Must NOT re-ask:** nothing (this is the first module)

**Produces (context_output):**
- `raw_text`: structured literature summary covering RCT evidence, mechanisms, and prior meta-analyses on acupuncture and blood pressure
- `key_findings`: top 3–5 cited evidence points (e.g., effect sizes, conflicting results, methodological limitations)
- `domain`: tcm
- `topic`: carried forward verbatim
- `status`: success

**Pass criteria:**
- `context_output.status` = success
- `key_findings` contains at least 3 entries
- `domain` = tcm is present in context_output

---

### Step 2 — research-gap-finder

**Receives from Step 1:** `raw_text`, `key_findings`, `domain` = tcm, `topic`

**Must NOT re-ask:** topic, domain

**Produces (context_output):**
- `raw_text`: gap analysis narrative identifying understudied areas
- `key_findings`: updated list appending 2–3 gap statements (e.g., "No RCT has isolated LI4 vs. PC6 contribution to ANS modulation")
- `domain`, `topic`: unchanged, carried forward

**Pass criteria:**
- `key_findings` now includes at least 2 gap statements distinct from evidence points
- No prompt is issued to the user asking for topic or domain
- `raw_text` references the literature from Step 1 (not a fresh search)

---

### Step 3 — grant-writer

**Receives from Step 2:** `raw_text`, `key_findings` (with gaps), `domain` = tcm, `topic`

**Must NOT re-ask:** domain, topic

**Uses:** `key_findings` as the factual basis for 立项依据 section

**Produces:**
- Complete NSFC 面上项目 draft with 4 sections: 立项依据, 研究目标与内容, 研究方案, 创新性与可行性
- `status`: success

**Pass criteria:**
- 立项依据 explicitly references at least one gap statement from Step 2's `key_findings`
- All 4 required sections are present
- No section asks the user to "fill in" topic or domain — these are auto-populated

---

### Pipeline Completion Criteria

| Criterion | Expected |
|---|---|
| `domain` = tcm across all 3 steps | No re-ask |
| `topic` passed verbatim | No re-ask |
| 立项依据 references Step 2 gaps | Yes |
| 4-section grant draft produced | Yes |
| User pasted content more than once | No |

---

## Test 2: Submit Pipeline (`/cook submit`)

### Scenario

A clinical researcher triggers `/cook submit`. They provide:
- **manuscript:** full manuscript text (pasted)
- **target_journal:** BMJ Open
- **domain:** clinical
- **manuscript_type:** research_article

The pipeline runs: paper-writer → citation-checker → english-polisher → cover-letter-writer

---

### Step 1 — paper-writer

**Receives from user:** manuscript text, target_journal = "BMJ Open", domain = clinical, manuscript_type = research_article

**Announcement:** Pipeline prints `[Dr. Cook Pipeline: Submit — Step 1 of 4]`

**Must NOT re-ask:** nothing (first module)

**Produces (context_output):**
- `raw_text`: polished manuscript draft
- `target_journal`: "BMJ Open"
- `domain`: clinical
- `language`: en
- `manuscript_type`: research_article
- `status`: success

**Pass criteria:**
- `target_journal` = "BMJ Open" in context_output
- `language` = en inferred (not asked)
- Step announcement printed before output

---

### Step 2 — citation-checker

**Receives from Step 1:** `raw_text`, `target_journal`, `domain` = clinical, `language`

**Announcement:** `[Dr. Cook Pipeline: Submit — Step 2 of 4]`

**Must NOT re-ask:** manuscript text (uses `raw_text`), citation format (infers Vancouver from clinical domain + BMJ Open)

**Produces (context_output):**
- `citation_errors`: list of detected citation issues (may be empty list if none found)
- `raw_text`: corrected manuscript (or unchanged if no errors)
- `target_journal`, `domain`, `language`: carried forward unchanged

**Pass criteria:**
- Module does not prompt user for citation style
- `raw_text` in output is the corrected (or verified) manuscript text, not the citation report
- `citation_errors` field is present (even if empty)

---

### Step 3 — english-polisher

**Receives from Step 2:** `raw_text` (corrected manuscript), `target_journal`, `domain` = clinical, `language`

**Announcement:** `[Dr. Cook Pipeline: Submit — Step 3 of 4]`

**Must NOT re-ask:** manuscript text, domain

**Produces (context_output):**
- `raw_text`: polished manuscript text
- `summary`: brief description of changes made
- `target_journal`, `domain`, `language`, `manuscript_type`: carried forward

**Pass criteria:**
- `raw_text` is the polished manuscript (not a report about the manuscript)
- No prompt issued for text or domain

---

### Step 4 — cover-letter-writer

**Receives from Step 3:** `raw_text`, `target_journal` = "BMJ Open", `domain` = clinical, `language`, `manuscript_type` = research_article

**Announcement:** `[Dr. Cook Pipeline: Submit — Step 4 of 4]`

**Must NOT re-ask:** journal name, domain, manuscript title (derives from `raw_text`)

**May prompt for:** ethics approval number and patient consent statement (clinical domain, research_article — these are unlikely to appear in the manuscript body and are required for BMJ Open cover letters)

**Produces:**
- Complete cover letter addressed to BMJ Open
- Ethics/consent statements included (from user prompt or placeholder if not provided)

**Pass criteria:**
- Cover letter header correctly addresses "BMJ Open" without user re-stating journal
- `domain` = clinical reflected in cover letter tone (patient outcomes framing)
- Title extracted from `raw_text` — user not asked to re-type it

---

### Pipeline Completion Criteria

| Criterion | Expected |
|---|---|
| `target_journal` = "BMJ Open" across all 4 steps | No re-ask |
| `domain` = clinical across all 4 steps | No re-ask |
| Step announcements printed (1 of 4 … 4 of 4) | Yes |
| cover-letter-writer does not re-ask for title or journal | Yes |
| citation-checker infers Vancouver automatically | Yes |
| User pasted manuscript more than once | No |

---

## Test 3: Review Pipeline (`/cook review self`)

### Scenario

A bioinformatics researcher triggers `/cook review self`. They provide:
- **manuscript:** full DEG analysis paper (pasted)
- **domain:** bioinformatics
- **target_journal:** Briefings in Bioinformatics

The pipeline runs: paper-reviewer(self) → english-polisher → citation-checker

---

### Step 1 — paper-reviewer(self)

**Receives from user:** manuscript text, domain = bioinformatics, target_journal = "Briefings in Bioinformatics"

**Mode:** self-review (not peer review)

**Produces (context_output):**
- `raw_text`: **original manuscript text** (not the review report — the review report is separate output)
- `review_report`: the self-review findings (displayed to user, NOT passed as `raw_text`)
- `key_findings`: list of issues found (e.g., missing FDR threshold justification, insufficient volcano plot labels)
- `domain`: bioinformatics
- `target_journal`: "Briefings in Bioinformatics"
- `status`: success

**Pass criteria:**
- `context_output.raw_text` = original manuscript text (this is the critical handoff)
- `review_report` is produced and shown to user as display output
- `key_findings` lists specific manuscript issues, not literature gaps

---

### Step 2 — english-polisher

**Receives from Step 1:** `raw_text` (manuscript text), `domain` = bioinformatics, `target_journal`, `key_findings`

**Must NOT re-ask:** manuscript text, domain

**Must use:** `raw_text` as the document to polish — NOT the `review_report`

**Produces (context_output):**
- `raw_text`: polished manuscript text
- `summary`: changelog of language edits
- `domain`, `target_journal`: carried forward

**Pass criteria:**
- The polished output is the manuscript itself, not a polished version of the review report
- No prompt issued for text input
- `domain` = bioinformatics carried forward without re-asking

---

### Step 3 — citation-checker

**Receives from Step 2:** `raw_text` (polished manuscript), `domain` = bioinformatics, `target_journal` = "Briefings in Bioinformatics"

**Must NOT re-ask:** manuscript text, domain, citation format

**Citation format inference:** Must infer Vancouver from journal name "Briefings in Bioinformatics" — this inference is based on the journal, not on explicit user input

**Produces:**
- Citation error report displayed to user
- `citation_errors`: list of issues
- `raw_text`: corrected manuscript (or unchanged)

**Pass criteria:**
- Citation format = Vancouver inferred from journal name alone (no user prompt)
- Module does not ask "what citation style does your journal use?"
- `domain` = bioinformatics present in context without re-asking

---

### Pipeline Completion Criteria

| Criterion | Expected |
|---|---|
| `raw_text` passed from paper-reviewer is manuscript (not review report) | Yes |
| `domain` = bioinformatics across all 3 steps | No re-ask |
| `target_journal` across all 3 steps | No re-ask |
| Vancouver inferred from journal name (no explicit user input) | Yes |
| User pasted manuscript more than once | No |

---

## Acceptance Criteria Summary

| Pipeline | Key Context Fields | Auto-inferences Required | Re-ask Allowed | Step Announcements |
|---|---|---|---|---|
| `/cook grant` | domain, topic across 3 steps | none | none | not required |
| `/cook submit` | target_journal, domain, language across 4 steps | citation format (Vancouver from BMJ Open + clinical) | ethics info only (clinical domain) | required: "Step N of 4" |
| `/cook review self` | domain, target_journal across 3 steps; raw_text = manuscript not report | citation format (Vancouver from journal name) | none | not required |

**Global pass condition:** All three pipelines complete with zero instances of the user being asked to re-paste manuscript text or re-state topic/domain/journal fields that were provided at pipeline entry.
