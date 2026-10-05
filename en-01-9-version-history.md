# Version History

This is a summary of the main milestones. The full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/CBR-RAR5-Converter/blob/main/CHANGELOG.md) in the repository.

## Current version: 0.2.2 (2026-10-05)

Real application ID (`io.github.seguidodoblado.CbrRar5Converter`, instead of the example one) and every README badge
linked to its destination. No saved data changes.

## 0.2.1 (2026-10-05)

Theme selector (System, Light or Dark) in Preferences, and system icons on the buttons and the header menu
(symbolic with the dark theme, colored with the light one). `CODE_OF_CONDUCT.md` in Spanish and English.

## 0.2.0 (2026-10-05)

Interface in Spanish and English, with a header menu (Preferences, with a language selector, and a standard
About window). Debian-compliant packaging (installs in `/usr/share/cbr-rar5-converter`, with `copyright`, manual
pages and `md5sums`, and passes lintian with no errors), continuous integration (ruff, pytest and lintian) and a
deployment that only leaves the release as a draft if CI passes. The code moves to `src/` with the interface in
`ui/`, there are 28 tests, a privacy policy and community documents in Spanish and English, and the license is
GPL-3.0 or later.

## Main milestones

- **0.1.0** — First release: RAR4/RAR5 detection by header, recursive `.cbr` discovery excluding `Corregido`
  folders, conversion with `rar` (extract + `-ma5` repack), output validation, atomic replace without
  overwriting, GTK 4 interface with per-file and per-batch progress, and DEB packaging.
- **0.1.1** — Requirements documentation (including the `rar` command) and `Recommends: rar` in the DEB package.
- **0.1.2** — The documented development workflow drops the virtual environment and `pip install`; it now relies
  only on system packages (`python3-gi`, `python3-pytest`), matching the author's other projects.
- **0.1.3** — Documentation restructured with the bilingual template (9-page wiki per language and a short
  README) and `__version__` synced with `pyproject.toml`.
- **0.1.4** — English README, community files (code of conduct, contributing, security, support and Pull Request
  template), logo and screenshot in the README.
- **0.2.0** — Interface in Spanish and English with a language selector, header menu with an About window,
  Debian-compliant packaging, CI and CD, `src/` with `ui/`, more tests, a privacy policy and GPL-3.0-or-later.
- **0.2.1** — Theme selector (System, Light or Dark) and system icons on the buttons and the menu.
- **0.2.2** — Real application ID (`io.github.seguidodoblado.CbrRar5Converter`).

See also: [Troubleshooting](en-01-7-troubleshooting).
