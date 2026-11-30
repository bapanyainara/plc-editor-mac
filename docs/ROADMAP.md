# Kujang PLC Editor — Roadmap

**English.** Three milestones take Kujang PLC Editor from a solid ST-first project editor with best-effort interchange (v0.1 "Landasan") through graphical LD and FBD editors and, if Alli agrees, an optional MATIEC compile step (v0.2 "Pahat") to a workbench with SFC, a clearly labelled IL editor, Bahasa Indonesia, and, if Alli agrees, an OpenPLC Runtime-compatible export (v1.0 "Bengkel"). Releases ship as ad-hoc-signed DMGs on GitHub Releases until the project has its own Apple developer account; notarization follows then, and the Mac App Store is the long-term target. A compiler and a runtime are options, not facts about this repository. This product is planned; application code does not exist yet.

**Bahasa Indonesia.** Tiga milestone membawa Kujang PLC Editor dari editor proyek berbasis ST dengan pertukaran best-effort (v0.1 "Landasan"), lalu editor LD/FBD dan — jika Alli setuju — langkah kompilasi MATIEC opsional (v0.2 "Pahat"), hingga workbench dengan SFC, editor IL yang dilabeli warisan, Bahasa Indonesia, dan — jika Alli setuju — ekspor kompatibel OpenPLC Runtime (v1.0 "Bengkel"). Kompiler dan runtime adalah opsi, bukan fakta tentang repositori ini. Produk ini masih direncanakan; kode aplikasi belum ada.

> Milestone names are workshop words: *landasan* (the workbench / anvil), *pahat* (the chisel), *bengkel* (the workshop). Dates are not fixed until Alli confirms capacity and sequencing after the current `iec61850-mac` focus (PRD OQ-3).

## v0.1 — "Landasan" · editor core (MVP)

- [ ] `IEC61131Kit`: project model, ST lexer/diagnostics, variable/type tables
- [ ] Native project open/save (folder format proposed, OQ-20)
- [ ] ST editor with highlighting, find, problem list, go-to declaration
- [ ] Best-effort interchange import/export with an accept/skip/fail report (profile OQ-16)
- [ ] Nara Pastel light/dark, VoiceOver & keyboard for primary flows
- [ ] GitHub Actions on macOS 15: `swift test` + app build
- [ ] Ad-hoc-signed DMG + SHA-256; README Gatekeeper steps
- [ ] **No compiler and no runtime in this milestone**

## v0.2 — "Pahat" · graphical languages + optional compile

- [ ] Ladder Diagram editor + inspectable ST lowering
- [ ] Function Block Diagram editor + lowering
- [ ] Richer interchange of graphical bodies
- [ ] Glossary and bundled sample projects
- [ ] **Optional:** pin and invoke MATIEC `iec2c` (only if OQ-15 is accepted), with the 2nd-edition-draft limitation documented next to Compile

## v1.0 — "Bengkel" · workbench

- [ ] Sequential Function Chart editor
- [ ] Instruction List editor with a legacy-language notice
- [ ] Project-wide cross-reference
- [ ] Bahasa Indonesia complete; accessibility audit (including canvases)
- [ ] **Optional:** OpenPLC Runtime-compatible export (only if OQ-17 is accepted)
- [ ] Docs section on kujang.org; demo video

## When a Kujang-owned Apple developer account exists

- Developer ID signing + Hardened Runtime + notarization in `release.yml`
- Optional Homebrew cask

## Later (not committed)

- **Mac App Store edition**: sandboxed editor; compiler only if OQ-10 allows. Needs the developer account and a licensing solution for GPLv3 (OQ-18/19)
- Print / PDF of a POU
- Online debug / forcing (needs a runtime)
- Shared `NaraPastel` / `KujangKit` packages

## Explicit non-goals

Replacing TIA / CODESYS / Studio 5000 in v1.0, IEC 61499, protocol stacks (sibling apps), a silent MATIEC fork, claiming a certified interchange, Windows/Linux UI, flashing hardware in this release line.
