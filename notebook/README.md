# Notebook

The interpretation layer — kemp-sys's equivalent of `tek-design-system/audits/`. Everything here is `provenance: authored-analysis`: gear-buying research, comparisons, design critiques, project planning essays, idea drafts. Dated, disposable, cheap to regenerate. The durable records live in [`corpus/`](../corpus/README.md); the boundary is defined there.

## Layout

```
notebook/
├── research/<YYYY-MM-DD>-<slug>/     buying research, roundups, comparisons
├── ideas/<YYYY-MM-DD>-<slug>/        design/architecture ideas, game concepts pre-canon
└── plans/<YYYY-MM-DD>-<slug>/        project plans (remodel, re-plumb, build sequencing)
```

One folder per piece of analysis, named by date + kebab slug. Supporting assets go in an `assets/` subfolder inside it.

## Rules

1. **Every file opens with the banner and frontmatter:**

   ```markdown
   ---
   provenance: authored-analysis
   authored_by: [bryan, claude]
   authored_date: <YYYY-MM-DD>
   applies_to: [<subject-id>, …]
   ---

   > **Authored analysis — not corpus.** Provisional interpretation; when it disagrees with an `observed` corpus record, the record wins.
   ```

2. **Nothing here promotes into corpus by copy-paste.** When research hardens into fact (the pedal is bought, the plan is executed), the fact gets re-derived as a corpus record — a `profile.md`, a log entry — not moved across the line.
3. **When a game concept graduates to canon**, it moves into `corpus/sources/game-<slug>/design/` as `provenance: authored-work` and gets rewritten as canon (declarative rules, not exploration). The notebook draft stays behind as history or gets deleted — its job is done.
4. **Disposable means disposable.** Superseded analysis gets deleted or left to rot; never edited to keep it "current". Fresh question, fresh dated folder.
5. Gear roundups follow Charter Rule 10: specs verified from primary sources, linked in the doc.
