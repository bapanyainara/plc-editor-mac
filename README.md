<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/kujang-horizontal-on-dark.png">
    <img src="docs/assets/kujang-horizontal.png" alt="Kujang" width="260">
  </picture>
</p>

<h1 align="center">
  <img src="docs/assets/plc-editor-mac-appicon.png" alt="" width="72"><br>
  Kujang PLC Editor
</h1>

<p align="center">
  <b>A native, open-source IEC 61131-3 PLC programming editor for macOS.</b><br>
  Structured Text · Ladder · FBD · SFC · IL · PLCopen XML / IEC 61131-10 interchange.
</p>

<p align="center">
  <a href="https://github.com/bapanyainara/plc-editor-mac/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/bapanyainara/plc-editor-mac/ci.yml?branch=main&label=CI&logo=github"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-6F58B8"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-2C6FA0?logo=apple">
  <img alt="Universal" src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-1A7A70">
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6-C05228?logo=swift&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--alpha-B84460">
</p>

---

> **Status: pre-alpha.** The specification is complete ([docs/](docs/)); application code has not been written yet. Features below are the planned scope with their target release. A compiler (MATIEC) and an OpenPLC Runtime export are **options under review**, not capabilities of this repository today. Star/watch the repo to follow along.

**Ringkasan (Bahasa Indonesia).** Kujang PLC Editor adalah aplikasi macOS native dan open-source untuk pemrograman IEC 61131-3: editor Structured Text dan model proyek pada MVP, kemudian Ladder Diagram dan Function Block Diagram, lalu Sequential Function Chart dan Instruction List, plus impor/ekspor PLCopen XML / IEC 61131-10. Kompiler MATIEC dan ekspor ke OpenPLC Runtime adalah **opsi yang masih keputusan**, bukan fitur yang sudah ada di repositori ini. Aplikasi berlisensi GPL-3.0. Cocok untuk insinyur otomasi, integrator, dan mahasiswa pengguna Mac. Rilis awal berupa DMG di GitHub Releases yang belum dinotarisasi (proyek belum memiliki akun Apple developer). Target jangka panjang: Mac App Store.

Most IEC 61131-3 IDEs run only on Windows. Open-source tools such as Beremiz and the OpenPLC Editor already run on a Mac, but not as native SwiftUI apps. **Kujang PLC Editor** aims to be that native, keyboard-friendly, dark-mode-aware editor — for automation engineers, integrators, students and tooling developers.

## Features

| | Feature | Release |
|---|---|---|
| 📁 | **Project model** — configurations, resources, programs, function blocks, functions, types, variables | v0.1 |
| 📝 | **Structured Text editor** — highlighting, find, problem list, go-to declaration | v0.1 |
| ↔️ | **Interchange** — best-effort PLCopen XML / IEC 61131-10 import & export, with an accept/skip/fail report | v0.1 |
| 🪜 | **Ladder Diagram** and **Function Block Diagram** editors, with inspectable lowering to ST | v0.2 |
| 🔧 | **Optional MATIEC compile** (`iec2c` → C) — only if that decision is accepted; not present today | v0.2 (decision) |
| 🔀 | **Sequential Function Chart** and a clearly labelled **Instruction List** (legacy) editor | v1.0 |
| 📦 | **Optional OpenPLC Runtime-compatible export** — only if that decision is accepted | v1.0 (decision) |
| 🌗 | Light & dark mode (Nara Pastel), VoiceOver, keyboard; English & Bahasa Indonesia | v0.1 / v1.0 |

See the [roadmap](docs/ROADMAP.md) and the decision table in the [PRD](docs/PRD.md#43-compiler-and-runtime-options-decisions-not-facts).

## Requirements

- macOS 14 Sonoma or later, Apple Silicon or Intel
- A compiler or a soft-PLC runtime is **not** required to use the v0.1 editor

## Install

DMGs will be published on [GitHub Releases](https://github.com/bapanyainara/plc-editor-mac/releases) starting with v0.1.

> **Unsigned build notice.** The project has no Apple developer account yet, so release builds will be **ad-hoc signed and not notarized**. macOS Gatekeeper will refuse to open the app the first time. Check the SHA-256 checksum from the release notes, then use one of the options below. If you prefer, [build from source](#build-from-source) instead.

1. Verify the download: `shasum -a 256 Kujang-PLC-Editor-*.dmg` and compare with the release notes.
2. Open the DMG and drag **Kujang PLC Editor** to *Applications*.
3. Open the app once. macOS reports that it cannot verify the app. Click **Done** (or **OK**).
4. Allow it:
   - **macOS 15 Sequoia and later:** open *System Settings › Privacy & Security*, scroll to *Security*, click **Open Anyway** next to the Kujang PLC Editor message, and confirm with your password. (The old Control-click › Open shortcut no longer works on macOS 15.)
   - **macOS 14 Sonoma:** Control-click the app in *Applications*, choose **Open**, then **Open** again. *Open Anyway* in System Settings also works.
   - **Terminal alternative (any version):**
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Kujang PLC Editor.app"
     ```

You only need to do this once per downloaded version. Developer ID signing and notarization will follow once the project has its own Apple developer account. The **Mac App Store** is the long-term goal. A Homebrew cask may come later.

## Build from source

Prerequisites: Xcode 16+ (Swift 6).

```bash
git clone https://github.com/bapanyainara/plc-editor-mac.git
cd plc-editor-mac
swift test --package-path Packages/IEC61131Kit
open KujangPLCEditor.xcodeproj   # build & run the "Kujang PLC Editor" scheme
```

> The package and Xcode project are part of the v0.1 work and are not in the repository yet. The planned build is described in [docs/SAD.md](docs/SAD.md) §7.

Architecture: `IEC61131Kit` (project model, ST diagnostics, interchange) → view models → SwiftUI. An optional tool runner for MATIEC is a later, explicit decision. Details in [docs/SAD.md](docs/SAD.md).

## Documentation

| Document | |
|---|---|
| [PRD](docs/PRD.md) | Vision, personas, features (MoSCoW), compiler/runtime options, release plan |
| [SRS](docs/SRS.md) | Functional & non-functional requirements, GPL compliance, traceability |
| [SAD](docs/SAD.md) | Architecture, concurrency, build, CI |
| [UI/UX spec](docs/UI-UX-SPEC.md) | Screens and Nara Pastel tokens |
| [Test plan](docs/TEST-PLAN.md) | Test cases mapped to requirements |
| [Roadmap](docs/ROADMAP.md) | Milestones and later ideas |
| [Specification PDF](docs/Kujang-PLC-Editor-Specification.pdf) | All of the above in one document |

## Contributing

Contributions are welcome — code, tests, Bahasa Indonesia translations, sample projects and interchange reports. Please read [CONTRIBUTING.md](docs/CONTRIBUTING.md). Be honest about tools: do not add a Compile or Deploy action that calls a tool we have not pinned and documented.

## License & credits

**Kujang PLC Editor** is free software, licensed under the **GNU General Public License v3.0 or later** — see [LICENSE](LICENSE).

This project is independent of Beremiz, MATIEC, the OpenPLC Project, and the vendors named in the [PRD competitive landscape](docs/PRD.md#5-competitive-landscape). It is not affiliated with or endorsed by them. If MATIEC is later adopted as an optional toolchain, it will be credited to Mario de Sousa and contributors and used under GPL-3.0, with its 2nd-edition-draft language basis documented in the UI.

Other components: Inter, Plus Jakarta Sans and JetBrains Mono fonts (SIL OFL 1.1). Full notices will live in `THIRD_PARTY_NOTICES.md` and the app's *About › Acknowledgements*.

IEC 61131 is a standard of the International Electrotechnical Commission. CODESYS, TIA Portal, and other names are trademarks of their respective owners.

---

<p align="center">
  Part of <b><a href="https://kujang.org">Kujang</a></b> — open-source Industrial IoT &amp; Automation apps for macOS ·
  <a href="https://github.com/bapanyainara/iec61850-mac">iec61850-mac</a> ·
  <a href="https://github.com/bapanyainara/iec104-mac">iec104-mac</a> ·
  <a href="https://github.com/bapanyainara/modbus-mac">modbus-mac</a><br>
  Made by <a href="https://github.com/bapanyainara">Alli Nur Magribi</a>
</p>
