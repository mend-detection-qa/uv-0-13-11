# Probe: wildcard-constraints-preview

## Metadata

| Field | Value |
|---|---|
| Pattern | `wildcard-constraints-preview` |
| Feature tags | `lockfile_format`, `version_constraints` |
| PM | uv |
| PM version under test | 0.13.11 |
| Generated | 2026-12-01T00:00:00Z |
| Target | local |

## Purpose

This probe exercises two uv 0.13.11 release features simultaneously:

### 1. `lockfile_format` — preview flag / schema interplay

uv 0.13.11 changed how preview features interact with the lock file.
When `[tool.uv] preview = true` is set in `pyproject.toml`, uv is
permitted to write preview-specific metadata into `uv.lock`. A lock
file written in this mode is **not loadable** by a uv instance that
does not have preview enabled. This is a schema-version-compatibility
boundary.

The probe captures the interplay:
- `pyproject.toml` carries `[tool.uv] preview = true`.
- The `uv.lock` was produced with preview enabled.
- Any uv instance attempting to load this lock without `preview = true`
  would reject it (or silently ignore preview fields, depending on the
  exact uv version).

**What Mend must detect.** Mend's UA does NOT have a native uv
resolver (as of the resolver knowledge current at probe generation —
see `## Mend resolver notes` below). The `preview` flag and lock file
schema version are invisible to Mend's pip-based detection path. This
probe acts as a **detection gap marker**: the expected tree reflects
the uv-resolved dependency set, but Mend may resolve differently via
the pip path.

### 2. `version_constraints` — wildcard specifier normalisation

uv 0.13.11 normalises wildcard requirements during resolution:

- `requests==2.*` → resolved to `2.32.3` (latest 2.x)
- `packaging==24.*` → resolved to `24.2` (latest 24.x)

The original specifiers are preserved in `uv.lock` under
`[package.metadata] requires-dist` for the root package, while the
`[[package]]` entries record the resolved (concrete) versions. This is
the normalisation artifact this probe targets.

**What Mend must detect.** Because Mend uses the pip resolver path
for uv projects, it will see the wildcard specifiers in `pyproject.toml`
(e.g. `requests==2.*`) and resolve them through pip at scan time. The
resolved versions may differ from those pinned in `uv.lock` depending
on when the scan runs. The probe's `expected-tree.json` documents the
uv-locked versions as the ground truth; divergences indicate Mend is
not honouring the lockfile.

## Package graph

```
wildcard-preview-probe (0.1.0)
├── packaging (24.2)      [==24.* wildcard resolved]
└── requests (2.32.3)     [==2.* wildcard resolved]
    ├── certifi (2024.12.14)
    ├── charset-normalizer (3.4.0)
    ├── idna (3.10)
    └── urllib3 (2.2.3)
```

## Python version detection

- Highest-precedence file: `.python-version` → `3.11.9`
- Also present (lower precedence):
  `pyproject.toml` `[project] requires-python = ">=3.11"`
- Mend will use: `3.11.9` from `.python-version` (PIP precedence
  chain: `.python-version` ranks above `pyproject.toml`)
- Cross-tool agreement: yes (`>=3.11` covers `3.11.9`)

## Mend config

Bucket B — no `.whitesource` (dynamic Python detection covers it;
the uv tool itself is not in the `install-tool` list and cannot be
pinned via `versioning`).

## Mend resolver notes

The upstream UA resolver knowledge (python.md, refreshed at probe
generation time) documents the following for uv projects:

- **No native uv resolver.** Mend's UA does not parse `uv.lock`
  directly. The lock file format (`[[package]]` TOML) is NOT listed
  in the Python resolver's `lock_files` metadata.
- **UV Project Filtering** (`MEND_SCA_UV_PROJECTS`). The UA can
  exclude UV-managed project manifests from scan when this env var
  is set. By default it is unset, so the pyproject.toml is scanned.
- **Detection path.** A `pyproject.toml` without `[tool.poetry]`
  triggers the **Pip Resolver**. Mend installs pip, runs
  `pip install --dry-run --report` against the declared dependencies,
  and builds the tree from pip's output — not from `uv.lock`.
- **Consequence for this probe.** The `preview = true` flag and the
  wildcard-to-concrete normalisation recorded in `uv.lock` are both
  invisible to Mend. Mend resolves `requests==2.*` and
  `packaging==24.*` through pip at scan time. If a newer 2.x patch
  of requests has been released since `uv.lock` was created, Mend
  will report the newer version while the expected tree pins the
  locked version.

This probe is therefore marked **exploratory** in addition to its
regression-bound categories: results showing version divergence
between the expected tree and Mend's output are expected and document
the lockfile-bypass bug class for uv projects.

## Version note

The resolved versions (`requests 2.32.3`, `packaging 24.2`) reflect
the latest available versions as of the probe's knowledge cutoff
(August 2025). By December 2026 (probe generation date), newer patch
releases within those wildcard ranges may exist. Regenerate `uv.lock`
with the actual uv 0.13.11 binary to get the true current pinned
versions.
