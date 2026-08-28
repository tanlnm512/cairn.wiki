# Changelog Highlights

> Curated, human-readable release summaries. For the complete, authoritative
> history (every fix, every migration), read
> [CHANGELOG.md](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md).
>
> This page lags CHANGELOG.md on purpose — it's the "what matters" view, not
> the ledger.

---

## [Unreleased] — environment propagation + wiring verification

**Focus:** custom `CAIRN_HOME` installs work end-to-end — the root cause of
[#70](https://github.com/tanlnm512/cairn/issues/70), where a client-spawned
server silently resolved an empty default store.

- **Every generated integration now carries the store location**: stdio MCP
  registrations embed `env.CAIRN_HOME` across all nine client shapes (the
  Claude global-scope registration uses the verified `claude mcp add -e`
  form), generated hook commands and the git post-commit template embed the
  assignment, and the LaunchAgent plist propagates it to the SSE daemon.
  Default-home installs generate **byte-identical** configs.
- **Missing stores fail loudly**: the error names the resolved path, the env
  resolution chain, and the remediation — on both the server boot and CLI
  paths — instead of a raw `sqlite3.OperationalError`.
- **Two verification layers**: `cairn install-agents` spawn-verifies every
  written stdio registration (per-client PASS/FAIL naming both stores on
  mismatch), and `cairn doctor` gains a tenth `environment` check (store
  existence, registration consistency with mixed severity, platform/transport
  supportability, binary coherence). `cairn config --json` is a new
  read-only resolution probe.
- A changed-`CAIRN_HOME` reinstall now refreshes stale env in the
  zcode/opencode/kilo config shapes.

Spec-driven build: `specs/archive/2026-08-28-env-propagation/` (23 tasks,
6 phases). Tests: 2602 passed.

---

## 0.6.1 (2026-08-07) — post-audit hardening

**Focus:** no API changes. Two threads of work landed:

### Incremental reindex correctness
`cairn update` had a class of bugs where derived state under-refreshed and
incoming edges broke silently. Highlights:
- `incremental_update` now **rebuilds `dataflow` + `transitive_edges`** after a
  change (previously only `cairn build` did → stale impact lookups post-update).
- New `resolver.repair_incoming_edges` re-resolves edges from *other* files
  that pointed at re-created symbols, and backfills `target_name` (was cleared
  to NULL on resolved edges).
- `--repo` builds take the advisory `build_lock` (concurrent builds raise
  instead of interleaving writes).
- Each file's delete+reinsert is one transaction (rollback on failure).

### Code↔docs reconciliation
A 7-agent parallel audit of full `src/` vs every doc surfaced 12 high + 23
medium + 34 low discrepancies; **all 12 high + 5 medium fixed in this release**:
- Broken README install example (`--client claude,cursor` → repeated flags).
- `opencode` installable but not uninstallable via `--client`.
- Stale install template regenerating wrong ANN / recall_memory / layer claims
  into every fresh AGENTS.md.
- "wiki generate is critic-gated" overclaim scoped to compass only.
- SCIP `configuration.md` row: "skipped by tree-sitter" → actual coexistence-
  then-merge model.
- Version drift (README / SECURITY / `architecture.html`) refreshed to 0.6.x.

**Also folded from `[Unreleased]`** (work that predated the audit): the
vertical-rail flow UI for `cairn init` / `cairn build`, hybrid SCIP/tree-sitter
indexing, and the portable `.kg` database.

**Tests:** 597 passed, 1 skipped.

---

## 0.6.0 (2026-08-05)

**Focus:** `install-agents` gets an interactive checkbox picker;
`scripts/install.sh` no longer silently mis-installs semantic-search deps or
wires up AI-client hooks that fail on every invocation.

See the [full 0.6.0 entry](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md)
in CHANGELOG.md.

---

## Earlier releases

- **[0.5.x](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md)** —
  MCP tool-count reconciliation, Go parser, PEP 440 version comparison in
  `cairn upgrade`, README rewrite to lead with PyPI install.
- **[0.4.0](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md)** —
  inaugural documented release (prior history was internal).

Full detail for every version is in
[CHANGELOG.md](https://github.com/tanlnm512/cairn/blob/main/CHANGELOG.md).

---

## How releases work

cairn uses tag-triggered PyPI Trusted Publishing (no API tokens):

1. CHANGELOG `[Unreleased]` → `[X.Y.Z] - YYYY-MM-DD`; bump `pyproject.toml` +
   `src/cairn/__init__.py`.
2. Commit `release: X.Y.Z`, merge to `main`.
3. `git tag vX.Y.Z && git push origin vX.Y.Z`.
4. `.github/workflows/release.yml` builds wheel + sdist, publishes to PyPI,
   cuts a GitHub Release.

See [docs/release-checklist.md](https://github.com/tanlnm512/cairn/blob/main/docs/release-checklist.md)
for the pre-release pass each tag runs through.
