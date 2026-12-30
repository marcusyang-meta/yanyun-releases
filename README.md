# Yanyun Overlay portable releases

This repository is the **release-only download channel** for Yanyun Overlay portable builds. It contains no source code; the Overlay and packet-runtime sources live in private repositories.

## Download

Open [Releases](../../releases) and choose the newest build marked **Pre-release**. Every successful CI build publishes a new pre-release tagged `overlay-portable-v<version>-run<run_id>.<attempt>`.

Assets in each release:

- `yanyun-overlay-<version>-portable.zip` — portable package: Overlay executable, `packet-runtime/`, WebView2 loader, docs, license materials, `BUILD-INFO.json`, `SHA256SUMS.txt`
- `BUILD-INFO.json` — source commit, CI run and tag information
- `SHA256SUMS.txt` — SHA-256 of every file inside the portable package

## Install and run

1. Download and extract the ZIP.
2. Install Npcap 1.x (external prerequisite; it is not bundled).
3. Right-click `Start-As-Admin.cmd` and run it as administrator.
4. Verify `SHA256SUMS.txt`, or compare the ZIP SHA-256 with the one in the release notes.

## Notes

- Builds are unsigned Windows x64 pre-releases, so Windows SmartScreen may warn.
- Source commit and CI run IDs are recorded in `BUILD-INFO.json`.
- This repository has no stable "latest" release by design: treat the newest Pre-release as the current build.
