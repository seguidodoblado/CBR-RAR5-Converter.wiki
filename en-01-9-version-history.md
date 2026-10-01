# Version History

This is a summary of the main milestones. The full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/CBR-RAR5-Converter/blob/main/CHANGELOG.md) in the repository.

## Current version: 0.1.4 (2026-10-01)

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

See also: [Troubleshooting](en-01-7-troubleshooting).
