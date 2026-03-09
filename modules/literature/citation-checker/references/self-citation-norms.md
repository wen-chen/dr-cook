# Self-Citation Norms Reference

Loaded by citation-checker in Step 6 when `check_self_citation = true`. Provides rate thresholds, identification algorithm, journal-specific guidance, mitigation strategies, and common mistakes.

**Definition.** A self-citation is any reference where at least one author of the current manuscript is also an author of the cited paper. Any authorship position qualifies.

---

## Acceptable Rates by Article Type

The following table provides nuanced thresholds. The SKILL.md uses simplified 20%/30% defaults for general use; apply this table when `domain` context is available or when the article type is known.

| Article Type | Acceptable (no flag) | Warning | Alert |
|---|---|---|---|
| Regular research article | ≤ 15% | 16–20% | > 20% |
| Review / meta-analysis | ≤ 20% | 21–30% | > 30% |
| Grant application | ≤ 25% | 26–35% | > 35% |
| Case report / short communication | ≤ 10% | 11–15% | > 15% |
| Thesis / dissertation | ≤ 20% | 21–30% | > 30% |

**Default thresholds** (when article type is unknown): Warning at > 20%, Alert at > 30%.

> **Threshold priority:** When article type is known, apply the article-type-specific thresholds above. Fall back to default thresholds (>20% WARNING, >30% ALERT) only when article type cannot be determined from context.

---

## How to Identify Self-Citations

### Step-by-step algorithm

1. **Extract the author identifier.** Take `author_name`. Extract surname and at least one initial. Surname-only matching is permitted (higher false-positive risk — note in output).

2. **Normalize the name.** Convert to lowercase. Strip punctuation. Prepare: `surname_only` and `surname_initial` (e.g., "zhang x", "smith j").

3. **Scan each reference entry.** Extract and normalize all author tokens. Match against `surname_only` or `surname_initial`. Fuzzy rule: treat "Smith J" as matching "Smith JA" and "Smith J A".

4. **Flag matched references.** Mark as self-citation; record reference number and matched author token.

5. **Calculate rate.** `self_citation_rate = (self-citations / total references) × 100`. Round to one decimal place.

6. **Apply thresholds** from the table above (or defaults if article type is unknown).

### Handling edge cases

- **Name ambiguity:** Common surnames (e.g., "Wang", "Li", "Zhang", "Smith") risk false positives — note and recommend manual verification.
- **Consortium or group authors:** Skip group-name author fields; cannot be matched to an individual.
- **Non-Latin scripts:** Attempt pinyin matching for Chinese-character names; note if skipped due to script mismatch.

---

## Journal-Specific Notes

| Journal / Tier | Self-Citation Guidance |
|---|---|
| High-impact (Nature, Science, Cell, NEJM, Lancet, BMJ) | Typically expect ≤ 10%; anything above 15% may attract editorial comment |
| Mid-tier clinical (JAMA, Annals of Internal Medicine, Gut) | ≤ 15% recommended; no formal stated limit in most cases |
| MDPI and similar open-access publishers | No formal stated limit; flag if > 35% |
| Chinese domestic journals (CNKI-indexed) | CNKI similarity checks may flag repetitive self-citation clusters; recommend ≤ 20% |
| Preprint servers (bioRxiv, medRxiv) | No editorial limits; standard academic norms apply |

When `parameters.target_journal` is present, cross-reference against this table and apply the appropriate guidance in the output note.

---

## Mitigation Strategies

When the rate exceeds Warning or Alert threshold:

1. **Replace non-essential self-citations.** For each flagged entry, ask: is this cited for background only? If so, find an equivalent external reference and replace.

2. **Keep foundational self-citations.** Legitimate when the current paper directly extends the cited work, uses its method or dataset, or when it is the best available synthesis.

3. **Update to the latest version.** Cite only the most recent comprehensive publication; remove intermediate versions from the same line of work.

4. **Add a self-citation disclosure.** For Warning/Alert rates, include a one-sentence cover letter note acknowledging the rate and its reason.

5. **Avoid citing conference abstracts as self-citations.** Replace with the corresponding full paper if available, or remove.

---

## Common Mistakes

- **Citing own abstracts excessively:** low evidentiary weight, inflates rate without adding credibility.
- **Citing tangentially related prior work:** referencing a self-authored paper on a different topic is a red flag for reviewers.
- **Not updating an old self-citation:** citing an outdated version when a newer one exists is both a self-citation and currency-of-evidence issue.
- **Counting only first-author papers:** any authorship position counts.
- **Assuming review articles are exempt:** higher rate is allowed, but excessive self-citation in a review signals selection bias.
