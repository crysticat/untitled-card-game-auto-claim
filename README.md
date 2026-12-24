# UCG 2-Hour Claim Companion

A Windows desktop companion for tracking the UCG.lol claim cooldown. The configured minimum interval is **2 hours (120 minutes)**.

## Current status

This repository contains the v1.2.0 review-source package locally, but the source ZIP still needs to be uploaded as a repository file or GitHub Release asset. The GitHub connection available for this task can create and update text files, but cannot upload binary release assets or rename repositories.

**Automatic claim submission is not enabled.** The integration layer intentionally remains disabled until UCG.lol's owner supplies the approved API endpoint, authentication method, request format, and response format. This project does not automate Discord user accounts, use self-bots, or extract browser session cookies.

## Source package

- Intended package: `UCG_2-Hour_Claim_Companion_v1.2.0_review_source.zip`
- SHA-256: `7267e5e378099ab2af09e0958c455f507e961702f80a69ef49fca08bba457b20`
- Package contents: PySide6 desktop app, scheduler, SQLite storage, Discord helper, disabled API integration contract, Windows run/build scripts, and tests.
- See `DEVELOPER_REVIEW.md` inside the source package for integration requirements and review notes.

## Build

The package targets Python 3.12+ and PySide6. On Windows, extract the source package and run `build_windows.bat` from its project directory.

## Existing project files

The original Project Suncoast GTA build prompt has been kept in this repository unchanged while this claim-companion project is being added.
