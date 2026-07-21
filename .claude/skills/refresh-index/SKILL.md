---
name: refresh-index
description: Regenerate corpus/sources/<subject>/index.md by walking every .md file in the subject and rebuilding the cross-asset index from frontmatter. Use after processing skills run, after merging parallel changes, or any time the index drifts from what's on disk. Idempotent. --check mode reports drift without writing (future CI gate). Adapted from Tek's refresh-index skill.
---

# Refresh index

Rebuilds a subject's `index.md` from the frontmatter of every markdown file under it. The index is **generated, navigational, and carries no frontmatter** — it inherits `observed` by location and is never hand-edited (edits are lost on the next run).

Usage: `/refresh-index <subject>` for one subject, `/refresh-index --all` for every subject under `corpus/sources/`, `--check` (combinable) to diff against the current index and report drift without writing.

## Process

1. Walk `corpus/sources/<subject>/**/*.md` excluding `index.md`, `_index.md`, and anything under `uploads/`.
2. Parse each file's frontmatter (`class`, ids, titles; for logs also count `## YYYY-MM-DD` entries and capture the newest date).
3. Write `index.md`:

```markdown
# <subject-id> — index

<one-line subject summary, taken from profile.md's Summary if present>

## Profile
[profile.md](profile.md) — <make> <model>, <status>

## Hardware views
| part_id | title | view |
|---|---|---|
| [rear-panel](hardware/rear-panel.md) | Rear panel | rear |

## Docs
| doc_id | title | chunks |
|---|---|---|
| [katana-100-owners-manual](docs/katana-100-owners-manual/_index.md) | Owner's Manual | 8 |

## Logs
| stream | entries | latest |
|---|---|---|
| [maintenance](logs/maintenance.md) | 12 | 2026-07-18 |

## Design (authored-work)
| file | title |
|---|---|
| [rules.md](design/rules.md) | Core rules v-current |
```

Omit sections with no content. Every path must resolve — a broken link means a file was moved without its references; fix the reference, don't drop the row.

4. `--check`: compare the regenerated content to the committed `index.md`; exit non-zero with a diff summary if they differ. This is the future CI gate (mirrors Tek's).

## Rules

- Idempotent — same inputs, same output, safe to run any time.
- Never invent summary text beyond what frontmatter/profile provide.
- If frontmatter is malformed in a source file, report the file and skip it — don't guess its row.
