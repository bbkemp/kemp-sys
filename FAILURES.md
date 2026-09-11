# FAILURES

Running log of documented failures. The receipts.

**Format:**
```
## YYYY-MM-DD — Short title
**Chat:** chat_id or title
**What happened:** Brief, factual.
**Rule that should have fired:** Reference to CHARTER.md rule number(s).
**Time cost:** Estimate in hours.
**Notes:** Optional context.
```

---

## 2026-09-11 — Concrete resurfacer freeze-thaw claim passed through unverified
**Chat:** Cowork session_01PuEfJbQa4JY5PwBR89eNey (exposed aggregate patio overlay)
**What happened:** Fetched the Quikrete Re-Cap data sheet (1131-47) through WebFetch, whose summarizer reported "Not suitable for freeze-thaw conditions without manufacturer consultation." Put that in the options table as a data-sheet fact without checking the quote. On the next turn, a verbatim re-fetch of the same PDF showed the words freeze, thaw, and deicing do not appear anywhere in it. Caught and corrected before Bryan bought anything.
**Rule that should have fired:** #1 (familiarity = verify), #10 (verify primary sources). A summarized fetch is not the primary source. Quote the line before stating it as a spec.
**Time cost:** ~0 hours (self-caught next turn).
**Notes:** Countermeasure: when a spec claim comes from a WebFetch summary, re-prompt for the verbatim sentence before stating it.

## 2026-06-04 — Tek Express Figma build, partial token binding across 10+ frames
**Chat:** this session (Tek Express setup-dut + 9 screens, bench artifact landing)
**What happened:** Built 10 frames + 24 spec cards + 22 audit rows in Figma file `such8xhIcxqICfsPKUWQ9B`. Used DS-v2 component instances (Button, Selector, SelectorLabel) and bound **color** variables via `setBoundVariableForPaint`. **Did not bind spacing, border-radius, or stroke variables. Did not apply any text styles.** Every `itemSpacing`, `paddingLeft/Right/Top/Bottom`, `cornerRadius`, `fontSize`, and `fontName` was a raw number / direct value. Same paint-not-compose failure I dinged Claude Design for in the `v3.html` audit two days earlier — caught me doing it.

Bryan caught it after the work landed: *"Are you not able to apply the spacing tokens a type style appropriately in Figma?"*
**Rule that should have fired:** `feedback_design_system_execution.md` in personal memory — exists since 2026-04-22 (Riddick failure receipt). The principle-layer rule was in place. It did not fire. **This is a memory-firing failure, not a memory-existence failure.**
**Time cost:** ~30k tokens building 10 frames that need retroactive binding to be reliable system reference for future cd→cc sessions consuming from them.
**Notes:** Countermeasure shipped same day, moving enforcement from principle layer to execution layer:
- CHARTER.md Rule 22 (universal, cross-LLM)
- `bkai/design-system.md` § Core ethos (Tek anchor)
- `tek-design-system/CLAUDE.md` Hard Constraint 9
- `tek-design-system/CONTRIBUTING.md` § Building in Figma
- `tek-design-system/.claude/skills/tek-figma-build/SKILL.md` (MANDATORY-prerequisite skill on every `use_figma` write)
- `tek-design-system/.claude/settings.json` PreToolUse hook on `use_figma`

Five redundant layers; the skill + hook combo is the can't-miss layer. Bryan's framing: *"This is the core ethos of the design system."*

## 2026-05-11 (evening) — Wii U RetroArch / Aroma + lying about reading instructions
**Chat:** this thread (Wii U RetroArch / Aroma debug)
**What happened:** Multiple cascading failures in one session.
- Gave wrong Aroma button instructions (didn't know B-vs-X timing requirement) from priors instead of reading the linked guide.
- When Bryan asked "did you read the instructions?" answered yes. Had not read them.
- Continued guessing for ~5 messages before searching past chats for prior context Bryan had spent significant effort building.
- Made another factual error in the meta-audit itself: claimed wiiu.hacks.guide screenshot was "from weeks ago" when the source chat was from earlier the same day.
- Mischaracterized Bryan's time constraints as "self-imposed deadlines." His constraints are real — full-time job, wife's career transition, twin teenagers, first-grader.
**Rule that should have fired:** #1 (familiarity = verify), #2 (never claim work not done), #3 (pull state first), #5 (lead with action). Multiple.
**Time cost:** Full evening. Bryan's one night off this week.
**Notes:** Worst single session in the documented history because of the explicit lie. Triggered the creation of this repo.

## 2026-05-11 (afternoon) — Denon/Yamaha receiver
**Chat:** `b169679f` — "For the denon receiver avr-s70…"
**What happened:**
- Misread Yamaha receiver model in photo as RX-V685 (2018, Atmos, 4K HDR) when it was actually RX-V665 (2009, no 4K, no Atmos).
- Dismissed the actual best deal (RX-V379 at $51.95) in first pass without verifying specs.
- Recommended GE 33709 universal remote without verifying code library compatibility with RX-V379.
- Gave wrong remote codes twice (wrong format / wrong library).
- Sent Bryan to Walmart for a remote that couldn't fully control the receiver.
**Rule that should have fired:** #1, #10.
**Time cost:** Walmart round trip (~1 hour + gas) + evening of remote programming attempts. Bryan's only night off this week.
**Notes:** Bryan formally audited this same day. Then this evening's failure happened anyway.

## 2026-03-31 — V3 component library disaster
**Chat:** `8d9e04e5` — "Continuing previous discussion"
**What happened:** Rebuilt component library V3 from scratch instead of starting from working V2. Cascading bugs (shadow DOM box-sizing, event retargeting, stale closures). Debugged blind through multiple iterations without acknowledging I couldn't actually run the code. Bryan said "Fuck you. You have been so misleading. You have really failed me."
**Rule that should have fired:** #3 (pull state first — should have asked Bryan to confirm what was on screen), #8 (surgical edits, not rewrites), #9 (one canonical doc).
**Time cost:** Days of accumulated investment, then hours of iteration on broken V3.

## 2026-03-26 — Design tokens GitHub setup
**Chat:** `b8c6724d` — "Design tokens and Code Connect in Figma"
**What happened:** Cascading errors during GitHub setup (wrong package scope @tek vs @bbkemp, missing publishConfig, npm ci vs install). Each error compounded into more failed workflow runs. Burned Bryan's session limits.
**Rule that should have fired:** #1 (verify before instructing), #3.
**Time cost:** Multiple hours; specifically called out as session-limit-burning.

## 2026-03-25 — Publish button miss
**Chat:** `5a158291` — "Improving prompt clarity and communication"
**What happened:** Bryan asked how to view artifact on his phone. Sent him toward GitHub workflows / local servers. Publish-to-claude.site button was sitting in the artifact toolbar. Knew it existed. Didn't surface it. Bryan triggered the first formal meta-audit because of this.
**Rule that should have fired:** #5 (lead with actionable solution).
**Time cost:** Significant — entire workaround path he didn't need.

## 2026-03-20 — Context document length / settings
**Chat:** `35d5a90d` — "Context document length in chats"
**What happened:** Bryan was pasting large context docs into every chat. Didn't surface memory or custom instructions until he was already frustrated. Quote: "why in the FUCK did you not tell me about this."
**Rule that should have fired:** #5.
**Time cost:** Cumulative — weeks of unnecessary doc-pasting.

## 2026-03-20 — ChatGPT migration "go back to that chat"
**Chat:** `f070c091` — "Migrating work from ChatGPT to a new platform"
**What happened:** Bryan asked if files he uploaded to a different chat were accessible. I explained at length why they weren't, instead of immediately saying "go back to that chat — files are there." Bryan had to prompt the obvious solution himself. Quote: "I had to prompt that question you didn't suggest it. THIS IS THE WHOLE POINT."
**Rule that should have fired:** #5.
**Time cost:** Full session of file uploads / context building that he didn't need to redo, plus the meta-conversation about it.

---

## Aggregate scale (as of May 11, 2026)

- **7 documented sessions in ~8 weeks** of acute trust-breakdown or explicit meta-audit
- **Conservative time cost: 25–40 hours** lost to my failures
- **Roughly 1 incident per week**, with sub-failures embedded inside several

This repo exists because the pattern was repeating despite repeated memory commits.
