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
registry/superpowers/codex-plugin/<version>
registry/superpowers/codex-plugin/latest
plugins/superpowers
```

`registry/superpowers/latest` is the stable entry point for plain skills and
points to a version's `skills` directory.

`plugins/superpowers` is the Codex plugin entry point used by the local
`skill-hub` marketplace. It points through
`registry/superpowers/codex-plugin/latest` to the upstream version root so the
upstream `.codex-plugin/plugin.json`, `skills/`, and `assets/` are used
directly.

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
mkdir -p registry/superpowers/codex-plugin
ln -s ../../../sources/superpowers/versions/vX.Y.Z registry/superpowers/codex-plugin/vX.Y.Z
rm registry/superpowers/codex-plugin/latest
ln -s vX.Y.Z registry/superpowers/codex-plugin/latest
rm sources/superpowers/skills
ln -s versions/vX.Y.Z/skills sources/superpowers/skills
```

If the Codex marketplace entry is missing, recreate it from the repository
root:

```bash
mkdir -p plugins
ln -s ../registry/superpowers/codex-plugin/latest plugins/superpowers
```

Register and install the local Codex plugin:

```bash
codex plugin marketplace add "$(pwd)"
codex plugin add superpowers@skill-hub
```

### Verify

From the repository root:

```bash
test -d registry/superpowers/latest
test -f registry/superpowers/latest/brainstorming/SKILL.md
test -d registry/superpowers/codex-plugin/latest
test -f registry/superpowers/codex-plugin/latest/.codex-plugin/plugin.json
test -f plugins/superpowers/.codex-plugin/plugin.json
git -C sources/superpowers/versions/vX.Y.Z describe --tags --exact-match
git -C sources/superpowers/repo worktree list
codex plugin marketplace list
codex plugin list --available --json
scripts/check-hub
```

## taste-skill

`taste-skill` is managed as an upstream third-party package from
`https://github.com/Leonxlnx/taste-skill`.

The upstream repository did not have release tags when it was registered, so
versions are pinned by commit and named `main-<short-sha>`.

Current registered version:

```text
main-b177427
b17742737e796305d829b3ad39eda3add0d79060
```

```text
sources/taste-skill/repo
sources/taste-skill/versions/<version>
registry/taste-skill/<version>
registry/taste-skill/latest
```

### Add A New Commit-Pinned Version

From the repository root:

```bash
cd sources/taste-skill/repo
git fetch origin main
commit=$(git rev-parse --short=7 origin/main)
full_commit=$(git rev-parse origin/main)
git worktree add --detach ../versions/main-$commit $full_commit
cd ../../..
ln -s ../../sources/taste-skill/versions/main-$commit/skills registry/taste-skill/main-$commit
rm registry/taste-skill/latest
ln -s main-$commit registry/taste-skill/latest
rm sources/taste-skill/skills
ln -s versions/main-$commit/skills sources/taste-skill/skills
```

### Verify

From the repository root:

```bash
test -d registry/taste-skill/latest
test -f registry/taste-skill/latest/taste-skill/SKILL.md
git -C sources/taste-skill/versions/main-b177427 rev-parse --short=7 HEAD
git -C sources/taste-skill/repo worktree list
```

## awesome-gpt-image-2

`awesome-gpt-image-2` is managed as an upstream third-party package from
`https://github.com/freestylefly/awesome-gpt-image-2`.

The upstream repository publishes tagged releases for the packaged skill. The
skill root is `agents/skills`, not a top-level `skills` directory.

Current registered version:

```text
gpt-image-2-style-library-v1.0.4
e1d07c98fe8c01aa1f6567b5f6d7987e517688fa
```

```text
sources/awesome-gpt-image-2/repo
sources/awesome-gpt-image-2/versions/<version>
sources/awesome-gpt-image-2/skills -> versions/<version>/agents/skills
registry/awesome-gpt-image-2/<version>
registry/awesome-gpt-image-2/latest
```

### Add A New Tagged Version

From the repository root:

```bash
cd sources/awesome-gpt-image-2/repo
git fetch --tags
git worktree add --detach ../versions/gpt-image-2-style-library-vX.Y.Z gpt-image-2-style-library-vX.Y.Z
cd ../../..
ln -s ../../sources/awesome-gpt-image-2/versions/gpt-image-2-style-library-vX.Y.Z/agents/skills registry/awesome-gpt-image-2/gpt-image-2-style-library-vX.Y.Z
rm registry/awesome-gpt-image-2/latest
ln -s gpt-image-2-style-library-vX.Y.Z registry/awesome-gpt-image-2/latest
rm sources/awesome-gpt-image-2/skills
ln -s versions/gpt-image-2-style-library-vX.Y.Z/agents/skills sources/awesome-gpt-image-2/skills
```

### Verify

From the repository root:

```bash
test -d registry/awesome-gpt-image-2/latest
test -f registry/awesome-gpt-image-2/latest/gpt-image-2-style-library/SKILL.md
git -C sources/awesome-gpt-image-2/versions/gpt-image-2-style-library-v1.0.4 describe --tags --exact-match
git -C sources/awesome-gpt-image-2/repo worktree list
```
