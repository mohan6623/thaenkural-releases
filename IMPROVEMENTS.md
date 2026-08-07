# ThaenKural Release Channel — Proposed Improvements

This document lists improvements for the `thaenkural-releases` repository
(installers + auto-update manifest for the ThaenKural Tamil dictation app for
Windows). Items are grouped by theme and roughly ordered by impact within each
section.

## 1. Auto-update infrastructure

1. **Define and document the update manifest schema.** Specify the manifest
   format (JSON or XML), required fields (`version`, download URL, SHA-256
   checksum, signature, release notes URL, minimum supported OS/build), and
   where it is served from. No schema exists today, so the client and the
   release process have nothing to agree on.
2. **Choose and document the updater framework.** Decide between
   Squirrel.Windows, WinSparkle/WinSparkle-compatible feeds, electron-updater
   (NSIS), or MSIX with an App Installer file. Each has different manifest and
   hosting requirements; picking one upfront shapes everything else in this
   repo.
3. **Sign the update manifest.** The manifest is the trust anchor for every
   update. Sign it (e.g. ed25519 for electron-updater/Squirrel-style flows, or
   DSA/RSA for WinSparkle) and document how the public key ships with the
   client and how key rotation works.
4. **Support release channels.** Provide separate manifests for `stable` and
   `beta` (e.g. `stable.json` / `beta.json`) so early adopters can test builds
   without affecting all users.
5. **Publish delta updates.** For Squirrel or electron-updater, publish delta
   packages alongside full installers to cut download size for existing users.
6. **Keep previous releases for rollback.** Retain at least the last few
   installers and keep their manifest entries available so a broken release can
   be rolled back by pointing the manifest at a known-good version.

## 2. Release integrity & security

7. **Sign the Windows installer (Authenticode).** Unsigned installers trigger
   SmartScreen warnings and erode trust. Document the code-signing certificate
   setup (OV vs EV) and add signing to the release pipeline.
8. **Publish SHA-256 checksums for every artifact.** Provide a `SHA256SUMS`
   (or per-file `.sha256`) next to each installer so users and the updater can
   verify integrity.
9. **Add a `SECURITY.md`.** Document how to report vulnerabilities, especially
   relevant for an update channel, where a compromise would push malicious
   binaries to every user.
10. **Protect the release path.** Require branch protection on `main`, signed
    release tags, and least-privilege CI credentials. Anyone able to alter the
    manifest controls what every installed client downloads.
11. **Document the privacy story.** A dictation app uses the microphone; link
    to a privacy policy and disclose any telemetry in the release notes/README
    so the release channel doesn't become a trust gap.

## 3. Release process & automation

12. **Automate releases with CI.** A GitHub Actions workflow that, on a version
    tag: builds/imports the installer, signs it, generates checksums, updates
    the channel manifest(s), and publishes the release. Manual manifest edits
    are the most likely place for a bad update to ship.
13. **Validate the manifest in CI.** Add a check that parses the manifest
    against its schema, verifies checksums match the published artifacts, and
    confirms download URLs resolve — on every PR that touches it.
14. **Adopt and document a versioning scheme.** Semantic versioning with a
    clear mapping to the client's version comparison logic, plus a documented
    "how to cut a release" runbook.
15. **Use GitHub Releases (or Git LFS) for binaries.** Don't commit installer
    binaries directly to git — it inflates the repo permanently. Attach them
    to tagged GitHub Releases (with the manifest referencing those URLs) or
    use Git LFS.
16. **Generate changelogs automatically.** Produce per-release notes from
    commit history or a curated changelog so users see what an update contains
    before installing it.

## 4. Repository hygiene

17. **Add a `.gitignore`.** Cover build artifacts, downloaded installers,
    signing tools output, and OS/editor junk before the repo starts
    accumulating them.
18. **Add a `LICENSE`.** Clarify the licensing of anything distributed through
    this channel (at minimum the scripts/manifests in this repo).
19. **Expand the README.** Document the release flow end to end: prerequisites,
    how to cut a release, how the manifest is structured, how to roll back, and
    where installers are hosted.
20. **Add issue templates / support links.** This repo is the public-facing
    download point for the app; give users an obvious place to report install
    or update problems.
