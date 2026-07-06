# Agent Rules for skill-hub

## Repository Purpose

This repository is a local skill hub. It keeps third-party skill packages, local
skills, and stable registry entry points in one place so other projects can link
to skills without depending on scattered upstream checkouts.

## Start Here

- Architecture map: `docs/architecture/index.md`
- Operations runbook: `docs/operations/runbook.md`
- Verification matrix: `docs/testing/verification-matrix.md`
- Package operations: `docs/packages.md`
- Harness backlog: `docs/harness-backlog.md`

## Layout

- `sources/` contains upstream source repositories and checked-out versions.
- `sources/<package>/repo/` is the full upstream git clone.
- `sources/<package>/versions/<version>/` is a detached, version-specific
  worktree when a package supports tags or releases.
- `sources/<package>/skills` may point to the currently selected version's
  `skills` directory for convenience.
- `registry/<package>/<version>` is the stable public entry point for a specific
  version.
- `registry/<package>/latest` points to the newest registered version.
- `registry/<package>/codex-plugin/<version>` points to a full upstream version
  root when Codex needs a plugin manifest, assets, and skills together.
- `local/` is for user-authored skills maintained in this hub.
- `.agents/plugins/marketplace.json` is the local Codex marketplace manifest for
  this hub.
- `.agents/skills/` is a local runtime bridge for personal harness-maintenance
  skills. Keep entries relative and do not treat them as public registry API.
- `plugins/` contains local Codex plugin entry points used by the marketplace.

## Versioning Rules

- Prefer versioned registry links over direct links into `sources/`.
- Keep `latest` as a symlink to the newest registered version name, for example
  `latest -> v6.1.1`.
- Use the spelling `latest`; do not create `lastest`.
- Do not overwrite or delete older registered versions when adding a new one.
- For upstream packages, fetch tags in `sources/<package>/repo` and add new
  version worktrees under `sources/<package>/versions/`.
- For Codex plugins, keep the plain skill registry and plugin registry separate:
  `registry/<package>/<version>` should expose skills, while
  `registry/<package>/codex-plugin/<version>` should expose the upstream version
  root.

## Package Operation Docs

Before changing a package under `sources/` or `registry/`, read
`docs/packages.md` for package-specific setup, upgrade, and verification
instructions.

## Editing Rules

- Preserve existing symlink targets unless the task explicitly asks to change
  version selection.
- Use relative symlinks so the hub remains movable.
- Keep documentation concise and command-oriented.
- Do not vendor, rewrite, or edit upstream package contents unless the task is
  specifically about patching that upstream checkout.
- Do not remove user-authored files from `local/` without explicit permission.
- Preserve unrelated user changes in this hub and inside upstream worktrees.

## Verification

Run the standard check before claiming completion:

```bash
scripts/check-hub
```

The check covers symlink shape, package entry points, version pins, plugin
manifests, Codex plugin visibility, and whitespace in the current diff.

For manual inspection after structural changes, these focused views are useful:

```bash
find sources registry local plugins .agents -maxdepth 5 -print | sort
find sources registry plugins .agents -type l -exec sh -c 'for p do printf "%s -> %s\n" "$p" "$(readlink "$p")"; done' sh {} + | sort
```

When a tagged version is added, also verify the checkout:

```bash
git -C sources/<package>/versions/<version> describe --tags --exact-match
git -C sources/<package>/repo worktree list
```

For commit-pinned or otherwise untagged versions, run the package-specific
verification listed in `docs/packages.md`.

## Development Workflow Routing

| Need | Use | Read first | Project verification |
| ---- | --- | ---------- | -------------------- |
| Feature or harness design | `superpowers:brainstorming` when available | `docs/architecture/index.md` | Design approval plus `scripts/check-hub` after changes |
| Multi-step implementation | `superpowers:writing-plans`, `superpowers:executing-plans`, or `superpowers:subagent-driven-development` when available | Relevant docs and `docs/testing/verification-matrix.md` | `scripts/check-hub` |
| Bug diagnosis | `superpowers:systematic-debugging` when available | `docs/operations/runbook.md` | Targeted command plus `scripts/check-hub` if harness files changed |
| Completion proof | `superpowers:verification-before-completion` when available | `docs/testing/verification-matrix.md` | `scripts/check-hub` |
| Harness maintenance | `zq-software-agent-harness` via `.agents/skills/zq-software-agent-harness/SKILL.md` when available | This file and `docs/harness-backlog.md` | `scripts/check-hub` |

## Harness Feedback Loop

After debugging or completion verification:

1. Preserve the command, exit code, failing path, evidence, and established root
   cause.
2. Classify the result as a one-off implementation defect, confirmed harness
   gap, or unconfirmed hypothesis.
3. Return one-off implementation defects to the active debugging or
   implementation workflow; do not update the harness.
4. Treat an event as a confirmed harness gap only when evidence shows missing or
   stale instructions, an unsafe or unreliable environment, an unenforced
   architecture rule, missing verification coverage, weak observability, or a
   repeated repository-specific operation.
5. For a confirmed harness gap, update the smallest durable owner:
   `AGENTS.md`, architecture docs, runbook, package docs, check script, or
   `docs/harness-backlog.md`.
6. Rerun `scripts/check-hub` after authorized harness changes. Record uncertain
   or unauthorized improvements in `docs/harness-backlog.md`.

## Done Criteria

A change is complete when:

- the requested registry/source/local structure exists,
- all changed symlinks resolve correctly,
- relevant version pins are documented,
- `scripts/check-hub` has run successfully or any skipped checks are explained,
- unrelated upstream files and user-authored local skills are untouched.
