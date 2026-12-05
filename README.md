# dev_standards

![Specification](https://img.shields.io/badge/specification-v1.5.0-blue)

Canonical repository for `GOLDEN_STD.md`, the personal Universal Development & AI Agent Contract of wonder76.

## Lifecycle

Project stage: **Alpha**: the standard is under continuous revision.

The stage describes maturity, not the version number. The specification keeps its own version series (currently `1.x`, inherited from upstream) and is versioned independently of application lifecycle stages, as defined in §8 of `GOLDEN_STD.md`. The `0.x.y` series for Alpha applies to application projects, not to this standard.

This repository hosts the standard document; individual application projects declare their own lifecycle stage in their `README.md` or `AGENTS.md`.

## Contents

- `GOLDEN_STD.md` — the standard (specification v1.5.0)
- `VERSION` — current specification version
- `CHANGELOG.md` — published specification editions
- `docs/` — reserved for module and supporting documentation

## Sync for AI coding assistants

Check for a newer version:

```bash
curl -s https://raw.githubusercontent.com/wonder76/dev_standards/refs/heads/main/VERSION
```

Synchronize a local copy:

```bash
curl -s https://raw.githubusercontent.com/wonder76/dev_standards/refs/heads/main/GOLDEN_STD.md -o GOLDEN_STD.md
```

## Versioning

This standard follows §8 of `GOLDEN_STD.md`. Documentation-only and test-only patches do not require a version bump. When publishing a new specification edition, synchronize the header `Specification Version`, identifier, revision history, `VERSION`, this README badge, and the changelog.
