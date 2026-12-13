---
title: "Hermes upgrade ledger (LOG LINE)"
date: 2026-12-13
---

# Hermes upgrade ledger (LOG LINE)

One line per base-image transition of the wrapper's `FROM` tag, oldest first. Append a line for every bump — the format and rules live in [the report contract](solutions/workflow-issues/hermes-upgrade-report-contract.md); `UNKNOWN` beats a guess. Correlate any later regression with the transition that plausibly caused it.

```
2026-10-31 | v2026.8.3 → v0.22.5 | UNKNOWN | PM rework: uv symlink, npm 12 flags, sealed venv, USER root; honcho moved to runtime (PR #1)
2026-11-24 | v0.22.5 → v0.23.4 | UNKNOWN | All assumptions held; nano added; catalog caveat retired; pnpm warning cosmetic (PR #3)
2026-12-13 | v0.23.4 → v1.0.2 | UNKNOWN | Olympus: dashboard/serve deprecated, dashboard.sessions→gateway; Webapp adopted at runtime; assumptions held
```
