# Changelog

## 1.3.0 — reliability and packaging upgrade

- Enforce the two-hour minimum in the SQLite settings layer.
- Repair invalid or legacy settings during load.
- Fix active-cycle interval adjustments and stop/restart behavior.
- Commit a successful claim and the matching scheduler snapshot atomically.
- Add CSV export and SQLite integrity diagnostics.
- Add a single-instance application lock.
- Tighten Discord channel link validation.
- Add native Windows x64, macOS ARM64, and macOS x64 build workflows.
- Keep automatic claiming disabled pending the UCG owner's official API contract.

## 1.2.0 — two-hour review build

- Set the approved minimum reminder interval to 120 minutes.
- Add the disabled official-provider interface and owner review notes.
