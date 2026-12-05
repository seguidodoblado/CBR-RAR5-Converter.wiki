# Estructura de archivos

## Datos de usuario

CBR RAR5 Converter no guarda índices, historial ni registros. Lo único que guarda son el idioma y el tema de la interfaz, y
solo si los cambias en Preferencias: `~/.config/cbr-rar5-converter/settings.json`. No crea nada bajo
`~/.local/share` ni `~/.cache`. El otro rastro que deja son los propios archivos convertidos, en la carpeta
`Corregido` junto a cada original.

## Carpeta `Corregido`

Se crea automáticamente junto al primer archivo que se convierte en cada carpeta de origen, replicando la ruta
relativa cuando la búsqueda es recursiva. Es la única carpeta que la aplicación escribe, y solo contiene los
`.cbr` ya convertidos a RAR5.

## Código fuente (repositorio)

```
src/cbr_rar5_converter/
├── __init__.py      # __version__
├── __main__.py       # Punto de entrada: fija el idioma y lanza la GUI
├── detector.py        # Detección de formato por cabecera (RAR4/RAR5)
├── discovery.py        # Búsqueda de archivos .cbr, exclusión de "Corregido"
├── planning.py          # Cálculo del destino y estado inicial de cada archivo
├── conversion.py         # RarConverter (llama a `rar`) y ConversionService (escritura segura)
├── models.py              # RarFormat, ConversionStatus, ConversionItem (con .label traducido)
├── queue.py                # ConversionQueue: ejecuta el servicio sobre una lista de items
├── settings.py              # Lee/escribe ~/.config/cbr-rar5-converter/settings.json (idioma y tema)
├── assets/
│   └── cbr-rar5-converter.svg  # Logotipo de la aplicación (icono y «Acerca de»)
├── i18n/
│   └── __init__.py           # install() + _() + ngettext() (gettext, dominio "cbr-rar5-converter")
└── ui/
    ├── __init__.py            # paquete de la interfaz
    ├── gui.py                  # Interfaz GTK4: ventana, lista, progreso, menú de la cabecera y «Acerca de»
    ├── preferences.py           # Ventana de Preferencias: idioma y tema, aplica reiniciando la app
    └── theming.py                # Tema GTK hermano claro/oscuro e icono (simbólico/de color) según el modo
```

## Pruebas, calidad y empaquetado

```
tests/                 # pytest: detección, búsqueda, planificación, conversión, ajustes, tema e i18n
├── test_gui.py        # lanza gui/ en un proceso aislado (sin red, X y D-Bus propios)
└── gui/               # pruebas sobre la ventana real: conftest.py, fakes.py (rar falso) y test_flows.py
pyproject.toml         # dependencias, pytest (pythonpath=src) y ruff (línea de 100)
.github/workflows/
├── ci.yml             # ruff, pytest, pruebas de la interfaz y .deb + lintian; también reutilizable (workflow_call)
└── cd.yml             # al subir una etiqueta vX.Y.Z: ejecuta el CI y, si pasa, publica en borrador el .deb del CI
build-deb.sh           # construye el .deb (comprueba que las versiones coincidan, compila i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, launcher y manuales
i18n-extract.sh        # regenera po/cbr-rar5-converter.pot y actualiza po/*.po
i18n-compile.sh        # compila po/*.po a src/cbr_rar5_converter/i18n/<idioma>/LC_MESSAGES/*.mo
po/                    # cbr-rar5-converter.pot, en.po y README.md
```

`queue.py` y los estados de `models.py` están pensados como puntos de extensión para futuras funciones (por
ejemplo, arrastrar y soltar, integración con Nemo o un registro de conversiones), aunque hoy la GUI llama
directamente a `ConversionService` sin pasar por la cola.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
