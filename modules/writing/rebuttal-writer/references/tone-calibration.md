# Tone Calibration Reference

This file defines the tone spectrum used by rebuttal-writer to calibrate the register and assertiveness of response letters. It is loaded during Step 4, after `revision_type` is confirmed, and applied throughout drafting.

---

## Tone Spectrum Table

| Revision Type | Journal Tier | Default Tone | Key Characteristics |
|---|---|---|---|
| minor | any | Collegial | Concise, appreciative, minimal hedging |
| major | top (Nature / Science / Cell / NEJM / Lancet) | Respectful-assertive | Acknowledge valid points; firmly defend with data |
| major | mid / general | Respectful | Balance gratitude and explanation |
| rejection_appeal | any | Measured-assertive | Open strong; address "fatal flaws" directly; provide new evidence if possible |

---

## Tone Rules by Level

### Collegial (minor revisions)

Apply when `revision_type: minor` regardless of journal tier.

- Open each response with "Thank you for this observation."
- Keep responses brief: 2–4 sentences per comment.
- Frame all changes as improvements; never say "We disagree" — use "We respectfully note that..."
- Do not cite lengthy literature for minor suggestions; a one-sentence clarification suffices.
- Manuscript change entries must specify the exact revision location.

### Respectful-assertive (major revision, top-tier journal)

Apply when `revision_type: major` AND `journal` maps to a top-tier outlet (Nature, Science, Cell, NEJM, Lancet, or equivalents).

Distinguish among three categories for each comment and handle each differently:

**(a) Fully accept:** Acknowledge validity, describe the change with section/line specifics. Opener: "We thank Reviewer N for this observation. We have revised [location]."

**(b) Partially accept:** Acknowledge the valid element, explain the constraint, describe the partial change. Example: "We agree that [aspect] is important. Given [constraint], we have [change] and noted this limitation in the Discussion."

**(c) Respectfully rebut:** Never open with "No." Begin: "We appreciate this comment." Cite specific data, statistics, or literature. Close: "We believe this does not require a manuscript change, but we have added a brief note in the Discussion."

### Respectful (major revision, mid / general journal)

Apply when `revision_type: major` AND `journal` is not a top-tier outlet (or journal is unknown).

Use the same (a)/(b)/(c) framework as Respectful-assertive with the following openers and constraints:

**(a) Fully accept:** "Thank you for this suggestion. We have revised [section] accordingly."
**(b) Partially accept:** "We appreciate this point. We have partially addressed it by [action]; however, [limitation]."
**(c) Respectfully rebut:** "We respectfully note that [evidence]. We have added a clarifying sentence in the Discussion."

**Key distinction from Respectful-assertive:** In (c) rebuttals, avoid "our data conclusively demonstrate" — use "our data suggest" or "our results indicate" instead.

**Length guideline:** Responses are typically 3–6 sentences for (a)/(b) and 4–8 sentences for (c).

- It is acceptable to add clarification text to the manuscript even for points you are rebutting, to pre-empt the same question from future readers.

### Measured-assertive (rejection appeal)

Apply when `revision_type: rejection_appeal` regardless of journal tier.

- **Opening:** Begin with a formal appeal statement, not an apology. Example: "We respectfully request reconsideration. We have prepared a revised manuscript and detailed point-by-point response."
- **Contribution statement:** Within the first two paragraphs, state the key scientific contribution in 2 sentences — what gap is filled and why it matters to the journal's readership.
- **"Fatal flaws":** For each disqualifying concern, write a dedicated labeled subsection (e.g., "Regarding the concern about sample size:"). Lead with the strongest available counter-evidence.
- **Emotional register:** No language implying frustration, disappointment, or urgency. Do not call the decision "surprising" or "unfair."
- **Closing:** "We respectfully request reconsideration and believe the revised manuscript addresses all concerns raised."

---

## Phrase-Level Language Rules (all tones)

**Avoid — condescending:**
- "Obviously", "clearly", "of course", "as is well known", "it is trivial that"

**Avoid — implies failure or weakness:**
- "We tried to...", "We attempted to...", "We hoped to..."

**Prefer — active and evidence-grounded:**
- "We examined...", "Our analysis demonstrates...", "As shown in Figure X / Table Y..."
- "As reported in [Author et al., Year]..."
- "We have revised [Section] to clarify this point."

**Avoid — vague commitment:**
- "We will address this in future work" (only if genuinely impossible to address now)
- "We agree with the reviewer" without specifying the change made

---

## Chinese-Language Tone Note

When `language: zh`, apply the same tone tier but adjust register to match Chinese academic conventions, which tend toward greater deference.

- Use "感谢审稿人的宝贵意见" (Thank you for the reviewer's valuable comments) as the standard opener for each reviewer section.
- Use "我们已按审稿人意见修改" (We have revised as suggested by the reviewer) for accepted points.
- For rebuttals in Chinese, prefer "我们认为" (We believe) over stronger assertive phrasing, even in Respectful-assertive mode.
- Reviewer comment quotes remain in their original language (typically English); do not translate the quoted text.
