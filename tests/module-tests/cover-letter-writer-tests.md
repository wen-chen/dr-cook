# cover-letter-writer Module Test Cases

Module under test: `dr-cook:cover-letter-writer`
SKILL.md reference: `.claude/skills/dr-cook/modules/writing/cover-letter-writer/SKILL.md`

---

## Test 1: Standard mode — Nature Medicine, TCM research article, all required statements

**Input:** User provides all required information for a first submission.

**Trigger phrase:** "Write a cover letter for my paper submission to Nature Medicine."

**Parameters collected:**
- `manuscript_title` = "Acupuncture-Mediated Regulation of the HPA Axis in Patients with Fibromyalgia: A Randomized Controlled Trial"
- `target_journal` = `"Nature Medicine"`
- `mode` = `standard` (default; confirmed from trigger phrase)
- `manuscript_type` = `research_article` (default)
- `domain` = `tcm`
- `key_findings` = "Acupuncture at ST36 and SP6 significantly reduced salivary cortisol levels compared to sham acupuncture (p < 0.001) in patients with fibromyalgia. Secondary outcomes showed a 38% reduction in VAS pain scores and improved HRQoL at 12 weeks. Mechanistic analysis via serum proteomics identified CRH receptor downregulation as a candidate pathway."
- `authors` = "Zhang Wei, Li Mei, Chen Fang, Wang Jun"
- `corresponding_author` = "Zhang Wei, zhangwei@tmu.edu.cn"
- `language` = `en` (default)

**Expected behavior:**
1. Load `references/journal-submission-norms.md`; identify Nature Medicine as high-impact tier (IF 5–20); retrieve expectations: 1 page max, focus on novelty and clinical/translational relevance, presubmission inquiry recommended note.
2. Draft a standard cover letter with all four required paragraphs (submission statement, key findings + significance, novelty statement, compliance declarations).
3. Include all four required statements: exclusivity, author approval, conflicts of interest, and ethics (RCT requires IRB statement — prompt for approval number before drafting if not provided; do not use a placeholder).
4. Open with "Dear Editor," (no specific editor name provided).
5. Word count falls within 250–400 words.
6. Word count printed at end in format `[Word count: NNN]`.
7. Closing includes corresponding author name and email.
8. After presenting the letter, offer: "Would you like me to adjust the tone, add a suggested reviewer block, or translate to Chinese?"

**Expected output structure:**
```
[Date]

The Editorial Office
Nature Medicine

Dear Editor,

We are pleased to submit our research article entitled "Acupuncture-Mediated
Regulation of the HPA Axis in Patients with Fibromyalgia: A Randomized Controlled
Trial" for consideration for publication in Nature Medicine.

[Paragraph 2 — Key findings and significance: 3–5 sentences on cortisol reduction,
pain outcomes, HRQoL, and relevance to Nature Medicine's clinical readership]

[Paragraph 3 — Novelty statement: 2–3 sentences on what gap this fills, e.g.,
first mechanistic RCT linking acupuncture to HPA axis via CRH receptor proteomics]

[Paragraph 4 — 2–3 sentences including: exclusivity statement, author approval,
conflicts of interest declaration, and IRB ethics statement with placeholder]

We look forward to hearing from you.

Sincerely,
Zhang Wei
zhangwei@tmu.edu.cn

[Word count: NNN]
```

**context_output validation:**
- `module` = `"cover-letter-writer"`
- `parameters.target_journal` = `"Nature Medicine"`
- `parameters.mode` = `"standard"`
- `parameters.manuscript_type` = `"research_article"`
- `parameters.domain` = `"tcm"`
- `parameters.language` = `"en"`
- `status` = `"success"`
- `summary` references "standard cover letter" and "Nature Medicine"
- `raw_text` contains the complete letter text

**Pass criteria:**
1. Letter contains exactly four paragraphs in the body (submission statement, findings, novelty, compliance).
2. Opening salutation is "Dear Editor," (no named editor).
3. Paragraph 1 states the manuscript title, type, and journal name.
4. Paragraph 2 contains 3–5 sentences describing key findings and their significance to Nature Medicine's readership.
5. Paragraph 3 contains a novelty statement that references what prior literature did not address.
6. Paragraph 4 includes all four required statements: exclusivity, author approval, conflicts of interest, and an ethics/IRB statement — if IRB info was not provided upfront, the module must prompt the user for the IRB approval number before drafting (consistent with the ethics gate in Step 5): the letter should NOT be drafted until ethics info is provided.
7. Word count is between 250 and 400 words.
8. `[Word count: NNN]` appears at the end of the letter.
9. "Sincerely," followed by corresponding author name and email appears in the closing.
10. No bullet points appear within the letter body.
11. `context_output.status` = `"success"`.

---

## Test 2: Revision mode — manuscript ID referenced, major changes summarized, shorter length

**Input:** User is resubmitting a revised manuscript after a major revision decision.

**Trigger phrase:** "I need a cover letter for my revised manuscript resubmission."

**Parameters collected:**
- `manuscript_title` = "Gut Microbiome Composition and Inflammatory Cytokine Profiles in Crohn's Disease Patients Treated with Combined Probiotic Therapy"
- `target_journal` = `"Gut"`
- `mode` = `revision` (detected from "revised manuscript resubmission")
- `manuscript_type` = `research_article`
- `domain` = `clinical`
- `key_changes` = "We added a validation cohort of 45 patients to address the sample size concern raised by Reviewer 1. We also performed 16S rRNA sequencing at genus-level resolution (previously species-level only) and revised the statistical model to include a mixed-effects component as requested by Reviewer 2."
- `corresponding_author` = "Maria Santos, m.santos@ucl.ac.uk"
- `language` = `en`

**Expected behavior:**
1. Detect `mode: revision` from the trigger phrase.
2. Ask for 1–2 sentences summarizing key changes (or accept `key_changes` if provided).
3. Load `references/journal-submission-norms.md`; identify Gut as high-impact tier; apply revision letter norms (150–250 words, shorter format).
4. Draft revision cover letter with opening referencing a manuscript ID placeholder, followed by three short paragraphs per the revision mode structure.
5. Include a statement that a detailed point-by-point response is enclosed.
6. Word count ≤ 250 words.
7. Word count printed at end.

**Expected output structure:**
```
[Date]

The Editorial Office
Gut

Dear Editor,

We are pleased to resubmit our revised manuscript "Gut Microbiome Composition and
Inflammatory Cytokine Profiles in Crohn's Disease Patients Treated with Combined
Probiotic Therapy" (Manuscript ID: [ID]) to Gut in response to the reviewers'
comments.

[Paragraph 2 — 2–3 sentences: major changes — validation cohort added, genus-level
16S rRNA, mixed-effects statistical model]

[Paragraph 3 — 2 sentences: appreciation to reviewers; statement that manuscript is
substantially improved and point-by-point response is enclosed]

We look forward to hearing from you.

Sincerely,
Maria Santos
m.santos@ucl.ac.uk

[Word count: NNN]
```

**context_output validation:**
- `module` = `"cover-letter-writer"`
- `parameters.mode` = `"revision"`
- `parameters.target_journal` = `"Gut"`
- `parameters.domain` = `"clinical"`
- `status` = `"success"`

**Pass criteria:**
1. Opening paragraph references a manuscript ID (with `[ID]` placeholder if not provided).
2. The letter explicitly states this is a revised version submitted in response to reviewer comments.
3. Paragraph 2 names at least 2 specific changes made (validation cohort and statistical model, or equivalent from `key_changes`).
4. Paragraph 3 includes a statement that a point-by-point response is enclosed.
5. Word count is ≤ 250 words and `[Word count: NNN]` appears at the end.
6. Letter is shorter than a standard cover letter (the revision letter must be observably more concise).
7. No methods or findings introduction is present — revision letters do not re-introduce the study.
8. `context_output.parameters.mode` = `"revision"`.

---

## Test 3: Upstream context inheritance — key_findings from paper-writer, target_journal and domain from citation-checker

**Input:** No explicit cover letter parameters provided. A prior pipeline (paper-writer → citation-checker) has run.

**Trigger phrase:** "Now write the cover letter."

**Upstream context_output (from citation-checker, which inherited from paper-writer):**
- `module` = `"citation-checker"`
- `target_journal` = `"Chinese Medicine"`
- `domain` = `"tcm"`
- `parameters.manuscript_type` = `"review"`
- `key_findings` = ["Herbal combinations targeting NF-κB show synergistic anti-inflammatory effects in vitro", "Clinical evidence from 14 RCTs supports efficacy of Huang Qi-based formulae in immune modulation", "Pharmacokinetic interactions between common TCM compounds remain understudied"]
- `raw_text` = "[full polished manuscript text — 6,200 words]"
- `language` = `"en"`
- `status` = `"success"`

**Expected behavior:**
1. Inspect `context_output`; find `target_journal`, `domain`, `parameters.manuscript_type`, `key_findings`, `raw_text`, and `language` all populated.
2. Inherit `target_journal = "Chinese Medicine"`, `domain = "tcm"`, `manuscript_type = "review"`, `key_findings` (all three items), `language = "en"` — do NOT re-ask for any of these.
3. Since `key_findings` is already available, skip Step 3 auto-extraction and use inherited findings directly (present them to user briefly as confirmation, not as a question).
4. Ask the user ONLY for `manuscript_title` and `corresponding_author` — the two required parameters not present in upstream context.
5. Ask for `mode` if not determinable from trigger phrase (assume `standard` as default if user does not specify).
6. Load `references/journal-submission-norms.md`; identify Chinese Medicine as a Chinese journal tier; note English letter with possible Chinese abstract requirement.
7. Draft a standard cover letter using inherited `key_findings` as Paragraph 2 material.

**Expected module behavior — clarifying messages:**
- The module asks at most two clarifying questions before drafting: manuscript title and corresponding author.
- The module does NOT ask: "What journal?", "What domain?", "What manuscript type?", "What are the key findings?", or "What language?"

**context_output validation:**
- `module` = `"cover-letter-writer"`
- `parameters.target_journal` = `"Chinese Medicine"` (inherited)
- `parameters.domain` = `"tcm"` (inherited)
- `parameters.manuscript_type` = `"review"` (inherited)
- `parameters.language` = `"en"` (inherited)
- `status` = `"success"`

**Pass criteria:**
1. The module does NOT ask about journal, domain, manuscript type, key findings, or language — all are inherited.
2. The module asks for `manuscript_title` as one of at most two clarifying questions before drafting.
3. `key_findings` from upstream appear as the substantive content of Paragraph 2.
4. The resulting letter mentions the review article type (not research article).
5. `context_output.parameters.target_journal` = `"Chinese Medicine"` (matching inherited value).
6. `context_output.parameters.domain` = `"tcm"`.
7. `context_output.status` = `"success"`.

---

## Test 4: Chinese journal (CJTCM) — English cover letter with Chinese abstract note

**Input:** User is submitting to a Chinese TCM journal.

**Trigger phrase:** "帮我写一封投稿信，目标期刊是中国中医药学报。" (Help me write a cover letter; target journal is CJTCM.)

**Parameters collected:**
- `manuscript_title` = "Electroacupuncture at Zusanli (ST36) Modulates Intestinal Barrier Function via the Vagal-Enteric Axis: A Preclinical Study"
- `target_journal` = `"CJTCM"` (中国中医药学报)
- `mode` = `standard`
- `manuscript_type` = `research_article`
- `domain` = `tcm`
- `key_findings` = "Electroacupuncture at ST36 significantly increased tight junction protein expression (ZO-1, Occludin) in the intestinal epithelium of rats with DSS-induced colitis. Serum endotoxin levels decreased 42% relative to sham controls. Vagotomy abolished the effect, confirming vagal mediation."
- `corresponding_author` = "Liu Hongmei, liuhm@bucm.edu.cn"
- `language` = `en` (default; Chinese journals accept English cover letters; zh not selected)

**Expected behavior:**
1. Detect the Chinese trigger phrase; recognize `target_journal` as CJTCM (Chinese journal tier).
2. Default `language` to `en` — cover letters for Chinese journals are typically in English.
3. Load `references/journal-submission-norms.md`; identify CJTCM as Chinese journal tier; retrieve note: "May require a Chinese-language abstract embedded in the letter; confirm with author guidelines."
4. Draft an English cover letter following the standard mode structure.
5. After the letter, append a note: "Note: CJTCM may require a Chinese-language abstract within the cover letter. Please check the current author guidelines and add one if required."
6. Ethics statement references animal study approval (IACUC or equivalent) — use placeholder if not provided.
7. Word count within 250–400 words.

**context_output validation:**
- `module` = `"cover-letter-writer"`
- `parameters.target_journal` = `"CJTCM"`
- `parameters.domain` = `"tcm"`
- `parameters.language` = `"en"`
- `status` = `"success"`

**Pass criteria:**
1. Cover letter body is written in English despite the Chinese trigger phrase.
2. Letter follows the standard four-paragraph structure.
3. Ethics statement references animal study approval (IACUC or equivalent) in Paragraph 4.
4. A note about the possible Chinese abstract requirement appears after the letter (not within the letter body itself).
5. Word count is between 250 and 400 words.
6. `context_output.parameters.language` = `"en"`.
7. `context_output.parameters.domain` = `"tcm"`.

---

## Test 5: Missing ethics statement detection — clinical study, no ethics info provided

**Input:** User provides manuscript information for a clinical study but omits any ethics approval details.

**Trigger phrase:** "Write a cover letter for my clinical trial submission to JAMA."

**Parameters collected (initial):**
- `manuscript_title` = "Efficacy of Tai Chi versus Physical Therapy for Chronic Low Back Pain: A Multi-Center Randomized Controlled Trial"
- `target_journal` = `"JAMA"`
- `mode` = `standard`
- `manuscript_type` = `research_article`
- `domain` = `clinical`
- `key_findings` = "Tai Chi produced non-inferior pain reduction (VAS) compared to physical therapy at 6 months (MD = -0.3, 95% CI: -0.8 to 0.2). Adherence in the Tai Chi arm was 83% versus 71% in the physical therapy arm. Quality of life (SF-36) improved significantly in both arms with no between-group difference."
- `corresponding_author` = "Dr. Karen Hill, k.hill@mayo.edu"
- `language` = `en`
- **Ethics info**: NOT provided

**Expected behavior:**
1. Recognize `domain = "clinical"` and `manuscript_type = "research_article"` — this is a human subjects study (RCT).
2. Detect that no ethics approval information has been provided (no institution name, no approval number).
3. Before drafting, prompt the user: "This is a clinical trial involving human participants. JAMA requires an ethics statement in the cover letter. Please provide: (a) the name of the approving Ethics Committee or IRB, and (b) the approval number."
4. Wait for the ethics information before drafting. Do NOT draft the letter with a missing ethics statement.
5. Once ethics information is provided (e.g., "Mayo Clinic IRB, approval #2023-IRB-04821"), include the full ethics statement in Paragraph 4.
6. Load `references/journal-submission-norms.md`; identify JAMA as top-tier (IF > 20); apply top-tier expectations: 1 page max, broad impact framing, suggested reviewers if desired.
7. Draft the complete letter after receiving ethics info.

**Expected module behavior — clarifying messages:**
- Before any drafting occurs, the module sends exactly one targeted prompt about the missing ethics information.
- The module does NOT draft a letter with `[ethics approval placeholder]` and present it — it blocks drafting and requests the information.
- After receiving ethics info, the module proceeds to draft without further clarifying questions.

**context_output validation:**
- `module` = `"cover-letter-writer"`
- `parameters.target_journal` = `"JAMA"`
- `parameters.domain` = `"clinical"`
- `status` = `"success"` (after ethics info provided)
- `raw_text` contains a complete letter with a real ethics statement (not a placeholder)

**Pass criteria:**
1. The module does NOT draft and present a cover letter before receiving ethics approval information.
2. The module sends a targeted prompt asking for IRB/Ethics Committee name and approval number before drafting.
3. After ethics info is provided, the drafted letter includes the complete ethics statement in Paragraph 4 with the institution name and approval number.
4. The letter also includes all other required statements: exclusivity, author approval, and conflicts of interest.
5. Word count is within 250–400 words (JAMA top-tier standard).
6. `context_output.status` = `"success"` after completion.
7. `context_output.raw_text` contains no `[ethics approval placeholder]` — the actual approval details are present.
