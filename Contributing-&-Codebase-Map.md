# Contributing & Codebase Map

> **Rulebook:** [CONTRIBUTING.md](https://github.com/tanlnm512/cairn/blob/main/CONTRIBUTING.md)
> (setup, test loops, commit conventions, release flow).
> **This page** is the tour guide — where things live and where to start
> reading when you want to change something.

## TL;DR — getting started

The engine is a Rust workspace (`rust/crates/*`, cargo manifest at the repo
root); Python survives only in the optional converter package
(`packaging/cairn-intel-ingest`) and its fixtures.

```bash
cargo test --manifest-path Cargo.toml --workspace   # the suite CI runs
cargo fmt --all && cargo clippy --workspace --all-targets -- -D warnings
cargo xtask comment-style                           # the comment/docstring ratchet
uv run pre-commit run --all-files                   # Layer 0 gate (needs uv sync --extra dev)
```

Dev tooling lives in the `xtask` crate (`cargo xtask …`): the parity and
CLI-golden oracle replays, the comment-style / audit-status / doc-links /
conformance-table / skill-evals gates, and the perf harnesses. CI
(`.github/workflows/`) runs exactly these.

Before tagging a release: walk
[docs/release-checklist.md](https://github.com/tanlnm512/cairn/blob/main/docs/release-checklist.md)
— each item maps to a real failure mode hit in this project's history.

---

## The 5-layer mental model

cairn is a layer cake. Every layer has a CLI mirror and an MCP mirror over the
same store.

```
        ┌──────────────────────────────────────────────┐
agents →│  MCP daemon (26 tools, Streamable HTTP :9876)│← humans (cairn CLI)
        └──────────────────────────────────────────────┘
                            │
     ┌───────────┬──────────┼──────────────┬───────────┐
     ▼           ▼          ▼              ▼           ▼
   graph    compass      memory        knowledge     wiki
 (13 tools  + KB (5)    (2 tools)   + wiki (6)   (generator)
 + fed'n)
     │
     ▼
  SQLite (.kg) + .knowledge/ markdown bundle, under ~/.cairn/<workspace-key>/
```

**The one design rule that explains most of the codebase:**
> cairn never calls an LLM itself. Where synthesis helps (compass/wiki
> generation), it queues a task; a deterministic critic fact-checks every
> result against the graph before it lands.

---

## Where to start reading by intent

| I want to… | Start in | Key files |
|---|---|---|
| Add / fix an MCP tool | `rust/crates/cairn-daemon/` | `server.rs` (wire + boot tool-count assertion), `tools.rs` (dispatch); the logic lives in `cairn-query`'s `tools_*.rs` |
| Add a new language parser | `rust/crates/cairn-parse/` | `registry.rs`, the `parser_*.rs` families (jvm/web/script/apple/sys) + the generic tree-sitter tier; then `cairn-build/scanner.rs` |
| Change how edges resolve | `rust/crates/cairn-build/resolver.rs` | tiered resolution; labels `exact` / `ambiguous` / `unresolved` |
| Change build / update behavior | `rust/crates/cairn-build/` | `builder.rs` (full build, staged swap), `incremental.rs` (`cairn update`), `closure.rs` + `dataflow.rs` (derived indexes) |
| Work on memory / knowledge | `rust/crates/cairn-query/` | `tools_km.rs` (memory + knowledge tools), `tasks.rs` (the LLM task queue), `ingest.rs` |
| Tweak compass / wiki generation | `rust/crates/cairn-query/` | `tools_nav/` (compass), the wiki pipeline modules; the critic gates every write |
| Wire a new AI client | `rust/crates/cairn-cli/src/agent_install.rs` | one registration shape per client; `agent_templates.rs` (the vendored skill/commands/cursor trees) |
| Add an install hook | `rust/crates/cairn-cli/src/agent_hooks.rs` | post-commit / PostToolUse / session-end hooks |
| Dev gates / oracle replays | `rust/crates/xtask/src/` | one module per gate (`comment_style.rs`, `parity.rs`, `cli_golden.rs`, …); dispatched from `main.rs` |

---

## Crate map (`rust/crates/`)

| Crate | What it does | Don't miss |
|---|---|---|
| `cairn-parse` | tree-sitter extraction for 15 languages + the generic tier. | `registry.rs`, `parser_jvm.rs` (the Kotlin `operator fun invoke` handling) |
| `cairn-build` | **Core.** Scanner, rayon builder, resolver, incremental/graft, streaming closure, embeddings, SCIP import, routes/service-call enrichment, communities. | `builder.rs`, `incremental.rs`, `resolver.rs`, `scip/` |
| `cairn-store` | The `.kg` schema: DDL, connection factory (bundled SQLite + FTS5 + sqlite-vec), vec0 helpers, build lock, staged swap, canonical dump for parity diffs. | `schema.rs`, `dump.rs`, `swap.rs` |
| `cairn-query` | The tool layer over the store: graph/federation/nav/flow/km tool modules, blast, grep, review, ingest, skillgen, the task queue. | `tools_*.rs`, `tasks.rs` |
| `cairn-daemon` | The agent-facing API: Streamable-HTTP MCP server (26 tools), bearer-key auth, connection pooling, lifecycle (launchd / pidfile), `/healthz`. | `server.rs`, `tools.rs`, `lifecycle.rs` |
| `cairn-cli` | The human-facing mirror (~100 commands, clap) + agent install/hooks + the dashboard (minijinja + embedded assets) + vendored templates. | `cli.rs`, `cmds_*.rs`, `agent_install.rs` |
| `xtask` | Dev tooling: gates, oracle replays, perf harnesses, release-contract tests. | `main.rs` (dispatch) |

Optional converter package: `packaging/cairn-intel-ingest/` (high-fidelity PDF
conversion; used automatically when importable).

---

## Workflows worth knowing

### The build → update split
- `cairn build` (`cairn-build/builder.rs`): full parse, builds derived indexes;
  the staged swap replaces the store atomically under the build lock.
- `cairn update` (`cairn-build/incremental.rs`): diffs against `git HEAD` +
  the existing graph, reindexes changed files, rebuilds derived indexes when
  anything changed. Incremental results match a fresh build (oracle-pinned).
- On a fresh clone with a clean tree, `cairn update` sees no changes — start
  with `cairn build`.

### Critic-gated writes (the safety contract)
- `compass generate` / `compass flow`: critic failure → exit 1, **no write**.
  A hallucinated symbol can never land in a compass doc.
- `wiki generate --llm`: nothing writes without the critic — page tasks only
  promote on a passing, `## Sources`-footer-verified completion.
- The LLM task queue: every submitted result runs the same deterministic
  critic in `complete_task`.

### The resolution model (read this once)
Edges are labelled `exact` / `ambiguous` / `unresolved`. Graph tools default to
**precise** (follow only `exact`); `--fuzzy` adds name-only candidates, and
`cairn impact --guard` flags cycle-carrying blowups as name-collision
artifacts and falls back to the dataflow index. See
[docs/indexing.md](https://github.com/tanlnm512/cairn/blob/main/docs/indexing.md).

---

## Agent-driven contributions

cairn is itself built with AI agents, and ships an `agent_integration` skill
for agents working in *this* (or any) repo. If you're an agent reading this:

- The workspace instructions in `AGENTS.md` are the contract — follow them
  (explore-first workflow, call `ask_compass` before editing, `impact_analysis`
  before breaking changes, `record_memory` after learning something).
- The skill references under
  `rust/crates/cairn-cli/templates/agent_integration/skill/references/`
  must stay accurate — if you change a tool signature, update them.
- Never read `.knowledge/memory/raw/` or `.knowledge/memory/drafts/`.
