# Open Access Source Patterns

Loaded by literature-downloader during Tier 2 retrieval (Step 4 of the workflow). Provides information about open access source patterns and how to identify and use publisher OA portals. Reference this file when PMC full-text retrieval fails, to determine whether an alternative OA route exists before falling back to a download list.

---

## Tier 1 Source: PubMed Central (PMC)

- **Scope:** NIH-funded research (mandatory deposit requirement), plus articles from journals with PMC deposit agreements. Largest open-access full-text repository for biomedical literature.
- **Identification:** Article has a PMCID in the format PMC + digits (e.g., PMC9876543). PMCID is distinct from PMID — do not confuse them.
- **Access via MCP:** Call `get_full_text_article` with the PMCID. See `pubmed-mcp-guide.md` for format requirements.
- **Key note:** Having a PMCID does not guarantee that full text is retrievable via MCP — some early deposits are metadata-only. If `get_full_text_article` returns no body text, treat as Tier 2.

---

## Tier 2 Sources: Alternative Open Access Routes

### Europe PMC

- **Scope:** Articles funded by European research funders (Wellcome Trust, MRC, BBSRC, and other cOAlition S members). Significant overlap with PubMed; some articles deposited here are not in US PMC.
- **Identification:** Article metadata may include "Europe PMC" in available links, or funder acknowledgement from a European body.
- **Access:** REST API at `https://europepmc.org/RestAPI` — not directly available via PubMed MCP tools. Provide the direct article URL to the user: `https://europepmc.org/article/MED/[PMID]`.

### bioRxiv / medRxiv (Preprints)

- **Identification:** DOI prefix `10.1101/`. medRxiv is health sciences; bioRxiv is life sciences broadly.
- **Access:** Direct URL pattern: `https://www.biorxiv.org/content/[DOI]` or `https://www.medrxiv.org/content/[DOI]`.
- **Important:** Preprints are not peer-reviewed. Always include a note when citing or delivering preprint content: "This is a preprint and has not undergone peer review."

---

## Publisher OA Portals

Use DOI prefix to identify the publisher, then apply the access pattern.

| Publisher | DOI Prefix | Access Pattern | Notes |
|-----------|-----------|----------------|-------|
| PLOS (all journals) | 10.1371/ | `https://journals.plos.org/plos[journal]/article?id=[DOI]` | Fully OA; all content freely available |
| BioMed Central | 10.1186/ | `https://[journal].biomedcentral.com/articles/[DOI]` | Fully OA publisher |
| Frontiers | 10.3389/ | `https://www.frontiersin.org/articles/[DOI]/full` | Fully OA publisher |
| eLife | 10.7554/ | `https://elifesciences.org/articles/[article-id]` | Fully OA; article ID from DOI suffix |
| PeerJ | 10.7717/ | `https://peerj.com/articles/[article-id]` | Fully OA publisher |
| Wiley Open Access | 10.1002/ or 10.1111/ | Check OA status in metadata; not all Wiley articles are OA | OA status varies by article — verify via `get_article_metadata` |
| Nature Portfolio OA | 10.1038/ | Check OA status in metadata; Nature Communications and Scientific Reports are fully OA | Nature and Nature Medicine are subscription; subjournal matters |
| Springer Open | 10.1007/ | Check OA status in metadata | Hybrid publisher; OA status per-article |
| Oxford University Press | 10.1093/ | Check OA status in metadata | Hybrid publisher; some journals fully OA (e.g., Nucleic Acids Research) |
| Cell Press (Elsevier) | 10.1016/ | Check OA status in metadata | Subscription by default; Cell Reports and iScience are OA |

**Rule for hybrid publishers (Wiley, Springer, Nature, OUP, Elsevier):** Always call `get_article_metadata` to confirm OA status. Do not assume OA from the publisher name alone. The metadata `oa_status` field is the authoritative source.

---

## Fallback Download List Format

When Tier 1 (PMC) and Tier 2 (publisher OA) both fail, generate this table for the user:

| Title | Authors | Year | Journal | PMID | DOI | PMCID | OA Status | Best URL | Notes |
|-------|---------|------|---------|------|-----|-------|-----------|----------|-------|

**Column guidance:**
- **Best URL:** Use `https://doi.org/[DOI]` as the default. If a PubMed page URL is more accessible, use `https://pubmed.ncbi.nlm.nih.gov/[PMID]/`.
- **Notes:** For subscription articles, write "Access via institutional VPN + library proxy". For retracted articles, write "RETRACTED — do not cite". For preprints, write "Preprint — not peer reviewed".

---

## What This Module Will NOT Do

- Access Sci-Hub, LibGen, or similar services that circumvent copyright controls.
- Bypass publisher paywalls or attempt to retrieve subscription content without authentication.
- Claim to have retrieved full text when only metadata or an abstract was obtained.
- Fabricate or hallucinate article content when retrieval fails.
- Provide access to articles flagged as retracted without prominently noting the retraction status.
