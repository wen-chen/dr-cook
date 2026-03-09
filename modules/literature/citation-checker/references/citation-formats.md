# Citation Formats Reference

Loaded by citation-checker in Step 3. Contains field-order requirements, author format rules, DOI format rules, in-text citation regex patterns, and error checklists for Vancouver, APA 7th, and GB/T 7714-2015.

---

## Vancouver Style

### Author Format

- Pattern: `Surname Initials` — surname first, initials without periods or spaces.
- Up to **6 authors**; if 7+, list first 6 then `, et al`. Separated by `, `; no ampersand.

### Journal Name

- NLM abbreviated title (Index Medicus / PubMed). No period after abbreviation. Full name is ERROR.

### Article Reference Format

```
Author(s). Title. J Abbrev. Year;Volume(Issue):StartPage-EndPage. doi:10.xxx/xxx
```

### DOI Format

`doi:` prefix, lowercase. `https://doi.org/...` is WARNING.

### In-Text Citation Patterns

| Pattern | Regex | Example |
|---|---|---|
| Single | `\[\d+\]` | `[1]` |
| Multiple | `\[\d+(?:,\s*\d+)+\]` | `[1,2]` or `[1, 2]` |
| Range | `\[\d+[-–]\d+\]` | `[1-3]` or `[1–3]` |
| Mixed | `\[\d+(?:[,\-–]\s*\d+)*\]` | `[1,3-5]` |

### Common Errors Checklist — Vancouver

- [ ] Issue number missing: `15:234–240` instead of `15(3):234–240`
- [ ] Full journal name used instead of NLM abbreviation
- [ ] DOI formatted as URL instead of `doi:10.xxx/xxx`
- [ ] Author initials separated by periods (`J.A.` instead of `JA`)
- [ ] More than 6 authors without "et al"; references sorted alphabetically
- [ ] Semicolon missing between year and volume: `2022 15(3)` instead of `2022;15(3)`

---

## APA 7th Edition Style

### Author Format

- Pattern: `Surname, I. I.` — surname first, each initial with period and space.
- Two authors: joined by `&`. List all up to 20; if 21+: first 19, `...`, last author.
- No "et al" in reference list (in-text only).

### Journal Name

Full journal name required; abbreviated name is WARNING. Name and volume italicized.

### Article Reference Format

```
Author(s). (Year). Title of article. *Journal Name*, *Volume*(Issue), StartPage–EndPage. https://doi.org/xxx
```

### DOI Format

`https://doi.org/xxx` (full URL). `doi:10.xxx` prefix is WARNING.

### In-Text Citation Patterns

| Pattern | Regex | Example |
|---|---|---|
| Single author | `\(Surname,\s+\d{4}\)` | (Smith, 2022) |
| Two authors | `\(Surname\s+&\s+Surname,\s+\d{4}\)` | (Smith & Jones, 2022) |
| Three or more | `\(Surname\s+et al\.,\s+\d{4}\)` | (Smith et al., 2022) |
| Narrative | `Surname\s+\(\d{4}\)` | Smith (2022) found... |
| Institutional | `\([A-Z]{2,},\s+\d{4}\)` | (WHO, 2022) |

**Matching notes:** When "et al." appears, match on first-author surname only. Year matching is exact (±0). Multiple works in one parenthetical are separated by semicolons — split and match each independently.

### Common Errors Checklist — APA 7th

- [ ] DOI as `doi:10.xxx` instead of `https://doi.org/xxx`
- [ ] Year at end instead of second position; abbreviated journal name
- [ ] "&" replaced with "and"; "et al" in reference list for ≤20 authors
- [ ] Title not in sentence case; missing issue number (non-continuous pagination)

---

## GB/T 7714-2015 (Chinese National Standard)

### Author Format

- Pattern: `SURNAME Initials` — surname all caps, initials space-separated.
- Up to **3 authors**; if 4+, first 3 then `, 等` (or `, et al` for English). Note: 3-author threshold differs from Vancouver's 6.

### Journal Name

Full name preferred; NLM abbreviation acceptable for well-established foreign journals.

### Document Type Identifier

Mandatory — placed in square brackets after the title. Missing identifier is ERROR.

| Type | Identifier |
|---|---|
| Journal article | `[J]` |
| Monograph / book | `[M]` |
| Dissertation / thesis | `[D]` |
| Conference paper | `[C]` |
| Newspaper | `[N]` |
| Standard | `[S]` |
| Patent | `[P]` |
| Electronic document | `[EB/OL]` |

### Article Reference Format

```
Author(s). Title[J]. Journal Name, Year, Volume(Issue): StartPage-EndPage.
```

### DOI Format

Optional but recommended: `DOI: 10.xxx/xxx` (all caps prefix, colon, space).

### In-Text Citation Patterns

Same as Vancouver: `[1]`, `[1,2]`, `[1-3]`.

### Common Errors Checklist — GB/T 7714-2015

- [ ] Document type identifier `[J]` missing after article title
- [ ] Wrong author count threshold: applying 6-author rule (Vancouver) instead of 3-author rule
- [ ] Mixing `[J]` and `[M]` types for the same document
- [ ] Author surname not in all caps for Chinese pinyin names
- [ ] Using "et al" instead of "等" for Chinese-language references
- [ ] Colon missing before page numbers: `2022, 15(4) 789` instead of `2022, 15(4): 789`
- [ ] Year, volume, issue, and pages not separated by commas as required

---

## In-Text Citation Matching — Summary

| Style | In-Text Format | Reference List Order |
|---|---|---|
| Vancouver | `[1]`, `[1,2]`, `[1-3]` | By citation order in text |
| APA 7th | `(Author, Year)` / `(Author et al., Year)` | Alphabetical by surname |
| GB/T 7714 | `[1]`, `[1,2]`, `[1-3]` | By citation order in text |
