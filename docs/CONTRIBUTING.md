# Contributing to Kujang PLC Editor

**English.** Thank you for helping! Kujang PLC Editor is GPL-3.0-or-later software. Contributions of code, tests, translations (especially Bahasa Indonesia), documentation, sample projects and interchange reports are welcome. Please open an issue before large changes, sign off your commits (DCO), keep language logic in `IEC61131Kit`, use Nara Pastel tokens instead of raw colors, and make sure CI is green.

**Bahasa Indonesia.** Terima kasih sudah ingin berkontribusi! Kujang PLC Editor adalah perangkat lunak GPL-3.0-or-later. Kontribusi berupa kode, test, terjemahan (terutama Bahasa Indonesia), dokumentasi, proyek contoh, dan laporan pertukaran sangat diterima. Buka issue dulu sebelum perubahan besar, tandatangani commit Anda (DCO), letakkan logika bahasa di `IEC61131Kit`, gunakan token Nara Pastel alih-alih warna mentah, dan pastikan CI hijau.

## Ground rules

- Be kind and constructive; we follow the [Contributor Covenant](https://www.contributor-covenant.org/) v2.1.
- **Be honest about tools.** Do not add a Compile or Deploy action that calls a tool we have not pinned and documented. Do not claim a full PLCopen / vendor-IDE round-trip.
- **Security issues**: do not open a public issue; email the maintainer (address in `SECURITY.md`) **[OQ: maintainer security contact]**.

## Licensing of contributions

- All contributions to Kujang are licensed under **GPL-3.0-or-later** (inbound = outbound).
- Sign off every commit with the [Developer Certificate of Origin](https://developercertificate.org/): `git commit -s`.
- New source files start with:
  ```swift
  // SPDX-License-Identifier: GPL-3.0-or-later
  // Copyright (c) 2026 The Kujang PLC Editor contributors
  ```
- Do not add dependencies with licences incompatible with GPLv3. Ask first.
- **MATIEC and OpenPLC are not in the tree today.** If they are adopted (PRD OQ-15 / OQ-17), they remain upstream projects. Do not silently fork them; patches, if unavoidable, live in `Vendor/patches/` with an explanation.
- **Future App Store edition.** App Store terms are widely considered incompatible with plain GPLv3, so a future edition may need extra permission from contributors (for example a GPLv3 §7 additional permission). Nothing changes for today's contributions; if this is adopted it will be announced and asked for openly (PRD OQ-19).

## Getting started

Requirements: macOS 14+, Xcode 16+ (Swift 6).

```bash
git clone https://github.com/bapanyainara/plc-editor-mac.git
cd plc-editor-mac
swift test --package-path Packages/IEC61131Kit
open KujangPLCEditor.xcodeproj
```

> The Xcode project and package are part of the v0.1 work; until they land, see SAD.md §7. This repository currently contains the specification only.

## Project structure

See SAD.md §4.1. In short: `App/` (SwiftUI), `Packages/IEC61131Kit` (model, no UI), `docs/`.

## Coding guidelines

- Swift 6, strict concurrency; no new warnings.
- `IEC61131Kit` must not import SwiftUI/AppKit and must not spawn tools.
- Parsing, lint and interchange run on the workspace actor, not the main actor.
- `swiftformat` + `swiftlint`; Nara Pastel tokens only; every user-facing string in `Localizable.xcstrings`. Never translate IEC 61131-3 keywords or user identifiers.
- Accessibility labels for all interactive elements; graphical editors always keep a textual equivalent.

## Tests

- Add or update tests for every change (Swift Testing). Tag with `FR-xxx` / `TC-xxx`.
- Interchange tests use owned fixtures and an expected report; don't add third-party files without permission (OQ-6).
- Compiler tests are tagged `matiec` and run only when the pin is present.

## Commits and pull requests

- Conventional Commits: `feat(st): goto declaration`, `fix(xml): report skipped bodies`, `docs: …`, `test: …`, `l10n(id): …`.
- One topic per PR; say how you tested. Screenshots for UI changes in light **and** dark mode. CI green; maintainer review required.

## Translations

Bahasa Indonesia is the first non-English language. Use the glossary in UI-UX-SPEC.md §8. Other languages are welcome after v1.0.

## Interchange reports

Imported a third-party file? Open an issue with the *Interchange report* template: source tool and version (if we may name it), profile, what was accepted/skipped/failed, a sanitised fixture if you have permission to share it. Never share confidential plant logic.

## Design and brand

Follow the Kujang Brand Guide and Nara Pastel. The Kujang name and logo are brand assets; please don't use them for forks' distributions without permission.
