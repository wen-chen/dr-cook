# PubMed MCP Tool Reference Guide

Loaded by literature-downloader during the retrieval workflow. Documents available PubMed MCP tools, their parameters, expected return structures, and error handling patterns. Consult this file before making any PubMed MCP tool call.

---

## Available Tools

### `search_articles`

**Purpose:** Search PubMed by keyword, author, MeSH term, or Boolean query.

**Key parameters:**
- `query` (string, required) — Search terms; supports PubMed Boolean syntax (AND, OR, NOT), field tags ([ti], [au], [mh]), and date filters.
- `max_results` (integer, default: 20) — Number of results to return.
- `sort` (`relevance` | `date`) — Sort order for results.

**Returns:** List of articles, each with: PMID, title, authors, abstract, year, journal name.

**Use when:** User provides a topic description, natural language query, or article title; or when finding a PMID from a title.

---

### `get_article_metadata`

**Purpose:** Retrieve full metadata for a specific article by PMID.

**Key parameters:**
- `pmid` (string, required) — PubMed ID as a string (e.g., "35123456").

**Returns:** Title, authors, abstract, MeSH terms, publication types, DOI, PMCID (if available), OA status, available links (publisher, PMC, Europe PMC).

**Use when:** You have a PMID and need OA status, DOI, PMCID, or full metadata for retrieval path determination or download list population.

---

### `get_full_text_article`

**Purpose:** Retrieve full text of an article from PubMed Central (PMC).

**Key parameters:**
- `pmcid` (string, required) — PubMed Central ID in the format "PMC" followed by digits (e.g., "PMC9876543"). Do NOT pass a raw PMID.

**Returns:** Full article text in structured format: title, abstract, section headings, body text, and reference list.

**Important:** Only works for PMC-deposited articles; publisher-only OA articles return an error. Obtain PMCID via `get_article_metadata` or `convert_article_ids` first — do not guess. On error "Article not available in PMC", fall back to Tier 2 or Tier 3.

**Use when:** You have a confirmed PMCID and need full text.

---

### `convert_article_ids`

**Purpose:** Convert between PMID, PMCID, and DOI identifiers.

**Key parameters:**
- `ids` (list of strings, required) — One or more identifiers to convert. Can be mixed types in a single call.
- `id_type` (`pmid` | `pmcid` | `doi`) — The type of the input identifiers.

**Returns:** Mapped identifiers for each input — PMID, PMCID, and DOI where available. Unmappable identifiers are flagged.

**Use when:** User provides a DOI and a PMCID is needed for full-text retrieval; or to confirm PMCID existence from a PMID.

---

### `find_related_articles`

**Purpose:** Find PubMed articles similar to a seed article based on content similarity.

**Key parameters:**
- `pmid` (string, required) — PMID of the seed article.
- `max_results` (integer, default: 10) — Number of related articles to return.

**Returns:** List of related articles with PMID, title, authors, year, and relevance score.

**Use when:** User wants to expand a literature set from a known paper, or when a search yields too few results.

---

## Error Handling Patterns

| Error | Likely Cause | Recommended Response |
|-------|-------------|---------------------|
| "Article not in PMC" or "Article not available in PMC" | Article not deposited in PMC; subscription-only journal | Proceed to Tier 2: call `get_article_metadata` and check publisher OA status via `oa-sources.md` |
| "PMID not found" | PMID does not exist, has been retracted, or is malformed | Call `get_article_metadata` to verify; if retracted, report retraction notice to user; do not silently skip |
| "Invalid PMCID format" | PMCID passed without "PMC" prefix, or raw PMID passed instead | Reformat as "PMC" + digits; re-call; if source was a PMID, call `convert_article_ids` first |
| "MCP connection failed" or no response | PubMed MCP server unavailable | Fall back: provide a PubMed web URL (https://pubmed.ncbi.nlm.nih.gov/[pmid]); generate download list manually from any known metadata |
| "Rate limit exceeded" | Too many API calls in rapid succession during batch mode | Process remaining identifiers in smaller batches of 5; add brief pause between groups |

---

## Batch Processing Pattern

When `batch_mode = true`, apply this sequence for each identifier:

```
For each identifier in list:
  1. convert_article_ids(ids=[identifier], id_type=<detected type>)
     → obtain PMID and PMCID
  2. get_full_text_article(pmcid=PMCID)
     → if success: record retrieval_status = "full_text"
     → if error ("Article not in PMC"): proceed to step 3
  3. get_article_metadata(pmid=PMID)
     → check OA status and available links
     → if publisher OA link found: record retrieval_status = "metadata_only", report URL
     → if subscription only: record retrieval_status = "failed", record DOI for download list
  4. After all identifiers: compile batch report with counts and per-article status table
```

Record each outcome immediately. Do not wait until all articles are processed to assess errors — an early failure should not prevent retrieval of subsequent articles.
