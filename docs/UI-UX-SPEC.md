# Kujang PLC Editor — UI / UX Specification

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — planned product, no screens implemented yet |
| **Design system** | Nara Pastel v1.0.0 · Kujang Brand Guide v1.0 |
| **Platforms** | macOS 14+, light and dark mode |
| **Related** | SRS.md (FR IDs in brackets) |

---

## 0. Executive summary

**English.** The app follows a calm macOS IDE layout: a **sidebar** (project tree), a **content** area (ST editor first; later LD/FBD/SFC canvases) and an **inspector** (variables, properties, glossary) plus a bottom **problem list**. Neutral lilac surfaces keep the code calm; colour is reserved for meaning — diagnostics (error, warning, note) and language chips (ST sky, LD teal, FBD butter, SFC peach, IL muted). Lavender is the only primary accent. v0.1 screens: welcome, workspace, ST editor, variable/type tables, interchange report. Compile and runtime actions appear only when those options are actually present. Colour is never the only signal.

**Bahasa Indonesia.** Aplikasi mengikuti tata letak IDE macOS yang tenang: **sidebar** (pohon proyek), area **konten** (editor ST; kemudian kanvas LD/FBD/SFC), **inspector**, dan **daftar masalah**. Warna hanya untuk makna. Layar v0.1: welcome, ruang kerja, editor ST, tabel variabel/tipe, laporan pertukaran. Aksi Compile dan runtime hanya muncul bila opsi itu benar-benar ada. Warna tidak pernah menjadi satu-satunya penanda.

---

## 1. Design principles

1. **Calm by default, loud only for meaning.**
2. **The project is the map.** The tree always shows where the current POU lives.
3. **Honest tools.** No Compile button until a compiler is pinned. Interchange always shows what was skipped.
4. **Teach while working.** Glossary entries for POU kinds and typologies.
5. **Mac-native.** Standard toolbar, sidebar, inspector, tabs, ⌘-shortcuts, SF Symbols.

---

## 2. Foundations

### 2.1 Color tokens used
The same Nara Pastel surface, border, text, brand, selection and shadow tokens as the other Kujang apps (`naraCanvas`, `naraBase`, `naraSunken`, `naraRaised`, `naraOverlay`, `naraRowAlt`, `naraHover`, `naraPressed`, `naraBorder*`, `naraText*`, `naraLavender*`, `naraSelected*`, `naraShadow`).

**Status mapping:** good = saved / clean; warning = diagnostics warning or skipped import items; alarm = error diagnostic or failed import; offline = unused; invalid = unsupported construct; selected = current POU or row.

**Language mapping:** ST → `protocol.mms` (sky); LD → `protocol.sv` (teal); FBD → `protocol.report` (butter); SFC → `protocol.goose` (peach); IL → a muted `status.offline` chip plus the "legacy" label. PALETTE.md ink/fill rules apply.

### 2.2 Typography
SF Pro for chrome; JetBrains Mono (or SF Mono) 13 pt (compact 12 pt) for ST and IL. Scale: Title 20/600, Section 13/600 uppercase, Body 13/400, Caption 11/500.

### 2.3 Layout and spacing
4-pt grid; paddings 8/12/16/24; sidebar 220–300 pt; inspector 260–340 pt; problems pane 140–220 pt; minimum window 1100 × 700 pt.

### 2.4 Iconography
SF Symbols; Kujang PLC Editor app icon (`icons/plc-editor-mac-appicon.png`) in About and Welcome. Language chips use a `.mid` dot plus ST / LD / FBD / SFC / IL.

### 2.5 Motion
≤ 200 ms transitions; no cursor animation beyond the system caret; Reduce Motion respected (no canvas auto-pan flourishes).

---

## 3. Information architecture

```mermaid
flowchart TB
    W[Welcome] --> WS[Workspace]
    subgraph WS[Workspace window]
      T[Project tree] --> ST[ST editor]
      T --> VAR[Variable / type tables]
      ST --> P[Problem list]
      T --> R[Interchange report]
      T -.-> LD[LD / FBD · v0.2]
      T -.-> SFC[SFC / IL · v1.0]
    end
```

---

## 4. Screens

### 4.1 Welcome (FR-121)
Icon, one-line promise, recent projects, **New project**, **Open**, **Open documentation**, honest pre-alpha status. No invented screenshots. No "Compile" if no compiler is present.

### 4.2 Workspace and project tree (FR-001, FR-002)
Standard macOS split view. Tree sections: Configuration, Resource, Programs, Function blocks, Functions, Types, Resources of documentation. Contextual menu: new POU, rename, delete (with confirm). Dirty-dot on unsaved POUs.

### 4.3 ST editor (FR-010 – FR-013)
A full-width editor (AppKit `NSTextView` interop is allowed). Gutter line numbers, current-line highlight using `surface.rowAlt`, find banner, problem squiggles that are not colour-only (underline style + problem list). Go-to declaration from a contextual menu and a shortcut.

### 4.4 Variable and type tables (FR-020, FR-021)
Spreadsheet-like table in the inspector or a tab: name, class, type, initial, comment, address. Inline validation. New row at the bottom.

### 4.5 Interchange report (FR-030 – FR-032)
A document-like report after import: counts, then a table of accepted / skipped / failed with locations and reasons. Export is a Share/Save sheet with the chosen profile (OQ-16). The empty state never says "fully compatible with CODESYS/TIA".

### 4.6 LD / FBD canvases (FR-040, FR-041) — v0.2
A canvas with a palette, zoom, snap-to-grid, and a "Show lowered ST" inspector tab. VoiceOver users are offered the textual equivalent as the primary accessible representation.

### 4.7 Compile panel (FR-050 – FR-052) — only if OQ-15
A panel with the pinned tool version, the 2nd-edition-draft notice, **Compile**, a cancellable progress, and "Reveal generated C". Absent from the UI otherwise.

### 4.8 SFC / IL — v1.0
SFC canvas with the same "textual equivalent" rule. IL editor with a persistent legacy-language banner.

---

## 5. Cross-cutting patterns
Empty states name the next action. Errors go to the problem list *and* a banner if they block a command. Dirty projects confirm on close. Sample projects (v0.2) open as copies, never as the read-only bundle file itself.

---

## 6. Keyboard map (excerpt)

| Shortcut | Action |
|---|---|
| ⌘N | New project / new POU (context) |
| ⌘O | Open |
| ⌘S | Save |
| ⌘⇧S | Save as / Export interchange |
| ⌘F | Find |
| ⌘L | Focus problem list |
| ⌘B | Compile (only if OQ-15) |
| F12 or ⌃⌘J | Go to declaration |
| ⌘K | Command palette |
| ⌘, | Settings |

---

## 7. Accessibility checklist
Diagnostics have text + symbol, not colour alone. The tree, tables and problem list are full VoiceOver rovers. Graphical editors expose a textual equivalent. Reduce Motion / Increase Contrast respected.

---

## 8. Localization (en / id)
String Catalogs; English in v0.1, Bahasa Indonesia in v1.0. Do not translate IEC 61131-3 keywords or user identifiers. Glossary (excerpt): *program organization unit* / *unit organisasi program*; *function block* / *blok fungsi*; *ladder diagram* / *diagram tangga*; *structured text* / *teks terstruktur*; *variable* / *variabel*.

---

## 9. Reference
Nara Pastel PALETTE.md v1.0.0; Kujang Brand Guide v1.0; SRS §3 and §4.4; Apple HIG (macOS, accessibility).
