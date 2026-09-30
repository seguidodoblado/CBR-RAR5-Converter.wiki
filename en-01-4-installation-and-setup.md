# Installation & Setup

## DEB package (recommended)

Download the `.deb` from the
[latest release](https://github.com/seguidodoblado/CBR-RAR5-Converter/releases) and install it:

```bash
sudo apt install ./cbr-rar5-converter_<version>_all.deb
```

`apt` automatically installs `python3-gi` and `gir1.2-gtk-4.0` (GTK 4/PyGObject) and recommends `rar`. `rar` is
proprietary software from RARLAB, so APT installs it if it's available in your repositories, but the package
install doesn't fail if it's missing; without it, items fail with "No se encontró el comando 'rar'" (command not
found).

## Development environment

The package has no runtime dependencies of its own: no virtual environment or `pip install` needed, just the
system's Python and libraries.

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 python3-pytest
```

Run the app from the repository:

```bash
python3 -m cbr_rar5_converter
```

## Building the DEB package from source

```bash
chmod +x build-deb.sh
./build-deb.sh
sudo apt install ../cbr-rar5-converter_<version>_all.deb
```

## Checks (for contributing)

```bash
python3 -m pytest
```

`ruff` isn't packaged for Ubuntu/Mint, so linting isn't part of this project's standard workflow.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
