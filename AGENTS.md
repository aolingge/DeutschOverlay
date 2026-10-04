# AGENTS.md

## Test commands
python -m pytest
python -m pytest tests/test_app_smoke.py tests/test_package_layout.py

## Project scope
- DeutschOverlay is a Windows Python/PySide6 application.
- Keep loop runs focused on test failures, packaging checks, and small maintenance items.
- Do not run unattended audio capture, model downloads, publishing, or installer changes.

## Loop conventions
- Report-only week one (L1) before enabling auto-fix (L2)
- See LOOP.md for cadence and human gates
