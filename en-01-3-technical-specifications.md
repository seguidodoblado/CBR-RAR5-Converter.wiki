# Technical Specifications

## Format detection

Detection reads the first 64 bytes of the file and compares them against the RAR header signature:

| Format | Signature (hex) |
|---|---|
| RAR4 | `52 61 72 21 1A 07 00` (`Rar!\x1a\x07\x00`) |
| RAR5 | `52 61 72 21 1A 07 01 00` (`Rar!\x1a\x07\x01\x00`) |
| Unknown | Any other header, or the file can't be read |

The file extension is never used to decide the format: a `.cbr` can contain RAR4, RAR5, or not even be a valid
RAR, and detection reflects that as-is.

## File discovery

It walks the given paths (loose files or folders) looking for `.cbr`/`.CBR`, excludes any path that contains a
`Corregido` path component, and, for folders, can be limited to the top level or recurse into subfolders
depending on the **Buscar subcarpetas** option. The result is sorted alphabetically (case-insensitive) with no
duplicates.

## Planning

For each file, a destination is computed: the same relative path, but under a `Corregido` subfolder created next
to the original. Only files detected as RAR4 end up in "Preparado" (Ready) state; the rest go straight to
"Omitido" (Skipped) with the reason ("Not RAR4", or similar).

## Conversion

Conversion uses the external `rar` program (not bundled, see
[Installation & Setup](en-01-4-installation-and-setup)) in two steps, inside a temporary directory:

1. `rar x -idq -o- <source> <temp>` — extracts the original `.cbr` contents.
2. `rar a -ma5 -r <temp_destination> .` — repacks that content with the `-ma5` switch (RAR5 format).

The progress `rar` reports on its output (lines with a percentage) is translated into the UI's progress bars.

## Safe writing

`ConversionService` never writes directly to the final destination:

1. Checks that the file is RAR4 and that the destination doesn't already exist (if it does, it fails without
   touching anything).
2. Converts to a temporary file inside the same folder as the final destination.
3. Verifies that temporary file has a valid RAR5 header (runs it back through the detector).
4. Replaces atomically with `os.replace` and `fsync`s the destination directory, so the write is confirmed on
   disk.
5. If any step fails, the item moves to "Error" state with the reason, and neither the original nor any prior
   destination is affected.

## Interface language

The interface is available in Spanish and English through `gettext`: Spanish is the source language and English
is read from the `po/en.po` catalog (compiled to `.mo` when building the package and in CI, and not versioned).
The language is chosen in **Preferences** (System, Español or English); with "System" it comes from the desktop
or the `$LANGUAGE` variable, and any other language falls back to Spanish. The choice is saved in
`~/.config/cbr-rar5-converter/settings.json` and applied by restarting the application.

The states and formats in `models.py` (`Preparado`, `Omitido`, `RAR4`…) are stable keys the code relies on; what
the user sees is their `.label` property, which is translated. Paths, file names and the output of the `rar`
program are not translated.

## Theme

The theme is chosen in **Preferences** (System, Light or Dark) and saved as `dark_mode` in `settings.json`
(`true`, `false` or absent to follow the system). It is applied at startup, before the window is created: in
Cinnamon/Mint changing the theme once the window is shown does not repaint it, which is why changing it restarts
the application. The sibling theme is derived from the system's (`ui/theming.py`: the `Mint-Y[-Dark]-<Accent>`
convention and, for the rest, `<theme>[-<accent>]-dark`).

## File format

Only files with the `.cbr` extension are processed (comic book RAR, case-insensitive). `.cbz`, `.cb7`, and any
other comic format are left untouched.

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
