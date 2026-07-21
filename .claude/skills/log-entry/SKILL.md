---
name: log-entry
description: Append a dated entry to a subject's event stream in corpus/sources/<subject>/logs/ — pool chemistry readings, bike or guitar maintenance, house repairs, game playtest sessions, shed projects. Creates the stream file with locked frontmatter if it doesn't exist. Append-only — never rewrites or regenerates existing entries. Use whenever Bryan reports something happened or was measured: "logged the pool numbers", "changed the strings", "playtested shipwrights last night".
---

# Log entry

The append-only class the Tek corpus doesn't have. Personal life is a stream of events with no re-runnable source, so logs are journals: one file per stream, newest entry first, entries never edited after commit.

## Streams

One file per recurring event type, per subject. Common streams:

| Subject | Stream file | Entry payload |
|---|---|---|
| `pool` | `logs/chemistry.md` | FC, CC, pH, TA, CH, CYA, salt, water temp — whichever were measured |
| `pool` | `logs/maintenance.md` | Filter cleans, part swaps, chemical additions with amounts |
| `house` | `logs/maintenance.md` | Repairs, filter changes, service visits, warranty events |
| Any gear/bike | `logs/maintenance.md` | Strings/tires/pads changed, setup adjustments, repairs, mods |
| `game-<slug>` | `logs/playtests.md` | Date, players, duration, what broke, what worked, rule changes prompted |
| `shed` | `logs/projects.md` | Build sessions, what got done, materials used |

New stream types are fine — the stream name should describe the event type, not the date.

## Hard rules

1. **Append-only.** Never rewrite, reorder, or "clean up" existing entries. Corrections are new entries referencing the old date. No skill regenerates log files.
2. **Newest first.** New entries go directly under the frontmatter block.
3. **Record, don't interpret.** What happened, what was measured, what was changed. "The pH keeps drifting, maybe replace the cell" is notebook material — link it, don't inline it.
4. **First entry locks the stream's field format.** Later entries in the same stream carry the same fields (empty ones omitted, new fields appended — never renamed).
5. **Real dates only.** The entry date is when the event happened, stated by Bryan — not today's date assumed. If ambiguous, ask.
6. **Privacy:** no vendor invoice numbers, no addresses, no serials. Cost of a service visit is fine.

## Format

Stream file created on first use:

```yaml
---
provenance: observed
class: log
subject: <subject-id>
domain: <domain>
stream: <stream-name>
applies_to: [<subject-id>]
---
```

Entry template (fields vary by stream; locked by the stream's first entry):

```markdown
## 2026-07-21 — <one-line summary>

- **What:** <event / work done / readings>
- **Readings:** FC 4.5 · pH 7.6 · TA 80 · CYA 70          (chemistry-style streams)
- **Parts / materials:** <what was used, consumed, replaced>
- **Outcome / follow-up:** <done, or what's pending>
- **Refs:** [rear-panel](../hardware/rear-panel.md), receipt in uploads/pdfs/
```

Keep entries terse — a log line, not an essay. Multi-paragraph narrative (a playtest debrief with design implications) splits: the observed facts here, the design thinking in `notebook/` or a `design/` update.

## Process

1. Identify subject + stream from what Bryan said; create `logs/` and the stream file (frontmatter above) if missing.
2. Draft the entry from his report. Only what he stated — no inferred values. Ask one question if a load-bearing field is missing (date, or which unit for a reading).
3. Insert under the frontmatter, above the previous newest entry.
4. Update the subject `index.md` log-stream row (entry count + latest date), or run `/refresh-index <subject>`.

## See also

- [`corpus/README.md`](../../../corpus/README.md) — the append-only exception to idempotence.
- [`refresh-index`](../refresh-index/SKILL.md).
