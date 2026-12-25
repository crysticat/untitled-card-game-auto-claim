# Developer review — v1.3.0

## What changed

- Enforced the 120-minute minimum in storage as well as the settings widget.
- Repaired out-of-range or malformed persisted settings on load.
- Corrected interval changes for an active reminder cycle, including before the first confirmed claim.
- Made stop clear the old reminder deadline; starting again creates a fresh reminder while retaining the last successful claim timestamp.
- Stored a successful manual result and its matching scheduler state in one SQLite transaction.
- Added a SQLite integrity check, CSV history export, and single-instance lock.
- Hardened Discord channel URL validation against embedded credentials and custom ports.
- Added Windows, Apple Silicon macOS, and Intel macOS packaging workflows.
- Made local packaging names read the app version from one shared version module.

## Still intentionally unavailable

Automatic claim submission remains disabled. The codebase has no authorized UCG transport, because the documented endpoint/authentication/request/response contract has not been provided in this repository. A normal Discord user account is not automated and no browser session material is collected.

## Runtime requirements

- Python 3.12+
- PySide6 6.x for the desktop application
- Windows 10/11 x64 or macOS on the matching build architecture

## Verification

Run:

```bash
python -m unittest discover -s tests -v
python -m compileall -q .
python app.py --version
```

The test suite uses Python's standard library only. The GUI and PyInstaller packaging still need native Windows/macOS runner verification through GitHub Actions.
