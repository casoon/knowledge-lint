# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- **Contributors:** the crate is published to crates.io from a tag workflow (`release-crates.yml`) through Trusted Publishing, after approval in the `crates-io` environment.
- **Pages:** the project site uses the current shared theme (0.27.0).
- **Pages:** the footer links the matching CASOON service page.
- **Website:** the start page shows a recorded `knowledge-lint lint` run that fails on a broken
  glossary entry and passes after the fix, and how a run works as a diagram. What is checked per
  category kind is a diagram in the [docs overview](https://casoon.github.io/knowledge-lint/docs/).
- **Website:** the footer follows the page language instead of always showing German text, and
  the start page now carries a release teaser and an FAQ (theme 0.11.1).

## [0.1.0] - 2026-08-01

### Added

- `lint` command: validates a knowledge directory against its `_types.yml` and exits 1 on any
  error, 0 when only warnings remain.
- Config-driven categories with the kinds `knowledge_entry`, `sops_secret` and `assets`, and a
  configurable status vocabulary (`status_values`, `active_status`).
- Frontmatter checks for required fields, `type` per category, allowed `status` values,
  `last_reviewed` dates, review intervals and `related` links.
- Structural SOPS check for secrets and a best-effort scan for plaintext keys in entries.
- `_attachments.yml` checks for local paths, `http(s)` URLs and `referenced_by` entries.
- `clean` command: removes demo content from every category and resets `_attachments.yml`.
