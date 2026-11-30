# Kujang PLC Editor — Software Requirements Specification (SRS)

*Structured after ISO/IEC/IEEE 29148:2018 (software requirements specification content).*

| | |
|---|---|
| **Product** | Kujang PLC Editor (`bapanyainara/plc-editor-mac`) |
| **Version** | 0.1 draft · 30 Nov 2026 — first issue; compiler/runtime are options, not present |
| **Author** | Alli Nur Magribi |
| **Related** | PRD.md (features F-xx, stories US-xx), SAD.md, UI-UX-SPEC.md, TEST-PLAN.md |

---

## 0. Executive summary

**English.** This SRS turns the PRD into verifiable requirements. It defines functional requirements (FR-001 … FR-129: project model, Structured Text editor, variables and types, interchange, Ladder and FBD editors, an optional MATIEC compile step, SFC, IL, an optional OpenPLC Runtime export, and application concerns) and non-functional requirements for performance, reliability, security, accessibility, localization and maintainability. v0.1 requirements do **not** depend on a compiler or a runtime. MATIEC (`iec2c`, GPL-3.0, IEC 61131-3 2nd-edition-draft basis, ST/IL/textual SFC inputs) and OpenPLC Runtime compatibility are specified only as **conditional** requirements, gated on PRD OQ-15 and OQ-17; they are not facts about this repository. External interfaces (project files, PLCopen XML / IEC 61131-10, optional tool invocation), macOS constraints (ad-hoc-signed MVP DMG, a future sandboxed App Store edition), GPLv3 obligations, and a traceability matrix are included. The product is planned; no application code exists yet.

**Bahasa Indonesia.** SRS ini menerjemahkan PRD menjadi kebutuhan yang dapat diverifikasi. Kebutuhan v0.1 **tidak** bergantung pada kompiler atau runtime. MATIEC dan kompatibilitas OpenPLC Runtime hanya muncul sebagai kebutuhan **bersyarat**, tergantung OQ-15 dan OQ-17; keduanya bukan fakta tentang repositori ini. Produk masih direncanakan; kode aplikasi belum ada.

---

## 1. Introduction

### 1.1 Purpose
Specify the externally observable behaviour and quality attributes of Kujang PLC Editor so that design (SAD), UI (UI-UX-SPEC) and verification (TEST-PLAN) can be derived and traced.

### 1.2 Scope
Kujang PLC Editor is a macOS desktop application for:
- **editing** IEC 61131-3 programs (ST in v0.1; LD and FBD in v0.2; SFC and IL in v1.0);
- **interchanging** projects via a documented XML profile (PRD OQ-16);
- **optionally**, if decided, invoking MATIEC to generate C and/or exporting toward an OpenPLC Runtime layout.

It is **not** a field deployment tool, a safety-certified environment, or an IEC 61499 tool.

### 1.3 Product perspective
A standalone, offline desktop app. No accounts or telemetry. Any compiler is an optional helper process started by the user; any runtime is a separate program, not embedded in v1.0.

### 1.4 Definitions, acronyms, abbreviations

| Term | Meaning |
|---|---|
| IEC 61131-3 | International standard for PLC programming languages. Kujang's *editor* reference is the 2013 3rd edition unless a later ADR says otherwise |
| ST / LD / FBD / SFC / IL | Structured Text, Ladder Diagram, Function Block Diagram, Sequential Function Chart, Instruction List |
| POU | Program Organization Unit — program, function block, or function |
| PLCopen XML | Informal name for the PLCopen TC6 XML interchange format (commonly 2.0 / 2.01) |
| IEC 61131-10 | IEC 61131-10:2019, PLC open XML exchange format |
| MATIEC / `iec2c` | Open-source translator (GPL-3.0) from ST, IL and textual SFC to ANSI C, based on a Final Draft of IEC 61131-3 2nd Ed. (2001-12-10), maintained at `beremiz/matiec` |
| OpenPLC Runtime | A separate open-source soft-PLC runtime; compatibility is an optional export target (PRD option C), not a bundled fact |
| Lowering | Kujang's (planned) translation of a graphical body into ST or textual SFC/IL so a compiler that does not accept graphics can run |
| Nara Pastel | Shared Kujang UI color system (`PALETTE.md`) |

### 1.5 References
- IEC 61131-3:2013 (editor language reference); IEC 61131-10:2019 (XML exchange)
- PLCopen TC6 XML specification (publicly described 2.0 / 2.01 profiles)
- MATIEC README — https://github.com/beremiz/matiec (only if OQ-15 is accepted)
- Beremiz and OpenPLC Editor public project pages (competitors / companion ecosystems, not dependencies of v0.1)
- ISO/IEC/IEEE 29148:2018
- GNU GPL v3
- Apple: Hardened Runtime, Notarization, App Sandbox documentation
- Kujang Brand Guide v1.0; Nara Pastel PALETTE.md v1.0.0

### 1.6 Requirement conventions
- **Shall** / **should** as usual. Conditional requirements are marked **(if OQ-15)** or **(if OQ-17)**.
- ID format `FR-nnn`, `NFR-xxx-nn`. **Rel.**: 0.1, 0.2, 1.0. **Lib**: **Kujang**, or the named tool if invoked.

---

## 2. Overall description

### 2.1 User classes
Automation engineers, integrators/trainers, students, tooling developers (PRD §3). Users are assumed to be technical; they are not assumed to be administrators of their Mac.

### 2.2 Operating environment
- macOS 14 Sonoma or later; Apple Silicon and Intel (universal binary).
- No network requirement for v0.1–v1.0 editor features.
- Optional tools (MATIEC, a local runtime) are not required to *launch* the app.

### 2.3 Design and implementation constraints
- **C-1** UI shall be SwiftUI (AppKit interop allowed for the text view and later for a canvas if SwiftUI is insufficient).
- **C-2** The canonical project model lives in a Swift package `IEC61131Kit` with no SwiftUI dependency. Language parsing, interchange and lowering belong there, not in views.
- **C-3** v0.x/v1.0 releases are DMGs on GitHub Releases, **ad-hoc signed and not notarized**. Bundle ID (proposed): `org.kujang.plc` **[OQ-7]**.
- **C-4** App Sandbox is **not** enabled for the Direct edition. The App Store edition is sandboxed. A compiler binary, if any, sits behind `KUJANG_APPSTORE` until OQ-10 is resolved.
- **C-5** App licence: GPL-3.0-or-later. If MATIEC is bundled, it remains GPL-3.0 and its notices travel with the Combined Work (see §7).
- **C-6** The product shall not claim conformance to a compiler or runtime that is not actually pinned and invoked.

### 2.4 Assumptions and dependencies
See PRD §10 and §4.3.

---

## 3. Functional requirements

### 3.1 Project model (F-01)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-001 | The system shall create, open and save a project atomically, including configurations, resources, POUs (program / function block / function), user-defined data types, and variable lists. | 0.1 | Kujang (`IEC61131Kit`) |
| FR-002 | The system shall present a navigable project tree and shall restore the last session's open files on launch (with user-visible paths). | 0.1 | Kujang |
| FR-003 | A corrupt or unsupported project file shall produce a diagnostic, not a crash, and shall not overwrite the original on a failed save. | 0.1 | Kujang |

### 3.2 Structured Text editor (F-02)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-010 | The system shall edit ST with syntax highlighting for keywords, literals, comments and POU names known in the project. | 0.1 | Kujang |
| FR-011 | The system shall provide find, comment/uncomment, indent/dedent, and a problem list populated by the project's diagnostics. | 0.1 | Kujang |
| FR-012 | The system should go to the declaration of a variable or POU in project scope. | 0.1 | Kujang |
| FR-013 | Diagnostics shall cite file and line. Once a compiler is present (if OQ-15), compiler messages shall be mapped to the same list. Without a compiler, the v0.1 parser/linter shall still catch unmatched tokens and unknown identifiers in project scope, and shall not pretend to be a full 61131-3 type checker. | 0.1 | Kujang |

### 3.3 Variables and types (F-03)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-020 | The system shall edit variable lists (name, type, class such as VAR / VAR_INPUT / VAR_OUTPUT / VAR_IN_OUT / VAR_GLOBAL / VAR_TEMP / VAR_EXTERNAL, initial value, comment, optional address). Duplicate names in the same scope are errors. | 0.1 | Kujang |
| FR-021 | The system shall support elementary types and, in v0.1, arrays, structures and enumerations at least as declarations; unsupported attributes shall be reported, not dropped silently. | 0.1 | Kujang |

### 3.4 Interchange (F-04)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-030 | The system shall import a user-selected interchange file and produce a structured report: accepted, skipped, failed, each with a location and a reason. v0.1 may accept declarations and ST bodies first; graphical bodies may be reported as skipped until v0.2. | 0.1 | Kujang |
| FR-031 | The system shall export the current project to the chosen interchange profile (OQ-16) such that a subsequent import into *this* app reconstitutes the modelled subset. | 0.1 | Kujang |
| FR-032 | The system shall never claim a complete or certified round-trip with a named vendor IDE. | 0.1 | Kujang |
| FR-033 | v0.2 should import and export graphical LD/FBD bodies that the app can edit. | 0.2 | Kujang |

### 3.5 Ladder and FBD (F-05, F-06)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-040 | The system shall edit LD networks (contacts, coils, parallel/series connections, simple standard FBs agreed in the v0.2 design, comments) and shall keep a textual equivalent used for storage and lowering. | 0.2 | Kujang |
| FR-041 | The system shall edit FBD pages (boxes, ports, connections, comments) with the same textual-equivalent rule. | 0.2 | Kujang |
| FR-042 | Lowering to ST shall be deterministic and visible (the user can inspect the ST). Lowering failures are diagnostics, not silently dropped networks. | 0.2 | Kujang |

### 3.6 Optional MATIEC compile (F-07, if OQ-15)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-050 | **(if OQ-15)** The system shall pin a MATIEC revision, invoke `iec2c` on the lowered ST (and textual SFC/IL when present), and display the tool's stdout/stderr in the problem list. | 0.2 | MATIEC + Kujang |
| FR-051 | **(if OQ-15)** The UI shall state that MATIEC is based on a 2nd-edition draft and that some IEC 61131-3:2013 constructs may be rejected. Constructs the project already knows are unsupported should be flagged *before* the tool is started, when feasible. | 0.2 | Kujang |
| FR-052 | **(if OQ-15)** The user shall be able to open the generated C. Compile shall be an explicit action, never a background surprise. | 0.2 | Kujang |
| FR-053 | If OQ-15 is declined, FR-050–FR-052 are withdrawn and the UI shall not show a working Compile action. | 0.2 | Kujang |

### 3.7 SFC, IL, OpenPLC export, search (F-08 – F-11)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-060 | The system should edit SFC (steps, transitions, action associations) with a textual equivalent for interchange and, if OQ-15, for MATIEC. | 1.0 | Kujang |
| FR-061 | The system should edit IL with a persistent "legacy language" notice (IEC 61131-3:2013 still describes IL; many later tools de-emphasise it). | 1.0 | Kujang |
| FR-062 | **(if OQ-17)** The system should export a folder/layout documented against a *pinned* OpenPLC Runtime version, or fail with a clear reason. It shall not bundle or rebrand the OpenPLC Editor. | 1.0 | Kujang |
| FR-063 | The system should provide a project-wide cross-reference for a variable or POU. | 1.0 | Kujang |

### 3.8 Application (F-20 – F-24, F-28)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-110 | Light/dark/system appearance via Nara Pastel; adjustable editor size. | 0.1 | Kujang |
| FR-111 | v0.1 primary flows (welcome, open, ST edit, save, import report) shall be operable with VoiceOver and keyboard. Graphical-editor a11y is required in the release that ships that editor, with a textual equivalent always available. | 0.1 / 0.2 | Kujang |
| FR-112 | String Catalogs; English complete in v0.1, Bahasa Indonesia in v1.0. IEC 61131-3 keywords and identifiers are never translated. | 0.1 / 1.0 | Kujang |
| FR-113 | Sample projects and a short glossary should ship in v0.2. | 0.2 | Kujang |
| FR-114 | A clean clone shall build the app with documented scripts; CI on every push/PR (SAD §12). | 0.1 | Kujang |
| FR-121 | A welcome window shall offer recent projects, new project, documentation, and an honest pre-alpha status until v0.1 ships. It shall not advertise a compiler that is not present. | 0.1 | Kujang |
| FR-122 | About / Acknowledgements shall credit typography and, if bundled, MATIEC (Mario de Sousa / contributors, GPL-3.0) and any other tools, and shall link `LICENSE` and `THIRD_PARTY_NOTICES.md`. | 0.1 | Kujang |
| FR-123 | Release DMGs shall be ad-hoc signed with a published SHA-256 and README Gatekeeper instructions until a Kujang-owned developer account exists. | 0.1 | Kujang |

---

## 4. Non-functional requirements

### 4.1 Performance

| ID | Requirement |
|---|---|
| NFR-PERF-01 | UI hitch < 100 ms while typing in a 2 000-line ST POU; parsing/lint of that POU off the main actor. |
| NFR-PERF-02 | Opening a project with 200 POUs and 5 000 variables shall reach an editable window in ≤ 3 s on Apple M-series (excluding interchange parse of unusually large third-party files, which shall show progress). |
| NFR-PERF-03 | Cold launch to welcome ≤ 2 s on Apple M-series. |

### 4.2 Reliability and availability

| ID | Requirement |
|---|---|
| NFR-REL-01 | Malformed ST or XML shall never crash the app. |
| NFR-REL-02 | Saves are atomic; a crash shall not truncate the last good project file. |
| NFR-REL-03 | An optional compiler process shall be killable from the UI and shall not hang the app if it stalls (timeout + stop). |

### 4.3 Security and safety

| ID | Requirement |
|---|---|
| NFR-SEC-01 | This editor does not talk to live I/O in v0.1–v1.0. If a runtime export is added, it shall not start or flash hardware without a later, explicit feature and confirmation. |
| NFR-SEC-02 | **(if OQ-15)** The compiler is invoked as a pinned binary with arguments the app constructs; user-supplied paths are treated as data, not as shell strings. |
| NFR-SEC-06 | SHA-256 on releases; ad-hoc sign now; Developer ID + notarization once a Kujang-owned account exists. |
| NFR-SEC-07 | App Store edition: App Sandbox, user-selected files; compiler omitted until OQ-10. |
| NFR-SEC-08 | Any vendored tool is pinned by version and hash. |

### 4.4 Usability and accessibility

| ID | Requirement |
|---|---|
| NFR-ACC-01 | Nara Pastel pairs meet WCAG 2.1 AA. |
| NFR-ACC-02 | Status and diagnostics are never colour alone. |
| NFR-ACC-03 | VoiceOver and keyboard for v0.1 flows; graphical editors expose a textual equivalent. |
| NFR-ACC-04 | Respect Reduce Motion and Increase Contrast. |
| NFR-ACC-05 | Minimum hit target 24 × 24 pt in toolbars and palettes. |

### 4.5 Localization

| ID | Requirement |
|---|---|
| NFR-L10N-01 | English (`en`) and Bahasa Indonesia (`id`). |
| NFR-L10N-02 | IEC 61131-3 keywords (`PROGRAM`, `VAR`, `IF`, …) and user identifiers are never translated. |
| NFR-L10N-03 | UI uses the user's locale; project files use a documented, stable encoding (UTF-8). |
| NFR-L10N-04 | Layouts tolerate +40 % expansion. |

### 4.6 Maintainability and portability

| ID | Requirement |
|---|---|
| NFR-MNT-01 | `IEC61131Kit` has no SwiftUI dependency; coverage ≥ 70 % at v0.1, ≥ 80 % at v1.0 of its Swift code. |
| NFR-MNT-02 | Swift 6, strict concurrency, zero warnings in CI. |
| NFR-MNT-03 | A toolchain upgrade (if any) is a pin change + CI. |
| NFR-MNT-04 | Universal binary (arm64 + x86_64), macOS 14.0 deployment target. |

---

## 5. External interface requirements

### 5.1 User interfaces
Defined in UI-UX-SPEC.md.

### 5.2 Hardware interfaces
None required. (A later runtime might use network or serial I/O; that is out of this SRS's v1.0 scope.)

### 5.3 Software interfaces

| Interface | Description |
|---|---|
| `IEC61131Kit` | Project model, ST diagnostics, interchange, lowering |
| MATIEC `iec2c` | Optional, if OQ-15: stdin/files in, C and messages out |
| OpenPLC Runtime | Optional export *target*, if OQ-17: a documented folder layout, not an API embedded in-process |
| Swift / SwiftUI / AppKit on macOS 14+ | Application |

### 5.4 Communications interfaces
None for v0.1–v1.0 editor features.

### 5.5 File formats

| Format | Use |
|---|---|
| Kujang project (documented; likely a folder + XML or a single XML, decided in SAD) | Native save |
| PLCopen TC6 XML and/or IEC 61131-10 XML | Import/export (OQ-16) |
| `.st` / textual POU extracts | Optional export for review or for `iec2c` |
| Generated `.c` / `.h` | Only if OQ-15 |
| OpenPLC project folder | Only if OQ-17 |

---

## 6. macOS platform constraints

### 6.1 Privileged ports
Not applicable to the editor.

### 6.2 App Sandbox and the Mac App Store edition
Direct edition: not sandboxed (easier to spawn a compiler later). App Store edition: sandboxed, editor-only until OQ-10. `KUJANG_APPSTORE` excludes a bundled compiler if the sandbox cannot host it.

### 6.3 Local network privacy
Not required for v0.1–v1.0 editor features.

### 6.4 Signing, Hardened Runtime and notarization
Ad-hoc now; Developer ID + Hardened Runtime + notarization later. If MATIEC is bundled, the Hardened Runtime must allow running that tool (no disabled library-validation exception unless an ADR justifies it).

---

## 7. Licensing compliance (GPLv3)

Kujang code is **GPL-3.0-or-later**.

| Obligation | Implementation |
|---|---|
| Combined work under GPLv3 | App, `IEC61131Kit`, scripts; `LICENSE` is the full GPLv3; SPDX headers |
| Corresponding Source for every binary | Each GitHub Release links the tagged source and a rebuildable archive |
| If MATIEC is bundled (OQ-15) | MATIEC remains GPL-3.0; its notices and Corresponding Source are included; no proprietary plugins linked into it |
| If an OpenPLC-related file layout is emitted (OQ-17) | Confirm the runtime licence before shipping any runtime *code*; mere compatibility of a file layout is documented honestly |
| Notices | Acknowledgements + `THIRD_PARTY_NOTICES.md` |
| No extra restrictions on the Direct edition | No EULA. App Store terms remain a problem for GPLv3 (OQ-18/19) |
| Contributions | Inbound = outbound GPL-3.0-or-later, DCO |
| Trademarks | "Kujang" name/logo are brand assets, not under the GPL |

This section is engineering guidance, not legal advice.

---

## 8. Traceability matrix (PRD → SRS → Test)

| Feature | Requirements | Tests |
|---|---|---|
| F-01 Project model | FR-001 – FR-003 | TC-PRJ-01 – TC-PRJ-04 |
| F-02 ST editor | FR-010 – FR-013 | TC-ST-01 – TC-ST-05 |
| F-03 Variables / types | FR-020, FR-021 | TC-VAR-01, TC-VAR-02 |
| F-04 Interchange | FR-030 – FR-033 | TC-XML-01 – TC-XML-04 |
| F-05, F-06 LD / FBD | FR-040 – FR-042 | TC-LD-01, TC-FBD-01, TC-LOW-01 |
| F-07 MATIEC (if OQ-15) | FR-050 – FR-053 | TC-CC-01 – TC-CC-03 |
| F-08 – F-11 SFC / IL / export / xref | FR-060 – FR-063 | TC-SFC-01, TC-IL-01, TC-OPLC-01, TC-XREF-01 |
| F-20 – F-24, F-28 Application | FR-110 – FR-114, FR-121 – FR-123 | TC-APP-*, TC-NFR-* |

---

## 9. Open questions (in addition to PRD OQ-*)

| ID | Question |
|---|---|
| OQ-20 | Native project on-disk format: a folder of XML/ST files, or a single package document? Proposed: a folder (`*.kujangplc/`) with UTF-8 XML + `.st` so diffs and git are natural. |
| OQ-21 | Which ST subset is "in" for v0.1 lint (e.g. no object-oriented 2013 features yet)? |
