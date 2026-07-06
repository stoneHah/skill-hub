# AGENTS.md

## Repository Purpose

This repository is a local skill hub. It keeps third-party skill packages, local
skills, and stable registry entry points in one place so other projects can link
to skills without depending on scattered upstream checkouts.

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
- `local/` is for user-authored skills maintained in this hub.

## Versioning Rules

- Prefer versioned registry links over direct links into `sources/`.
- Keep `latest` as a symlink to the newest registered version name, for example
  `latest -> v6.1.1`.
- Use the spelling `latest`; do not create `lastest`.
- Do not overwrite or delete older registered versions when adding a new one.
- For upstream packages, fetch tags in `sources/<package>/repo` and add new
  version worktrees under `sources/<package>/versions/`.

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

## Verification

After structural changes, run focused checks from the repository root:

```bash
find sources registry local -maxdepth 5 -print | sort
find sources registry -type l -exec sh -c 'for p do printf "%s -> %s\n" "$p" "$(readlink "$p")"; done' sh {} + | sort
```

When a tagged version is added, also verify the checkout:

```bash
git -C sources/<package>/versions/<version> describe --tags --exact-match
git -C sources/<package>/repo worktree list
```

For commit-pinned or otherwise untagged versions, run the package-specific
verification listed in `docs/packages.md`.

## Done Criteria

A change is complete when:

- the requested registry/source/local structure exists,
- all changed symlinks resolve correctly,
- relevant version pins are documented,
- verification commands have been run and their results checked,
- unrelated upstream files and user-authored local skills are untouched.
