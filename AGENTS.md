# openwebui-systemd-stack — agent rules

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

## Context
`CONTEXT.md` is read at session start (see Workspace baseline). Key sections:
- §Now / §Next — current state and next steps
- §Decisions — do not reverse without asking

## Workspace baseline
- Docs and commits in English. Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`).
- Never read, print, or commit `.env`, keys, or tokens.
- Small, scoped changes; do not refactor unrelated code.
- Behavior change → add or update a test where the repo has tests; user-visible change → update docs.
- Do not push, merge, tag, or release unless asked. Cloud/remote session: work on a branch, open a PR.
- Session: start by reading this repo's `CONTEXT.md` §Now / §Next, even for a concrete task. At the end, if state
  changed, update §Now / §Next and propose deleting finished items; delete only after the owner confirms.
