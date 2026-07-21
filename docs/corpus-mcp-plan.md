# bkai MCP Endpoint — Plan

The retrieval endpoint over the personal corpus. Direct descendant of the shipped Tek MCP Endpoint (`tek-design-system/apps/mcp/`, plan at `tek-design-system/docs/mcp-server-plan.md`) — same architecture, same stack, smaller surface. That endpoint is the proof; this one reuses its decisions rather than re-litigating them.

Status: **planned.** The corpus format is designed for this consumer from day one (frontmatter-driven chunks, one retrieval-sized `.md` per asset), so the endpoint can ship whenever there's enough corpus to be worth querying.

## Approach in one paragraph

Hosted remote MCP server (streamable HTTP) on Vercel, backed by Neon Postgres + pgvector, Voyage embeddings, Cohere Rerank — the stack already proven on the Tek endpoint. A GitHub Action ingests on every push to `main`: corpus markdown → chunked, embedded, upserted with frontmatter as metadata. Consumers configure one URL in Claude Code, claude.ai, or any MCP client. No local server, no consumer-side keys; all secrets are deployment env vars. **One endpoint, one link, zero consumer setup.**

## Deltas from the Tek endpoint

| Topic | Tek | bkai |
|---|---|---|
| Data surfaces | Tokens + components + corpus | **Corpus only** — no token/component tables. Smaller server. |
| Provenance values | `observed`, `authored-analysis` | Adds **`authored-work`** (game designs, build plans). Returned on every result like the others. |
| Chunking | One vector per `.md` file | Same, **except logs**: one vector per dated entry (`## YYYY-MM-DD` section), so "what was the pool's CYA in June" retrieves the entry, not a 200-entry file. |
| Filters | subject, class, applies_to, provenance | Adds **`domain`** (music-gear, pool, house, games, …) and **date range** (log entries). |
| Access | Secret URL → org SSO later | **Secret URL, permanently.** Single-user; the link is the key, rotateable in one redeploy. No SSO story needed. |
| Privacy | Internal/competitor material | **Personal material.** The privacy rules in `corpus/README.md` keep secrets out of the corpus itself; the endpoint additionally never serves `uploads/` (they're not in git anyway). If the repo goes private, ingestion needs a repo-scoped read token — one env var, no architecture change. |

## Design principles (inherited)

1. **Read-only.** The corpus is written by the skills; the server observes, never mutates. Log appends happen in git, not through MCP.
2. **Citations always.** Every result returns repo path, subject, domain, class, and `provenance:` so a consuming agent applies the right trust posture without reading the file.
3. **`main` is what the endpoint serves.** Ingest fires on push to `main` only.

## Tool surface

| Tool | Input | Returns |
|---|---|---|
| `list_subjects` | optional `domain` | Subject IDs + domain + asset counts per class |
| `get_subject_index` | subject | The subject's `index.md` |
| `get_profile` | subject | `profile.md` — the fact sheet, parsed |
| `search_corpus` | query + filters: `subject`, `domain`, `class`, `provenance`, `applies_to`, `date_from`/`date_to` | Ranked chunks: path, title, snippet, frontmatter |
| `get_chunk` | repo path | Full markdown body + frontmatter |
| `get_log` | subject + stream, optional limit/date range | Latest N entries of a stream, parsed — the "what's the current state" fast path that skips search entirely |

`search_corpus` runs the proven retrieval flow: embed query (Voyage) → hybrid pgvector + Postgres full-text → metadata filter → top 20 → Cohere Rerank → top 5, repo-path citations on every result.

## Build sequence

1. **Prereq:** corpus has real content — a few subjects with profiles, at least one chunked manual, active log streams. An endpoint over an empty corpus proves nothing.
2. `apps/mcp/` in this repo (or a copy-and-trim of Tek's `apps/mcp/` — evaluate at build time; the Tek app is the reference implementation either way): Next.js route + MCP streamable-HTTP handler, Neon project, Voyage + Cohere keys as env vars, secret path segment.
3. `ingest.yml` GitHub Action: on push to `main`, parse `corpus/**` frontmatter, chunk (per-file; per-entry for logs), embed, upsert.
4. Wire into `.mcp.json` locally (gitignored, `.mcp.json.example` committed — same secret-hygiene pattern as Tek).
5. Fast-follow: a small eval set of real questions ("what gauge strings on the Strat", "last filter clean", "shipwrights turn order") run against the deployment before merging retrieval-affecting changes — the Tek eval-harness pattern at personal scale.
