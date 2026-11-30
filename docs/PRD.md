# Kujang PLC Editor — Product Requirements Document (PRD)

| | |
|---|---|
| **Product** | Kujang PLC Editor (repository `bapanyainara/plc-editor-mac`) |
| **Owner** | Alli Nur Magribi — Industrial IoT Engineer (GitHub `bapanyainara`) |
| **Brand** | Kujang (kujang.org) — open-source Industrial IoT & Automation apps for macOS |
| **License** | GPL-3.0 (app) · optional compile toolchain discussed below (MATIEC is GPL-3.0; not decided, not bundled yet) |
| **Document version** | 0.1 (draft for review) · 30 Nov 2026 — first issue, written with the Kujang portfolio decisions already recorded on this date (distribution, signing, platform) |
| **Status** | Draft — planned product, no application code yet. Open questions are marked **[OQ-n]** and collected in §12 |

---

## 0. Executive summary

**English.** Kujang PLC Editor is a native, open-source macOS application (SwiftUI, macOS 14+, universal Apple Silicon + Intel) for writing IEC 61131-3 PLC programs: Structured Text first, then Ladder Diagram and Function Block Diagram, later Sequential Function Chart and Instruction List. It aims to give Mac users what today usually means a Windows vendor IDE, or a cross-platform but non-native tool such as Beremiz or the OpenPLC Editor. The MVP (v0.1 "Landasan") is an editor, not a runtime: a project model (configuration, resource, program/function-block/function POUs, data types, variables), a serious ST editor, project save/open, and a best-effort import of PLCopen XML / IEC 61131-10 interchange — shipped as an ad-hoc-signed DMG on GitHub Releases (the project has no Apple developer account yet). v0.2 "Pahat" adds graphical LD and FBD editors and, if Alli confirms the decision, an optional **MATIEC** compile step (`iec2c`, GPL-3.0, which accepts ST, IL and *textual* SFC based on the IEC 61131-3 2nd-edition draft, and emits ANSI C). Graphical languages would be lowered to ST before that compiler is invoked — that lowering is Kujang work, and MATIEC is an option, not a fact about any code in this repository. v1.0 "Bengkel" adds SFC, IL (as a legacy language, clearly labelled), Bahasa Indonesia, and an optional path to deploy generated C toward an **OpenPLC Runtime**-compatible layout (again a decision, not an existing integration). The long-term distribution target is the Mac App Store; a sandboxed edition of a pure editor + file interchange is a good App Store fit, while bundling a compiler toolchain and talking to a local runtime may need extra entitlements. The project is also Alli's portfolio piece: it must actually build, have tests in CI, and comply cleanly with GPLv3 and with the licences of any toolchain it later invokes.

**Bahasa Indonesia.** Kujang PLC Editor adalah aplikasi macOS native dan open-source (SwiftUI, macOS 14+, universal Apple Silicon + Intel) untuk menulis program PLC IEC 61131-3: Structured Text lebih dulu, lalu Ladder Diagram dan Function Block Diagram, kemudian Sequential Function Chart dan Instruction List. Tujuannya memberi pengguna Mac apa yang hari ini biasanya berarti IDE vendor di Windows, atau alat lintas platform tetapi tidak native seperti Beremiz atau OpenPLC Editor. MVP (v0.1 "Landasan") adalah editor, bukan runtime: model proyek (konfigurasi, resource, POU program/function-block/function, tipe data, variabel), editor ST yang serius, simpan/buka proyek, dan impor best-effort PLCopen XML / IEC 61131-10 — dirilis sebagai DMG ber-tanda-tangan ad-hoc di GitHub Releases (proyek belum memiliki akun Apple developer). v0.2 "Pahat" menambah editor grafis LD dan FBD serta, jika Alli mengonfirmasi keputusannya, langkah kompilasi opsional **MATIEC** (`iec2c`, GPL-3.0, yang menerima ST, IL, dan SFC *tekstual* berdasarkan draf edisi ke-2 IEC 61131-3, dan menghasilkan ANSI C). Bahasa grafis akan diturunkan ke ST sebelum kompiler itu dipanggil — penurunan itu pekerjaan Kujang, dan MATIEC adalah opsi, bukan fakta tentang kode di repositori ini. v1.0 "Bengkel" menambah SFC, IL (sebagai bahasa warisan, dilabeli dengan jelas), Bahasa Indonesia, dan jalur opsional untuk men-deploy C hasil generate ke tata letak yang kompatibel dengan **OpenPLC Runtime** (lagi-lagi keputusan, bukan integrasi yang sudah ada). Target distribusi jangka panjang adalah Mac App Store; edisi ber-sandbox dari editor murni + pertukaran file sangat cocok untuk App Store, sementara membundle toolchain kompiler dan berbicara dengan runtime lokal mungkin membutuhkan entitlement tambahan. Proyek ini juga menjadi portofolio Alli: harus benar-benar bisa di-build, memiliki uji di CI, dan patuh GPLv3 serta lisensi toolchain yang kelak dipanggil.

---

## 1. Vision

> *A calm, trustworthy IEC 61131-3 editor that feels at home on a Mac — sharp and precise like the kujang blade it is named after.*

Engineers and students who write PLC programs on a Mac should not need a Windows VM or a non-native Python/wx IDE to edit ST, draw a ladder, or exchange a project as PLCopen XML. Kujang PLC Editor brings a native, keyboard-friendly, dark-mode-aware tool to macOS, published openly so others can learn from it and extend it.

---

## 2. Problem statement

1. **Platform gap.** The widely used IEC 61131-3 programming environments we could verify (CODESYS Development System, Siemens TIA Portal, Rockwell Studio 5000 / Logix Designer, Schneider EcoStruxure Control Expert, Beckhoff TwinCAT) are Windows IDEs. Mac-based engineers use virtual machines or borrowed laptops.
2. **Open-source tools exist, but not as native Mac apps.** Beremiz (GPLv2-or-later IDE, with MATIEC as the compiler) and the OpenPLC Editor (a Beremiz-based fork targeting the OpenPLC Runtime) run on macOS via Python and wxWidgets. They are valuable, and this project does not pretend to replace their depth in v1.0. There is still no first-class SwiftUI IEC 61131-3 editor.
3. **Interchange is uneven.** PLCopen TC6 XML is widely cited; IEC 61131-10:2019 is the IEC standard for an XML exchange format. Importing "a PLCopen file" is never a complete promise. Kujang will be honest about what it can round-trip.
4. **Compiler and runtime are separate questions.** An editor can be useful without a compiler. A compiler can be useful without a field runtime. This specification keeps those decisions explicit (see §4.3 and OQ-15–OQ-17) and does not claim that any toolchain is already integrated.

---

## 3. Target users and personas

| ID | Persona | Context | Key needs | Frustrations today |
|---|---|---|---|---|
| P1 | **Rani — Automation engineer** (6 years) | Writes and reviews PLC logic on a MacBook, deploys on someone else's Windows toolchain | A serious ST editor, LD/FBD that look like 61131-3, XML export to hand to a vendor IDE | Windows VM for every edit; fonts and shortcuts feel wrong |
| P2 | **Dimas — Integrator / trainer** | Prepares training projects and exchanges examples with clients | Project tree, variables, PLCopen/61131-10 import-export, a clean PDF/print later | Examples locked in vendor formats |
| P3 | **Sari — Electrical / control-systems student** | Learns IEC 61131-3 at university, has a MacBook Air | Free tool, ST first, then ladder, explanations of POUs and typologies, a safe way to *see* a compile result later | No licence for CODESYS/TIA; OpenPLC Editor works but is not a native Mac app |
| P4 | **Ben — Tooling / runtime developer** | Builds a soft-PLC or a code generator | A clear project model, a documented interchange, a compiler option he can hook | Has to parse XML himself and switch OSes for a UI |
| P5 | **Recruiter / reviewer** (secondary) | Reviews Alli's portfolio | Clear README, screenshots, CI badges, architecture docs | — |

---

## 4. Goals and non-goals

### 4.1 Goals

- **G1** Provide a native macOS editor for IEC 61131-3 Structured Text, with a project model that can grow to LD, FBD, SFC and IL.
- **G2** Import and export projects using a documented interchange (PLCopen XML and/or IEC 61131-10 — exact profile is **[OQ-16]**), with honest diagnostics when a construct is skipped.
- **G3** Decide, explicitly, whether and how to invoke **MATIEC** (`iec2c`) to generate C, and whether to aim at **OpenPLC Runtime** layout compatibility — options, not faits accomplis (see §4.3).
- **G4** Be *buildable by anyone*: one documented command builds the app; CI proves it on every commit, including parser/editor tests that do not need a compiler.
- **G5** Look and feel first-class on macOS: SwiftUI, light/dark, Nara Pastel theme, VoiceOver, keyboard navigation, English and Bahasa Indonesia.
- **G6** Comply fully with GPLv3, and with the licence of any bundled or invoked toolchain (MATIEC is GPL-3.0).
- **G7** Reach the Mac App Store in the long term with a sandboxed edition, without compromising GPL compliance (see §4.4).

### 4.2 Non-goals

- **NG1** Not a vendor replacement for TIA Portal, CODESYS, Studio 5000 or similar in v1.0 — no vendor download plugins, no fieldbus configurators, no motion/CNC, no safety PLC (IEC 61508 / 13849) certification.
- **NG2** Not IEC 61499 (that is a different architecture; tools such as 4diac cover it).
- **NG3** No IEC 61850, IEC 60870-5-104 or Modbus protocol stacks inside this app — those live in sibling Kujang apps. A later "I/O mapping to a Kujang runtime" is out of v1.0.
- **NG4** No Windows/Linux builds of the app (the `IEC61131Kit` model package may be portable later, but that is not a goal).
- **NG5** No Mac App Store release in v0.x/v1.0. The App Store is the long-term target; the MVP ships as a DMG on GitHub Releases.
- **NG6** No cloud services, telemetry or accounts. The app works fully offline.
- **NG7** Not an online debugger or a soft-PLC *in v0.1*. A compiler and a runtime target are later, optional, and decided in the open.
- **NG8** Kujang will not re-implement a 61131-3 compiler in v0.x if MATIEC is chosen; it also will not silently fork MATIEC. If MATIEC is not chosen, the alternative is recorded as an ADR before any compile UI ships.

### 4.3 Compiler and runtime options (decisions, not facts)

These are options for Alli to confirm. **Nothing in this repository currently vendors MATIEC, OpenPLC, or Beremiz.**

| Option | What it is | Licence / basis | Implication if chosen |
|---|---|---|---|
| **A. Editor only** (v0.1 default) | Edit and interchange; no compile button | — | Smallest, App Store-friendliest, still useful |
| **B. MATIEC (`iec2c`)** | Open-source translator ST/IL/textual SFC → ANSI C, started by Mario de Sousa, maintained at `beremiz/matiec`. README states it is based on the *Final Draft of IEC 61131-3, 2nd Ed. (2001-12-10)* | GPL-3.0 | Graphical LD/FBD/SFC must be **lowered to ST (or textual SFC/IL)** by Kujang first. Language coverage will not magically include 3rd-edition (2013) or later features the compiler does not implement. Bundling `iec2c` makes that binary part of the GPL Combined Work |
| **C. OpenPLC Runtime compatibility** | Emit or arrange MATIEC output (and supporting files) so the existing OpenPLC Runtime can load it | OpenPLC Runtime and Editor have their own licences (Editor historically mixed Beremiz GPLv2 / MATIEC GPLv3; confirm the current runtime licence before bundling) | A *target*, not a fork of the OpenPLC Editor. Deployment might be "export a project the runtime accepts", not "embed the runtime" |
| **D. Other / later** | A different GPL-compatible compiler, or a Kujang-written one | TBD | Only with a new ADR |

**Recommended plan (for review):** v0.1 ships option A. v0.2 may add option B if OQ-15 is accepted. v1.0 may add option C if OQ-17 is accepted. Until those decisions are signed off, the UI may mention "Compile (planned)" but must not pretend a compiler is present.

### 4.4 Distribution and signing strategy (decided 2026-11-30, portfolio-wide)

| Stage | Channel | Signing | Feature set |
|---|---|---|---|
| MVP v0.1 → v1.0 | DMG on GitHub Releases | **Ad-hoc signed, not notarized** — the project has no Apple developer account yet. README documents the Gatekeeper bypass and publishes SHA-256 checksums; building from source is always possible. | Full Direct edition: editor, interchange, and — if chosen — a bundled or side-by-side MATIEC binary plus an optional runtime-export path |
| When a Kujang-owned Apple Developer Program account exists | DMG, Developer ID signed + notarized; optional Homebrew cask | Developer ID + Hardened Runtime + notarization | Full; Hardened Runtime must allow spawning a compiler tool if option B is in the bundle |
| Long-term target | **Mac App Store** ("App Store edition") | Apple distribution signing, App Sandbox | Editor + user-selected files + interchange. A bundled compiler (executing a helper binary, writing C into a working directory) may or may not fit the sandbox — **[OQ-10]**. If it does not, the store edition stays editor-only |

Design considerations for the App Store edition:
- **App Sandbox:** user-selected files, security-scoped bookmarks, no network requirement for v0.1.
- **Licensing:** App Store terms are widely considered to conflict with GPLv3 (Kujang, and MATIEC if bundled). See **[OQ-18]** and **[OQ-19]**.
- Homebrew cask is optional and comes later.

---

## 5. Competitive landscape

Only tools whose existence and platform we could verify from public sources are listed. Pricing is intentionally **not** stated.

| Tool | Publisher / license | Platform | Relevant capabilities (public sources) | Kujang PLC Editor position |
|---|---|---|---|---|
| **CODESYS Development System** | CODESYS GmbH (commercial) | Windows (the IDE) | Full IEC 61131-3, many targets | Reference professional IDE. Kujang targets Mac users and learners, free and open source; it does not try to match CODESYS breadth in v1.0. |
| **Siemens TIA Portal, Rockwell Studio 5000 / Logix Designer, Schneider EcoStruxure Control Expert, Beckhoff TwinCAT** | Respective vendors (commercial) | Windows | Vendor-specific 61131-3 environments | Out of scope as competitors to "beat"; they define what many users must still deploy to. Kujang aims to *edit and interchange*, not to flash those targets. |
| **Beremiz** | Beremiz project (IDE GPLv2-or-later; related runtimes have their own licences); uses MATIEC | Linux, Windows, macOS (Python / wx) | Full-ish 61131-3 IDE, MATIEC compile, online debug, many extensions | The closest open-source peer in *depth*. Kujang differentiates with a native SwiftUI Mac UI and a smaller, honest v1.0 scope. It may *invoke* MATIEC; it is not a Beremiz fork. |
| **OpenPLC Editor** | OpenPLC Project (public repos state it contains modified Beremiz and MATIEC) | Windows, Linux, macOS (Python / wx) | Editor targeting the OpenPLC Runtime | A valuable companion ecosystem. Kujang may optionally *export toward* that runtime (option C); it is not a re-skin of the OpenPLC Editor. |
| **MATIEC (`iec2c`)** | Mario de Sousa / Beremiz maintainers, GPL-3.0 | CLI on POSIX (and others) | ST, IL, textual SFC → C, based on a 2nd-edition draft | A compiler *option* for Kujang (option B), not a competitor. Limitations of its language basis are documented in §4.3. |

---

## 6. User stories

| ID | Story | Feature(s) |
|---|---|---|
| US-01 | As Sari, I want to create a project with a program POU and write ST with syntax highlighting and inline diagnostics so that I can learn the language. | F-01, F-02, F-03 |
| US-02 | As Rani, I want a project tree of configurations, resources, POUs, types and variables so that I can find my way around a real-sized project. | F-01 |
| US-03 | As Dimas, I want to import a PLCopen XML / 61131-10 file and see what was accepted or skipped, so that I can take an example from another tool. | F-04 |
| US-04 | As Rani, I want to export the same interchange so that I can hand a project to a Windows IDE. | F-04 |
| US-05 | As Rani, I want to draw a ladder network (contacts, coils, simple function blocks) so that I can edit the logic electricians expect to see. | F-05 |
| US-06 | As Dimas, I want to draw an FBD page (boxes and connections) for the same reason. | F-06 |
| US-07 | As Ben, I want an optional "Compile to C" that runs MATIEC on the lowered ST and shows the compiler's messages, so that I can inspect the generated C. | F-07 |
| US-08 | As Sari, I want a Sequential Function Chart editor and a clearly labelled IL editor so that I can study those languages too. | F-08, F-09 |
| US-09 | As Ben, I want an optional export that an OpenPLC Runtime can consume, if that path is chosen. | F-10 |
| US-10 | As any user, I want light/dark mode, keyboard and VoiceOver. | F-20, F-21 |
| US-11 | As an Indonesian student, I want the UI in Bahasa Indonesia. | F-22 |
| US-12 | As a reviewer, I want to build from a clean clone with one script and see green CI. | F-24 |

---

## 7. Feature list (MoSCoW)

| ID | Feature | Description | MoSCoW | Release |
|---|---|---|---|---|
| F-01 | Project model | Create/open/save a Kujang project: configurations, resources, tasks (declaration only in v0.1), programs, function blocks, functions, data types, global and local variables, documentation comments. Autosave / atomic write. | Must | v0.1 |
| F-02 | ST editor | Syntax highlighting, indentation, comment/uncomment, find, go-to declaration (project scope), a problem list. Language profile documented (v0.1 aims at a useful subset of IEC 61131-3:2013 ST; constructs the chosen compiler cannot accept are flagged once option B exists). | Must | v0.1 |
| F-03 | Variable and type editors | Tabular variable lists (name, type, class, initial, comment, address if any). Elementary types, arrays, structures, enumerations — as far as the interchange and the v0.1 parser go; honest errors for the rest. | Must | v0.1 |
| F-04 | Interchange | Import and export PLCopen XML and/or IEC 61131-10 (profile **[OQ-16]**). A report lists accepted, skipped and failed constructs, with locations. v0.1 import is best-effort and may be ST-and-declarations first; graphical bodies may wait until v0.2. | Must (best-effort import + export of what we model) | v0.1 / richer in v0.2 |
| F-05 | Ladder Diagram editor | Graphical LD: contacts, coils, power rails, simple FBs, comments; generate/round-trip a textual form for storage and for a compiler lowering. | Should | v0.2 |
| F-06 | Function Block Diagram editor | Graphical FBD: boxes, ports, connections, comments; same lowering story as LD. | Should | v0.2 |
| F-07 | Optional MATIEC compile | If OQ-15 is accepted: pin a MATIEC revision, invoke `iec2c` on lowered ST (and textual SFC/IL when present), show stdout/stderr, open the generated C. Document the 2nd-edition-draft basis. If OQ-15 is declined, this feature is dropped or replaced by a new ADR. | Should (conditional) | v0.2, decision first |
| F-08 | Sequential Function Chart | Graphical SFC (steps, transitions, actions) in v1.0, with a textual form for interchange and for MATIEC if option B is on. | Should | v1.0 |
| F-09 | Instruction List | An IL editor clearly labelled as a **legacy** language still described in IEC 61131-3:2013, with a warning that later editions and many tools de-emphasise it. | Could | v1.0 |
| F-10 | Optional OpenPLC Runtime export | If OQ-17 is accepted: produce a folder/layout the OpenPLC Runtime can load, documented against a pinned runtime version. Not a re-bundle of the OpenPLC Editor. | Could (conditional) | v1.0, decision first |
| F-11 | Cross-reference and search | Project-wide references to a variable or POU. | Could | v1.0 |
| F-20 | Appearance | Light/dark/system via Nara Pastel; adjustable editor size. | Must | v0.1 |
| F-21 | Accessibility | VoiceOver, full keyboard, colour never the only signal (including LD/FBD state later). | Must | v0.1 (textual); graphical a11y in the release that adds the editor |
| F-22 | Localization | English (base) and Bahasa Indonesia. Language keywords stay English (IEC 61131-3 identifiers are not translated). | Should (id) | strings ready v0.1, id complete v1.0 |
| F-23 | Learning aids | Short glossary (POU, VAR, VAR_INPUT, typologies, ST vs LD vs FBD vs SFC vs IL). Sample projects bundled. | Could | v0.2 |
| F-24 | Reproducible build & CI | GitHub Actions on macOS 15; unit tests for the project model, ST parser/highlighter, and interchange fixtures. Compiler tests only if option B is adopted. | Must | v0.1 |
| F-25 | Print / PDF of a POU | — | Could | post-1.0 |
| F-26 | Online debug / forcing | — | Could | post-1.0 (needs a runtime) |
| F-27 | Mac App Store edition | Sandboxed editor; compiler only if OQ-10 allows | Could (long-term target) | Future |
| F-28 | Notarized Developer ID release + Homebrew cask | Signed/notarized DMG; optional cask | Should | when developer account exists |

---

## 8. Success metrics

| Metric | Target | How measured |
|---|---|---|
| Build reproducibility | Clean clone → app built with one script on macOS 15; CI green ≥ 95 % of main-branch runs | GitHub Actions |
| Interchange | v0.1: documented fixtures import with a written accept/skip report; v1.0: a published set of community files **[OQ-6]** | TEST-PLAN fixtures |
| Editor competence | A new user creates a program POU and runs (or type-checks) a 20-line ST example in ≤ 5 minutes | Hallway test with 3 students |
| Stability | 0 known crash bugs at release; opening a 2 000-line ST POU stays within NFR-PERF | TEST-PLAN |
| Adoption (portfolio) | 100 GitHub stars and 10 external issues/PRs within 6 months after v1.0 | GitHub insights |
| Accessibility | All v0.1 primary flows completable with VoiceOver and keyboard | Manual audit |

---

## 9. Release plan

Implementation of this product is planned to follow the current focus on `iec61850-mac`. Dates below are indicative placeholders only.

### MVP — v0.1 "Landasan" (editor core)

Scope: F-01, F-02, F-03, F-04 (best-effort), F-20, F-21, F-24; English UI with all strings in a String Catalog. **No compiler and no runtime.**

Exit criteria: all v0.1 test cases pass in CI; sample projects open; interchange fixtures produce a report (not a silent drop); universal binary; **ad-hoc signed, non-notarized DMG** on GitHub Releases with SHA-256 and Gatekeeper instructions.

### v0.2 "Pahat" (graphical languages + optional compile)

Scope: F-05, F-06, F-04 richer graphical interchange, F-23; **F-07 only if OQ-15 is accepted**.

Exit criteria: LD and FBD fixtures edit and lower to ST; if F-07 is in, MATIEC is pinned and `iec2c` runs on a golden ST file in CI.

### v1.0 "Bengkel" (workbench)

Scope: F-08, F-09, F-11, F-22 complete; **F-10 only if OQ-17 is accepted**. Docs section on kujang.org. Still an ad-hoc-signed DMG unless a Kujang-owned developer account exists (then F-28).

Exit criteria: full regression green; Bahasa Indonesia complete; accessibility audit passed, including a pass over LD/FBD/SFC with VoiceOver as far as the toolkit allows.

### Future (not scheduled)

F-25 print, F-26 online debug, F-27 App Store edition, F-28 notarized releases.

```mermaid
gantt
    title Kujang PLC Editor release plan (indicative)
    dateFormat  YYYY-MM-DD
    todayMarker off
    axisFormat  %b %Y
    section v0.1 Editor
    IEC61131Kit project model + ST    :a1, 2027-07-05, 28d
    Interchange best-effort           :a2, after a1, 21d
    section v0.2 Graphical
    LD + FBD editors                  :b1, after a2, 35d
    Optional MATIEC (if OQ-15)        :b2, after b1, 21d
    section v1.0
    SFC + IL + l10n                   :c1, after b2, 28d
    Optional OpenPLC export (if OQ-17):c2, after c1, 21d
```

Dates are indicative and assume work starts after the current `iec61850-mac` focus; Alli to confirm capacity and sequencing. **[OQ-3]**

---

## 10. Assumptions and dependencies

- The language *reference* for Kujang's own editor is **IEC 61131-3:2013** (3rd edition), which is the edition most current tooling still discusses in public sources. A later edition, if adopted, is a new ADR. This is independent of MATIEC's documented 2nd-edition-draft basis.
- Interchange: PLCopen TC6 XML and IEC 61131-10:2019 are related but not automatically identical; the exact profile is OQ-16.
- MATIEC and OpenPLC are **not** dependencies of v0.1. If adopted later they are pinned by commit and documented in `Vendor/`.
- No application code, parser, or compiler exists in this repository today.

---

## 11. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Scope creep toward a full CODESYS/TIA | Delay, unfinished v1.0 | Non-goals NG1, NG7; v0.1 is editor-only |
| Interchange "compatibility" oversold | Angry users, bad portfolio signal | Best-effort + accept/skip report; never claim a certified round-trip |
| MATIEC language basis (2nd-ed draft) surprises users | Compile fails on 2013 syntax | Flag unsupported constructs; document the basis next to the Compile button |
| GPL obligations if MATIEC is bundled | Legal / reputation | SRS §7; Corresponding Source includes the pinned MATIEC; no proprietary plugins |
| App Store vs GPLv3 (and a bundled compiler) | Store edition blocked | OQ-10, OQ-18/19; store edition can stay editor-only |
| Graphical a11y is hard | LD/FBD unusable with VoiceOver | Textual equivalent always available; a11y is an exit criterion, not an afterthought |
| Unsigned MVP DMG blocked by Gatekeeper | Users give up | README bypass + checksums; notarize once a Kujang account exists |

---

## 12. Open questions for Alli

| ID | Question |
|---|---|
| OQ-1 | **Resolved 2026-11-30 (portfolio).** Long-term target is the Mac App Store; the MVP ships as a DMG on GitHub Releases. Homebrew cask is optional/later. |
| OQ-2 | **Resolved 2026-11-30 (portfolio).** No developer account yet. MVP DMGs are ad-hoc signed with Gatekeeper bypass instructions. |
| OQ-3 | Available weekly capacity and target date for v0.1, and whether `plc-editor-mac` waits until `iec61850-mac` v0.1 (recommended) or is developed in parallel. The Gantt dates are placeholders. |
| OQ-6 | Which third-party PLCopen / 61131-10 files may be used as published fixtures? |
| OQ-7 | **Proposed.** Bundle identifier `org.kujang.plc`, display name "Kujang PLC Editor". Please confirm. |
| OQ-9 | **Resolved 2026-11-30 (portfolio).** Minimum macOS 14 Sonoma confirmed. |
| OQ-10 | Can a sandboxed App Store edition spawn a bundled MATIEC (if chosen) and write C into a working directory? Default if unclear: store edition is editor-only. |
| OQ-15 | Adopt option B (pin and invoke MATIEC `iec2c`) for v0.2? Recommended: yes, as an *optional* toolchain, with the 2nd-edition-draft limitation documented. |
| OQ-16 | Interchange profile for v0.1: PLCopen TC6 XML 2.0x, IEC 61131-10:2019, or "import both, export one"? Default proposed: import both best-effort, export PLCopen TC6 2.01 until 61131-10 export is proven. |
| OQ-17 | Adopt option C (OpenPLC Runtime-compatible export) for v1.0? Default: decide after OQ-15, and confirm the runtime's current licence before bundling anything. |
| OQ-18 | App Store edition licensing for Kujang's (and possibly MATIEC's) GPLv3. |
| OQ-19 | Should Kujang add a GPLv3 §7 additional permission (App Store exception) to its own code now, and ask contributors to accept it? |
