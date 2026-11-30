# Changelog

Changes to the packaging scripts and automation. Continuum application versions are not listed here; each GitHub Release names the version it packages.

## 2026-11-30

- `Install.ps1`, `Uninstall.ps1` and `Detect.ps1` now work when PowerShell runs in Constrained Language Mode (AppLocker or App Control for Business script enforcement). Before, the install exited 1 and Intune reported `0x80070001`. Replace both the package file and `Detect.ps1` in the Intune app to pick this up.
- The smoke test runs a second pass in Constrained Language Mode.
- Troubleshooting: added the `0x80070001` and `0x80070005` symptoms and corrected the `0x8007013A` row.

## 2026-10-02

- Initial public release.
- `Get-Installer.ps1` now refuses an installer whose Authenticode signature is not valid or not issued to `OnePlace Company Inc.`, and returns a structured result.
- `Build-Kit.ps1` pins Microsoft's Content Prep Tool to a commit and verifies its SHA-256 and signature; names the package `Continuum-<version>-<arch>.intunewin`; writes `kit-manifest-<arch>.json` next to the text manifest; accepts `-ExpectedVersion`.
- Added `tests/` (constants drift, package structure, smoke test) and `tools/New-ReleaseNotes.ps1`.
- Added the weekly publish workflow and CI.
- No change to `Install.ps1`, `Uninstall.ps1`, `Common.ps1` or `Detect.ps1`.
