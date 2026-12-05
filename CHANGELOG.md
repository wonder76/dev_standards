# Changelog

Published editions of `GOLDEN_STD.md`. The full history, including upstream editions before the personal fork, is in the Specification Revision History table of `GOLDEN_STD.md`.

## 1.5.0 (2026-12-05)

- **Standard**: added the Rewritten Remote History rule to §1. After a history rewrite and force push (e.g. to remove an exposed email or secret), agents must detect it on `git fetch`, preserve any local work, and only then realign with `git reset --hard origin/<branch>`, never pushing the old history back. History rewrites must use `--force-with-lease` and be reported to the user.
- **Docs/Test**: synchronized header, identifier, revision history, `VERSION`, README badge, and this changelog. Validation: `git diff --check` clean, version strings consistent across files. No application suite applies (documentation-only repository).

## 1.4.0 (2026-12-05)

- **Standard**: added the Repository Setup Rule for local AI agent settings. `.claude/settings.local.json` can contain tokens or passwords from commands approved with "don't ask again", so agents must keep it in the repository `.gitignore`, check the machine-wide `core.excludesFile`, and report and rotate secrets if the file is already tracked.
- **Repository**: added `.gitignore` applying the same rule to this repository.
- **README**: clarified that the Alpha stage describes the standard's maturity, while its specification version follows its own `1.x` series independently of application lifecycle versioning.
- **Docs/Test**: synchronized header, identifier, revision history, `VERSION`, README badge, and this changelog. Validation: `git diff --check` clean, version strings consistent across files, Markdown links checked. No application suite applies (documentation-only repository).

## 1.3.1 (2026-09-08)

- **Standard**: personal fork of the universal standard. Repository references and sync URLs repointed to `wonder76/dev_standards`; framework-specific UI examples generalized. Content baseline matches upstream v1.3.1.
