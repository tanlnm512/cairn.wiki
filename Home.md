# cairn

> **Local codebase intelligence system**: structural graph + compass + wiki + agent memory.
> Runs entirely on your machine. No network calls, no torch in the default install.

cairn parses your repos with tree-sitter into a precise, language-aware
**structural graph** (symbols, call edges, definitions, blast radius) stored in
SQLite, then layers a **compass** (per-module navigation guides), a **wiki**
(architecture docs), **memory** (decisions / patterns / mistakes / workarounds),
and a **knowledge** store on top. The same store backs the `cairn` CLI and a
27-tool MCP server — making it **agent-first**: your coding agents query one
local source of truth instead of re-reading the whole repo every turn.

---

## Where to read what

**The authoritative docs live in the repo, version-pinned to each release.**
This wiki holds only living / cross-version / contribution-oriented content and
defers to `docs/` for everything technical. When in doubt, the tagged `docs/`
wins over the wiki.

| Topic | Read this | Lives in |
|---|---|---|
| Install + first run | [Quickstart](https://github.com/tanlnm512/cairn/blob/main/docs/quickstart.md) | `docs/` |
| Every CLI command + flag | [CLI reference](https://github.com/tanlnm512/cairn/blob/main/docs/cli-reference.md) | `docs/` |
| The 28 MCP tools | [MCP tools](https://github.com/tanlnm512/cairn/blob/main/docs/mcp-tools.md) | `docs/` |
| Env vars + `cairn.json` | [Configuration](https://github.com/tanlnm512/cairn/blob/main/docs/configuration.md) | `docs/` |
| 5-layer design | [Architecture](https://github.com/tanlnm512/cairn/blob/main/docs/architecture.md) · [overview](https://github.com/tanlnm512/cairn/blob/main/docs/architecture-overview.md) | `docs/` |
| SCIP compiler-grade indexes | [SCIP](https://github.com/tanlnm512/cairn/blob/main/docs/scip.md) | `docs/` |
| Resolution labels + worked example | [walkthrough](https://github.com/tanlnm512/cairn/blob/main/docs/examples/resolution-walkthrough.md) | `docs/` |
| Performance methodology | [Benchmarks](https://github.com/tanlnm512/cairn/blob/main/docs/benchmarks.md) | `docs/` |
| Full release history | [CHANGELOG](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md) | repo root |

> **Tip:** replace `main` in those URLs with a specific tag (e.g. `v0.6.1`) to
> read the docs exactly as they shipped with that release.

---

## This wiki

| Page | What it's for |
|---|---|
| **Home** (this page) | Navigation + pointer to `docs/` |
| [Roadmap](./Roadmap) | Near-term plans + tracked issues. Changes every release. |
| [Contributing & Codebase Map](./Contributing-&-Codebase-Map) | Contributor tour of `src/cairn/*` — where to start reading. |
| [FAQ & Troubleshooting](./FAQ-&-Troubleshooting) | Common errors, install issues per client, known gaps. |
| [Changelog Highlights](./Changelog-Highlights) | Curated, human-readable release summaries (full log in `CHANGELOG.md`). |

---

## Quick links

- **Install:** `pip install cairn-intel` (see [Quickstart](https://github.com/tanlnm512/cairn/blob/main/docs/quickstart.md))
- **Report a bug / request a feature:** [GitHub Issues](https://github.com/tanlnm512/cairn/issues)
- **Report a security issue:** [SECURITY.md](https://github.com/tanlnm512/cairn/blob/main/SECURITY.md) (private advisory, not a public issue)
- **Contribute:** [CONTRIBUTING.md](https://github.com/tanlnm512/cairn/blob/main/CONTRIBUTING.md) + [this wiki's contributing page](./Contributing-&-Codebase-Map)

## Status

**Beta — pre-1.0.** Public surfaces (CLI flags, MCP tool shapes, knowledge-file
layout) may still shift before 1.0. Feedback welcome via
[GitHub issues](https://github.com/tanlnm512/cairn/issues).

[MIT](https://github.com/tanlnm512/cairn/blob/main/LICENSE) — © 2025–2026 Tan Le
