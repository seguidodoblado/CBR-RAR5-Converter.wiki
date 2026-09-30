# Glossary

**CBR**
: File extension for a digital comic (Comic Book RAR): a RAR archive containing the comic's pages as images.

**RAR4**
: The classic version of the RAR archive format, with header `Rar!\x1a\x07\x00`.

**RAR5**
: The newer version of the RAR format (since WinRAR 5.0), with header `Rar!\x1a\x07\x01\x00`.

**Header**
: The initial bytes of a file that identify its format. The app uses the header, not the file extension, to
decide whether a `.cbr` is RAR4 or RAR5.

**`Corregido` folder**
: Subfolder the app creates next to the original file to hold the RAR5-converted version, without touching the
original. Any `.cbr` already inside a `Corregido` folder is excluded from the search.

**Atomic replace**
: Safe-writing technique: the result is first produced as a temporary file, and only renamed to the final
destination (`os.replace`) once it has been verified to be valid, avoiding a half-written file if something
fails midway through the conversion.

**`rar` (program)**
: RARLAB's command-line tool, used to extract (`rar x`) and repack (`rar a -ma5`) the files. It's proprietary
software and isn't installed automatically.

See also: [Technical Specifications](en-01-3-technical-specifications).
