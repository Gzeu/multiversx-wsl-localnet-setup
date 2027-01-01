# CI audit — multiversx-wsl-localnet-setup

Last detected failure: Security & Quality Checks: shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (Shell)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
# TODO: scrie aici comenzile reale de rulare pentru acest proiect
```
