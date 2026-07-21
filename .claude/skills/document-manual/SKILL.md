---
name: document-manual
description: Process a manual, install guide, or spec sheet (PDF) into chunked, cross-linked markdown for the personal corpus. Use when given a PDF at corpus/sources/<subject>/uploads/pdfs/. Produces _index.md plus one .md per top-level section under corpus/sources/<subject>/docs/<doc-id>/, and back-updates the Manual references section of any hardware view the chunks relate to. Adapted from Tek's document-pdf skill.
---

# Document manual

Chunks a PDF into retrieval-sized markdown. Adapted from `tek-design-system/.claude/skills/document-pdf/` — same shape: `_index.md` + one chunk per top-level heading, verbatim-faithful, cross-linked.

**Canonical-lock:** first processed manual chunk becomes the canonical format reference; mirror it thereafter. Template below is the spec until then.

## Inputs

A PDF at `corpus/sources/<subject>/uploads/pdfs/<file>.pdf`. Optional `--doc-id <kebab>` (default: kebab of the doc title, e.g. `katana-100-owners-manual`).

## Hard rules

1. **Chunk by the document's own structure** — one `.md` per top-level section (or per chapter for big manuals), targeting retrieval-sized chunks. Never one giant file; never per-page confetti.
2. **Verbatim over paraphrase.** Specs, procedures, warnings, and ratings are transcribed exactly. Summarize only in the chunk's one-line frontmatter `summary:`; the body stays faithful to the source.
3. **Assume a text layer.** Scanned-image PDFs need external OCR first; report and stop rather than transcribing from page images at length.
4. **The PDF stays in `uploads/`, gitignored.** Markdown is the committed artifact. Note the source filename + revision/date in `_index.md`.
5. **Privacy gate:** receipts processed as docs drop card numbers, addresses, and order numbers — keep item, date, vendor, warranty terms; price is fine unless the corpus README says otherwise for that item.
6. **Cross-link, both directions.** Chunks covering a physical control/port declare `related_views: [<view-id>]`; back-update that hardware view's `## Manual references` with a link to the chunk in the same run.

## Process

1. Read the PDF's cover + TOC (Read tool, `pages` parameter). Derive `doc-id`, title, revision, and the chunk plan (list of top-level sections → chunk filenames).
2. Show the chunk plan (section → file) briefly, then process section by section.
3. Write `corpus/sources/<subject>/docs/<doc-id>/<section-id>.md` per section:

```yaml
---
provenance: observed
class: doc-chunk
subject: <subject-id>
domain: <domain>
doc_id: <doc-id>
doc_title: <as printed>
section_id: <kebab>
section_title: <as printed>
source_pages: <e.g. 12-18>
summary: <one line>
applies_to: [<subject-id>, …]   # a manual covering a product family lists every owned unit
related_views: []
---
```

Body: `# <section_title>` → faithful transcription (headings demoted one level, tables as markdown tables, procedures as numbered lists, warnings kept with their ⚠ context) → `## Confidence notes` (illegible figures, tables too complex to transcribe — pointed at `source_pages` instead of silently dropped).

4. Write `_index.md`: doc title, source filename, revision/date, and a table of every chunk (`section_id | title | pages`). Navigational — no frontmatter.
5. Back-update `related_views` targets' `## Manual references` sections.
6. Update the subject `index.md` (or `/refresh-index <subject>`).

## Idempotence

Re-running regenerates the whole `docs/<doc-id>/` from the PDF. Hand-edits to chunks are lost — fix at the source or don't re-run. A revised manual (new firmware/edition) gets a **new** `doc-id` suffix (`…-rev-b`) rather than overwriting, if the old revision still matters; otherwise regenerate in place.

## See also

- [`corpus/README.md`](../../../corpus/README.md) — layout, applies_to semantics.
- [`document-gear`](../document-gear/SKILL.md) — the views these chunks pair to.
- Tek original: `tek-design-system/.claude/skills/document-pdf/SKILL.md`.
