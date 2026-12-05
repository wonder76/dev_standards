# dev_standards

![Specification](https://img.shields.io/badge/specification-v1.4.0-blue)

Canonical repository for `GOLDEN_STD.md`, the personal Universal Development & AI Agent Contract of wonder76.

## Lifecycle

Project stage: **Alpha** (`0.x.y`-style continuous revision of the standard itself).

This repository hosts the standard document; individual application projects declare their own lifecycle stage in their `README.md` or `AGENTS.md`.

## Contents

- `GOLDEN_STD.md` — the standard (specification v1.4.0)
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
