# Security Policy

## Reporting a Vulnerability

If you discover a potential security issue in this project, please report it to
**security@security4media.org** rather than opening a public GitHub issue.

Please include as much detail as you can: affected module/version, a reproduction if possible, and
the potential impact. We'll acknowledge your report and follow up as we investigate.

## Release Artifact Signing

Published Maven artifacts across Security4Media repositories are signed with a team-owned GPG key
rather than an individual's personal key.

- **Signing identity**: `Security4Media Releases <releases@security4media.org>`
- **Fingerprint**: `448C 1716 4DA1 EF78 7059 C31C 176E 655B BA86 86E3`
- **Structure**: a certify-only master key kept offline, plus a signing subkey used in CI so the
  master never needs to be exposed to automation.
- **Signing subkey expiry**: 2027-07-29 — must be renewed (or replaced) before this date.
- **Custody**: private key material and passphrase are stored in the team's LastPass shared folder;
  CI access is via the `GPG_SIGNING_KEY` / `GPG_SIGNING_KEY_PASSPHRASE` repository secrets.
- To verify a release artifact, check its signature against the fingerprint above.

This file provides the org-wide default; a repository with its own `SECURITY.md` uses that instead
of this one.
