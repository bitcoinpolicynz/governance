# Vendored Components

This repository contains a vendored (copied) snapshot of the reusable
governance scaffolding. It is self-contained: nothing here references the
source repository at runtime, and updates are pulled in manually by
re-vendoring.

| Source | Ref | Vendored |
|---|---|---|
| https://github.com/infra-commons/governance | `feat/governance-in-a-box-components` @ `8dc24ef` | 2026-07-07 |

Upstream licence (Apache-2.0) and NOTICE are preserved in this repo.

## Re-vendoring

```bash
git -C <fresh-clone-of-source> archive <ref> | tar -x -C .
# then review the diff — local BPNZ-specific files (this file, README header)
# must survive; org.yml and meetings/ are gitignored and unaffected.
```
