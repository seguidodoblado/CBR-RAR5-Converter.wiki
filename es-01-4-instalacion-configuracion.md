# Instalación y configuración

## Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/CBR-RAR5-Converter/releases) e
instálalo:

```bash
sudo apt install ./cbr-rar5-converter_<versión>_all.deb
```

El paquete instala la aplicación en `/usr/share/cbr-rar5-converter` (hasta la 0.1.4, en `/opt`), con su
`copyright`, el `changelog` y páginas de manual en inglés y español (`man cbr-rar5-converter`).

`apt` instala automáticamente `python3-gi` y `gir1.2-gtk-4.0` (GTK 4/PyGObject) y recomienda `rar`. El comando
`rar` es software propietario de RARLAB, así que APT lo instala si está disponible en tus repositorios, pero la
instalación del paquete no falla si falta; sin él, los elementos fallan con «No se encontró el comando 'rar'».

## Entorno de desarrollo

El paquete no tiene dependencias de tiempo de ejecución propias: solo el Python y las bibliotecas del sistema.
Para las herramientas de desarrollo (`pytest` y `ruff`) se usa un entorno virtual que hereda los paquetes del
sistema, porque PyGObject no se instala bien con `pip`:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Ejecutar la aplicación desde el repositorio:

```bash
PYTHONPATH=src python3 -m cbr_rar5_converter
```

## Construir el paquete DEB desde el código

```bash
chmod +x build-deb.sh
./build-deb.sh
sudo apt install ../cbr-rar5-converter_<versión>_all.deb
```

## Comprobaciones (para contribuir)

```bash
sh i18n-compile.sh   # compila las traducciones (las pruebas de idioma las necesitan)
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../cbr-rar5-converter_<versión>_all.deb
```

`pytest` incluye las pruebas de la interfaz (`tests/test_gui.py`), que lanzan la ventana real en un proceso aparte y
aislado: sin red, con servidor X y bus D-Bus propios, carpetas temporales y un `rar` falso, sin abrir nada en tu
escritorio ni tocar tus datos. Necesitan estas herramientas y, si falta alguna, se omiten:

```bash
sudo apt install xvfb xauth dbus-daemon adwaita-icon-theme
```

El CI de GitHub ejecuta esas mismas comprobaciones (las de la interfaz en un job propio, donde que falte algo es un
fallo) y construye el `.deb`. Al subir una etiqueta `vX.Y.Z`, el
workflow CD ejecuta el CI sobre ese commit y, solo si pasa, comprueba que la etiqueta coincide con
`debian/changelog` y deja la release en borrador con ese mismo `.deb` (no lo vuelve a construir), las notas y su
SHA-256, para que la revises y la publiques desde GitHub.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
