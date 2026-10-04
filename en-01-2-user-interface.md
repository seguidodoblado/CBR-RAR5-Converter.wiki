# User Interface

## Main window

A single window (1100×600 by default, resizable) with:

- **Add files** (*Añadir archivos* with the interface in Spanish): opens a picker to choose one or more loose `.cbr` files.
- **Add folder** (*Añadir carpeta*): opens a picker to choose a whole folder.
- **Search subfolders** (*Buscar subcarpetas*, checkbox): when checked, searching a folder also recurses into
  its subfolders; otherwise only the top level is scanned.
- **Prepare / start** (*Preparar / iniciar*): starts converting every item in the list that is in "Ready"
  state.
- An info line summarizing the list (total, ready, skipped, failed).
- Two progress bars: **Current file** (*Archivo actual*, the percentage `rar` reports while extracting/repacking
  that file) and **Batch progress** (*Progreso del lote*, position within the set being converted).
- A list with one row per added file: `File: <path> | Format: <RAR4/RAR5/Unknown> | Status: <...> | Destination:
  <path under Corregido>` (`Archivo | Formato | Estado | Destino` in Spanish). The row updates itself as
  conversion progresses.

## Header menu

A menu button on the right of the title bar ("Main menu") with two entries, each with its system icon:

- **Preferences**: the interface language (System, Español or English) and the theme (System, Light or Dark). They
  are saved and applied by restarting the application; while a conversion is running the "Apply and restart"
  button is disabled.
- **About CBR RAR5 Converter**: the standard GNOME window with the logo, version, author (with the e-mail as a
  link), the repository link, the GPL-3.0-or-later license and, with the interface in English, the translator
  credits.

## Theme and icons

"Light" and "Dark" switch to the sibling GTK theme of the one the system has, keeping the accent (`Mint-Y-Aqua` ↔
`Mint-Y-Dark-Aqua`); "System" leaves the desktop's own. The buttons (Add files, Add folder, Prepare / start) and
the header menu use icons from the user's icon theme: symbolic ones (monochrome, which GTK recolors) with the dark
theme and colored ones with the light theme, with a fallback if the theme lacks the icon.

## File states in the list

- **Detected / Ready** (*Detectado / Preparado*): it's RAR4, queued, ready to convert.
- **Skipped** (*Omitido*): not RAR4 (already RAR5, or unrecognized header), or it was already under a `Corregido`
  folder.
- **Converting** (*Convirtiendo*): in progress right now.
- **Completed** (*Completado*): the RAR5 file now exists under `Corregido/` and passed header validation.
- **Error**: something failed (see [Troubleshooting](en-01-7-troubleshooting)); the row keeps the failure
  message.

## File selection

When adding files or a folder, the app looks for `.cbr` (or `.CBR`, case-insensitive), excludes any path that
passes through a folder named `Corregido` (so it never reprocesses its own output), and drops duplicates already
in the list. Each new file is analyzed on the spot (format detection + destination planning) before being added
to the list.

See also: [Usage Guide](en-01-5-usage-guide).
