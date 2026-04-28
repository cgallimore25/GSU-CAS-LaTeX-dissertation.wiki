All notable changes to this project are documented here.
This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

---

## `v4.0.0` — 2026-04-27

[![Latest](https://img.shields.io/badge/latest-v4.0.0-teal)](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/releases/tag/v4.0.0)
![Breaking](https://img.shields.io/badge/breaking-change-red)

Freezes dependencies to prevent breaking changes introduced by `longtable v4.24`, which conflicts with the `glossaries` package.
All susceptible packages are now vendored with the repository.

### Added

- Vendored copies of all packages susceptible to upstream syntax changes
- Customization commands for linked references to figure panels and subpanels
- Caption font size and appendix spacing controls within CAS-permitted ranges
- Additional snippets for SI unit insertion and link commands
- Support for standalone table compilation with an example demo file
- In-depth documentation for linking, glossaries, SI units, and figure panel references inside the template itself
- Default line ending specification and normalization settings for cross-OS compatibility

### Changed

- Page numbering updated per CAS Formatting Review (Spring 2025): roman numerals in frontmatter, arabic in main matter
- Table captions repositioned above figures per CAS requirements
- Frontmatter approval page now adapts dynamically to committee member count while maintaining correct spacing

### Fixed

- Master chapter file reference corrected, enabling standalone compilation of both full chapters and individual sections

---

## `v3.0.0` — 2025-03-10

[![](https://img.shields.io/badge/v3.0.0-teal)](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/releases/tag/v3.0.0)
![Breaking](https://img.shields.io/badge/breaking-change-red)

Contains all changes from `v2.0.0` and migrates abbreviation management to the `glossaries` package.

### Changed

- Abbreviation management migrated from a custom approach to the `glossaries` package
- Sample table example updated to use modern packages for table property control

### Removed

- `deluxetable` package removed to prevent collisions with the `supertabular` environment used for List of Abbreviations formatting

---

## `v2.0.0` — 2025-03-06

[![](https://img.shields.io/badge/v2.0.0-teal)](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/releases/tag/v2.0.0)

### Added

- git-guides as a subtree (replaces submodule; automatically downloads markdown content)
- Project-specific `.code-snippets` file
- Additional `settings.json` IntelliSense tab completion routines
- Appendix figure, table, and equation prefixing with the appendix number
- Flexible committee member count support via `.cls` file change

### Changed

- Custom `biblatex` and `siunitx` formatting tucked into `usercommands.tex`
- Preamble refactored into more organized content groupings
- Forward SyncTeX fix applied to the subfiles structure

### Fixed

- References and Appendices ordering and inclusion in the Table of Contents corrected; added to `backmatter.tex`

---

## `v1.0.1` — 2025-02-05

[![](https://img.shields.io/badge/v1.0.1-teal)](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/releases/tag/v1.0.1)

### Added

- Open-source license file
- Updated installation documentation

---

## `v1.0.0` — 2025-02-02

[![](https://img.shields.io/badge/v1.0.0-teal)](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/releases/tag/v1.0.0)

Initial release.
Full configuration for writing a CAS LaTeX dissertation in VS Code.

### Added

- `subfiles` package integration for individual section compilation
- Example usages for complex acronym and SI unit handling
- git-guides submodule for version control onboarding
- LaTeX distribution guidance, including an ultra-lean targeted dependency install option