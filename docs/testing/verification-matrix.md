# Verification Matrix

Use this matrix to choose checks by change type. Always run `scripts/check-hub`
before claiming completion for harness changes.

| Change type | Minimum checks | Extra checks | Notes |
| ----------- | -------------- | ------------ | ----- |
| Docs only | `git diff --check`; `scripts/check-hub` | Preview rendered Markdown when formatting matters | Keep root docs concise and link to deeper docs |
| Registry or plugin symlink change | `scripts/check-hub`; inspect `find sources registry plugins .agents -type l ...` output | Manually inspect moved `latest` target | Preserve older version links |
| Tagged upstream version | `scripts/check-hub`; `git -C sources/<package>/versions/<version> describe --tags --exact-match`; `git -C sources/<package>/repo worktree list` | Package-specific checks from `docs/packages.md` | Fetch tags in the upstream repo first |
| Commit-pinned upstream version | `scripts/check-hub`; `git -C sources/<package>/versions/<version> rev-parse HEAD`; `git -C sources/<package>/repo worktree list` | Compare full commit against `docs/packages.md` | Use version names like `main-<short-sha>` |
| Codex plugin bridge | `scripts/check-hub`; `codex plugin marketplace list`; `codex plugin list --available --json` | Reinstall the plugin only when changing installation state | `codex plugin marketplace list` does not support `--json` in the current CLI |
| Local authored skill | `scripts/check-hub`; inspect `local/<skill>/SKILL.md` | Run the skill's own verification if it documents one | Do not remove local files without explicit permission |
| Upstream package patch | Upstream package tests plus `scripts/check-hub` | Package-specific CI or release checks | Keep hub docs separate from upstream implementation docs |

## Standard Check Scope

`scripts/check-hub` is intentionally structural. It proves the hub can resolve
and expose registered skills and plugins. It does not prove that upstream
package internals work beyond the package-specific checks documented in
`docs/packages.md`.
