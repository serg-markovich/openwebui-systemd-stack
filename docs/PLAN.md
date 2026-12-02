# PLAN — openwebui-systemd-stack

## Goal

Local AI stack for a laptop: Open WebUI in Docker + Ollama on the host, managed by a systemd user service with XDG desktop launchers. Start on demand, battery-friendly, no root for daily use.

## Status

MAINTENANCE — v1.6.0, working stack; low activity, docs synced (per the README, 2026-11-25).

## Next steps

- [ ] TODO: extract concrete next steps from `CONTEXT.md` (only verified facts here).

## Not now

- Updating the Open WebUI image without cause (`make update` — as versions ship).
- Changing the networking scheme (Docker bridge → Ollama) — it works, leave it alone.

## Open questions

- Rename the `master` branch to `main` for consistency with the other repos?

## Links

- [AGENTS.md](../AGENTS.md), [CONTEXT.md](../CONTEXT.md), `docs/ARCHITECTURE.md`, `docs/QUICK_START.md`, `docs/SECURITY.md`
- `../_hub/context/` — shared workspace context.
