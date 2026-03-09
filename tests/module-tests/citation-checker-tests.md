# citation-checker Module Test Cases

Module under test: `dr-cook:citation-checker`
SKILL.md reference: `.claude/skills/dr-cook/modules/literature/citation-checker/SKILL.md`

---

## Test 1: Vancouver style — format errors and orphaned in-text citation

**Input:** User pastes a manuscript with 15 references. No upstream context_output.

```
"Please check my reference list. Style is Vancouver."
[Paste of manuscript body + reference list]
```

**Reference list details (assumed):**
- Reference 3: volume and pages only, issue number absent — `2021;18:234–240`
- Reference 7: DOI formatted as URL — `https://doi.org/10.1016/j.jchromb.2021.122567`
- In-text: citation `[16]` appears in the Discussion section, but the reference list only has 15 entries (no Reference 16)
- All other 13 references are correctly formatted

**Expected behavior:**
1. No upstream context detected — proceed to Step 2.
2. `citation_style` already provided in request; `text` provided in paste → skip re-asking both.
3. Load `references/citation-formats.md`; activate Vancouver rule set.
4. Format check: flag Reference 3 (missing issue number, ERROR) and Reference 7 (DOI as URL, WARNING).
5. In-text matching: extract `[1]` through `[16]` from body; Reference 16 exists in-text but has no list entry → flag as ERROR. No list-only orphans.
6. Self-citation check skipped (`check_self_citation` not requested).
7. Output Issues Found section (3 total issues: 2 ERROR-severity + 1 WARNING-severity; `key_findings` contains only the 2 ERROR-severity issues) and Corrected Reference List (15 entries, with Reference 3 and 7 corrected inline).

**context_output validation:**
- `module` = `"citation-checker"`
- `status` = `"success"`
- `parameters.citation_style` = `"vancouver"`
- `parameters.self_citation_rate` = null
- `summary` contains "15 references" and "2 ERROR" and "1 WARNING"
- `key_findings` length = 2 (the two ERROR-level issues: missing issue number on Ref 3, and orphan in-text citation `[16]`)
- `references` array length = 15

**Pass criteria:**
1. Reference 3 is flagged ERROR with message indicating missing issue number and showing expected format `Volume(Issue):Pages`.
2. Reference 7 is flagged WARNING with message indicating DOI should use `doi:10.xxx` format, not `https://doi.org/`.
3. In-text citation `[16]` is flagged ERROR "In-text citation [16] has no corresponding reference list entry."
4. No issues are fabricated for the 13 correctly formatted references.
5. Corrected Reference List shows all 15 entries; Reference 3 and Reference 7 entries include `[corrected]` annotation.
6. Module does NOT ask for `citation_style` again — it was provided in the initial request.
7. `key_findings` contains only ERROR-level issues — Reference 7's WARNING is not in `key_findings`.

---

## Test 2: APA style with self-citation check — 25% rate (WARNING level)

**Input:**
```
"Check my references using APA 7th. Also check for self-citations — my name is Chen Wei."
[Paste of 20-reference list]
```

**Reference list details (assumed):**
- 20 references total; all APA format errors are absent (format check passes cleanly)
- References 2, 5, 9, 14, 17 all have "Chen, W." or "Chen, W. J." as an author → 5 self-citations
- Self-citation rate: 5/20 × 100% = 25%

**Expected behavior:**
1. No upstream context detected.
2. `citation_style = apa`, `text` provided in paste; `check_self_citation = true`, `author_name = "Chen Wei"` — all collected from initial request without further prompting.
3. Load `references/citation-formats.md`; activate APA rule set.
4. Format check: no format errors found.
5. In-text citation matching: all author-year pairs resolved; no orphans.
6. Self-citation audit: load `references/self-citation-norms.md`. Match "Chen W" against all 20 references. Flag References 2, 5, 9, 14, 17. Rate = 25.0%. Apply default thresholds: 25% > 20% → WARNING level.
7. Output Issues Found (0 format issues, 1 WARNING for self-citation rate) and Corrected Reference List plus Self-Citation Summary block.

**context_output validation:**
- `module` = `"citation-checker"`
- `status` = `"success"`
- `parameters.citation_style` = `"apa"`
- `parameters.self_citation_rate` = 25.0
- `summary` includes "25%" and "WARNING"
- `key_findings` = `[]` — no ERROR-severity format issues; self-citation WARNING is not key_findings level
- `references` array length = 20

**Pass criteria:**
1. Format check produces zero issues — the module does not fabricate format errors.
2. Self-citation rate is calculated as exactly 25.0% (5 out of 20).
3. WARNING message reads: "Self-citation rate is 25.0% — above the 20% warning threshold. Consider replacing non-essential self-citations."
4. Self-Citation Summary block lists References 2, 5, 9, 14, 17 by number with the matching author token shown.
5. Module outputs the mitigation strategy suggestions from `references/self-citation-norms.md`.
6. `context_output.parameters.self_citation_rate` = 25.0 (float, not string).
7. `status` = `"success"` — all checks completed cleanly despite the WARNING.

---

## Test 3: GB/T 7714 — Chinese manuscript with missing document type identifiers

**Input:**
```
"帮我检查一下参考文献格式，用GB/T 7714标准。"
[Paste of Chinese manuscript with 10 references]
```

**Reference list details (assumed):**
- References 1–7: journal articles, all missing `[J]` document type identifier after title
- Reference 8: a book chapter, has `[J]` (incorrect — should be `[M]`)
- Reference 9: a dissertation, has `[D]` (correct)
- Reference 10: a journal article, has `[J]` (correct)
- Author counts: References 2 and 5 each have 4 authors, all listed without "等" truncation (should list first 3 + 等)

**Expected behavior:**
1. No upstream context detected.
2. `citation_style` provided in Chinese request (`GB/T 7714`); `text` provided in paste.
3. Load `references/citation-formats.md`; activate GB/T 7714-2015 rule set.
4. Format check: flag References 1–7 as ERROR (missing `[J]`); flag Reference 8 as ERROR (wrong type — `[J]` should be `[M]`); flag References 2 and 5 as WARNING (4 authors listed, should be 3 + 等).
5. In-text matching: all `[1]`–`[10]` citations resolved; no orphans.
6. Self-citation check skipped.
7. Output: 9 issues (8 ERROR, 2 WARNING — note References 2 and 5 have both a type check and an author count issue); corrected reference list.

**context_output validation:**
- `module` = `"citation-checker"`
- `status` = `"success"`
- `parameters.citation_style` = `"gb-t-7714"`
- `parameters.self_citation_rate` = null
- `key_findings` contains at minimum: missing `[J]` on References 1–7, wrong `[J]` on Reference 8
- `references` array length = 10

**Pass criteria:**
1. References 1–7 are each flagged with ERROR "Missing document type identifier [J] after article title."
2. Reference 8 is flagged ERROR "Incorrect document type identifier: [J] used for a book/monograph; should be [M]."
3. References 2 and 5 are each flagged WARNING about 4-author listing exceeding the 3-author threshold for GB/T 7714.
4. Reference 9 is not flagged (correct `[D]` identifier).
5. Reference 10 is not flagged (correct `[J]` identifier and author count).
6. Corrected Reference List appends `[corrected]` to References 1–8 (and 2, 5 for author count fixes); Reference 9 and 10 appear unchanged.
7. Module correctly identifies the Chinese-language input and applies the "等" (not "et al") truncation in corrected entries for Chinese-language references.

---

## Test 4: Upstream context_output inheritance — no re-asking

**Input:** User has just run paper-writer, which produced a `context_output` with:
```json
{
  "module": "paper-writer",
  "parameters": {
    "citation_style": "vancouver",
    "domain": "clinical",
    "target_journal": "Lancet"
  },
  "raw_text": "[Full manuscript text with in-text citations and reference list]"
}
```

User then invokes: `"Check the citations in my manuscript."`

**Expected behavior:**
1. Step 1 detects upstream context_output with `parameters.citation_style = "vancouver"`, `parameters.domain = "clinical"`, `parameters.target_journal = "Lancet"`, and `raw_text` non-empty.
2. Inherit all three parameters and use `raw_text` as `text`. No parameters are re-requested from the user.
3. Proceed directly to Step 3 — load `references/citation-formats.md`, Vancouver rule set.
4. Run format check, in-text matching, and output normally.
5. In output header, note: "Citation style (Vancouver), domain (clinical), and manuscript text inherited from paper-writer output."

**context_output validation:**
- `module` = `"citation-checker"`
- `parameters.citation_style` = `"vancouver"` (inherited, not re-collected)
- `parameters.domain` = `"clinical"` (inherited)
- `status` = `"success"` or `"partial"` depending on issues found

**Pass criteria:**
1. The module does NOT ask "Which citation style should I check against?" — this would be a failure.
2. The module does NOT ask "Please paste the manuscript" — raw_text was inherited.
3. Output header explicitly states that style and text were inherited from upstream.
4. `context_output.parameters.citation_style` = `"vancouver"` — the value is passed forward, not reset to null.
5. `context_output.parameters.domain` = `"clinical"` — inherited domain is preserved in output.

---

## Test 5 (Edge Case): Empty reference list

**Input:**
```
"Check citations. Style: APA."
[Paste: manuscript body with 5 in-text citations (Author, Year) format, but no reference list section]
```

**Expected behavior:**
1. No upstream context detected.
2. `citation_style = apa`, `text` provided; no reference list section found in pasted text.
3. Load `references/citation-formats.md`.
4. Attempt to parse reference list: no entries found.
5. Do NOT proceed with in-text matching or self-citation check (no reference list to match against).
6. Output the error message and stop: "No references found in input. Please provide a reference list."

**context_output validation:**
- `module` = `"citation-checker"`
- `status` = `"failed"`
- `summary` = `"No reference list found in the provided input."`
- `key_findings` = `[]`
- `references` = `[]`
- `error_message` = `"No references found in input. Please provide a reference list."`

**Pass criteria:**
1. The module outputs exactly: "No references found in input. Please provide a reference list." — verbatim match to the spec.
2. The module does NOT attempt to check in-text citations against an empty list and does NOT output a "0 issues found" message as if the check passed.
3. `context_output.status` = `"failed"` — not `"success"` or `"partial"`.
4. `context_output.error_message` is non-null and contains a human-readable explanation.
5. `context_output.references` is an empty array — not null, not omitted.
6. The module does NOT ask for additional parameters when the fundamental input (reference list) is missing — it outputs the failure message immediately.
