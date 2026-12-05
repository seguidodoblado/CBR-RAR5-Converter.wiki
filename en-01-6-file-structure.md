# File Structure

## User data

CBR RAR5 Converter doesn't store indexes, history or logs. The only things it saves are the interface language and theme, and
only if you change them in Preferences: `~/.config/cbr-rar5-converter/settings.json`. It creates nothing under
`~/.local/share` or `~/.cache`. The other trace it leaves is the converted files themselves, inside a `Corregido`
folder next to each original.

## The `Corregido` folder

It's created automatically next to the first file converted in each source folder, mirroring the relative path
when the search is recursive. It's the only folder the app ever writes to, and it only holds `.cbr` files already
converted to RAR5.

## Source code (repository)

```
src/cbr_rar5_converter/
├── __init__.py      # __version__
├── __main__.py       # Entry point: sets the language and launches the GUI
├── detector.py        # Header-based format detection (RAR4/RAR5)
├── discovery.py        # .cbr file discovery, "Corregido" exclusion
├── planning.py          # Computes each file's destination and initial state
├── conversion.py         # RarConverter (calls `rar`) and ConversionService (safe writing)
├── models.py              # RarFormat, ConversionStatus, ConversionItem (with translated .label)
├── queue.py                # ConversionQueue: runs the service over a list of items
├── settings.py              # Reads/writes ~/.config/cbr-rar5-converter/settings.json (language and theme)
├── assets/
│   └── cbr-rar5-converter.svg  # Application logo (icon and About window)
├── i18n/
│   └── __init__.py           # install() + _() + ngettext() (gettext, domain "cbr-rar5-converter")
└── ui/
    ├── __init__.py            # interface package
    ├── gui.py                  # GTK4 interface: window, list, progress, header menu and About window
    ├── preferences.py           # Preferences window: language and theme, applied by restarting the app
    └── theming.py                # Light/dark sibling GTK theme and icon (symbolic/colored) depending on the mode
```

## Tests, quality and packaging

```
tests/                 # pytest: detection, discovery, planning, conversion, settings, theme and i18n
├── test_gui.py        # runs gui/ in an isolated process (no network, own X and D-Bus)
└── gui/               # tests on the real window: conftest.py, fakes.py (fake rar) and test_flows.py
pyproject.toml         # dependencies, pytest (pythonpath=src) and ruff (line length 100)
.github/workflows/
├── ci.yml             # ruff, pytest, interface tests and .deb + lintian; also reusable (workflow_call)
└── cd.yml             # when a vX.Y.Z tag is pushed: runs CI and, if it passes, publishes the CI's .deb as a draft
build-deb.sh           # builds the .deb (checks version consistency, compiles i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, launcher and manual pages
i18n-extract.sh        # regenerates po/cbr-rar5-converter.pot and updates po/*.po
i18n-compile.sh        # compiles po/*.po to src/cbr_rar5_converter/i18n/<language>/LC_MESSAGES/*.mo
po/                    # cbr-rar5-converter.pot, en.po and README.md
```

`queue.py` and the states in `models.py` are extension points for future features (for example, drag & drop,
Nemo integration, or a conversion log), though today the GUI calls `ConversionService` directly without going
through the queue.

See also: [Technical Specifications](en-01-3-technical-specifications).
