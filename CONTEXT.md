# openwebui-systemd-stack — context

## Now (2026-12-08)
MAINTENANCE, v1.6.0. Working stack; low activity. Default branch is `master` (CI runs on `master` only).

## Next
- [ ] Make the image tag env-driven: `OPENWEBUI_VERSION` is declared in `.env.example` but Compose ignores it, so `make update` only re-pulls the pinned tag.
- [ ] Stop hardcoding the volume name in `Makefile` backup/restore (breaks if the clone directory is renamed).
- [ ] Respect `WEBUI_PORT`: `Makefile` echo and `scripts/start-with-browser.sh` hardcode `localhost:3000`.

## Not now
- Updating the image without a reason.
- Changing the Docker-bridge → host-Ollama networking (works).

## Open questions
- Rename `master` → `main` for consistency with the other repos? (CI triggers would need updating.)

## Decisions
- Ollama binds to `0.0.0.0` and the UI port is published on `0.0.0.0`; protection relies on the host firewall (see `docs/SECURITY.md`).
- Container has no restart policy: the systemd user unit owns the lifecycle (start on demand, battery-friendly).
