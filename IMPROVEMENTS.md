# Improvement ideas — thaenkural-releases

This repo is currently a stub (`README.md` only). Below are concrete improvements to turn it into a reliable Windows release channel for ThaenKural (installers + auto-update).

## Release channel foundations

1. **Define the release layout** — Document and enforce a stable path/URL scheme for installers (e.g. `releases/vX.Y.Z/ThaenKural-Setup.exe`) and a single canonical update manifest URL the app always polls.
2. **Add an auto-update manifest** — Ship a versioned manifest (JSON/YAML) with `version`, `minVersion`, download URL, SHA-256, size, release notes (TA/EN), and optional rollout percentage.
3. **Integrity & authenticity** — Publish checksums (and ideally Authenticode-signed installers + a signed manifest) so the client can verify downloads before install.
4. **Channel separation** — Support `stable` / `beta` (and maybe `dev`) channels so testers can opt into pre-releases without risking production users.

## Repo & packaging

5. **Expand the README** — Install/download links, how updates work, supported Windows versions, Tamil IME/dictation requirements, and troubleshooting for common install/update failures.
6. **Release notes template** — Per-version notes with Tamil + English, breaking changes, and known issues so the updater UI and GitHub Releases stay consistent.
7. **GitHub Releases workflow** — Automate attaching the `.exe`/`.msi`, checksum file, and manifest update on each tagged release (e.g. `v*`).
8. **Keep binaries out of git history** — Prefer GitHub Releases / object storage for installers; store only manifests, scripts, and docs in the repo.

## Automation & quality

9. **CI for manifest validation** — Lint schema, ensure version monotonicity, verify checksums match attached assets, and fail PRs that break the update contract.
10. **Smoke-test the update path** — A small job (or script) that fetches the live manifest, checks HTTPS, redirects, and hash format before promoting a release.
11. **Rollback story** — Document how to pin or republish a previous manifest if a bad build ships; keep prior manifests retrievable.

## Product / UX for dictation users

12. **In-app update copy in Tamil** — Provide localized strings for “update available”, progress, restart required, and failure recovery.
13. **Offline / flaky-network behavior** — Document expected client behavior when the manifest or installer can’t be reached (retry, cache last-good, no silent break of dictation).
14. **Privacy & permissions note** — Clarify mic/accessibility permissions Windows may prompt for after update, especially relevant for Tamil dictation.

## Security & ops

15. **CODEOWNERS + protected main** — Require review before manifest or installer URL changes go live.
16. **Supply-chain basics** — Pin CI actions, restrict who can publish releases, and rotate any signing certificates on a schedule.
17. **Status / health endpoint** — Optional lightweight `health.json` or status page so support can tell “update CDN down” from “app bug”.

## Suggested first milestones

- [ ] Manifest schema + example `latest.json`
- [ ] README download + update docs
- [ ] Tag-driven GitHub Release + checksum upload
- [ ] CI schema/checksum validation
- [ ] Stable vs beta channel URLs
