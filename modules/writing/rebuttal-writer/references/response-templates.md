# Response Templates Reference

This file provides structural templates used by rebuttal-writer to format peer review response letters. It is loaded during Step 5, after the tone profile is selected, and the appropriate template is chosen based on `mode` and `revision_type`.

---

## Template 1 — Full Rebuttal Letter Structure

Use when `mode: full` and `revision_type` is `minor` or `major`.

```
[Journal Name] Revision — [Manuscript ID]

Dear Editor [and Reviewers],

[Opening paragraph: 3–4 sentences thanking editors and reviewers, stating all
concerns have been addressed, and noting the manuscript is substantially strengthened.]

---
REVIEWER 1

Reviewer 1, Comment 1: [Quote reviewer comment verbatim — do not paraphrase]
Response: [2–8 sentences. Lead with acknowledgment or rebuttal. Cite specific
evidence: figures, tables, statistics, or literature (Author et al., Year).
State what was changed and where.]
Manuscript change: [Section and line/paragraph, or "No change required — see
justification above."]

Reviewer 1, Comment 2: [Quote verbatim]
Response: [...]
Manuscript change: [...]

---
REVIEWER 2

Reviewer 2, Comment 1: [...]
[Continue for all reviewers]

---
[Closing: 1–2 sentences of commitment to quality.]

Sincerely,
[Author names]
```

**Formatting rules:**
- Separate each reviewer block with `---`.
- Number comments sequentially even if originals are lettered or unnumbered.
- If the editor provided comments, add an `EDITOR` block before Reviewer 1.
- For `language: zh`: authored text in Chinese; reviewer quotes remain in original language.

---

## Template 2 — Single Comment Response

Use when `mode: single`.

```
Reviewer [N], Comment [M]: [Quote the reviewer comment verbatim]

Response: [2–8 sentences. Lead with acknowledgment or rebuttal. Cite evidence.
State what was changed and where in the manuscript.]

Manuscript change: [Section and location — e.g., "Methods, paragraph 2, lines 87–91"
— or "No change required — see justification above."]
```

**Formatting rules:**
- No opening or closing paragraphs — this template produces only the comment block.
- Reproduce the verbatim quote exactly, including any grammatical errors.
- Maintain the three-part structure (comment / response / manuscript change) even for brief responses.

---

## Template 3 — Rejection Appeal Letter

Use when `revision_type: rejection_appeal`, regardless of `mode`.

```
Dear Editor [Name if known],

We respectfully request reconsideration of our manuscript "[Title]"
(Manuscript ID: [ID]).

[Paragraph 1 — Contribution: 2 sentences on the scientific question addressed,
the key finding, and why it matters to this journal's readership.]

Regarding [specific concern raised by Reviewer 1 / Editor]:
[3–6 sentences of counter-evidence: new data, reanalysis, or published literature.
Describe what is new or clarified — do not simply restate the original submission.
For cases where the reviewer mischaracterized the methods: begin with "We respectfully clarify that [method] was indeed used, as described in [section]. Specifically, [1–2 sentences restating what was done]. [Cite supporting literature if available, e.g., Author et al., Year]." Do not use the word "misunderstood."]

[Repeat labeled "Regarding [concern]:" subsections for each additional concern.]

We have prepared a detailed point-by-point response and revised manuscript
addressing all concerns. We believe the revised manuscript meets [Journal]'s
standards for [novelty / methodological rigor / clinical relevance].

We respectfully request reconsideration and remain available for further questions.

Sincerely,
[Author names]
```

**Formatting rules:**
- Labeled subsections ("Regarding [concern]:") are mandatory — do not merge concerns.
- Template 3 is the appeal cover letter only; the full point-by-point response is a separate document.
- Tone: Measured-assertive throughout. See `tone-calibration.md`.

---

## Handling Common Reviewer Request Types

| Reviewer Request | Response Strategy |
|---|---|
| "Add more samples / larger n" | Cite power calculation or comparable published N. If infeasible, explain constraint and add a Discussion limitation note. |
| "Cite [specific paper]" | If relevant, add it and note how it relates. If out of scope, explain in 1–2 sentences. |
| "Clarify [method]" | Add to Methods; in the response, quote the added text and give exact location. |
| "The conclusion is overstated" | Revise to more precise language; quote original and revised text in the response. |
| "Statistical method is inappropriate" | Justify with methodological literature, OR re-run and report new results. Do not defend an incorrect method. |
| "This finding is not novel" | Cite literature showing your specific population / context / mechanism has not been previously reported. |
| "Figure/table is unclear" | Describe the revision; specify what was updated (labels, legend, colors). |
| "Limit the scope of claims" | Revise and quote the revised sentence(s); justify any claims retained. |
