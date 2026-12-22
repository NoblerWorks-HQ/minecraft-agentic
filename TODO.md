# TODO

Working task list for **minecraft-agentic**. Read this at the start of a work session and keep it current as work completes - check items off with a date, add follow-ups as they surface. Stale TODOs are worse than none. Security debt (if any) is tracked separately in `SECURITY-DEBT.md`.

---

## Security audit 2026-12-16 Low (findings `engineering-standards/docs/SECURITY-AUDIT-VERIFIED-2026-12-16.md`)
- [x] 2026-12-18 "upgrade check": the web panel's websocket `upgrade` handler now runs the same Origin/Host guard as POSTs (`isAllowedUpgrade` in `src/http-guard.js`, tests in `test/http-guard.test.mjs`).
- [x] 2026-12-18 `npm audit`: 6 advisories (engine.io, ws, minimatch, semver; 5 high) cleared in-range by lockfile bumps; `npm test` passes. No major bumps needed.
- [ ] 2026-12-21 (Claude) next `npm run web` session: the browser viewer still connects (websocket through the guarded upgrade). ✏️ 2026-12-20 not yet: no session since; no Minecraft server on :25565 here (refused)
- *2 closed items archived (last 2026-12-20): [docs/TODO-ARCHIVE-2026-Q4.md](docs/TODO-ARCHIVE-2026-Q4.md#security-audit-2026-12-16-low-findings-engineering-standardsdocssecurity-audit-verified-2026-12-16md)*
- [x] 2026-12-21 (Claude) next `npm run web` session: the browser viewer still connects (websocket through the guarded upgrade).
