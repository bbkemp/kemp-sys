# kemp-sys MCP Endpoint — Plan

The retrieval endpoint over the personal corpus. Direct descendant of the shipped Tek MCP Endpoint (`tek-design-system/apps/mcp/`, plan at `tek-design-system/docs/mcp-server-plan.md`) — same architecture, same stack, smaller surface. That endpoint is the proof; this one reuses its decisions rather than re-litigating them.

Status: **planned.** The corpus format is designed for this consumer from day one (frontmatter-driven chunks, one retrieval-sized `.md` per asset), so the endpoint can ship whenever there's enough corpus to be worth querying.

## Approach in one paragraph

Hosted remote MCP server (streamable HTTP) on Vercel, backed by Neon Postgres + pgvector, Voyage embeddings, Cohere Rerank — the stack already proven on the Tek endpoint. A GitHub Action ingests on every push to `main`: corpus markdown → chunked, embedded, upserted with frontmatter as metadata. Consumers configure one URL in Claude Code, claude.ai, or any MCP client. No local server, no consumer-side keys; all secrets are deployment env vars. **One endpoint, one link, zero consumer setup.**

## Deltas from the Tek endpoint

| Topic | Tek | kemp-sys |
|---|---|---|
| Data surfaces | Tokens + components + corpus | **Corpus only** — no token/component tables. Smaller server. |
| Provenance values | `observed`, `authored-analysis` | Adds **`authored-work`** (game designs, build plans). Returned on every result like the others. |
| Chunking | One vector per `.md` file | Same, **except logs**: one vector per dated entry (`## YYYY-MM-DD` section), so "what was the pool's CYA in June" retrieves the entry, not a 200-entry file. |
| Filters | subject, class, applies_to, provenance | Adds **`domain`** (music-gear, pool, house, games, …) and **date range** (log entries). |
| Access | Secret URL → org SSO later | **Secret URL, permanently.** Single-user; the link is the key, rotateable in one redeploy. No SSO story needed. |
| Operating rules | None — pure data server | **The charter is baked into the endpoint** — served as MCP server `instructions` at the initialize handshake, so every connected client starts under Bryan's rules with zero manual fetch. See § Charter at the core. |
| Privacy | Internal/competitor material | **Personal material.** The privacy rules in `corpus/README.md` keep secrets out of the corpus itself; the endpoint additionally never serves `uploads/` (they're not in git anyway). If the repo goes private, ingestion needs a repo-scoped read token — one env var, no architecture change. |

## Charter at the core

The endpoint is not just a data server — it carries the operating contract. Today the charter reaches a session via the fetch ritual (web Claude `web_fetch`es `CHARTER.md` + an anchor, echoes the sentinel), with the **bkai compass** (`dashboard/index.html`) as the interim delivery workaround — a stopgap that exists precisely because this endpoint doesn't yet. Once the endpoint ships, connecting the one URL supersedes both: the charter arrives **up front, automatically**, in every MCP client that connects, and the compass retires.

Three layers, in order of how early they land:

1. **Server `instructions` (the "baked in up front" mechanism).** The MCP initialize handshake lets a server declare an `instructions` string, which conforming clients (Claude Code, claude.ai, and most others) surface to the model as part of the server's context — before any tool is called. The endpoint returns **`CHARTER.md` verbatim** (sentinel markers included) as its instructions. No fetch, no ritual: if the kemp-sys endpoint is connected, the charter is loaded. The instructions are read from the database at initialize time, not compiled into the deploy — so a charter edit pushed to `main` propagates on the next ingest, sentinel rotation included, with no redeploy.
2. **`get_charter` tool + MCP resource.** Returns current `CHARTER.md` (and optionally a named anchor file). This is the verification path: "quote the sentinel" now has a tool-call answer, and a mid-session re-check is one call. Anchor files (`corpus.md`, `design-system.md`, `homebrew.md`, `default.md`) are exposed as browsable MCP resources alongside it.
3. **Ingested into search.** Charter rules and anchors are embedded like any other chunk (`class: charter | anchor`, `provenance: authored-work` — the contract is canon, not analysis), so "what does the charter say about gear recommendations" retrieves Rule 10 with a repo-path citation.

**Honest caveat:** `instructions` delivery depends on the client honoring the MCP spec — most do, but the sentinel check remains the proof, same as today. The failure mode changes from "Claude never fetched" to "client didn't surface instructions," and the detection mechanism (can't quote the sentinel → it isn't loaded) is unchanged. The charter's own pass-phrase paragraph already covers this; no charter edit needed.

**Scope note:** the charter, not the whole repo's prose, goes in `instructions`. Anchors stay tool/resource-fetched — stuffing every anchor into initialize would tax every session with every project's context. The charter is the one layer that applies everywhere by definition.

## Design principles (inherited)

1. **Read-only.** The corpus is written by the skills; the server observes, never mutates. Log appends happen in git, not through MCP.
2. **Citations always.** Every result returns repo path, subject, domain, class, and `provenance:` so a consuming agent applies the right trust posture without reading the file.
3. **`main` is what the endpoint serves.** Ingest fires on push to `main` only.

## Tool surface

| Tool | Input | Returns |
|---|---|---|
| `get_charter` | optional `anchor` name | Current `CHARTER.md` verbatim (sentinel intact); with `anchor`, that anchor file too. The verification path for § Charter at the core. |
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
3. `ingest.yml` GitHub Action: on push to `main`, parse `corpus/**` frontmatter, chunk (per-file; per-entry for logs), embed, upsert — plus `CHARTER.md` and the root anchor files into the charter table (served as `instructions` + `get_charter`) and the search index.
4. Wire into `.mcp.json` locally (gitignored, `.mcp.json.example` committed — same secret-hygiene pattern as Tek).
5. Fast-follow: a small eval set of real questions ("what gauge strings on the Strat", "last filter clean", "shipwrights turn order") run against the deployment before merging retrieval-affecting changes — the Tek eval-harness pattern at personal scale.
