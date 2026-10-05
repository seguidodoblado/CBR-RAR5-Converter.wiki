# CBR RAR5 Converter

Desktop application (GTK 4 + PyGObject, interface in Spanish and English) that safely converts `.cbr` files in RAR4
format to RAR5, without modifying the originals.

---

## 🚀 Overview

**CBR RAR5 Converter** searches for `.cbr` files, detects by header whether each one is RAR4 or RAR5, and
converts the RAR4 ones by extracting them and repacking with `rar -ma5`. The result is saved in a `Corregido`
("Corrected") subfolder next to the original, which is never touched or overwritten. It's a personal tool, with
no server and no account: everything happens on your own machine.

---

## 🌟 Key features

- **Header-based detection**: tells RAR4 and RAR5 apart by reading the file's signature, not its extension.
- **Search files or folders**, with an option to recurse into subfolders.
- **Safe conversion**: works on a temporary file, validates that the result has a valid RAR5 header, and
  replaces atomically with `os.replace`; it never overwrites an existing destination.
- **Originals are never modified**: the converted file is saved under `Corregido/`, preserving the relative
  path.
- **Per-file and per-batch progress** when converting several comics at once.

---

## 📘 Documentation

1. [Product Description](en-01-1-product-description)
2. [User Interface](en-01-2-user-interface)
3. [Technical Specifications](en-01-3-technical-specifications)
4. [Installation & Setup](en-01-4-installation-and-setup)
5. [Usage Guide](en-01-5-usage-guide)
6. [File Structure](en-01-6-file-structure)
7. [Troubleshooting](en-01-7-troubleshooting)
8. [Glossary](en-01-8-glossary)
9. [Version History](en-01-9-version-history)

---

## 🛠️ Getting started

1. **Installation**: see [Installation & Setup](en-01-4-installation-and-setup).
2. **Basic usage**: see the [Usage Guide](en-01-5-usage-guide).
3. **Technical detail**: see [Technical Specifications](en-01-3-technical-specifications) for how format
   detection and safe conversion work.

---

## 🤝 Contributing

This is a personal project, but the code is public. Bug reports and proposals can be opened as
[issues on GitHub](https://github.com/seguidodoblado/CBR-RAR5-Converter/issues).

---

## 📄 License

This project is distributed under the GNU General Public License, version 3 or later (`COPYING` in the repository).

---

## ❓ Need help?

1. Check [Troubleshooting](en-01-7-troubleshooting).
2. Check the [Glossary](en-01-8-glossary) for technical terms.
3. Open an issue in the repository if you can't find an answer.

---

## 📅 Version history

See [Version History](en-01-9-version-history) or the full `CHANGELOG.md` in the repository.

---

**Last updated**: 2026-09-30
