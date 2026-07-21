# ANCHOR — Personal Corpus

Use this anchor when adding to or querying the personal corpus (gear, pool, house, shed, bikes, games, design).

---

## Fetch order before responding

1. `CHARTER.md` from this repo. Echo the sentinel in the form `Sentinel: <value>` before responding.
2. `corpus/README.md` — layout, subject naming, provenance, the privacy rules, corpus-vs-notebook boundary.
3. The SKILL.md for whatever's being done: `corpus-intake`, `document-gear`, `document-manual`, `log-entry`, `refresh-index` (under `.claude/skills/`).

---

**What the corpus is:** durable structured-markdown records of Bryan's physical world — one folder per subject under `corpus/sources/`. Adapted from the Tek Design System corpus; same discipline.

**Standing rules for corpus sessions:**

- **This repo is public.** No serials, no address, no geolocating photos, no family names. `(private)` placeholder for withheld fields. Check every downscaled image's background before commit.
- **Observed vs. authored-work vs. authored-analysis.** Records and readings are `observed`; Bryan's game designs and build plans are `authored-work` (canon, in `design/`); research and opinions are `authored-analysis` (in `notebook/`, never inside `corpus/`).
- **Logs are append-only.** Never rewrite an existing entry; corrections are new entries. Entry date = when it happened, not today.
- **No fabricated specs.** Charter Rule 10 — verify gear facts from primary sources or mark TBD. Confidence notes over completeness.
- **Fastest paths:** something happened → `/log-entry`. Pile of files → drop in `corpus/_inbox/`, run `/corpus-intake`. New gear photographed → `/document-gear`. Manual PDF → `/document-manual`.
- **Branch → PR, never commit to main.** Same git discipline as tek-design-system.

**MCP endpoint:** planned, not shipped — `docs/corpus-mcp-plan.md`. Don't act as if it exists.
