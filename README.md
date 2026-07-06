# skill-hub

Local hub for third-party and personal Codex skills.

## Layout

```text
skill-hub/
  sources/
    superpowers/
      repo/                  # upstream git clone
      versions/
        v6.1.1/              # checked-out version worktree
      skills -> versions/v6.1.1/skills
  registry/
    superpowers/
      v6.1.1 -> ../../sources/superpowers/versions/v6.1.1/skills
      latest -> v6.1.1
  local/
```

`registry/<package>/<version>` is the stable public entry point. `latest`
points to the newest registered version.

## Use From A Project

```bash
mkdir -p my-project/.skills
ln -s ../../skill-hub/registry/superpowers/latest my-project/.skills/superpowers
```

For a fixed version:

```bash
ln -s ../../skill-hub/registry/superpowers/v6.1.1 my-project/.skills/superpowers
```

## Add A New Superpowers Version

From the `skill-hub` root:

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
