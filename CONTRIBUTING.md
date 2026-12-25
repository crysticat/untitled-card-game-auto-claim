# Contributing

Thanks for helping improve UCG Claim Companion.

## Before opening a change

- Keep the two-hour minimum enforced in the scheduler and storage layers.
- Do not add Discord self-bot behavior, user-token handling, browser-cookie extraction, or undocumented UCG endpoints.
- Keep claim submission manual unless the UCG owner provides the complete approved integration contract.
- Preserve the existing per-user data directory so upgrades do not discard settings or claim history.
- Add or update unit tests for behavior changes.

## Local checks

```bash
python -m unittest discover -s tests -v
python -m compileall -q .
python app.py --version
python app.py --check-data
```

For Windows and macOS packaging, use the matching native build script. PyInstaller does not cross-compile desktop applications.

## Pull requests

Include a short summary, the behavior changed, test results, and any manual platform checks still outstanding. Never include real Discord credentials, user tokens, cookies, or personal database files.
