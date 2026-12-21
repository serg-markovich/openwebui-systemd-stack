# Decisions

Decisions of this repo with their reasons. Do not reverse one without asking the owner.

- Ollama binds to `0.0.0.0` and the UI port is published on `0.0.0.0`; protection relies on the host firewall (see `docs/SECURITY.md`).
- Container has no restart policy: the systemd user unit owns the lifecycle (start on demand, battery-friendly).
