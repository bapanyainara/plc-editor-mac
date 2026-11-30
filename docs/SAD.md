# Kujang PLC Editor — Software Architecture Document (SAD)

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — first issue; planned architecture, no application code yet |
| **Author** | Alli Nur Magribi |
| **Scope** | macOS app, `IEC61131Kit` Swift package, optional tool invocation, CI/CD |
| **Related** | SRS.md (FR/NFR IDs), UI-UX-SPEC.md, TEST-PLAN.md |

---

## 0. Executive summary

**English.** Kujang PLC Editor has four layers: (1) a **document model** in the Swift package **`IEC61131Kit`** (projects, POUs, types, variables, ST diagnostics, interchange importers/exporters, and later graphical lowering) with no SwiftUI dependency; (2) **`@Observable` view models** on the main actor; (3) **SwiftUI views** themed by Nara Pastel (an AppKit text view is allowed for the ST editor if SwiftUI's is not enough); and (4) an **optional tool runner** that, *only if PRD OQ-15 is accepted*, spawns a pinned MATIEC `iec2c` binary and collects its messages. There is no protocol C library and no privileged helper. v0.1 is editor-plus-interchange only. MVP releases are ad-hoc-signed DMGs on GitHub Releases; a future sandboxed Mac App Store edition may omit the compiler (OQ-10). CI runs on **macOS 15** runners and tests the model, the ST diagnostics and interchange fixtures; compiler tests exist only if MATIEC is adopted. This is a planned architecture; the repository does not yet contain application code, and it does not vendor MATIEC or OpenPLC.

**Bahasa Indonesia.** Kujang PLC Editor terdiri dari empat lapisan: (1) **model dokumen** di paket Swift **`IEC61131Kit`** (tanpa ketergantungan SwiftUI); (2) **view model `@Observable`** di main actor; (3) **tampilan SwiftUI** bertema Nara Pastel; dan (4) **pelari alat opsional** yang, *hanya jika OQ-15 diterima*, menjalankan biner MATIEC `iec2c` yang dipasang. Tidak ada library protokol C dan tidak ada helper berhak istimewa. v0.1 hanya editor plus pertukaran file. Rilis MVP berupa DMG ber-tanda-tangan ad-hoc. CI di runner **macOS 15**. Ini arsitektur yang direncanakan; repositori belum berisi kode aplikasi, dan belum memasukkan MATIEC atau OpenPLC.

---

## 1. Architectural drivers

| Driver | Source | Architectural response |
|---|---|---|
| Editor useful without a compiler | PRD option A, F-01–F-04 | `IEC61131Kit` and the app launch with zero external tools |
| Don't oversell interchange | FR-032 | Importers return a structured accept/skip/fail report; no silent drop |
| Compiler is a decision | OQ-15, C-6 | Optional `ToolRunner` module, compiled in only when the pin exists |
| Graphical languages must reach a textual compiler | PRD §4.3 option B | Lowering lives in `IEC61131Kit`, result is inspectable ST |
| Responsive typing | NFR-PERF-01 | Parse/lint on a background actor; the text view stays on the main actor |
| Buildable by anyone | F-24 | No required CMake dependency in v0.1; CI is Xcode + `swift test` |

---

## 2. System context

```mermaid
flowchart LR
    user[Engineer / student] --> app[Kujang PLC Editor]
    app --> disk[Project folder · XML · ST]
    app --> xml[PLCopen / IEC 61131-10 files]
    app -.->|only if OQ-15| matiec[MATIEC iec2c]
    matiec -.-> c[Generated C]
    app -.->|only if OQ-17| oplc[OpenPLC Runtime layout<br/>separate process]
```

Solid arrows are v0.1. Dashed arrows are optional later decisions.

---

## 3. Layered architecture

```mermaid
flowchart TB
    subgraph L4["Layer 4 · SwiftUI / AppKit views"]
      V1[Welcome · Project tree]
      V2[ST editor]
      V3[Variable / type tables]
      V4[LD / FBD / SFC canvases]
      V5[Interchange report · Problems]
    end
    subgraph L3["Layer 3 · View models (@MainActor, @Observable)"]
      VM1[WorkspaceVM]
      VM2[EditorVM]
      VM3[ProblemsVM]
      VM4[ToolRunnerVM]
    end
    subgraph L2["Layer 2 · IEC61131Kit (Swift package)"]
      K1[Project · POU · Types · Variables]
      K2[ST lexer / diagnostics]
      K3[Interchange import / export]
      K4[Lowering LD/FBD/SFC → ST]
    end
    subgraph L1["Layer 1 · Optional tools"]
      T1[MATIEC iec2c — if OQ-15]
    end
    V2 --> VM2 --> K2 --> K1
    V1 --> VM1 --> K1
    V5 --> VM3 --> K3
    VM4 -.-> T1
    V4 --> K4
```

| Layer | Responsibility | Must not |
|---|---|---|
| L1 Optional tools | Translate ST/IL/textual SFC to C when present | Know about SwiftUI; run without an explicit user action |
| L2 IEC61131Kit | Model, diagnostics, interchange, lowering | Import SwiftUI/AppKit; spawn tools |
| L3 View models | UI state, file coordination, tool invocation | Parse XML or ST themselves |
| L4 Views | Layout, theming, accessibility, text input | Contain language logic |

---

## 4. Module decomposition

### 4.1 Repository layout

```text
plc-editor-mac/
├─ App/
│  ├─ KujangPLCEditorApp.swift
│  ├─ Features/{Welcome,Workspace,STEditor,Variables,Types,
│  │            Ladder,FBD,SFC,IL,Interchange,Problems,Settings}/
│  ├─ Theme/PastelTheme.swift
│  ├─ Resources/{Localizable.xcstrings, Assets.xcassets, Samples/}
│  └─ KujangPLCEditor.entitlements
├─ Packages/
│  ├─ IEC61131Kit/
│  │  ├─ Package.swift
│  │  ├─ Sources/IEC61131Kit/
│  │  └─ Tests/IEC61131KitTests/   # fixtures: ST, XML
│  └─ NaraPastel/
├─ Vendor/                        # empty in v0.1
│  ├─ matiec.lock                 # only if OQ-15
│  └─ patches/
├─ scripts/{bootstrap.sh, …}      # MATIEC build only if OQ-15
├─ docs/
└─ .github/workflows/{ci.yml, release.yml}
```

Today the repository contains only `LICENSE`, `README.md` and `docs/`.

### 4.2 IEC61131Kit public API (sketch)

```swift
public struct Project: Codable, Sendable { /* configurations, resources, pous, types */ }
public actor Workspace {
    public func open(url: URL) async throws -> Project
    public func save(_ project: Project, to url: URL) async throws
    public func diagnostics(for pou: POU.ID) async -> [Diagnostic]
    public func importInterchange(url: URL) async throws -> ImportReport
    public func exportInterchange(_ project: Project, to url: URL, profile: InterchangeProfile) async throws
    public func lowerToST(_ body: GraphicalBody) throws -> String
}

public struct ImportReport: Sendable {
    public var accepted: [ImportItem]
    public var skipped: [ImportItem]
    public var failed: [ImportItem]
}
```

This is a sketch, not a frozen API. The on-disk format is **[OQ-20]** (proposed: a `*.kujangplc/` folder of UTF-8 XML + `.st` files).

### 4.3 Optional tool runner

If OQ-15 is accepted, a small `ToolRunner` type (app layer, not the kit) constructs argv, sets a working directory, enforces a timeout, and parses `iec2c` messages into `Diagnostic`s. The binary is pinned and stored under `Vendor/` or `Tools/`. The kit never shells out.

---

## 5. Concurrency model

- Main actor: views, text input, document presentation.
- `Workspace` actor: file I/O, parse, lint, interchange, lowering.
- Tool runner: a dedicated process plus an async waiter; output is hopped back to the workspace / problem list.
- No C library threads in v0.1.

```mermaid
sequenceDiagram
    participant U as User
    participant E as EditorVM
    participant W as Workspace actor
    U->>E: types in ST
    E->>W: debounce diagnostics(pou)
    W-->>E: [Diagnostic]
    U->>E: Import XML
    E->>W: importInterchange
    W-->>E: ImportReport
```

---

## 6. Data flow

### 6.1 Edit and save
User edits → view model updates the in-memory `Project` → diagnostics request on the workspace actor → problem list. Save writes atomically (temp file + replace) into the project folder.

### 6.2 Interchange

```mermaid
flowchart LR
    xml[XML file] --> imp[Importer] --> report[ImportReport]
    imp --> model[Project]
    model --> exp[Exporter] --> xml2[XML file]
    report --> ui[Report UI]
```

Skipped graphical bodies in v0.1 still appear in the report so the user knows they were not silently deleted.

### 6.3 Optional compile (OQ-15)

```mermaid
sequenceDiagram
    participant U as User
    participant VM as ToolRunnerVM
    participant W as Workspace
    participant T as iec2c
    U->>VM: Compile
    VM->>W: lower graphical POUs to ST
    W-->>VM: ST files
    VM->>T: iec2c (timeout, pinned binary)
    T-->>VM: C + messages
    VM-->>U: problem list + "Reveal C"
```

---

## 7. Build system

### 7.1 v0.1
Xcode 16 + Swift 6, local SPM package `IEC61131Kit`. No CMake unless/until MATIEC is adopted.

```bash
# planned
git clone https://github.com/bapanyainara/plc-editor-mac.git
cd plc-editor-mac
swift test --package-path Packages/IEC61131Kit
open KujangPLCEditor.xcodeproj
```

### 7.2 If OQ-15 is accepted
`scripts/build-matiec.sh` fetches the pinned commit, builds `iec2c` as a universal (or arch-specific, with a fat binary) helper, and installs it into the app bundle's `Contents/Tools/`. CI runs a golden ST file through that helper.

### 7.3 Xcode project
`KujangPLCEditor.xcodeproj`, scheme "Kujang PLC Editor". `KUJANG_APPSTORE` excludes the tool runner and any bundled compiler.

---

## 8. Privileged access
None. The editor does not open BPF, bind privileged ports, or require a helper.

---

## 9. Persistence

| Data | Store |
|---|---|
| Project | User-chosen folder (proposed `*.kujangplc/`, OQ-20), atomic writes |
| Recent projects, layout, appearance | `UserDefaults` + security-scoped bookmarks for recents |
| Interchange files | User-selected; bookmarks when re-opened |

---

## 10. Error handling and logging
Diagnostics have a level, a location, a stable code, and a human-readable message. Interchange reports are first-class documents (and can be copied). OSLog for unexpected failures; no project source is sent off-device.

---

## 11. Packaging, signing and distribution

Bundle ID `org.kujang.plc` (proposed, OQ-7), macOS 14.

**Stage 1 — MVP: ad-hoc-signed DMG on GitHub Releases.** Universal archive, `CODE_SIGN_IDENTITY=-`, DMG with Nara Pastel background, `LICENSE`, `THIRD_PARTY_NOTICES.md`, SHA-256, Gatekeeper README.

**Stage 2 — Developer ID + notarization** once a Kujang-owned account exists. Optional Homebrew cask. If MATIEC is in the bundle, it is signed as a bundled tool.

**Stage 3 — Mac App Store edition** with `KUJANG_APPSTORE`, sandbox, compiler omitted until OQ-10. Blocked on the account and on GPLv3 store questions (OQ-18/19).

---

## 12. CI/CD (GitHub Actions)

```mermaid
flowchart LR
    push[push / PR] --> lint[swiftformat + swiftlint]
    push --> unit[IEC61131Kit tests<br/>ST fixtures + XML fixtures]
    push --> app[xcodebuild build + UI smoke]
    unit --> art[artifacts]
    app --> art
    opt[optional: MATIEC pin] -.-> cc[golden iec2c job]
    tag[tag v*] --> rel[release.yml: archive, ad-hoc sign,<br/>DMG, SHA-256, GitHub Release]
```

- Runners: **`macos-15`** (hosted `macos-14` images have been retired; the app still targets macOS 14).
- Stage 1 `release.yml` needs no secrets.
- Compiler jobs are added only after OQ-15.

---

## 13. Security architecture summary
- No network listener, no helper, no live I/O in v0.1–v1.0.
- Optional tools run as pinned binaries with constructed argv (NFR-SEC-02).
- Ad-hoc DMGs compensated by SHA-256 and a reproducible build until notarization.

---

## 14. Architecture decisions (ADR log)

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Canonical model in `IEC61131Kit`, no SwiftUI in the kit | Accepted (planned) |
| ADR-002 | v0.1 has no compiler and no runtime dependency | Accepted (planned) |
| ADR-003 | Interchange always produces an accept/skip/fail report | Accepted (planned) |
| ADR-004 | Graphical bodies lower to inspectable ST before any compiler | Accepted (planned) |
| ADR-005 | MATIEC adoption is gated on OQ-15; OpenPLC export on OQ-17 | Proposed |
| ADR-006 | On-disk format is a folder of UTF-8 files (OQ-20) | Proposed |
| ADR-007 | Shared `NaraPastel` package across Kujang apps | Proposed |
| ADR-008 | MVP: non-sandboxed, ad-hoc-signed DMG; App Store long-term (portfolio 2026-11-30) | Accepted |
| ADR-009 | Two editions from one tree (`KUJANG_APPSTORE`) | Accepted (App Store future) |

---

## 15. Open questions

See PRD §12 and SRS §9 (OQ-3, OQ-7, OQ-10, OQ-15–OQ-21, OQ-18/19).
