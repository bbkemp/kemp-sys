# Corpus

A structured-markdown corpus of Bryan's physical world and personal projects — one folder per *subject* (a guitar, an amp, the pool, the house, a bike, a board-game design) under [`sources/`](./sources/), with gear views, manuals, maintenance logs, and authored designs all in a locked markdown format.

Direct adaptation of the Tek Design System corpus (`tek-design-system/corpus/`) — same discipline, personal domains. Where a convention isn't specified here, the Tek corpus README is the reference; deliberate differences are called out inline.

**Corpus vs. retrieval.** The corpus is the *asset* — the durable markdown. The planned kemp-sys MCP endpoint ([docs/corpus-mcp-plan.md](../docs/corpus-mcp-plan.md)) is one *consumer* of it, alongside Claude Code reading files directly and plain grep. This folder holds the corpus, not retrieval code.

Downstream uses:

1. Any AI session can answer "what strings does the Strat take", "what was the pool's CYA last month", "what did I decide about the game's combat loop" from records instead of memory.
2. Feed the kemp-sys MCP endpoint when it ships — one secret URL, queryable from any MCP client.

## ⚠ Privacy — this repo is public

kemp-sys is a **public** repo. Until that changes, these rules are load-bearing:

- **Never commit:** home address or anything geolocating the house (visible street signs, house numbers, plates in photo backgrounds), serial numbers, alarm/network/lock details, purchase prices tied to identifiable high-value items, names of family members.
- Profile fields that would hold those values write `(private)` instead — the real value lives in local-only `uploads/notes/` or a password manager, not in git.
- Photos get checked for background exposure before the downscale is committed, same care as the "no untracked binaries" check.
- **The clean fix is flipping kemp-sys private** (or splitting the corpus to a private repo). This section exists because that decision hasn't been made yet; when it is, update this section in the same PR.

## Layout

**Subjects are folders.** A subject is anything worth querying about later — the working test: *it has a manual, a serial plate, a maintenance history, or it's a project with its own artifacts.* A specific guitar, an amp, a pedal worth tracking, the pool (as a system), the house (as a system), the shed, a bike, a gadget, a board-game design. Consumables and small accessories are not subjects — they appear as log entries or profile fields of their parent subject.

Domains group subjects **in frontmatter, not folders**: `music-gear`, `shed`, `gadgets`, `games`, `bikes`, `pool`, `house`, `design-architecture`, `hobby` (catch-all). Cross-subject joins happen at retrieval time via `domain:` and `applies_to:` frontmatter — never via folder hierarchy.

```
corpus/
├── _inbox/                        drop zone for unsorted assets — routed by /corpus-intake
└── sources/
    └── <subject-id>/              e.g. pool/, boss-katana-100/, game-<slug>/
        ├── uploads/               local-only dump zone — gitignored
        │   ├── photos/            gear, spaces, serial plates, work-in-progress shots
        │   ├── pdfs/              manuals, spec sheets, install guides, receipts
        │   ├── transcripts/       any text capture (voice notes transcribed, etc.)
        │   └── artifacts/         CAD, print files, spreadsheets, anything else
        ├── profile.md             the fact sheet: make/model, acquired, config, location
        ├── hardware/              one .md + downscaled image per distinct view (document-gear)
        ├── docs/<doc-id>/         chunked manual / guide markdown (document-manual)
        ├── logs/                  append-only dated event streams (log-entry)
        ├── design/                authored-work canon — game rules, build plans (by hand)
        └── index.md               cross-asset index (refresh-index)
```

Not every subject has every folder. The pool has heavy `logs/` and `docs/`; a pedal might be `profile.md` + one hardware view; a game design is mostly `design/` + playtest logs.

**Audio/video recordings are refused at intake.** Transcribe externally first (Whisper etc.), then intake the transcript.

## Subject naming

Kebab-case, specific enough to survive owning two of something:

| Domain | Pattern | Examples |
|---|---|---|
| music-gear | `<make>-<model>` | `boss-katana-100`, `fender-player-strat` |
| bikes | `<make>-<model>` | `trek-marlin-7` |
| gadgets / shed tools | `<make>-<model>` or plain name | `dewalt-dcd791`, `label-printer` |
| pool / house / shed | the system itself | `pool`, `house`, `shed` |
| games (creations) | `game-<slug>` | `game-shipwrights` |
| design-architecture | collection or project name | `design-library`, `shed-studio-remodel` |

## Workflow

1. Drop raw inputs into the right `uploads/<class>/` folder, or dump everything into `corpus/_inbox/` and run `/corpus-intake`.
2. Run the matching processing skill: `/document-gear` for photos, `/document-manual` for PDFs, `/log-entry` for events as they happen.
3. Skill produces, per asset: a downscaled reference (max 1600 px long edge for images) in the class output folder, plus structured markdown with frontmatter.
4. Run `/refresh-index` (or let the skill do it) so `index.md` reflects reality.

Markdown is the retrieval payload. PDFs, raw photos, and other binaries stay in `uploads/`, local-only.

## Local hygiene — committed vs. local-only

| Path | Committed? | Why |
|---|---|---|
| `sources/*/uploads/` | **No** (gitignored) | Raw photos, PDFs, receipts are large, privacy-sensitive, and add no retrieval value once their markdown is extracted. |
| `sources/*/profile.md`, `hardware/*.md`, `docs/**`, `logs/*.md`, `design/*.md` | Yes | The retrieval payload. |
| `sources/*/hardware/*.{jpg,png,webp}` | Yes | Downscaled reference image, paired 1:1 with its markdown — after the privacy check above. |
| `sources/*/index.md` | Yes | Generated cross-asset index. |

After an asset is processed, the original in `uploads/` can be deleted locally — the markdown + downscaled reference are the artifact. (Keep receipts and manuals somewhere, just not in git.)

## Provenance — three values

Every markdown artifact carries a `provenance:` frontmatter key. The Tek corpus has two values; the personal corpus needs a third, because Bryan's own creations are canonical artifacts, not analysis.

| `provenance:` | Meaning | Trust posture | Lives in |
|---|---|---|---|
| `observed` | As-is record of a real artifact or event — a gear view, a manual chunk, a serial-plate transcription, a chemistry reading, a service done. Verifiable against its source. | High — system of record. Errors are transcription errors, fixable against the source. | `corpus/sources/**` (profiles, hardware, docs, logs) |
| `authored-work` | Bryan's own creations — game rules, component lists, build plans, remodel designs. The file **is** the canonical artifact; there is no external source to check it against. Durable; versioned by git. | Canonical for what it defines. Disagreement with an `observed` playtest log is a *design decision to make*, not an error to correct. | `corpus/sources/<subject>/design/**` |
| `authored-analysis` | Interpretation — gear-buying research, comparisons, "should I re-plumb the pool" essays, design critiques. May contain inference and error. | Provisional — a starting position. When it disagrees with `observed`, observed wins. | `notebook/**` — never inside `corpus/` |

Rules carried over from Tek verbatim: never silently move an `authored-analysis` claim into an `observed` file (re-derive from the artifact); `authored-analysis` files carry `authored_by:` + `authored_date:` and open with a visible **"Authored analysis — not corpus"** banner. See [notebook/README.md](../notebook/README.md).

## Corpus vs. notebook

Same boundary as Tek's corpus-vs-audits split. The corpus is the as-is record: durable, write-once (logs append-only). The notebook is interpretation: dated, disposable, cheap to regenerate.

| | Corpus (here) | Notebook (`notebook/`) |
|---|---|---|
| Lifespan | Durable | Snapshot, disposable |
| Triggered by | Artifact acquired / event happened / design decided | A question, a purchase decision, an idea |
| Content | Observation + canon: specs, views, readings, rules | Research, comparisons, opinions, drafts |
| Example | `pool/logs/chemistry.md` entry | `notebook/research/2026-07-21-compressor-pedal-roundup/` |

Buying-research is the classic trap: the *roundup* is notebook; once a pedal is bought, its *profile and manual* become corpus.

## Logs — the append-only exception

Tek's corpus is write-once/regenerate-from-uploads. Personal life is a stream of events with no re-runnable source, so `logs/` breaks idempotence deliberately:

- One file per stream: `pool/logs/chemistry.md`, `pool/logs/maintenance.md`, `fender-player-strat/logs/maintenance.md`, `game-shipwrights/logs/playtests.md`.
- Entries are **append-only**, newest first, one `## YYYY-MM-DD — <summary>` section each, with domain-appropriate structured fields (chemistry readings, parts replaced, playtest outcomes).
- Never regenerate or rewrite a log file. Corrections are new entries referencing the old one.
- `provenance: observed` — a log records what actually happened or was measured.

The `/log-entry` skill owns the format; the first entry in each stream locks it.

## Markdown format — canonical-lock rule

Same mechanism as Tek: **the first processed asset of each class becomes the canonical format reference**, and every subsequent asset mirrors its frontmatter shape and body section order exactly. Each skill names where its canonical lives once one exists (the skill's template is the spec until then). Class-specific fields extend the base schema, never replace it.

Base frontmatter every content chunk opens with:

```yaml
---
provenance: observed | authored-work
class: profile | hardware-view | doc-chunk | log | design
subject: <subject-id>
domain: music-gear | shed | gadgets | games | bikes | pool | house | design-architecture | hobby
applies_to: [<subject-id>, …]
---
```

No design-opinion or should-I-buy content inside corpus chunks — that's notebook material.

## Idempotence

Every `document-*` skill is idempotent: re-running regenerates output from the current state of `uploads/`. Hand-edits to generated files are lost on re-run — fix the source instead, or accept the file as hand-maintained and stop re-running it. `logs/` and `design/` are exempt: append-only and hand-authored respectively; no skill regenerates them.

## Process completion — definition of done

A processed asset is ready to commit when:

- [ ] Markdown committed to `<subject>/<class-folder>/<id>.md` with correct `provenance:` and `domain:`
- [ ] Paired downscaled image committed (hardware views) — labels legible at 100% zoom, **privacy check passed**
- [ ] `Confidence notes` substantive; nothing fabricated — anything not derivable from the source is flagged
- [ ] Cross-references resolve to real files
- [ ] `index.md` regenerated and the entry exists
- [ ] `git status` shows no untracked binaries (uploads correctly gitignored)

## Undo and recovery

The corpus is markdown — every change is recoverable via git. Bad skill output: edit in place or `git checkout HEAD -- <path>` and re-run with corrected inputs. Originals stay in `uploads/` (local-only) so nothing assumes one-shot processing. There is no "undo intake" — re-route by `mv` or drop back into `_inbox/`.

## Scaling notes

Flat `sources/` is fine to ~50 subjects; domains stay in frontmatter, so resist vendor/domain subfolders until browsing friction is concrete. Log streams that exceed a few hundred entries can split by year (`chemistry-2026.md`) — a retrieval-time join via frontmatter, not a format change.

## Read order — touching corpus work

1. This file
2. The SKILL.md for the class you're working on: [`corpus-intake`](../.claude/skills/corpus-intake/SKILL.md), [`document-gear`](../.claude/skills/document-gear/SKILL.md), [`document-manual`](../.claude/skills/document-manual/SKILL.md), [`log-entry`](../.claude/skills/log-entry/SKILL.md), [`refresh-index`](../.claude/skills/refresh-index/SKILL.md)
3. The canonical format reference the skill names (once one exists)
4. [`notebook/README.md`](../notebook/README.md) — the corpus-vs-notebook boundary
5. [`docs/corpus-mcp-plan.md`](../docs/corpus-mcp-plan.md) — the retrieval endpoint plan
