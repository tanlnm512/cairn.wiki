<p align="center">
  <img src="https://raw.githubusercontent.com/tanlnm512/cairn/main/docs/assets/logo/cairn-mark.svg" alt="cairn — five stones, five layers" width="160">
</p>

# cairn

> **Local codebase intelligence system**: structural graph + compass + wiki + agent memory.
> Runs entirely on your machine. No network calls by default (an optional
> embeddings server is the only outbound path), no torch, no Python in the engine.

cairn parses your repos with tree-sitter into a precise, language-aware
**structural graph** (symbols, call edges, definitions, blast radius) stored in
SQLite, then layers a **compass** (per-module navigation guides), a **wiki**
(architecture docs), **memory** (decisions / patterns / mistakes / workarounds),
and a **knowledge** store on top. The same store backs the `cairn` CLI and a
**26-tool MCP server** — making it **agent-first**: your coding agents query one
local source of truth instead of re-reading the whole repo every turn.

The engine is a single native binary (Rust); the standalone installer, the
PyPI wheel, `cargo binstall --git` / `cargo install --git`, and the release
tarballs all ship the same `cairn` executable.

<img src="https://raw.githubusercontent.com/wiki/tanlnm512/cairn/images/readme-architecture.png" alt="cairn architecture: AI coding agents reach three surfaces — the MCP server over Streamable HTTP, the CLI and the dashboard — that share one local SQLite store; an LLM task queue runs off-path and writes only through a deterministic critic gate" width="960">

---

## Where to read what

**The authoritative docs live in the repo, version-pinned to each release.**
This wiki holds only living / cross-version / contribution-oriented content and
defers to `docs/` for everything technical. When in doubt, the tagged `docs/`
wins over the wiki.

| Topic | Read this | Lives in |
|---|---|---|
| Install + first run | [README](https://github.com/tanlnm512/cairn#readme) (install + quickstart) | repo root |
| Every CLI command + flag | [CLI reference](https://github.com/tanlnm512/cairn/blob/main/docs/cli-reference.md) | `docs/` |
| The 26 MCP tools | [MCP tools](https://github.com/tanlnm512/cairn/blob/main/docs/mcp-tools.md) | `docs/` |
| Indexing, parsers, resolution, SCIP overlay | [Indexing](https://github.com/tanlnm512/cairn/blob/main/docs/indexing.md) | `docs/` |
| Layer design + crate map | [Architecture](https://github.com/tanlnm512/cairn/blob/main/docs/architecture.md) | `docs/` |
| The architecture as diagrams (7 zoom levels), or as one HTML page | [Architecture diagrams](https://github.com/tanlnm512/cairn/blob/main/docs/architecture-diagrams.md) · [HTML edition](https://github.com/tanlnm512/cairn/blob/main/docs/diagrams/architecture.html) (the architecture text with every figure rendered; opens from a checkout) | `docs/` |
| Daemon / dashboard serving | [Deployment](https://github.com/tanlnm512/cairn/blob/main/docs/deployment.md) | `docs/` |
| Business-flow reference (F1–F9), charts, test coverage per flow | [Flow reference](https://github.com/tanlnm512/cairn/blob/main/docs/flows/index.md) | `docs/flows/` |
| Env vars + `cairn.json` keys | [README config section](https://github.com/tanlnm512/cairn#readme) + `cairn config --json` | repo root |
| Full release history | [CHANGELOG](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md) | repo root |

> **Tip:** replace `main` in those URLs with a specific tag (e.g. `v0.25.7`) to
> read the docs exactly as they shipped with that release.

---

## This wiki

| Page | What it's for |
|---|---|
| **Home** (this page) | Navigation + pointer to `docs/` |
| [Roadmap](./Roadmap) | Near-term plans + tracked issues. Changes every release. |
| [Contributing & Codebase Map](./Contributing-&-Codebase-Map) | Contributor tour of the Rust workspace — where to start reading. |
| [FAQ & Troubleshooting](./FAQ-&-Troubleshooting) | Common errors, install issues per client, known gaps. |
| [Changelog Highlights](./Changelog-Highlights) | Curated, human-readable release summaries (full log in `CHANGELOG.md`). |

---

## Quick links

- **Install:** `curl -LsSf https://raw.githubusercontent.com/tanlnm512/cairn/main/scripts/install.sh | sh`
  · `pip install cairn-intel` (or `uv tool install` / `pipx install`) ·
  `cargo binstall --git https://github.com/tanlnm512/cairn cairn-cli` (or
  `cargo install --git …` to build from source) · from a clone:
  `./scripts/install.sh`
- **Upgrade:** `cairn upgrade` detects the install channel from the installed
  files (installer, uv, pipx, pip, or cargo) and runs the matching command
- **Report a bug / request a feature:** [GitHub Issues](https://github.com/tanlnm512/cairn/issues)
- **Report a security issue:** [SECURITY.md](https://github.com/tanlnm512/cairn/blob/main/SECURITY.md) (private advisory, not a public issue)
- **Contribute:** [CONTRIBUTING.md](https://github.com/tanlnm512/cairn/blob/main/CONTRIBUTING.md) + [this wiki's contributing page](./Contributing-&-Codebase-Map)

## Status

**Beta — pre-1.0.** Public surfaces (CLI flags, MCP tool shapes, knowledge-file
layout) may still shift before 1.0. Feedback welcome via
[GitHub issues](https://github.com/tanlnm512/cairn/issues).

[MIT](https://github.com/tanlnm512/cairn/blob/main/LICENSE) — © 2025–2026 Tan Le
