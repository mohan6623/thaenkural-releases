# Release channel review

A review of `thaenkural-releases` as it stands at tag `v0.2.24` / `android-v0.4`.

This repository is a distribution channel: the only tracked file is `README.md`, and everything
that matters to users lives in GitHub Releases (installers, `.sig` files, and the Tauri
`latest.json` update manifest). The findings below are therefore mostly about the *release
artifacts and their conventions* rather than about source code.

Each item records what was observed, why it matters, and a suggested fix. Nothing here has been
changed yet — this document is a proposal.

---

## 1. The Windows updater and the Android channel share one "latest" pointer

**Observed.** Tauri's conventional updater endpoint is
`https://github.com/<owner>/<repo>/releases/latest/download/latest.json`, and that URL currently
resolves and serves the v0.2.24 manifest. The download counts are consistent with clients polling
it: `latest.json` has 35 downloads on v0.2.1 (which was "latest" for eight days) and 18 on
v0.2.24.

But `android-v0.4` is published in the same repository, as a normal non-prerelease release, and it
contains **no `latest.json`** (verified: `latest.json`, `latest-android.json`, `android.json` and
`updates.json` all 404 on that tag).

**Why it matters.** GitHub resolves `/releases/latest` to the most recent non-draft,
non-prerelease release. The moment an Android release wins that resolution, the Windows updater
endpoint starts returning a 404 and every Windows client silently stops receiving updates. There
is no error surfaced to the user — the app just quietly stops updating.

This is not hypothetical. All four tags point at the same commit (`b1b7f0f`, the initial README
commit), so all four releases report an identical `created_at` of `2026-07-12T05:31:19Z`. The
current resolution to v0.2.24 rather than to `android-v0.4` — which was *published* 18 seconds
later — is a tie-break, not a deterministic "newest wins". Any future Android release that lands
on a distinct, newer commit will take the `latest` pointer outright.

**Suggested fixes**, in descending order of robustness:

1. Split Android into its own repository (`thaenkural-android-releases`). Two products with two
   version lines should not share one channel.
2. Failing that, mark every Android release as a **prerelease**, which excludes it from
   `/releases/latest` resolution. This is a one-click change on existing releases and would
   immediately de-risk the current state.
3. Failing that, stop depending on the `latest` alias: point the updater at a stable, version-less
   URL that you control — e.g. a `latest.json` committed to `main` and served from
   `raw.githubusercontent.com`, or GitHub Pages. This also makes the manifest reviewable in git
   history and rollback a one-commit operation.

Option 2 is the cheapest immediate mitigation; option 1 or 3 is the durable fix.

## 2. The Android "update check" has nothing to check against

**Observed.** The `android-v0.4` release notes advertise an "update check" feature, but the
release ships only `ThaenKural_0.4.apk` — no manifest, no version metadata.

**Why it matters.** With no Android manifest, the client can only be querying the GitHub Releases
API. If it queries `/releases/latest`, it currently receives `v0.2.24` — a Windows release whose
version string is `0.2.24`. Comparing that against the Android version `0.4` happens to be safe
today only by accident of semver ordering (`0.4 > 0.2.24`). As soon as the Windows line reaches
`0.5.0`, every Android user will be told an update is available and pointed at a release whose
only artifacts are a `.exe` and an `.msi`.

**Suggested fix.** Publish an explicit `latest-android.json` (or equivalent) asset on each Android
release and have the client read that specific URL. Keep the two version lines in separate
namespaces so they can never be compared to each other.

## 3. The MSI is built and signed but unreachable by the updater

**Observed.** Every Windows release ships four installer artifacts — `*_x64-setup.exe`,
`*_x64_en-US.msi`, and a `.sig` for each — but `latest.json` defines only a single
`windows-x86_64` target pointing at the NSIS `-setup.exe`.

**Why it matters.** A user who installed from the MSI receives an NSIS-packaged update. The two
installer formats maintain separate uninstall registrations, so this can leave two entries in
Add/Remove Programs and two install roots, with the older MSI copy still on disk and still
launchable. The MSI's download count is currently 0, so no one appears to have hit this yet — but
the MSI is published and linked from the release page, so it is reachable.

**Suggested fix.** Either stop publishing the MSI (if NSIS is the supported path) or wire it up
properly. Tauri supports selecting the installer format for updates; whichever you choose, the
format a user installed should be the format they get updated with.

## 4. Users cannot independently verify what they download

**Observed.** No public key is published in this repository, and no `SHA256SUMS` file accompanies
any release. The `.sig` files are Tauri updater signatures — they are consumed by the app during
an in-app update and are not something a user can practically check by hand. The Android APK ships
with no signature or checksum asset at all.

**Why it matters.** This is an unsigned-by-Authenticode desktop app distributed as a direct
download, plus a sideloaded APK. A user who downloads manually — which the README and the Android
release notes both instruct them to do — has no way to confirm they got the right bytes. For a
tool that handles a Gemini API key and records audio, that gap matters more than for a typical
utility.

**Suggested fixes.**
- Commit the Tauri updater **public** key to the repository and document it.
- Attach a `SHA256SUMS` file to every release and document the verification command.
- For Android, publish the APK's signing-certificate fingerprint so users can verify with
  `apksigner verify --print-certs`.
- Longer term, consider Authenticode code-signing for the Windows installers. This is the single
  biggest UX improvement available — it removes the SmartScreen warning that every first-time
  installer currently faces.

## 5. Nothing validates a release at publish time

**Observed.** The repository has no GitHub Actions workflows (`gh workflow list` is empty).
Releases are assembled and uploaded by hand.

**Why it matters.** Every invariant this channel depends on is currently maintained by hand and
unchecked. The failure modes are silent and reach users directly. Some hand-assembly is already
visible: the JSON key order inside `latest.json` differs between releases (v0.2.0 has `url` before
`signature`; v0.2.1 and v0.2.24 have them reversed), which is a fingerprint of manual editing
rather than generation.

**Suggested fix.** Add a release-validation workflow, triggered on `release: published`, that
asserts:

- `latest.json` exists and parses;
- its `version` matches the release tag (minus the `v` prefix);
- every `platforms[*].url` returns HTTP 200;
- the `signature` string equals the contents of the corresponding `.sig` asset (they do match
  today — this pins that invariant);
- `pub_date` is a valid RFC 3339 timestamp;
- the referenced installer is actually attached to the release.

This is a small workflow and it converts a class of silent, user-visible breakage into a red X on
the release.

## 6. A 22-version gap in the published channel

**Observed.** The channel jumps `v0.2.0` → `v0.2.1` → `v0.2.24`. Versions 0.2.2 through 0.2.23
were built somewhere but never published here.

**Why it matters.** Anyone who installed 0.2.1 sat on it for eight days across 22 unpublished
iterations. More practically, the release notes for v0.2.24 describe only that build's changes, so
a user updating from 0.2.1 gets a changelog covering a fraction of what actually changed on their
machine.

**Suggested fix.** Maintain a `CHANGELOG.md` in this repository covering the full version range,
and have each release's notes link to it. Aggregate the intermediate changes into the notes of
whichever build actually ships.

## 7. Release notes are maintained twice, by hand, and have already drifted

**Observed.** Each release carries notes in two places — the GitHub release body and the `notes`
field of `latest.json` — and the two are differently worded for the same build. For v0.2.0 the
release body opens "Stabilization pass: atomic settings/history persistence, panic logging, Gemini
transient retry…" while the manifest says "Stability pass: crash-proof settings/history saves,
panic logging, faster recovery from network blips…".

**Why it matters.** The manifest text is what users see in the in-app update prompt; the release
body is what they see on the web. Keeping two hand-written copies in sync is a chore that will be
skipped, and the manifest copy — the one more users actually read — is the easier one to forget.
Note that the manifest wording is deliberately less technical, which is a reasonable choice; the
problem is that it is a *manual* second copy, not that it differs.

**Suggested fix.** Generate both from one source (a `CHANGELOG.md` entry), or accept the divergence
explicitly by generating the manifest `notes` from a dedicated field in the release template.

## 8. Update checks are happening; updates are apparently not

**Observed.** On v0.2.24, `latest.json` has 18 downloads while `ThaenKural_0.2.24_x64-setup.exe`
has exactly 1 and the MSI has 0. On v0.2.1, `latest.json` has 35 downloads.

**Why it matters.** Under the Tauri updater, a client that accepts an update downloads the
installer from the URL in the manifest, so installer downloads should loosely track accepted
updates. Eighteen checks producing one installer download is worth a look. There are innocent
explanations — most of those checks may be clients already on 0.2.24, or the developer's own
machines — but the alternative is that clients are seeing the update and failing to apply it, and
right now there is no way to tell the two apart.

**Suggested fix.** This is a question to answer, not a bug to fix. Add a lightweight update-outcome
signal to the app (even just a local log line on update-check, download-start, and install-result)
so the funnel is observable. Until then, treat the current numbers as unexplained rather than as
evidence of either outcome.

## 9. Repository hygiene

Small, cheap, and all currently missing:

- **No `LICENSE`.** The repository is public with no license, which by default reserves all rights
  and leaves redistribution rights ambiguous.
- **No `SECURITY.md`.** For an app that stores a user's Gemini API key and captures microphone
  audio, there should be a documented way to report a vulnerability privately.
- **No issue templates.** Issues are enabled but unstructured; a short bug template asking for app
  version, Windows build, and the relevant log excerpt would save a round-trip on every report.
- **Tags carry no source provenance.** All four tags point at `b1b7f0f`, the initial README commit,
  so a tag here identifies no source state at all. Recording the upstream commit SHA in each
  release body would restore build-to-source traceability.
- **Inconsistent tag scheme.** `v0.2.24` versus `android-v0.4`. If both products stay in one
  repository, a uniform `windows-v*` / `android-v*` scheme would at least make the channel
  filterable and the "latest" hazard in item 1 more obvious to whoever publishes next.

## 10. The README is two lines

**Observed.** `README.md` is a title and a one-sentence description. It is also the landing page
for a public release channel — the first thing a prospective user sees.

**Suggested fix.** Expand it to cover what a first-time visitor needs:

- a direct "Download for Windows" link to `/releases/latest`, and a separate, clearly labelled
  Android APK link (the two are easy to confuse given item 1);
- system requirements (Windows 10/11 x64 — note that only x64 is published, with no ARM64 build);
- the SmartScreen warning users will hit, and what to do about it;
- setup steps, including that a Gemini API key is required and where it is stored;
- a privacy statement: this app captures audio and sends it to a third-party API, which users
  deserve to know before installing;
- verification instructions once item 4 is addressed;
- Android sideloading instructions, currently buried in a release body;
- where to report bugs.

## 11. No prerelease or staged-rollout path

**Observed.** Every published release is a non-prerelease and goes to all users at once. There is
no beta channel.

**Why it matters.** Combined with item 5 (nothing validates a release) and item 1 (a broken
`latest.json` is invisible to users), a bad release reaches the entire install base with no
intermediate step at which it could be caught. The v0.2.1 release notes describe hotkeys dying
until restart under CPU load — exactly the kind of regression a beta ring surfaces first.

**Suggested fix.** Publish risky builds as prereleases and add an opt-in beta channel in the app
that reads a separate manifest. This composes well with item 1's fix: prereleases are already
excluded from `/releases/latest`, so a beta channel needs its own explicit endpoint anyway.

---

## Suggested order of work

**Fix first — these break things for users, silently:**

1. Item 1 — the Windows updater is one Android release away from going dark. Marking the Android
   releases as prereleases is a one-click mitigation available right now.
2. Item 2 — the Android update check breaks predictably when Windows reaches 0.5.0.
3. Item 5 — release validation in CI, which prevents items 1 and 2 from recurring.

**Then — trust and clarity:**

4. Item 4 (publish the public key and checksums) and item 10 (a real README) together address what
   a new user encounters on day one.
5. Item 3 — resolve the MSI question one way or the other.
6. Items 6 and 7 — changelog, generated from one source.

**Then — hygiene and process:**

7. Item 9 — license, security policy, issue templates.
8. Items 8 and 11 — update-funnel observability and a beta channel.
