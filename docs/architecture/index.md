# Architecture Index

## Purpose

This repository is a filesystem-backed skill hub. Its public API is the stable
set of symlink entry points under `registry/` and, for Codex plugins, `plugins/`.
Roadmaps and task execution history belong outside this architecture index.

## System Map

| Area | Path | Owns |
| ---- | ---- | ---- |
| Entry rules | `AGENTS.md` | Agent-facing map, safety rules, workflow routing, done criteria |
| Package operations | `docs/packages.md` | Package-specific upgrade, registration, and verification commands |
| Operations | `docs/operations/runbook.md` | Local setup, standard checks, troubleshooting |
| Verification | `docs/testing/verification-matrix.md` | Required checks by change type |
| Harness backlog | `docs/harness-backlog.md` | Deferred harness gaps and drift work |
| Upstream sources | `sources/<package>/repo` | Full upstream clone |
| Version worktrees | `sources/<package>/versions/<version>` | Detached, version-specific checkout |
| Convenience skill root | `sources/<package>/skills` | Relative symlink to the selected version's skill root |
| Public skill registry | `registry/<package>/<version>` | Stable versioned skill entry point |
| Public latest alias | `registry/<package>/latest` | Relative symlink to the newest registered version name |
| Codex plugin registry | `registry/<package>/codex-plugin/<version>` | Stable plugin-root entry point when a package is installed as a Codex plugin |
| Codex marketplace bridge | `plugins/<name>` | Local marketplace entry point pointing to a plugin registry `latest` |
| Local authored skills | `local/` | User-authored skills maintained in this hub |
| Local runtime bridges | `.agents/` | Codex marketplace manifest and personal skill links for this local runtime |

## Filesystem API Contracts

- Consumers should prefer `registry/<package>/<version>` for reproducible skill
  links and `registry/<package>/latest` only when floating to the newest local
  registration is intended.
- `registry/<package>/<version>` points to the package's skill root, not
  necessarily the upstream version root. Packages with non-standard skill roots
  document that root in `docs/packages.md`.
- `registry/<package>/codex-plugin/<version>` points to the upstream version root
  when Codex needs `.codex-plugin/plugin.json`, `skills/`, and assets together.
- `plugins/<name>` points through a plugin registry `latest` symlink. It is the
  path exposed by `.agents/plugins/marketplace.json`.
- All hub-owned symlinks must be relative and resolvable from the repository
  root. Do not create absolute symlinks.
- `latest` is the only accepted spelling for floating aliases.

## Package Lifecycle

1. Fetch upstream tags or commits in `sources/<package>/repo`.
2. Add a detached version worktree under `sources/<package>/versions/`.
3. Create the versioned registry symlink.
4. Move `registry/<package>/latest` only when intentionally changing the selected
   version.
5. Update `sources/<package>/skills` when the selected version changes.
6. Add or update Codex plugin registry entries only for packages installed as
   plugins.
7. Document version pins in `README.md` and `docs/packages.md`.
8. Run `scripts/check-hub`.

## Not In Scope

This hub does not define application runtime architecture, databases, HTTP APIs,
background jobs, or production services. Upstream repositories may contain those
systems, but this hub treats upstream contents as vendored source snapshots
unless a task explicitly asks to patch them.

## When To Update This Index

Update this file when the registry contract, package lifecycle, plugin bridge,
local skill policy, or source-of-truth documents change.
