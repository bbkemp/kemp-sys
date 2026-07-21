---
name: corpus-intake
description: Sort a pile of mixed files dropped into corpus/_inbox/ into the right corpus/sources/<subject>/uploads/<class>/ folder (and notebook/research/ for buying-research material). Recursively scans subfolders, uses parent folder names as classification hints, and peeks at content (first PDF pages, sample photos) so subject naming reflects what the file actually is. Shows a routing plan, waits for OK, then moves. Auto-creates new subject skeletons when a new make/model is detected, auto-unzips archives, batches prompts for generic-named photos. Use when you have a stack of manuals, receipts, gear photos, and project files to drop into the personal corpus without manually sorting them.
---

# Corpus intake (personal)

Adapted from `tek-design-system/.claude/skills/corpus-intake/`. Turns "dump it all in one place" into routed corpus uploads. Drop anything into `corpus/_inbox/` — flat files, folders, zips — run `/corpus-intake`, confirm the plan, files land in the right `uploads/<class>/`.

This skill **only sorts and moves**. Processing (`/document-gear`, `/document-manual`) runs after. No conversion, no OCR, no transcription.

Flags (first arg only): `--dry-run` prints the plan and exits; `--strict` fails on ambiguity instead of asking.

## Hard rules

1. **Never silently misroute.** Every destination appears in the routing plan; the user says go before any `mv`. Ambiguous file → ask, don't guess.
2. **Corpus vs. notebook boundary is load-bearing.** Manufacturer manuals, spec sheets, receipts, and gear photos are corpus (`uploads/`). Comparison spreadsheets, roundups, and research drafts are notebook (`notebook/research/<YYYY-MM-DD>-<slug>/assets/`). Crossing this line rots the corpus.
3. **Privacy gate (kemp-sys is public).** Nothing in `_inbox/` gets committed regardless — but flag in the plan any file whose *processed output* would carry privacy risk: photos likely showing house exterior/street, receipts with address, anything with serial numbers on show. The flag reminds the downstream skill to apply the corpus README privacy rules.
4. **Auto-create new subject skeletons.** New make/model detected → scaffold `corpus/sources/<subject-id>/uploads/{photos,pdfs,transcripts,artifacts}/.gitkeep` before the move, listed in the plan.
5. **One file → one destination. Always `mv`, never copy.** After the run the inbox is empty (or holds only declined files).
6. **Quick content scan, not full processing.** Peek before naming: first 1–3 PDF pages, 2–4 sample photos from generic-named batches, header rows of spreadsheets. Bounded — cover and TOC, not chapters.
7. **Parent folder name is classification signal.** A file in `_inbox/Katana 100 stuff/` routes like a file named `katana-100-…`.
8. **Per-mv verify, continue-on-failure.** Confirm source gone + destination exists after each move; log failures and continue, never abort the batch.

## Classification

Two dimensions per file: **subject** and **class** (plus a notebook override).

### Subject detection

Filename + all parent folder names, case-insensitive. Folder hint wins ties.

| Match | Subject |
|---|---|
| A make/model token (`katana`, `strat`, `marlin`, `dewalt dcd791`, …) | `corpus/sources/<make>-<model>/` — kebab it; auto-create if missing |
| `pool`, pool-equipment brands (Hayward, Pentair, Polaris, …) | `corpus/sources/pool/` |
| `house`, appliance/HVAC/utility brands, room names | `corpus/sources/house/` — unless the appliance merits its own subject (has a manual + service history → ask) |
| `shed`, workshop/studio context | `corpus/sources/shed/` |
| A game-design slug or `playtest`/`rules` markers | `corpus/sources/game-<slug>/` |
| Two+ products, or `vs`/`comparison`/`roundup`/`which`/`shortlist` | **Notebook** → `notebook/research/<YYYY-MM-DD>-<slug>/assets/` |
| No subject marker anywhere | **Ask** — offer existing subjects as a numbered list + "new subject" + "skip" |

### Class detection

| Extension | Default class | Overrides |
|---|---|---|
| `.pdf` | `uploads/pdfs/` | `receipt`/`invoice`/`order` in name → still `pdfs/`, tag `receipt` in plan |
| `.png .jpg .jpeg .webp .heic .tiff` | `uploads/photos/` | — |
| `.docx .doc .vtt .srt .txt` | `uploads/transcripts/` | `manual`/`spec` → `uploads/artifacts/` (flag) |
| `.xlsx .csv .numbers` | `uploads/artifacts/` | `comparison`/`vs`/`roundup` → notebook route |
| `.md` | `uploads/artifacts/` | `research`/`roundup`/`ideas` → ask if it's a notebook draft |
| `.stl .3mf .dwg .dxf .ai .fig .sketch` | `uploads/artifacts/` | — |
| `.zip .tar.gz .7z .rar` | Offer unzip-and-reintake (extract to `_inbox/<stem>/`, delete archive, re-discover) | encrypted → ask, never prompt for password |
| Audio/video (`.m4a .mp3 .wav .mp4 .mov .webm .mkv`) | **Refused** — transcribe externally, re-intake the transcript | — |
| Executables, source code, disk images, lockfiles, `node_modules/.git/dist` paths | **Refused** — not corpus material | — |

Junk (`.DS_Store`, `__MACOSX/`, `._*`, `~$*`, `Thumbs.db`) → delete without asking. iCloud `*.icloud` stubs → never mv; report "force-download in Finder, re-run intake". Generic-named photo batches (3+ of `IMG_NNNN` etc.) with no folder hint → batch-ask the subject once, not per file.

## Process

1. **Discover:** `find corpus/_inbox/ -type f` minus junk patterns (delete junk in place). Empty inbox → report and exit.
2. **Scan:** bounded content peek per the table above; findings become the plan's `Why` column.
3. **Plan:** Markdown table — `Original path | Subject | Class | Destination | Why | Action` — grouped: auto-route, warnings (privacy flags, >500 MB files, iCloud stubs), new subject skeletons, archives to unzip, needs input, refused.
4. **Wait.** `go` executes; `skip <file>` holds back; row overrides accepted; `cancel` stops. `ask` rows need answers first (`--strict`: error instead).
5. **Execute:** skeletons first, then unzips (re-discover + merge), then moves with per-mv verify. Quote every path. Finish with `find corpus/_inbox/ -mindepth 1 -type d -empty -delete`.
6. **Report:** disposition table (`moved`/`skipped`/`failed`), `git status` output proving no untracked binaries, and next steps: photos → `/document-gear <subject>`, pdfs → `/document-manual <subject> <file>`, new skeletons → commit the `.gitkeep`s.

## Out of scope

Format conversion, OCR, transcription, PDF unlock, curation decisions, `index.md` regeneration (processing skills own that), reverse moves.

## See also

- [`corpus/README.md`](../../../corpus/README.md) — layout, subject naming, privacy rules, corpus-vs-notebook boundary.
- [`document-gear`](../document-gear/SKILL.md), [`document-manual`](../document-manual/SKILL.md) — downstream processing.
- Tek original: `tek-design-system/.claude/skills/corpus-intake/SKILL.md` — richer edge-case tables (duplicates, symlinks, long filenames); its behaviors apply here unchanged.
