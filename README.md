# UCG.lol 2-Hour Claim Companion

A Windows/macOS desktop companion for tracking UCG.lol's approved two-hour claim interval. It provides a local countdown, reminders, a Discord channel shortcut, and a one-click copy of `/claim` so you can submit the command yourself.

> **Reminder mode, not an auto-claimer.** This release does not submit Discord commands. Automatic claims remain disabled until UCG provides a documented, owner-approved API and authentication contract.

## What the app does

- Shows the two-hour countdown and next eligible claim time.
- Enforces a hard 120-minute minimum in both the settings UI and SQLite storage.
- Saves reminder state and recovers the countdown after an app restart.
- Provides start, pause, resume, and stop controls.
- Prevents multiple app instances from racing over the same database.
- Stores settings and claim history outside the installation directory.
- Validates Discord channel links before opening them.
- Copies `/claim` to the clipboard for the user to submit manually.
- Records success, cooldown, and failed attempts.
- Exports claim history to CSV and checks database integrity.

## Safety boundary

The app does not collect Discord passwords, user tokens, browser cookies, or bot credentials. It does not automate a normal Discord user account, impersonate a user through a bot, or guess private UCG endpoints. A claim must be submitted by you in Discord.

The official-provider adapter is deliberately disabled. See [the owner API checklist](docs/OWNER_API_CHECKLIST.md) before implementing any integration.

## Run from source

Requires Python 3.12 or newer:

```bash
python -m pip install -r requirements.txt
python app.py
```

On Windows, run `run_windows.bat`.

## Build locally

**Windows x64:** run `build_windows.bat` from Command Prompt with Python 3.12 installed.

**macOS:** run:

```bash
chmod +x build_macos.sh
./build_macos.sh
```

PyInstaller must build on the target OS and CPU architecture. Build on Apple Silicon for ARM64 or on Intel macOS for x64.

## Diagnostics and tests

```bash
python app.py --version
python app.py --check-data
python -m unittest discover -s tests -v
python -m compileall -q .
```

`--check-data` checks SQLite integrity and prints local claim totals without opening the GUI.

## Local data

Data is kept outside the install folder so replacing the app does not erase settings or history:

- Windows: `%APPDATA%\UCGHourlyClaimer\claimer.sqlite3`
- macOS: `~/Library/Application Support/UCGHourlyClaimer/claimer.sqlite3`
- Linux: `$XDG_DATA_HOME/UCGHourlyClaimer/claimer.sqlite3` or `~/.local/share/UCGHourlyClaimer/claimer.sqlite3`

The timer runs while the app is open or minimized to the system tray. Choosing **Quit** exits the app; this version does not install a separate background service.

## Project notes

See [CHANGELOG.md](CHANGELOG.md), [DEVELOPER_REVIEW.md](DEVELOPER_REVIEW.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

The original GTA build prompt and v1.2.0 checksum are preserved under `archive/`. No open-source license has been selected yet.
