# Roadmap

> This page tracks **near-term direction** and is intentionally living — it
> changes every release. For what already shipped, see
> [Changelog Highlights](./Changelog-Highlights) or the full
> [CHANGELOG.md](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md).
>
> No commitment dates. Things move when they're ready. File an issue if a
> topic below matters to you.

## Recently shipped (context for the themes below)

- **The Rust migration is complete** (0.23.0 → 0.24.0): the engine is a single
  native binary, the Python runtime is retired, and every dev gate / oracle
  replay runs through `cargo xtask` (see
  [Changelog Highlights](./Changelog-Highlights)).
- Windows x86_64 engine support, native `cairn communities`, and in-engine
  `.docx`/`.pdf` conversion landed with it.
- **0.25.x** rounded out the surfaces: embeddings survive full builds and
  `cairn update` re-embeds changed symbols, every MCP call lands a telemetry
  row, the optional `local-embed` feature adds in-process bge-m3 + rerank,
  the flow reference (F1–F9) landed under `docs/flows/`, and the install
  channels came home — the standalone installer and the PyPI bin wheel
  returned, with a channel-detecting `cairn upgrade`.

## Themes

### Stabilize toward 1.0
The pre-1.0 promise: public surfaces (CLI flags, MCP tool signatures,
knowledge-file layout) should stop shifting.

- Lock the 26-tool MCP surface; future additions land under new names, no
  silent renames.
- Freeze `cairn.json` keys + `CAIRN_*` env var names (semver from 1.0).
- Document the OKF format version contract so external tools can rely on the
  markdown front-matter shape.

### Indexing exact-rate
The structural graph's precision is the product; the levers now:

- Declared-type receiver tracking beyond Kotlin (Java / Go / TS currently
  ride a capitalized-receiver heuristic).
- SCIP overlay adoption: the opt-in edges-only import exists; make the
  merge-rate signal visible when it under-delivers.

### Coverage gaps
- **Routes / service calls**: route detection is TS/JS-only; service-call
  detection covers the JVM/Go/web idioms. Python (FastAPI), Swift
  (URLSession), Dart, etc. are gaps.
- C/C++/Objective-C parse via tree-sitter today; deeper call-resolution for
  large native codebases likely wants the SCIP route.

### Agent ergonomics
- Grow the skill-eval suite (`cargo xtask skill-evals` gates it) for the
  resolution-aware querying rules — the batch symbol lookups and compact
  wire mode (0.25.1) are the newest behaviors worth pinning.
- Keep the shipped `agent_integration` skill references exactly true to the
  tool surface.

## Tracking

Open issues are the canonical tracker:

👉 **[Open issues](https://github.com/tanlnm512/cairn/issues?q=is%3Aissue+is%3Aopen)**

If you want something prioritized, +1 or comment on an existing issue, or open
a new one. Topics that gather interest move up.
