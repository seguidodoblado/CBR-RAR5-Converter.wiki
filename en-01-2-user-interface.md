# User Interface

## Main window

A single window (1100×600 by default, resizable) with:

- **Añadir archivos** ("Add files"): opens a picker to choose one or more loose `.cbr` files.
- **Añadir carpeta** ("Add folder"): opens a picker to choose a whole folder.
- **Buscar subcarpetas** ("Search subfolders", checkbox): when checked, searching a folder also recurses into
  its subfolders; otherwise only the top level is scanned.
- **Preparar / iniciar** ("Prepare / start"): starts converting every item in the list that is in "Preparado"
  (Ready) state.
- An info line summarizing the list (total, ready, skipped, failed).
- Two progress bars: **Archivo actual** ("Current file", the percentage `rar` reports while extracting/repacking
  that file) and **Progreso del lote** ("Batch progress", position within the set being converted).
- A list with one row per added file: `Archivo: <path> | Formato: <RAR4/RAR5/Unknown> | Estado: <...> | Destino:
  <path under Corregido>`. The row updates itself as conversion progresses.

## File states in the list

- **Detectado / Preparado** (Detected / Ready): it's RAR4, queued, ready to convert.
- **Omitido** (Skipped): not RAR4 (already RAR5, or unrecognized header), or it was already under a `Corregido`
  folder.
- **Convirtiendo** (Converting): in progress right now.
- **Completado** (Completed): the RAR5 file now exists under `Corregido/` and passed header validation.
- **Error**: something failed (see [Troubleshooting](en-01-7-troubleshooting)); the row keeps the failure
  message.

## File selection

When adding files or a folder, the app looks for `.cbr` (or `.CBR`, case-insensitive), excludes any path that
passes through a folder named `Corregido` (so it never reprocesses its own output), and drops duplicates already
in the list. Each new file is analyzed on the spot (format detection + destination planning) before being added
to the list.

See also: [Usage Guide](en-01-5-usage-guide).
