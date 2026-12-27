# Resource Monitor

Provider-neutral telemetry and health-history service: adapters and nodes
publish snapshots, events, and heartbeats; SQLite stores them; HTTP and MCP
serve them to consumers. See `README.md` for usage.

## Setup and tests

```bash
python3 -m venv .venv                       # must be .venv in the repo root
.venv/bin/python -m pip install -e '.[test]'
.venv/bin/python -m pytest
```

The installer tests also need `zsh` (on Debian/Ubuntu: `apt-get install zsh`).

## Where things are

- `src/resource_monitor/core.py`: orchestration over `adapters.py` and `storage.py`
- `models.py`: canonical records; mirrored by `schemas/` and `docs/canonical-schema.md`
- `api.py`: HTTP API; `mcp_server.py`: MCP tools
- `consumer_boundary.py`: client-side fallback when RM is unavailable
- `scripts/`: entry points; `deploy/`: macOS launchd installers (zsh)

## Rules

- This repository is public. Never commit credentials, tokens, real machine or
  deployment details, or operational logs. That includes `docs/lessons.md`.
- The core must not import or name a vendor, harness, model, or host. Support
  for a new one is an adapter plus configuration, not a core change.
- MCP tools are read-only or advisory. Do not add one that takes an action.
- Never present old or missing data as current: missing is `unknown`, not zero
  or healthy. See `docs/staleness-semantics.md`.
- Quota output is an explicit field allowlist. See `docs/quota-contract.md`.
- `call_resource_intelligence` returns the exact conservative fallback on an RM
  outage and does not raise. See `docs/graceful-degradation.md`.

## Learning loop

Lessons from earlier sessions, loaded automatically: @docs/lessons.md

1. Before starting, apply any lesson that fits the task.
2. Check the work against something real: tests, command output, or the user's
   feedback. Your own opinion that it looks right is not a check.
3. When a check fails for a non-obvious reason, or the user corrects you, add a
   lesson in the same change as the fix. Record only causes you confirmed.
4. Fix or delete a lesson that turns out to be wrong or outdated. If a test or
   a code change can prevent the mistake, prefer that and drop the lesson.
