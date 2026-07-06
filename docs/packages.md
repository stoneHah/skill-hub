# Package Operations

This document records package-specific operations for skills managed by this
hub. Keep general hub rules in `AGENTS.md`; add package details here as new
packages are registered.

## superpowers

`superpowers` is managed as an upstream third-party package.

```text
sources/superpowers/repo
sources/superpowers/versions/<version>
registry/superpowers/<version>
registry/superpowers/latest
```

### Add A New Tagged Version

From the repository root:

```bash
cd sources/superpowers/repo
git fetch --tags
git worktree add --detach ../versions/vX.Y.Z vX.Y.Z
cd ../../..
ln -s ../../sources/superpowers/versions/vX.Y.Z/skills registry/superpowers/vX.Y.Z
rm registry/superpowers/latest
ln -s vX.Y.Z registry/superpowers/latest
rm sources/superpowers/skills
ln -s versions/vX.Y.Z/skills sources/superpowers/skills
```

### Verify

From the repository root:

```bash
test -d registry/superpowers/latest
test -f registry/superpowers/latest/brainstorming/SKILL.md
git -C sources/superpowers/versions/vX.Y.Z describe --tags --exact-match
git -C sources/superpowers/repo worktree list
```
