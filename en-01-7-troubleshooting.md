# Troubleshooting

## "The 'rar' command was not found." (*No se encontró el comando 'rar'* in Spanish)

The `rar` program (proprietary software from RARLAB) is missing; it's needed to extract and repack the file. The
DEB package declares it as `Recommends`, so APT installs it if it's available in your repositories, but doesn't
fail if it's missing. Install it manually following RARLAB's instructions for your distribution and try again.

## "The destination already exists." (*El destino ya existe*)

The app never overwrites a file that's already in `Corregido/`. If you need to regenerate it, manually delete or
move the existing file in `Corregido/` before converting again.

## "The result does not have a valid RAR5 header." (*El resultado no tiene cabecera RAR5 válida*)

The temporary file `rar` generated didn't pass header validation. This usually points to an issue with the
source file itself (corrupted, or a format `rar` can't repack). Check that the original `.cbr` can be opened and
extracted manually with `rar` or `unrar`.

## No files show up when adding a folder

- If the `.cbr` files are in subfolders, check **Search subfolders** (*Buscar subcarpetas*) before adding the folder.
- Files already inside a `Corregido` folder (at any level) are always excluded from the search, by design:
  they're the output of previous conversions.

## "GTK 4/PyGObject is not installed." (*GTK 4/PyGObject no está instalado*)

System libraries are missing. Install them with:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## The icon doesn't show up after updating a previous install

Reinstall the package to force the icon cache refresh:

```bash
sudo apt install --reinstall ../cbr-rar5-converter_<version>_all.deb
```

## Other known limitations

- Only `.cbr` files are processed; other comic formats (`.cbz`, `.cb7`) are neither detected nor converted.
- Conversion doesn't edit metadata or rename files: it only changes the internal archive format.
- The progress shown depends on `rar` reporting a percentage on its output; if it doesn't, the current-file bar
  may not move even though the conversion is still running.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
