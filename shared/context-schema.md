# Dr. Cook Context Output Schema

## Purpose

This file defines the `context_output` data contract used by all 17 Dr. Cook modules. It is loaded by the main router (`SKILL.md`) during pipeline orchestration to document how structured data flows between sub-skills. Without a shared schema, each module would need to re-collect user parameters and could not build on prior modules' findings. This contract solves that problem by specifying exactly which fields each module produces and which fields it may consume from upstream.

## JSON Schema

```json
{
  "module": "string — name of the module that produced this output",
  "timestamp": "ISO-8601 — when this output was produced",
  "domain": "tcm | bioinformatics | clinical | pharmacology",
  "target_journal": "string | null — target journal name if known",
  "language": "en | zh — primary working language",
  "output_format": "text | markdown | latex | docx — defaults to markdown",
  "summary": "string — 100-200 word synthesis of this module's work",
  "key_findings": ["string — list of key conclusions or research questions"],
  "references": [
    {
      "pmid": "string | null",
      "doi": "string | null",
      "title": "string",
      "authors": "string",
      "year": "integer"
    }
  ],
  "raw_text": "string — primary text output (manuscript section, proposal, etc.)",
  "artifacts": ["filepath — paths to generated files"],
  "parameters": "object — all parameters collected by this module (passed downstream)",
  "status": "success | partial | failed",
  "error_message": "string | null — populated if status is partial or failed"
}
```

## Field Semantics

| Field | Written by | Read by | Notes |
|---|---|---|---|
| `summary` | literature-reviewer, research-gap-finder, any summarizing module | grant-writer, cover-letter-writer, downstream modules | 100-200 words |
| `key_findings` | literature-reviewer, research-gap-finder | paper-writer, grant-writer, cover-letter-writer | List of strings |
| `references` | literature-reviewer, citation-checker | paper-writer, grant-writer, citation-checker | Structured list |
| `raw_text` | paper-writer, grant-writer, rebuttal-writer, cover-letter-writer, translation modules | english-polisher, chinese-polisher, citation-checker | Polishing modules overwrite this field |
| `parameters` | every module | every downstream module | Prevents re-asking user for same info |

## Context Transfer Rules

1. **Parameter inheritance:** Downstream modules check `context_output.parameters` first. If a required parameter is already present, skip asking the user.
2. **Content passing:** `raw_text` and `key_findings` from the most recent upstream module are available as "known material" in the downstream module's context.
3. **Status propagation:** If upstream `status: failed`, the router pauses the pipeline and asks the user to skip or retry before continuing. If `status: partial`, the router proceeds but warns the user that downstream quality may be affected.

## Pipeline Field Dependency Map

**Grant pipeline:** literature-reviewer → research-gap-finder → grant-writer

| Module | Writes | Reads |
|---|---|---|
| literature-reviewer | summary, key_findings, references | — |
| research-gap-finder | summary (gaps), key_findings (questions) | key_findings, references |
| grant-writer | raw_text | summary, key_findings, references, parameters.domain |

**Submission pipeline:** paper-writer → citation-checker → english-polisher → cover-letter-writer

| Module | Writes | Reads |
|---|---|---|
| paper-writer | raw_text, parameters.section, parameters.manuscript_type | — |
| citation-checker | summary (issues), references (corrected) | raw_text, references |
| english-polisher | raw_text (polished), summary (changes) | raw_text |
| cover-letter-writer | raw_text | summary, target_journal, domain, key_findings |

**Review pipeline:** paper-reviewer → english-polisher → citation-checker

| Module | Writes | Reads |
|---|---|---|
| paper-reviewer | summary (checklist report), raw_text (annotated) | — |
| english-polisher | raw_text (polished) | raw_text |
| citation-checker | summary (issues), references (corrected) | raw_text, references |
