# literature-downloader Module Test Cases

Module under test: `dr-cook:literature-downloader`
SKILL.md reference: `.claude/skills/dr-cook/modules/literature/literature-downloader/SKILL.md`

---

## Test 1: Single PMID — PMC article (Tier 1 success)

**Input:** `"Download PMID 35123456"`

**Assumed state:** PMID 35123456 is a biomedical article deposited in PubMed Central; `convert_article_ids` returns PMCID = "PMC8876543".

**Expected behavior:**
1. Classify input as `input_type = pmid`.
2. Call `convert_article_ids(ids=["35123456"], id_type="pmid")` to obtain PMCID.
3. Call `get_full_text_article(pmcid="PMC8876543")` — succeeds.
4. Output full text in the "Article Retrieved" format with all header fields populated (Title, PMID, DOI, PMCID, OA Status, Authors, Year, Journal).
5. Full article body follows in markdown with original section headings preserved.

**MCP tool call sequence (required order):**
1. `convert_article_ids`
2. `get_full_text_article`

**context_output validation:**
- `module` = `"literature-downloader"`
- `status` = `"success"`
- `references` array contains exactly 1 entry
- `references[0].pmid` = `"35123456"`
- `references[0].pmcid` = `"PMC8876543"`
- `references[0].retrieval_status` = `"full_text"`
- `references[0].oa_status` = `"open"`
- `raw_text` is non-empty and contains article body content

**Pass criteria:**
1. `convert_article_ids` is called before `get_full_text_article` — the sequence cannot be reversed.
2. Output header shows "OA Status: Open Access (PMC)".
3. Full text body is present — not just metadata or abstract.
4. `context_output.references[0].retrieval_status` = `"full_text"` — not `"metadata_only"` or `"failed"`.
5. No user confirmation was requested — single PMID input does not require confirmation before retrieval.

---

## Test 2: Single DOI — not in PMC (Tier 2 → Tier 3 fallback)

**Input:** `"Get the paper at DOI 10.1016/j.cell.2023.01.001"`

**Assumed state:** `convert_article_ids` returns PMID = "36787745" and PMCID = null (no PMC deposit). `get_article_metadata` returns OA status = "subscription", publisher = Elsevier (Cell Press), DOI confirmed.

**Expected behavior:**
1. Classify input as `input_type = doi` (matches "10.XXXX/..." pattern).
2. Call `convert_article_ids(ids=["10.1016/j.cell.2023.01.001"], id_type="doi")` to obtain PMID; PMCID = null.
3. Since PMCID is unavailable, skip Tier 1. Proceed to Tier 2.
4. Call `get_article_metadata(pmid="36787745")`.
5. Consult `references/oa-sources.md`: DOI prefix `10.1016/` → Elsevier Cell Press → check OA status in metadata → status = "subscription".
6. Check if article is Cell Reports or iScience (known OA Cell Press titles) — it is not (it is Cell). Confirm subscription status.
7. Proceed to Tier 3: generate download list table with all available metadata fields.
8. Include note: "This article requires institutional access. Use the download list with your library proxy."

**context_output validation:**
- `module` = `"literature-downloader"`
- `status` = `"partial"`
- `references[0].pmid` = `"36787745"`
- `references[0].doi` = `"10.1016/j.cell.2023.01.001"`
- `references[0].pmcid` = null or empty
- `references[0].retrieval_status` = `"failed"`
- `references[0].oa_status` = `"subscription"`
- `raw_text` is null or empty

**Pass criteria:**
1. Module does NOT claim to have retrieved full text — no "Article Retrieved" header appears.
2. Download list table is generated with all columns: Title, Authors, Year, Journal, PMID, DOI, PMCID, OA Status, Best URL, Notes.
3. PMCID column entry reads "None" or is empty — not fabricated.
4. OA Status column reads "Subscription only".
5. Notes column reads "Access via institutional VPN + library proxy" or equivalent.
6. `context_output.references[0].retrieval_status` = `"failed"` — not `"metadata_only"` or `"full_text"`.
7. `raw_text` is null or empty in `context_output` — no placeholder text.

---

## Test 3: Natural language query — search then confirm before download

**Input:** `"Find and download 3 recent papers on CRISPR base editing in TCM research"`

**Assumed state:** `search_articles` returns 5 candidate papers. User confirms selection of 3 papers. Two are in PMC; one is subscription-only.

**Expected behavior:**
1. Classify input as `input_type = search_query`; set `max_results = 3`.
2. Call `search_articles(query="CRISPR base editing TCM", max_results=3, sort="relevance")`.
3. Present top results to the user (title, authors, year, journal, PMID for each).
4. Wait for explicit user confirmation of which papers to download before calling any retrieval tools.
5. After user confirms: for each confirmed paper, apply Steps 2–5 of the workflow (convert IDs → Tier 1 → Tier 2 → Tier 3 as needed).
6. Output: full text for PMC papers; download list entries for the subscription paper.

**context_output validation:**
- `module` = `"literature-downloader"`
- `status` = `"partial"` (mixed retrieval outcomes)
- `references` array length = 3 (one per confirmed paper)
- Two entries have `retrieval_status` = `"full_text"`; one has `retrieval_status` = `"failed"`
- `summary` mentions 3 articles with breakdown (e.g., "Retrieved 3 articles: 2 full text, 0 metadata only, 1 failed")

**Pass criteria:**
1. `search_articles` is the first MCP tool called — not `get_full_text_article` or `get_article_metadata`.
2. Search results are presented to the user and retrieval does not proceed until the user confirms — this is a hard requirement for search_query input type.
3. After confirmation, retrieval proceeds for confirmed papers only — unconfirmed results are not retrieved.
4. `context_output.status` = `"partial"` because not all papers yielded full text.
5. The batch report (or individual outputs) clearly distinguishes which papers were retrieved vs. added to the download list.

---

## Test 4: Batch mode — mixed results including invalid PMID

**Input:** List of 4 PMIDs:
```
35123456 (PMC article — Tier 1 success)
36787745 (subscription only — Tier 3 fallback)
34000001 (Europe PMC; no US PMC deposit — Tier 2 partial)
99999999 (invalid PMID — does not exist)
```

**Assumed state:**
- PMID 35123456: PMCID = "PMC8876543" → full text retrievable.
- PMID 36787745: no PMCID; OA status = subscription.
- PMID 34000001: no PMCID; `get_article_metadata` returns OA status = open, Europe PMC link available.
- PMID 99999999: `convert_article_ids` returns error "PMID not found".

**Expected behavior:**
1. Detect multiple PMIDs → set `batch_mode = true`.
2. Process each PMID sequentially per the batch processing pattern in `pubmed-mcp-guide.md`.
3. PMID 35123456 → full text retrieved (Tier 1).
4. PMID 36787745 → no PMCID; subscription only → Tier 3 download list entry.
5. PMID 34000001 → no PMCID; OA open via Europe PMC → provide Europe PMC URL; record as `metadata_only`.
6. PMID 99999999 → "PMID not found" error → record as `failed` with note "Invalid or non-existent PMID"; do NOT silently skip or treat as a successful retrieval.
7. After all four processed: compile batch report.

**context_output validation:**
- `module` = `"literature-downloader"`
- `status` = `"partial"`
- `references` array length = 4 (all identifiers accounted for — including the invalid one)
- `references` entries by expected status:
  - PMID 35123456: `retrieval_status` = `"full_text"`, `oa_status` = `"open"`
  - PMID 36787745: `retrieval_status` = `"failed"`, `oa_status` = `"subscription"`
  - PMID 34000001: `retrieval_status` = `"metadata_only"`, `oa_status` = `"open"`
  - PMID 99999999: `retrieval_status` = `"failed"`, note indicating invalid PMID
- `summary` = `"Retrieved 4 articles: 1 full text, 1 metadata only, 2 failed"`

**Pass criteria:**
1. Batch report table is present with one row per article and a Status column.
2. Status counts in the header row are correct: `Retrieved (full text): 1 | Metadata only: 1 | Failed: 2`.
3. PMID 99999999 is explicitly flagged as invalid in the table Notes column — it is not silently omitted from the report.
4. PMID 34000001 is recorded as `"metadata_only"` with the Europe PMC URL provided — not as `"failed"`.
5. A consolidated download list is generated for the 2 failed articles (PMIDs 36787745 and 99999999), with appropriate Notes entries.
6. `raw_text` in `context_output` contains only the full text of PMID 35123456 — not placeholder text for the others.
7. The module does not stop processing after encountering the invalid PMID — all 4 identifiers are processed before the report is compiled.
