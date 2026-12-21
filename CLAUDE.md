# openwebui-systemd-stack

Public repo. Laptop AI stack: Open WebUI in Docker + Ollama on the host, managed by a systemd
user service and XDG desktop launchers. Infra only: Bash, Make, Compose — no app code, no build step.

## Never
- Never edit generated copies in `~/.config/systemd/user/` or `~/.local/share/applications/`: `systemd/*.template` and `desktop/*.template` are the source of truth.
- Never put absolute paths or `$HOME` into templates: use `%%INSTALL_PATH%%`.
- Never hardcode the volume name in new code: `openwebui-stack_open-webui` depends on the clone directory name.
- Never commit `.env`, `backups/`, or generated `desktop/*.desktop`.
- Do not invent a test framework or change the Docker-bridge → host-Ollama networking without asking.

## Commands
- Verify (the CI gate): `make verify` (= `make lint`: `bash -n`, `shellcheck`, `docker compose config -q`)
- Diagnostics: `make doctor` · Status / logs: `make status` / `make logs`
- `make install`, `make start/stop/update`, `make backup/restore` touch the real system: run only when asked.

## Where things live
- `docker-compose.yml` — single `open-webui` service, named volume, healthcheck, `restart: "no"`.
- `Makefile` — the only operator entrypoint; wraps `systemctl --user` + `docker`, renders templates.
- `scripts/` — runtime helpers; `docs/` — user docs (`ARCHITECTURE.md`, `SECURITY.md`, ...).

## Code conventions
- New Bash: `#!/usr/bin/env bash`, `set -euo pipefail`, quote all vars, resolve root via `BASH_SOURCE` (see `scripts/update.sh`).
- Version bump: image tag in `docker-compose.yml` **and** `OPENWEBUI_VERSION` in `.env.example` **and** a `CHANGELOG.md` entry (Compose does not read `OPENWEBUI_VERSION`).
- After infra changes, re-check examples in `docs/ARCHITECTURE.md`.

## Done means
- `make verify` passes.

## Plan and decisions
- Plan and queue: `docs/plan.md`.
- Before architectural changes, check `docs/decisions.md`.
