# skill-hub

Local hub for third-party and personal Codex skills.

## Layout

```text
skill-hub/
  sources/
    <package>/
      repo/                  # upstream git clone
      versions/
        <version>/           # checked-out version worktree
      skills -> versions/<version>/<skill-root>
  registry/
    <package>/
      <version> -> ../../sources/<package>/versions/<version>/<skill-root>
      latest -> <version>
  local/
```

`registry/<package>/<version>` is the stable public entry point. `latest`
points to the newest registered version. Most packages use `skills` as the
skill root; package-specific exceptions are documented in `docs/packages.md`.

## Registered Packages

| Package | Latest | Notes |
| --- | --- | --- |
| `awesome-gpt-image-2` | `gpt-image-2-style-library-v1.0.4` | Tagged upstream release; skill root is `agents/skills` |
| `superpowers` | `v6.1.1` | Tagged upstream release |
| `taste-skill` | `main-b177427` | Commit-pinned upstream main |

## Use From A Project

```bash
mkdir -p my-project/.skills
ln -s ../../skill-hub/registry/<package>/latest my-project/.skills/<package>
```

For a fixed version:

```bash
ln -s ../../skill-hub/registry/<package>/<version> my-project/.skills/<package>
```

## Package Operations

See `docs/packages.md` for package-specific setup, upgrade, and verification
commands.
