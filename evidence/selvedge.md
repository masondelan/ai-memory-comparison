# Selvedge — Evidence

**Repo:** `masondelan/selvedge`  
**Stars:** 32  
**Language:** Python  
**License:** MIT  
**Created:** 2026-04-22  
**Description:** Local-first persistent decision memory for AI coding agents, preserving structured rationale, rejected approaches, and entity history.

Evidence is pinned to the released 0.3.22 source, commit `53c23b26fbd0943f7583eb9eb34ac043582a40fa`. This is source-backed evidence supplied by the Selvedge project, not an independent performance evaluation.

---

## System Metadata

| Field | Value |
|-------|-------|
| **Deployment** | Local CLI / MCP |
| **Storage** | SQLite |
| **Integration** | MCP / CLI / hooks |
| **Single binary?** | no |
| **Setup** | uv / pip |
| **Pricing** | Free MIT OSS |
| **Storage unit** | ChangeEvent |

- Source: [README.md:29-32](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L29-L32) — Local stdio and CLI. [README.md:50-63](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L50-L63) — uv tool install; same Python installation verified. [README.md:222-230](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L222-L230) — pip alternative and guided setup. [README.md:496-504](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L496-L504) — Structured local events. [docs/coding-agents.md:8-19](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/docs/coding-agents.md#L8-L19) — Same local store through two interfaces. [docs/agent-hooks.md:18-36](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/docs/agent-hooks.md#L18-L36) — Client-dependent adapters. [README.md:833-835](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L833-L835) — MIT software; separate client/provider costs may apply. [selvedge/models.py:90-133](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L90-L133) — Entity-keyed events with change type, rationale and lifecycle fields.

---

## Architecture

### Proxy ❌

### Web/TUI ❌

### Offline ✅
- Source: [README.md:29-46](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L29-L46) — Core storage and retrieval make no LLM calls; synthetic offline demo. Optional embedding model may need one-time download; optional CLI update check separate. [selvedge/semantic.py:8-20](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/semantic.py#L8-L20) — Core does not need optional embedding model; after one-time model download optional querying and re-indexing are local.

### Multi-agent ✅
- Source: [README.md:29-32](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L29-L32) — Different compatible tools read the same SQLite store across sessions. No distributed agent registry, team synchronization or concurrent coordination claim.

### LLM providers (count: 0) ❌

### Cache optimization ❌

### Procedural memory ❌

### Sandboxed execution ❌

### Scheduled/autonomous ❌

### Privacy/encrypt ✅
- Source: [docs/telemetry.md:3-17](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/docs/telemetry.md#L3-L17) — Local core; heartbeat off by default; optional independent CLI version check. Not encrypted at rest or a guarantee for connected clients.

### Data export ✅
- Source: [README.md:641-646](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L641-L646) — JSON, CSV, Markdown and Agent Trace exports.


## Data Model

### Entities ✅
- Source: [selvedge/models.py:90-103](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L90-L103) — Explicit entity_path and entity_type fields, not inferred from arbitrary text.

### Actions ✅
- Source: [selvedge/models.py:90-103](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L90-L103) — Structured change_type and diff represent operations; not arbitrary command transcript ingestion.

### Keywords/tags ❌

### Anticipated queries ❌

### Trigger rules ✅
- Source: [selvedge/server.py:930-945](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/server.py#L930-L945) — Explicit expiry/date/entity/dependency rules and review suggestions, evaluated upon query; not autonomous reversal.

### Domain tag ❌

### Task type ❌

### Context (why) ✅
- Source: [selvedge/models.py:95-103](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L95-L103) — Reasoning field alongside diff; rationale is recorded assertion, not verified truth.

### Source attribution ❌

### Origin + trust ❌

### Emotional ❌

### Conflict surfacing ❌

### Layered memory ❌

### Time-travel ✅
- Source: [README.md:552-559](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L552-L559) — Entity history, superseded_by and derived status; not arbitrary historic snapshot state or rewind.

### Schema fields (count: 16) ✅
- Source: [selvedge/models.py:90-133](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L90-L133) — 16 declared non-ID/non-timestamp event fields: entity_path, change_type, entity_type, diff, reasoning, agent, session_id, git_commit, project, changeset_id, metadata, revisit_after, expires_when, supersedes, constraint, stale_when. Not all populated; no schema migration claim.


## Search & Retrieval

### Full-text ✅
- Source: [selvedge/storage.py:1583-1605](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/storage.py#L1583-L1605) — SQL LIKE substring search with escaping, newest first; not FTS5 or BM25.

### Semantic/vector ✅
- Source: [selvedge/semantic.py:8-24](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/semantic.py#L8-L24) — Optional local static embeddings. [selvedge/semantic.py:95-108](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/semantic.py#L95-L108) — model2vec selectable model; not core dependency.

### Hybrid (BM25+Vec) ❌

### Deep (incl. thinking) ❌

### Code graph ❌

### Docs search ❌

### Fact metadata query ✅
- Source: [selvedge/server.py:647-702](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/server.py#L647-L702) — History filters entity, project, changeset and since.

### Timeline view ✅
- Source: [selvedge/server.py:647-702](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/server.py#L647-L702) — Temporal history with since, newest first.

### Search modes (count: 7) ✅
- Source: [README.md:552-559](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L552-L559) — Seven distinct read/query tools: diff, blame, history, changeset, search, prior_attempts, stale_decisions. Fuzzy is a prior_attempts option, not eighth query tool; log_change is write.

### Data sources (count: 1) ✅
- Source: [README.md:496-504](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L496-L504) — ChangeEvent records are the single searchable store data type; structured fields are not separate ingested sources.


## Knowledge Lifecycle

### Decay/forgetting ❌

### Supersede/replace ✅
- Source: [selvedge/models.py:118-133](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/models.py#L118-L133) — Explicit link overrides verdict without mutation. [README.md:617-621](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L617-L621) — Supersede CLI.

### Contradiction detection ❌

### Quarantine ❌

### Auto-resolution ❌

### Trust model ❌

### Explicit forget ❌


## Extraction Pipeline

### Auto-extraction ❌

### Content-aware preprocessing ❌

### Deduplication ❌

### Quality refinement ❌

### Narrative generation ✅
- Source: [selvedge/hooks/sessionstart.py:51-79](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/selvedge/hooks/sessionstart.py#L51-L79) — Deterministic project session-start digest summarizes relevant decisions/reverts and changesets. Not an LLM-generated transcript narrative.

### Clustering ❌

### Recurrence detection ❌

### Persona extraction ❌


## Platform Support

### Claude Code ✅
- Source: [docs/agent-hooks.md:18-22](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/docs/agent-hooks.md#L18-L22) — Claude Code adapter. [README.md:390-405](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L390-L405) — Documented MCP setup.

### Codex ✅
- Source: [README.md:445-455](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L445-L455) — Codex CLI setup.

### OpenCode ❌

### Gemini CLI ✅
- Source: [README.md:459-472](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L459-L472) — Gemini CLI setup.

### Copilot ❌

### Cursor ✅
- Source: [README.md:409-423](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L409-L423) — Cursor IDE setup.

### Windsurf ✅
- Source: [README.md:427-441](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/README.md#L427-L441) — Windsurf setup.

### OpenClaw ❌

### Hermes ❌

### pi/omp ❌

### Antigravity ❌


## Benchmarks

### LoCoMo ❌

### LongMemEval ❌

### PersonaMem ❌

### Token reduction ❌

### Methodology open ✅
- Source: [bench/coding_memory/README.md:18-46](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/bench/coding_memory/README.md#L18-L46), [protocol:25-69](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/bench/coding_memory/PROTOCOL.md#L25-L69), [October 10 historical results:3-29](https://github.com/masondelan/selvedge/blob/53c23b26fbd0943f7583eb9eb34ac043582a40fa/bench/coding_memory/results/2026-10-10/README.md#L3-L29) — Public runnable methodology and historical source commit 14dd2a5c81b45890ff86f5ba066f8f546aa7c2e9. All 18 attempts passed, a ceiling tie (6/6 each for no memory, maintained Markdown and Selvedge-injected history). Not a 0.3.22 measured benchmark or product advantage.
