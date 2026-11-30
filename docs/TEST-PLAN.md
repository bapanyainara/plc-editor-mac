# Kujang PLC Editor — Test Plan

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — planned product; tests will be implemented with the code |
| **Standard reference** | Structure inspired by IEEE 829 / ISO/IEC/IEEE 29119-3 |
| **Related** | SRS.md (FR / NFR IDs), SAD.md §12 (CI) |

---

## 0. Executive summary

**English.** Testing is built around fixtures the project owns: ST samples, interchange files, and later graphical bodies. L1 unit-tests `IEC61131Kit` (model, ST diagnostics, import report, lowering). L2 is file-level integration (open/save atomicity, import/export of the modelled subset). L3 (compiler) exists **only if OQ-15** is accepted, and then runs a pinned `iec2c` on golden ST. L4 is interchange against third-party files that we have permission to publish (OQ-6). L5 is UI/a11y; L6 is non-functional. No test results are claimed — application code does not exist yet.

**Bahasa Indonesia.** Pengujian dibangun di atas fixture milik proyek. Uji kompiler **hanya ada jika OQ-15 diterima**. Tidak ada hasil uji yang diklaim — kode aplikasi belum ada.

---

## 1. Scope
In scope: `IEC61131Kit`, the app, build scripts, packaging, and, if adopted, the pinned MATIEC invocation. Out of scope: certifying MATIEC or a vendor IDE, online debug, flashing hardware.

## 2. Test levels and tools

| Level | Tooling | Where | Trigger |
|---|---|---|---|
| L1 Unit | Swift Testing | CI | every push/PR |
| L2 Integration | Swift Testing + fixture folders | CI macOS 15 | every push/PR |
| L3 Compiler | pinned `iec2c` on golden ST | CI, only if OQ-15 | every push/PR once present |
| L4 Interop | Third-party XML we may publish | lab / CI fixtures **[OQ-6]** | pre-release |
| L5 UI & a11y | XCUITest, VoiceOver | CI smoke + manual | PR / pre-release |
| L6 Non-functional | Instruments, large-file open | lab Mac | pre-release |

## 3. Test environment

### 3.1 Fixtures
Owned samples under `Tests/Fixtures/` (ST, XML, later LD/FBD). A written expected `ImportReport` sits next to each interchange fixture. No vendor project is included without permission (OQ-6).

### 3.2 Machines
CI: GitHub-hosted `macos-15`. Lab: Apple Silicon and Intel Macs.

### 3.3 Tools
MATIEC is *not* installed in CI until OQ-15. If adopted, the pin is restored from `Vendor/matiec.lock` in the job.

## 4. Entry / exit criteria

| Release | Entry | Exit |
|---|---|---|
| v0.1 | Package tests run in CI | 100 % v0.1 TCs; no P1/P2; coverage ≥ 70 % of `IEC61131Kit`; interchange fixtures produce reports |
| v0.2 | v0.1 exit met | LD/FBD TCs; lowering TCs; if OQ-15, golden `iec2c` job green; coverage ≥ 75 % |
| v1.0 | v0.2 exit met | SFC/IL TCs; soak-equivalent a11y audit; coverage ≥ 80 %; if OQ-17, export fixture documented |

Severity: P1 crash / silent data loss / silent skipped import; P2 broken, no workaround; P3 workaround; P4 cosmetic.

## 5. Test cases

### 5.1 Project and ST

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-PRJ-01 | New / save / reopen | Create program POU, save, reopen | Model identical | FR-001 | L2 | 0.1 |
| TC-PRJ-02 | Atomic save | Interrupt a save (simulated) | Last good file intact | FR-003, NFR-REL-02 | L2 | 0.1 |
| TC-PRJ-03 | Corrupt file | Open a truncated project | Diagnostic, no crash | FR-003, NFR-REL-01 | L1 | 0.1 |
| TC-PRJ-04 | Session restore | Open two POUs, relaunch | Same files offered/restored | FR-002 | L5 | 0.1 |
| TC-ST-01 | Highlighting | Known keywords/comments | Highlighted; identifiers not keywords | FR-010 | L1/L5 | 0.1 |
| TC-ST-02 | Find / comment | Find and comment a line | Stable, undo works | FR-011 | L5 | 0.1 |
| TC-ST-03 | Unmatched token | Delete a `THEN` | Problem list + location | FR-013 | L1 | 0.1 |
| TC-ST-04 | Unknown identifier | Use an undeclared name | Diagnostic in project scope | FR-013 | L1 | 0.1 |
| TC-ST-05 | Go to declaration | On a VAR | Cursor moves to the list | FR-012 | L2 | 0.1 |
| TC-VAR-01 | Duplicate name | Two VARs, same name, same scope | Error | FR-020 | L1 | 0.1 |
| TC-VAR-02 | Types | Array / STRUCT / ENUM declarations | Stored and reopened | FR-021 | L1 | 0.1 |

### 5.2 Interchange

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-XML-01 | Import fixture | Import a owned XML | Report matches the oracle (accepted/skipped/failed) | FR-030 | L1 | 0.1 |
| TC-XML-02 | Export / reimport | Export, import into a clean app | Modelled subset reconstitutes | FR-031 | L2 | 0.1 |
| TC-XML-03 | No silent skip | Fixture with a graphical body in v0.1 | Appears under Skipped, not dropped from the report | FR-030, FR-032 | L1 | 0.1 |
| TC-XML-04 | Graphical round-trip | v0.2 LD/FBD fixture | Body editable after import | FR-033 | L2 | 0.2 |

### 5.3 Graphical, lowering, optional tools

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-LD-01 | Edit a contact/coil | Draw a trivial network, save, reopen | Network restored | FR-040 | L2 | 0.2 |
| TC-FBD-01 | Edit a box and wire | Same for FBD | Restored | FR-041 | L2 | 0.2 |
| TC-LOW-01 | Lower to ST | Lower a fixture network | Deterministic ST; visible in UI | FR-042 | L1 | 0.2 |
| TC-CC-01 | Golden iec2c | **if OQ-15** compile a golden ST | Expected C or expected messages | FR-050 | L3 | 0.2 |
| TC-CC-02 | Draft notice | **if OQ-15** open Compile | 2nd-edition-draft notice visible | FR-051 | L5 | 0.2 |
| TC-CC-03 | No button if declined | **if not OQ-15** | No working Compile action | FR-053 | L5 | 0.2 |
| TC-SFC-01 | SFC round-trip | v1.0 fixture | Restored; textual equivalent exists | FR-060 | L2 | 1.0 |
| TC-IL-01 | Legacy banner | Open an IL POU | Banner visible | FR-061 | L5 | 1.0 |
| TC-OPLC-01 | Export layout | **if OQ-17** | Matches the pinned runtime doc, or a clear failure | FR-062 | L2 | 1.0 |
| TC-XREF-01 | Cross-reference | Find uses of a VAR | All project uses listed | FR-063 | L2 | 1.0 |

### 5.4 Application and NFR

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-APP-01 | Appearance / VO | Light/dark; welcome → ST edit with VO | Completable | FR-110, FR-111 | L5 | 0.1 |
| TC-APP-03 | String Catalog | `id` in v1.0 | Keywords untranslated | FR-112 | L1 | 0.1 / 1.0 |
| TC-APP-04 | Welcome honesty | Cold launch | Pre-alpha; no fake compiler | FR-121, FR-122 | L5 | 0.1 |
| TC-APP-05 | Ad-hoc DMG | release.yml | Universal, ad-hoc, SHA-256 | FR-123, NFR-SEC-06 | L2 | 0.1 |
| TC-APP-06 | App Store flag | `KUJANG_APPSTORE` | Tool runner compiled out | NFR-SEC-07 | L2 | 1.0 |
| TC-NFR-01 | Typing hitch | 2 000-line POU | Hitch < 100 ms | NFR-PERF-01 | L6 | 0.1 |
| TC-NFR-02 | Large project open | 200 POUs | ≤ 3 s to editable on M-series | NFR-PERF-02 | L6 | 0.1 |
| TC-NFR-03 | Hostile XML | Truncated interchange | No crash | NFR-REL-01 | L1 | 0.1 |

## 6. Interoperability matrix (L4)
A living empty table for third-party files we are allowed to name (source, profile, result, date). **[OQ-6]** No results are invented.

## 7. Automation and CI mapping
L1, L2, L5 smoke: `ci.yml` on `macos-15`. L3 only after OQ-15. L4, L6, full L5: pre-release / manual.

## 8. Risks for testing
Third-party files may be copyrighted — only fixtures we may publish. MATIEC may reject 2013 syntax — golden files must match the pinned tool. Graphical a11y may need extra lab time; it is an exit criterion, not optional polish.
