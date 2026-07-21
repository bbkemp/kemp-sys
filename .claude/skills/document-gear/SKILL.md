---
name: document-gear
description: Document a physical thing — guitar, amp, pedal, bike, power tool, pool equipment, gadget — from photos in corpus/sources/<subject>/uploads/photos/. Produces one .md + downscaled image per distinct view under corpus/sources/<subject>/hardware/, and creates or updates the subject's profile.md fact sheet. Use after photos land via /corpus-intake. Twin of Tek's document-hardware skill with a personal-gear anatomy.
---

# Document gear

Turns photos of a physical thing into structured per-view markdown plus a subject fact sheet. Adapted from `tek-design-system/.claude/skills/document-hardware/` — same locked-observation pattern; the anatomy is knobs, jacks, ports, components, wear, and serial plates instead of instrument bezels.

**Canonical-lock:** the first processed view becomes the canonical format reference; every later view (any subject) mirrors its frontmatter shape and body section order exactly. Until one exists, the template below is the spec. Once processed, name the canonical here in a follow-up edit.

## Inputs

Photos in `corpus/sources/<subject>/uploads/photos/`. Optional: `--view <front|rear|full|detail-<feature>|serial-plate>`, `--photo <filename>`.

## Hard rules

1. **Format is locked** once a canonical exists.
2. **Confidence over completeness.** Uncertain labels, model variants, or part identifications go in `## Confidence notes`, never guessed. Charter Rule 10 applies: gear facts stated as fact must be verified against the manufacturer's page — cite the URL in Confidence notes when used.
3. **One `.md` per distinct view, not per photo.** Multiple angles of the same face → one file; clearest photo is canonical.
4. **`uploads/` is gitignored.** Downscaled reference (max 1600 px long edge) goes in `hardware/`; raw photos never committed.
5. **Privacy gate — kemp-sys is public.** Before committing any downscaled image: no house exterior/street context, no readable serial numbers, no family members, no security details in frame. A serial-plate view gets transcribed to `(private)` in markdown and its image is **not committed** while the repo is public — note this in Source photo.
6. **No opinions in chunks.** "Should I upgrade the pickups" is notebook material.

## Process

1. **Select** the clearest photo per view: sharp focus on labels, even lighting, full face visible, no hands. Standard views: `full` (whole item), `front`, `rear` (jacks/ports/power), `detail-<feature>` (e.g. `detail-control-plate`, `detail-drivetrain`), `serial-plate` (markdown only while public).
2. **Downscale:** `sips -Z 1600 -s format jpeg -s formatOptions 85 <src> --out corpus/sources/<subject>/hardware/<view-id>.jpg` (Mac; `magick` elsewhere). Re-read the output; every label must stay legible or pick a different source / note the illegibility.
3. **Write** `corpus/sources/<subject>/hardware/<view-id>.md`:

```yaml
---
provenance: observed
class: hardware-view
subject: <subject-id>
domain: <domain>
part_id: <view-id>
part_title: <human readable — "Rear panel", "Drivetrain">
view: full | front | rear | detail-<feature> | serial-plate
image: <view-id>.jpg          # or null if withheld for privacy
source_photo: uploads/photos/<original-filename>
features:
  - id: <kebab>
    label: <as printed, or "">
    type: knob | switch | jack | port | indicator | component | badge | wear | other
    location: <one-line spatial description>
    function: <observable behavior, not interpretation>
applies_to: [<subject-id>]
related_docs: []
---
```

Body sections in this exact order: `# <part_title>` → `## Purpose` → `## Feature inventory` (prose walkthrough of every `features[]` entry, region by region) → `## Visible text (verbatim)` (every label, marking, rating — highest-signal retrieval payload) → `## Condition notes` (wear, mods, missing parts — observed, dated) → `## Confidence notes` → `## Manual references` (placeholder until `docs/` exists, then explicit chunk links) → `## Source photo`.

4. **Create or update `profile.md`** at the subject root — the fact sheet:

```yaml
---
provenance: observed
class: profile
subject: <subject-id>
domain: <domain>
make: 
model: 
serial: (private)
acquired: <YYYY-MM or TBD>
status: in-use | stored | sold | project
location: <shed | studio | garage — coarse, no addresses>
applies_to: [<subject-id>]
---
```

Body: `# <Subject>` → `## Summary` (one paragraph, what it is and role) → `## Specs` (verified facts only, with source) → `## Configuration` (current settings, strings/tires/consumables in use) → `## History` (acquired, major changes — one line each; detail lives in `logs/`).

Only fill fields derivable from photos or documents on hand; everything else `TBD`. Never fabricate specs.

5. **Update `index.md`** — add the view (and profile) rows; or run `/refresh-index <subject>`.

## Idempotence

Re-running regenerates hardware views from current `uploads/photos/`. `profile.md` is merge-updated, not clobbered: skill-owned fields refresh, hand-maintained sections (`## History`) are preserved.

## See also

- [`corpus/README.md`](../../../corpus/README.md) — privacy rules, completion checklist.
- [`document-manual`](../document-manual/SKILL.md) — pairs manual chunks to these views via `related_docs`.
- [`log-entry`](../log-entry/SKILL.md) — service/maintenance history referencing these views.
