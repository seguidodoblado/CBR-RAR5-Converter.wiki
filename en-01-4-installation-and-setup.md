# Installation & Setup

## DEB package (recommended)

Download the `.deb` from the
[latest release](https://github.com/seguidodoblado/CBR-RAR5-Converter/releases) and install it:

```bash
sudo apt install ./cbr-rar5-converter_<version>_all.deb
```

The package installs the application in `/usr/share/cbr-rar5-converter` (up to 0.1.4, in `/opt`), with its
`copyright`, the `changelog` and manual pages in English and Spanish (`man cbr-rar5-converter`).

`apt` automatically installs `python3-gi` and `gir1.2-gtk-4.0` (GTK 4/PyGObject) and recommends `rar`. `rar` is
proprietary software from RARLAB, so APT installs it if it's available in your repositories, but the package
install doesn't fail if it's missing; without it, items fail with "No se encontró el comando 'rar'" (command not
found).

## Development environment

The package has no runtime dependencies of its own: just the system's Python and libraries. For the development
tools (`pytest` and `ruff`) a virtual environment that inherits the system packages is used, because PyGObject
doesn't install well with `pip`:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Run the app from the repository:

```bash
PYTHONPATH=src python3 -m cbr_rar5_converter
```

## Building the DEB package from source

```bash
chmod +x build-deb.sh
./build-deb.sh
sudo apt install ../cbr-rar5-converter_<version>_all.deb
```

## Checks (for contributing)

```bash
sh i18n-compile.sh   # compiles the translations (the language tests need them)
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../cbr-rar5-converter_<version>_all.deb
```

`pytest` includes the interface tests (`tests/test_gui.py`), which run the real window in a separate, isolated
process: no network, its own X server and D-Bus bus, temporary folders and a fake `rar`, without opening anything on
your desktop or touching your data. They need these tools and are skipped if any is missing:

```bash
sudo apt install xvfb xauth dbus-daemon adwaita-icon-theme
```

GitHub CI runs those same checks (the interface ones in their own job, where anything missing is a failure) and builds
the `.deb`. When a `vX.Y.Z` tag is pushed, the CD workflow runs CI on
that commit and, only if it passes, checks that the tag matches `debian/changelog` and leaves the release as a
draft with that same `.deb` (it doesn't build it again), the notes and its SHA-256, for you to review and publish
from GitHub. If anything fails, no draft is created.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
