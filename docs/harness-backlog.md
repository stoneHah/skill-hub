# Agent Harness Backlog

| Gap | Layer | Risk | Proposed asset | Validation | Priority |
| --- | ----- | ---- | -------------- | ---------- | -------- |
| Add CI or pre-commit hook for `scripts/check-hub` | Feedback sensor | Local checks can be skipped before commit | `.github/workflows/check-hub.yml` or a documented local hook | CI run or hook smoke test | P1 |
| Add Markdown link checking if docs grow | Feedback sensor | Broken internal doc links may not be caught by structural checks | Lightweight Markdown/link checker | Checker passes on `AGENTS.md`, `README.md`, and `docs/` | P2 |
| Decide whether personal `.agents/skills` links should be tracked or local-only | Governance | Personal runtime links may not be portable across machines | Policy note in `docs/architecture/index.md` or `.gitignore` update | `scripts/check-hub` plus `git status --short` review | P1 |
| Add package template for registering a new upstream skill package | Executable control | Manual symlink steps are easy to mistype | `docs/templates/package-registration.md` or `scripts/register-package` | Dry run against a fixture package | P2 |
