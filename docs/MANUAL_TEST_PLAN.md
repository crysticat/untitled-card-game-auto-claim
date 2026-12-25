# Manual test plan

Run the unit tests and compile check before testing the desktop interface:

```bash
python -m unittest discover -s tests -v
python -m compileall -q .
python app.py --version
python app.py --check-data
```

## Windows and macOS smoke tests

- Launch the app from source and from a packaged build.
- Confirm the dashboard opens, the countdown updates, and all controls respond.
- Confirm the app rejects an interval shorter than 120 minutes.
- Save settings, close the app, reopen it, and confirm settings/history remain.
- Start, pause, resume, and stop a reminder cycle.
- Change the interval during an active cycle and confirm the next deadline updates correctly.
- Record a confirmed success and verify the cooldown is persisted.
- Force-close and relaunch during a countdown; verify safe recovery from the last saved state.
- Confirm a second app instance is blocked with a clear message.
- Check tray minimize/restore and Quit behavior.
- Test valid Discord channel links and reject malformed, credential-bearing, non-HTTPS, or unexpected-host URLs.
- Confirm the helper copies only `/claim`; the user submits the command manually.
- Export the claim history to CSV and open it in a spreadsheet.
- Run `--check-data` and confirm a healthy database reports success.
- Test an empty database and a deliberately corrupted test copy without damaging the original user data.

## Release checks

- Build on Windows x64, Apple Silicon macOS, and Intel macOS separately.
- Verify output filenames include the version and platform.
- Verify SHA-256 files match the corresponding binary/archive.
- Test installation, launch, upgrade, and removal on clean test machines.
- Confirm an app update does not delete the per-user SQLite database.
- Verify macOS app signing/notarization separately before distributing publicly.

Do not mark a platform build as verified until the native build and smoke test have both completed on that platform.
