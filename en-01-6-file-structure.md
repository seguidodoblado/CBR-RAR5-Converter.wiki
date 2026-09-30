# File Structure

## User data

CBR RAR5 Converter doesn't store configuration, indexes, or logs anywhere on the system: it creates nothing
under `~/.config`, `~/.local/share`, or `~/.cache`. The only trace it leaves is the converted files themselves,
inside a `Corregido` folder next to each original.

## The `Corregido` folder

It's created automatically next to the first file converted in each source folder, mirroring the relative path
when the search is recursive. It's the only folder the app ever writes to, and it only holds `.cbr` files already
converted to RAR5.

## Source code (repository)

```
cbr_rar5_converter/
├── __main__.py      # Entry point, launches the GUI
├── gui.py            # GTK4 interface: window, list, progress
├── detector.py        # Header-based format detection (RAR4/RAR5)
├── discovery.py        # .cbr file discovery, "Corregido" exclusion
├── planning.py          # Computes each file's destination and initial state
├── conversion.py         # RarConverter (calls `rar`) and ConversionService (safe writing)
├── models.py              # RarFormat, ConversionStatus, ConversionItem
└── queue.py                # ConversionQueue: runs the service over a list of items
```

`queue.py` and the states in `models.py` are extension points for future features (for example, drag & drop,
Nemo integration, or a conversion log), though today the GUI calls `ConversionService` directly without going
through the queue.

See also: [Technical Specifications](en-01-3-technical-specifications).
