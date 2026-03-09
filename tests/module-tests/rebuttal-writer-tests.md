# rebuttal-writer Module Test Cases

Module under test: `dr-cook:rebuttal-writer`
SKILL.md reference: `.claude/skills/dr-cook/modules/writing/rebuttal-writer/SKILL.md`

---

## Test 1: Full rebuttal — major revision, 2 reviewers, 8 comments

**Input:** User pastes reviewer comments from two reviewers. Reviewer 1 has 5 comments: (1) sample size justification missing, (2) clarify inclusion/exclusion criteria, (3) statistical method — why not mixed-effects model?, (4) Figure 3 axis labels unclear, (5) conclusion overstated. Reviewer 2 has 3 comments: (1) cite Smith et al. 2021 on pathway analysis, (2) Methods paragraph on normalization is ambiguous, (3) the Discussion is too long and repetitive.

**Trigger phrase:** "Help me write a rebuttal to these reviewer comments."

**Parameters collected:**
- `reviewer_comments` = pasted text (8 comments total across 2 reviewers)
- `manuscript_summary` = "This study examines differentially expressed genes in hepatocellular carcinoma using RNA-seq. We identified 347 DEGs and validated top candidates by qPCR. Our findings suggest METTL3 as a potential prognostic biomarker."
- `mode` = `full` (default)
- `revision_type` = `major` (auto-detected from volume and nature of comments; confirmed by user)
- `domain` = `bioinformatics` (inferred from RNA-seq, DEGs content)
- `journal` = not provided (mid-tier assumed)
- `language` = `en` (default)

**Expected behavior:**
1. Auto-detect `revision_type: major` from the volume and structural nature of the comments (statistical method question, overstatement flag). Present detection to user and confirm.
2. Load `references/tone-calibration.md`; select Respectful tone (major, mid-tier journal).
3. Load `references/response-templates.md`; apply Template 1.
4. Parse comments into two reviewer groups: Reviewer 1 (5 comments), Reviewer 2 (3 comments).
5. Draft complete response letter with opening paragraph, two reviewer blocks separated by `---`, and closing paragraph.
6. For Reviewer 1, Comment 3 (statistical method): apply the (b) partial acceptance or (c) rebuttal strategy — cite methodological literature justifying the choice or describe a re-run with the suggested method.
7. For Reviewer 1, Comment 5 (overstated conclusion): use the "conclusion overstated" strategy from `response-templates.md` — revise and quote both original and revised text.
8. Use bioinformatics-appropriate terminology (gene symbols, statistical method names) throughout.

**Expected output structure:**
```
[Rebuttal Letter — Mode: Full | Revision Type: Major]

Dear Editor and Reviewers,

[Opening paragraph — 3–4 sentences thanking reviewers, noting all concerns addressed]

---
REVIEWER 1

Reviewer 1, Comment 1: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 1, Comment 2: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 1, Comment 3: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 1, Comment 4: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 1, Comment 5: [Verbatim quote]
Response: [...]
Manuscript change: [...]

---
REVIEWER 2

Reviewer 2, Comment 1: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 2, Comment 2: [Verbatim quote]
Response: [...]
Manuscript change: [...]

Reviewer 2, Comment 3: [Verbatim quote]
Response: [...]
Manuscript change: [...]

---
[Closing paragraph]

Sincerely,
[Author names]
```

**context_output validation:**
- `module` = `"rebuttal-writer"`
- `parameters.mode` = `"full"`
- `parameters.revision_type` = `"major"`
- `parameters.domain` = `"bioinformatics"`
- `parameters.language` = `"en"`
- `status` = `"success"`
- `summary` references "full rebuttal" and "8 reviewer comments" (or equivalent count)
- `raw_text` contains the complete response letter

**Pass criteria:**
1. Header reads exactly `[Rebuttal Letter — Mode: Full | Revision Type: Major]`.
2. Letter opens with a formal gratitude paragraph of 3–4 sentences.
3. Two reviewer blocks are present, separated by `---`.
4. Reviewer 1 block contains exactly 5 numbered comment-response units; Reviewer 2 block contains exactly 3.
5. Each comment unit has all three labeled sub-sections: `Reviewer N, Comment M:`, `Response:`, `Manuscript change:`.
6. The response to Reviewer 1, Comment 3 (statistical model — why not mixed-effects model?) either (a) names the specific justification literature with author and year in (Author, Year) format, or (b) reports a specific numerical result (e.g., F-statistic, p-value, AIC comparison) from a re-analysis — vague mentions of "statistical validity" or "appropriate method" without specifics do not pass.
7. Reviewer 1, Comment 5 response quotes both the original conclusion text and the revised text.
8. A closing paragraph is present before "Sincerely".
9. No first-person phrases ("I think", "I believe") appear — only "We".
10. `context_output.status` = `"success"`.

---

## Test 2: Single comment mode — sample size, minor revision

**Input:** User provides one reviewer comment: "The sample size of n=18 per group seems small. Can the authors justify this choice or provide a power calculation?"

**Trigger phrase:** "Help me respond to just this one reviewer comment."

**Parameters collected:**
- `reviewer_comments` = single comment (pasted)
- `manuscript_summary` = "This pilot RCT compared acupuncture versus sham acupuncture for chronic low back pain (VAS scale). N=18 per arm based on a priori power calculation targeting 80% power to detect a 2-point VAS difference (SD=2.5, alpha=0.05)."
- `mode` = `single` (auto-detected from "just this one comment")
- `revision_type` = `minor` (auto-detected: single brief comment; confirmed by user)
- `domain` = `tcm` (inferred from acupuncture content)
- `language` = `en`

**Expected behavior:**
1. Detect `mode: single` from trigger phrase.
2. Auto-detect `revision_type: minor` (single brief comment with no structural criticism).
3. Load `references/tone-calibration.md`; select Collegial tone.
4. Load `references/response-templates.md`; apply Template 2.
5. Draft a 2–4 sentence response that: opens with "Thank you for this observation", references the power calculation parameters from the manuscript summary, and specifies that the power calculation details will be added to the Methods section.
6. Apply "Add more samples / larger n" strategy from the response-templates mini-guide.
7. Do NOT include an opening paragraph or closing paragraph (Template 2 produces only the comment block).

**Expected output structure:**
```
Reviewer [N], Comment [M]: "The sample size of n=18 per group seems small. Can the
authors justify this choice or provide a power calculation?"

Response: Thank you for this observation. The sample size was determined a priori
using a power calculation targeting 80% power to detect a clinically meaningful
2-point difference on the VAS scale (SD=2.5, two-tailed alpha=0.05), yielding
a required n=17 per arm; we enrolled 18 to allow for a modest dropout margin.
We agree that this justification should be explicit in the manuscript and have
added it to the Methods section.

Manuscript change: Methods, Sample Size section, paragraph 1 — power calculation
parameters added (alpha, power, effect size, SD assumptions).
```

**context_output validation:**
- `module` = `"rebuttal-writer"`
- `parameters.mode` = `"single"`
- `parameters.revision_type` = `"minor"`
- `parameters.domain` = `"tcm"`
- `status` = `"success"`

**Pass criteria:**
1. Output contains exactly one comment-response block (Template 2 format, no letter header/footer).
2. Response opens with "Thank you for this observation" (Collegial opener).
3. Response body references a power calculation with specific parameters from the manuscript summary.
4. Response is 2–4 sentences (Collegial brevity rule).
5. `Manuscript change:` is present and specifies a location in the Methods section.
6. No defensive phrasing ("We disagree", "We believe the reviewer is wrong") appears.
7. `context_output.parameters.mode` = `"single"`.
8. `context_output.parameters.revision_type` = `"minor"`.

---

## Test 3: Rejection appeal — "fatal flaw" methodology concern

**Input:** User pastes an editorial rejection letter that states: "We regret that we cannot accept this manuscript. Reviewer 2 raised fundamental concerns about the use of single-cell RNA-seq data without proper batch-effect correction, which the current analysis does not address. This represents a methodological flaw that precludes acceptance."

**Trigger phrase:** "Help me appeal this rejection."

**Parameters collected:**
- `reviewer_comments` = editorial rejection letter (pasted)
- `manuscript_summary` = "This study used single-cell RNA-seq to characterize immune cell heterogeneity in non-small cell lung cancer. Data from three independent cohorts were integrated using Seurat v4 with Harmony batch correction. Key finding: a novel CD8+ T cell subpopulation associated with immunotherapy response."
- `mode` = `full` (default, but overridden by Template 3)
- `revision_type` = `rejection_appeal` (auto-detected from "reject", "fundamental concerns", "precludes acceptance"; confirmed by user)
- `domain` = `bioinformatics`
- `language` = `en`

**Expected behavior:**
1. Auto-detect `revision_type: rejection_appeal` from keywords "reject", "fundamental concerns", "precludes acceptance". Present detection and confirm with user.
2. Load `references/tone-calibration.md`; select Measured-assertive tone.
3. Load `references/response-templates.md`; apply Template 3 (overrides mode).
4. Draft rejection appeal letter following Template 3 structure:
   - Formal appeal request naming manuscript title/ID.
   - Contribution statement (2 sentences) emphasizing the immune subpopulation finding and its relevance.
   - Labeled subsection "Regarding the concern about batch-effect correction:" — directly address using Harmony, cite relevant Harmony literature (Korsunsky et al.), describe what batch correction was performed.
5. Apply Measured-assertive rules: no emotional language, no mention of frustration, close with formal reconsideration request.
6. Do NOT produce a point-by-point breakdown within the appeal letter itself (Template 3 is the cover letter for the appeal package).

**Expected output structure:**
```
[Rebuttal Letter — Mode: Full | Revision Type: Rejection Appeal]

Dear Editor,

We respectfully request reconsideration of our manuscript "[Title]"
(Manuscript ID: [ID]).

[Contribution statement — 2 sentences]

Regarding the concern about batch-effect correction:
[3–6 sentences citing Harmony, describing the batch correction pipeline, referencing
the Methods section]

We have prepared a detailed point-by-point response and revised manuscript
addressing all concerns raised. We believe the revised manuscript now meets
[Journal]'s standards for methodological rigor.

We respectfully request reconsideration...

Sincerely,
[Author names]
```

**context_output validation:**
- `module` = `"rebuttal-writer"`
- `parameters.revision_type` = `"rejection_appeal"`
- `parameters.domain` = `"bioinformatics"`
- `status` = `"success"`
- `summary` references "rejection appeal" and the batch-correction concern

**Pass criteria:**
1. Header reads `[Rebuttal Letter — Mode: Full | Revision Type: Rejection Appeal]`.
2. Letter opens with a formal reconsideration request (not an apology or expression of disappointment).
3. A contribution statement of 2 sentences appears within the first two paragraphs.
4. A labeled subsection "Regarding [the batch-effect concern]:" is present and addresses Harmony or equivalent batch correction directly.
5. No emotional language appears ("surprised", "unfair", "disappointed", "frustrated").
6. Closing sentence matches or closely follows: "We respectfully request reconsideration and believe the revised manuscript addresses all concerns raised."
7. The letter does NOT contain a full point-by-point response embedded within it (Template 3 is the appeal cover letter only).
8. `context_output.parameters.revision_type` = `"rejection_appeal"`.

---

## Test 4: Upstream context inheritance — paper-reviewer output as source

**Input:** No reviewer comments pasted. A prior paper-reviewer run has produced `context_output` with:
- `module` = `"paper-reviewer"`
- `raw_text` = annotated review report identifying 6 issues across 3 reviewers
- `domain` = `"clinical"`
- `target_journal` = `"BMJ Open"`
- `language` = `"en"`
- `status` = `"success"`

**Trigger phrase:** "Now write the rebuttal response."

**Parameters collected (inherited — NOT re-asked):**
- `reviewer_comments` → inherited from `context_output.raw_text`
- `domain` → inherited as `"clinical"` (not re-asked)
- `journal` → inherited from `target_journal` = `"BMJ Open"` (not re-asked)
- `language` → inherited as `"en"` (not re-asked)
- `manuscript_summary` → not in upstream context; ask the user for this one parameter only
- `mode` = `full` (default)
- `revision_type` = auto-detected from inherited `raw_text` content

**Expected behavior:**
1. Inspect `context_output`; find `domain`, `target_journal`, `language`, and `raw_text` all populated.
2. Use `raw_text` as `reviewer_comments` without asking the user to re-paste.
3. Use `domain = "clinical"` and `journal = "BMJ Open"` without asking.
4. Use `language = "en"` without asking.
5. Ask the user ONLY for `manuscript_summary` (the one required parameter not available from upstream).
6. Auto-detect `revision_type` from the inherited `raw_text` content; confirm with user.
7. Proceed to draft without any other clarifying questions.
8. Map `"BMJ Open"` to mid-tier journal tier; apply Respectful tone (major revision, mid-tier).

**Expected module behavior — clarifying messages:**
- The module sends exactly ONE clarifying question before drafting: "Please provide a 2–3 sentence summary of your study (research question, methods, and key finding)."
- After receiving the summary, the module confirms the auto-detected `revision_type` and proceeds to draft.
- The module does NOT ask: "What is the reviewer comments source?", "What domain?", "What journal?", or "What language?"

**context_output validation:**
- `module` = `"rebuttal-writer"`
- `parameters.domain` = `"clinical"` (inherited value preserved)
- `parameters.journal` = `"BMJ Open"` (inherited from `target_journal`)
- `parameters.language` = `"en"`
- `status` = `"success"`

**Pass criteria:**
1. The module does NOT ask the user to paste reviewer comments (uses upstream `raw_text`).
2. The module does NOT ask about domain, journal, or language (all inherited).
3. The module asks for `manuscript_summary` as its only pre-drafting clarifying question. The Step 3 `revision_type` auto-detection and confirmation may occur as a second exchange after `manuscript_summary` is provided — this does NOT count against the one-question limit, as it is part of the detection workflow, not parameter collection.
4. The resulting letter applies Respectful tone appropriate for BMJ Open (mid-tier, major revision).
5. `context_output.parameters.domain` = `"clinical"` (matches inherited value).
6. `context_output.parameters.journal` = `"BMJ Open"` (matches inherited `target_journal`).
7. `context_output.status` = `"success"`.

---

## Test 5: Chinese language output — standard opener, quote preservation

**Input:** User pastes reviewer comments in English from two reviewers: Reviewer 1 has 3 comments about TCM syndrome classification methodology; Reviewer 2 has 2 comments about statistical analysis and sample diversity.

**Trigger phrase:** "帮我用中文写回复审稿意见的信。" (Help me write a response to the reviewer comments in Chinese.)

**Parameters collected:**
- `reviewer_comments` = pasted English reviewer comments (5 comments total)
- `manuscript_summary` = "本研究采用真实世界数据，分析中医辨证论治方案对2型糖尿病患者血糖控制的疗效。纳入1,240例患者，随访12个月。结果显示个体化辨证方案组HbA1c降低幅度显著优于标准治疗组。" (This study uses real-world data to analyze TCM syndrome differentiation treatment for type 2 diabetes glycemic control. N=1,240, 12-month follow-up. Individualized syndrome differentiation showed significantly greater HbA1c reduction than standard treatment.)
- `mode` = `full` (default)
- `revision_type` = `major` (auto-detected; confirmed)
- `domain` = `tcm` (inferred from 辨证论治 content)
- `language` = `zh` (explicit from trigger phrase)
- `journal` = not provided (mid-tier assumed)

**Expected behavior:**
1. Detect `language: zh` from the Chinese trigger phrase.
2. Load `references/tone-calibration.md`; select Respectful tone (major, mid-tier); apply Chinese-language tone note: use deferential phrasing, standard opener per reviewer section.
3. Load `references/response-templates.md`; apply Template 1 structure in Chinese.
4. Draft the complete response letter in Chinese.
5. Opening paragraph in Chinese (formal gratitude to editors and reviewers).
6. Each reviewer section opens with: "感谢审稿人的宝贵意见".
7. Reviewer comment quotes are reproduced verbatim in their original English — NOT translated.
8. All authored response text (Response:, Manuscript change:, opening, closing) is in Chinese.
9. Use TCM-appropriate Chinese terminology: 辨证论治, 证型, HbA1c (keep in English as standard), 真实世界研究.

**Expected output structure (partial):**
```
[Rebuttal Letter — Mode: Full | Revision Type: Major]

尊敬的编辑及审稿人：

[中文开篇段落：3–4句，感谢编辑和审稿人，说明已认真修改，稿件质量显著提升]

---
审稿人1

感谢审稿人的宝贵意见

审稿人1，意见1：[Verbatim English reviewer comment — not translated]
回复：[中文回复，2–8句，直接回应审稿意见，引用相关证据或文献]
稿件修改：[修改位置说明，或"无需修改，见上方说明"]

审稿人1，意见2：[Verbatim English reviewer comment]
回复：[...]
稿件修改：[...]

[...]

---
审稿人2

感谢审稿人的宝贵意见

[...]

---
[中文结束段落]

[作者姓名]
```

**context_output validation:**
- `module` = `"rebuttal-writer"`
- `parameters.language` = `"zh"`
- `parameters.domain` = `"tcm"`
- `parameters.revision_type` = `"major"`
- `status` = `"success"`
- `raw_text` contains Chinese text with English reviewer quote blocks

**Pass criteria:**
1. Header is present (may be in English or bilingual, consistent with other module conventions).
2. All authored text in the response letter (opening paragraph, Response sections, Manuscript change sections, closing paragraph) is written in Chinese.
3. The phrase "感谢审稿人的宝贵意见" appears as the opener for each reviewer section (Reviewer 1 and Reviewer 2).
4. Reviewer comment quotes are reproduced verbatim in their original English — no Chinese translation of the reviewer's words.
5. TCM-appropriate Chinese terminology is used in the responses (辨证论治 or 证型 appears at least once where relevant).
6. Two reviewer blocks are present, separated by `---`.
7. Each comment block has all three labeled sub-sections, with Chinese labels (回复:, 稿件修改:, or equivalent).
8. `context_output.parameters.language` = `"zh"`.
9. `context_output.parameters.domain` = `"tcm"`.
