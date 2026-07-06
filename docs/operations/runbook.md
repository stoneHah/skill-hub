# Operations Runbook

## Local Setup

No package install is required for normal hub maintenance. Work from the
repository root:

```bash
cd /Users/zhengqun/Code/Skills/skill-hub
```

Codex plugin checks require the Codex CLI. If the CLI is available, register the
local marketplace from the repository root:

```bash
codex plugin marketplace add "$(pwd)"
codex plugin marketplace list
codex plugin list --available --json
```

## Standard Verification

Run the hub check before finishing changes:

```bash
scripts/check-hub
```

The check validates:

- diff whitespace,
- relative and resolving symlinks,
- absence of `lastest`,
- registry `latest` aliases,
- package entry points,
- Codex plugin manifests,
- current version pins,
- registry skill discovery through symlinks,
- Codex marketplace visibility when the CLI is installed.

## Package Operations

Before changing anything under `sources/` or `registry/`, read
`docs/packages.md`. It owns package-specific commands for tagged packages,
commit-pinned packages, non-standard skill roots, and plugin bridges.

Use the upstream source checkout for fetching:

```bash
git -C sources/<package>/repo fetch --tags
```

Use detached worktrees for version pins:

```bash
git -C sources/<package>/repo worktree add --detach ../versions/<version> <tag-or-commit>
```

## Troubleshooting

| Symptom | Inspect | Likely fix |
| ------- | ------- | ---------- |
| Broken skill link | `scripts/check-hub` and `readlink <path>` | Recreate the symlink as a relative path from the link location |
| `latest` points to the wrong version | `readlink registry/<package>/latest` | Replace only the `latest` symlink after confirming the intended selected version |
| Tag verification fails | `git -C sources/<package>/versions/<version> describe --tags --exact-match` | Confirm the worktree was created from the release tag, not a branch head |
| Commit pin changed | `git -C sources/<package>/versions/<version> rev-parse HEAD` | Update the version name and docs, or recreate the worktree at the documented commit |
| Codex marketplace does not show `skill-hub` | `codex plugin marketplace list` | Run `codex plugin marketplace add "$(pwd)"` from the repository root |
| `superpowers@skill-hub` is missing | `codex plugin list --available --json` | Confirm `.agents/plugins/marketplace.json`, `plugins/superpowers`, and the plugin registry symlinks resolve |

## Safety Boundaries

- Do not delete older registered versions when adding a new one.
- Do not rewrite upstream package contents unless explicitly patching that
  upstream checkout.
- Do not remove files from `local/` without explicit permission.
- Do not replace relative symlinks with absolute symlinks.
- Do not run destructive git commands unless explicitly requested.

## Completion Checklist

1. The requested source, registry, plugin, or local structure exists.
2. Version pins and package-specific notes are documented.
3. `scripts/check-hub` passes.
4. Any skipped external check is explained.
5. Unrelated upstream files and user-authored local skills are untouched.
