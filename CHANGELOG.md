# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/).

## [Unreleased]

### Added
- Proxmark5 entry to the compatibility matrix and device guide.
- Curated Google Merchant Center product feed for the recommended hardware lineup.
- "Featured on Hackaday" badge and a media-coverage section in the README.
- FAQ entries on 125 kHz / 134.2 kHz tags, phone-NFC limits and non-standard tags.
- "How to identify an unknown RFID/NFC tag" guide, covering frequency triage and SAK-to-family mapping.
- Per-page SEO titles and descriptions on the documentation site, plus `sitemap.xml` and `robots.txt`.

### Changed
- README and docs link out to the live store compatibility guide.
- Security policy documents the public/private repository boundary.
- Reorganized imports and modernized type annotations to satisfy the current Ruff ruleset; no runtime behavior change.

### Fixed
- Removed the retired Proxmark3 Easy from compatibility and outreach copy.
- Sphinx toctree block that prevented the Pages index from rendering cleanly.

## [0.1.0] - 2026-11-25

### Added
- Initial public release
- Serial device discovery for Windows / macOS / Linux
- ISO/IEC 14443-A tag identification (ATQA / SAK decode, UID read, CRC-A)
- ISO/IEC 14443-B ATQB parsing and CRC-B
- ISO/IEC 15693 inventory and UID helpers
- `rfidtoolkit` CLI with `devices` and `identify` subcommands, JSON output
- Hardware compatibility matrix (`data/compatibility.json`)
- Legal notice, security policy and contribution guide
