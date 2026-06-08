# ANCHOR — Tek Design System

Use this anchor when continuing work on the Tek Design System.

---

## Fetch order before responding

Two layers, both apply:

1. **Personal layer:** `CHARTER.md` from this repo. Echo the sentinel in the form `Sentinel: <value>` before responding.
2. **Repo layer:** `tek-design-system/CLAUDE.md` (raw URL: <https://raw.githubusercontent.com/bbkemp/tek-design-system/main/CLAUDE.md>). That file is the universal design-system contract — applies to anyone working on the repo. Read it before suggesting any code, token, or pipeline change.
3. Then read the rest of this file for Bryan-specific overlays on this project.

Direction matters: this anchor knows about the repo. The repo does not know about this anchor. Other contributors get the repo layer only.

---

**Project:** Tek Design System
**Repo:** `github.com/bbkemp/tek-design-system`
**Packages:** `@bbkemp/tokens`, `@bbkemp/ui` (both published to GitHub Packages)
**Lead:** Bryan Kemp (sole maintainer for design + pipeline)

**Pipeline architecture (summary; see repo CLAUDE.md + README for the canonical version):**
```
Figma Variables
  → Token Push plugin (custom, exports W3C DTCG JSON, commits to GitHub)
  → Style Dictionary build (GitHub Actions)
  → Outputs:
     • CSS custom properties → @bbkemp/tokens
     • Qt / QSS (TekTokens.h, tek.dark.qss, tek.light.qss)
     • C++ headers (for TekExpress)
     • WPF / XAML (pending — library decision Telerik vs ComponentOne)
```

**Token hierarchy:** Primitive → Semantic → Component (three-tier)

**Internal stakeholders:**
- Richard (manager)
- Anurag, Mahesha (TekExpress modernization team)
- TekExpress modernization path: WinForms .NET 4.8 → .NET 8 → WPF → eventually Avalonia

**Core ethos — applies to every Figma build, no exceptions:**

The same "tokens always" rule that governs code applies to every Figma write — at every property, on every node, every time. This is the **core ethos of the design system**, not a stylistic preference.

1. **Apply ALL existing variables to every element that can use them.** Spacing, border radius, colors, stroke weights — bind them. Raw numbers are forbidden where a variable exists.
2. **All type must have a text style applied.** No raw `fontName + fontSize` pairs.
3. **Use the component. If a component exists, use it. Every time.** Never draw a shape that mimics a tek-* component.
4. **No variable / component? Two paths:**
   - *Close to existing → defer.* 23px → use the 24px spacing token. A dropdown with a different caret → still the dropdown component.
   - *Genuinely new → bind what you can, add to the additions audit.* Use every variable that fits, every component that applies, then propose the new asset in the additions audit `.md` with explicit `(PROPOSED: tek-…)` annotations.

Two documented failures of this rule: Riddick screens 2026-04-22 (inline hex, no components, no variables) and Tek Express setup-dut + 9 screens 2026-06-04 (colors bound, spacing/radius/typography not). Both made it past the principle-layer memory. Enforcement now lives at execution time: `tek-design-system/.claude/skills/tek-figma-build/SKILL.md` (MANDATORY-prerequisite skill on every `use_figma` write) + a PreToolUse hook in `.claude/settings.json` + Hard Constraint 9 in `CLAUDE.md` + § Building in Figma in `CONTRIBUTING.md`. Universal version: CHARTER.md Rule 22.

**Bryan-specific overlays for this project:**
- Trigger phrases ("let's push it" / "merge it" / "status" / "park it" / "new branch for X" / "undo that") are codified in [`docs/workflow.md`](https://github.com/bbkemp/tek-design-system/blob/main/docs/workflow.md). Honor them exactly; no improvisation.
- For state checks before edits (current pipeline status, package versions, open PRs), use GitHub MCP tools rather than dragging Bryan through `gh auth login`.
- After a PR merges, cd to the main repo root before `git checkout main`. Never `git checkout main` from inside a worktree.

**Before responding, also:**
- Search past chats for recent Tek Design System work if the request references prior decisions.
- If unsure about current pipeline or package state, ask Bryan to confirm before suggesting changes. Don't guess from priors.
