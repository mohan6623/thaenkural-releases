# Improvement ideas — thaenkural-releases

This repo is meant to be the **release channel** for ThaenKural (Tamil dictation for Windows): installers + auto-update manifest. Today it only has a two-line README. Below are concrete improvements, ordered roughly by impact.

## 1. Ship a real auto-update manifest

- Add a versioned update feed (e.g. `latest.yml` / `latest.json` or WinGet-style) with `version`, download URL, SHA-256, release notes, and minimum OS.
- Document the schema so the Windows app and CI agree on one contract.
- Support stable vs beta channels if you plan prereleases.

## 2. Host installers with integrity checks

- Publish `.msi` / `.exe` (or MSIX) under `releases/` or GitHub Releases, not only in this repo’s git history (binaries in git bloat the clone).
- Always publish checksums (SHA-256) and optionally code-signing certificate thumbprint.
- Prefer GitHub Releases assets + a thin manifest in-repo (or generated on release).

## 3. Code-sign Windows builds

- Sign installers with an Authenticode certificate so SmartScreen doesn’t block first-run installs.
- Document the signing pipeline (CI secret → signtool / Azure Trusted Signing).
- Verify signatures in the update client before applying an update.

## 4. Automate release CI/CD

- Add a workflow that, on tag `v*`, uploads assets, updates the manifest, and opens/updates a GitHub Release.
- Fail the job if checksums, version bump, or changelog are missing.
- Optionally promote from a `beta` channel to `stable` with an explicit approval step.

## 5. Expand the README into a proper release docs page

- Download links for the latest stable build.
- System requirements (Windows version, mic, offline vs cloud ASR).
- Install / uninstall / update steps in English and Tamil.
- Troubleshooting (permissions, antivirus false positives, offline models).
- Link to the main app source repo, issues, and privacy policy.

## 6. Changelog and versioning policy

- Add `CHANGELOG.md` (Keep a Changelog) or generate notes from conventional commits.
- Define SemVer rules for the desktop app vs the update manifest format.
- Surface “what’s new” text in the in-app updater UI via the manifest.

## 7. Security & supply chain

- Pin Actions and use least-privilege `GITHUB_TOKEN` permissions.
- Add Dependabot / Renovate for workflow and tooling deps.
- Publish SBOM (CycloneDX/SPDX) with each release if the main build produces one.
- Document how users verify downloads (checksum + signature).

## 8. Distribution beyond GitHub

- WinGet manifest (`winget create` / Microsoft community repo) for discoverability.
- Optional Microsoft Store / MSIX packaging later.
- Mirror critical assets if GitHub Releases rate limits become an issue.

## 9. Repo hygiene

- Add `.gitignore`, `LICENSE`, `SECURITY.md`, and issue/PR templates.
- Add topics on GitHub (`tamil`, `dictation`, `windows`, `speech-to-text`).
- Set homepage URL once a product site or docs page exists.
- Keep this repo focused: **manifests + docs + release automation**, not app source.

## 10. Update-client contract tests

- Add a small test suite (or schema validation) that every published manifest must pass.
- Golden-file examples for `stable` and `beta` so CI catches breaking field renames.
- Document rollback behavior (previous version URL kept for N releases).

## Suggested first slice

1. Manifest schema + example `latest.json`
2. Tag-driven GitHub Actions release workflow
3. README with download + verify instructions
4. Authenticode signing in CI

Once those four land, the channel is usable by the Windows client even before WinGet/Store packaging.
