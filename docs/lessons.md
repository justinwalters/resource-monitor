# Lessons

Confirmed mistakes and surprises, one line each. `CLAUDE.md` says when to add,
fix, or remove one. This file is public: no secrets or private details.

Format: `- YYYY-MM-DD: what went wrong -> what to do (how it was confirmed)`

- 2026-12-27: `test_node_heartbeat_cli_rejects_invalid_interval` fails with `ModuleNotFoundError` -> install the package with `pip install -e '.[test]'`; pytest's `pythonpath` does not reach scripts run as subprocesses (passed once installed)
- 2026-12-27: Installer tests fail with `FileNotFoundError` for a `deploy/*.sh` file that exists -> install `zsh`, the scripts' interpreter (error went away once installed)
- 2026-12-27: `test_install_service.py` fails with "Python interpreter is not executable" -> create the virtualenv at `.venv` in the repo root; the tests hard-code that path (failed with a virtualenv elsewhere)
