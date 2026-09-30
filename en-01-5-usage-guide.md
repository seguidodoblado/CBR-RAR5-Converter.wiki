# Usage Guide

## Converting a batch of comics

1. **Añadir archivos** (Add files) or **Añadir carpeta** (Add folder). If you're adding a folder and want it to
   search inside subfolders too, check **Buscar subcarpetas** first.
2. The app detects the format of every `.cbr` it finds and adds it to the list with its state: "Preparado"
   (Ready, it's RAR4) or "Omitido" (Skipped: already RAR5, unrecognized format, or inside a `Corregido` folder).
3. Repeat step 1 as many times as you like to keep adding files or folders to the same list; items already
   present aren't duplicated.
4. Click **Preparar / iniciar** (Prepare / start). Every item in "Preparado" state is converted one at a time.
   The two progress bars show the current file's progress and the whole batch's progress.
5. When it finishes, each row ends up "Completado" (Completed, with the final path under `Corregido/`) or
   "Error" (with the reason).

## Where the result goes

The converted file is saved into a `Corregido` folder created next to the original, with the same name and the
same relative path (if you converted a folder with subfolders, that structure is preserved inside `Corregido`).
The original file is **never modified or deleted**.

## Running again over the same folder

If you add the same folder again later, files already inside `Corregido` are not detected again (they're
excluded from the search), and if a file's destination already exists, that file's conversion fails instead of
overwriting it.

See also: [User Interface](en-01-2-user-interface), [Troubleshooting](en-01-7-troubleshooting).
