# Instalación y configuración

## Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/CBR-RAR5-Converter/releases) e
instálalo:

```bash
sudo apt install ./cbr-rar5-converter_<versión>_all.deb
```

`apt` instala automáticamente `python3-gi` y `gir1.2-gtk-4.0` (GTK 4/PyGObject) y recomienda `rar`. El comando
`rar` es software propietario de RARLAB, así que APT lo instala si está disponible en tus repositorios, pero la
instalación del paquete no falla si falta; sin él, los elementos fallan con «No se encontró el comando 'rar'».

## Entorno de desarrollo

El paquete no tiene dependencias de tiempo de ejecución propias: no hace falta entorno virtual ni `pip install`,
solo el Python y las bibliotecas del sistema.

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 python3-pytest
```

Ejecutar la aplicación desde el repositorio:

```bash
python3 -m cbr_rar5_converter
```

## Construir el paquete DEB desde el código

```bash
chmod +x build-deb.sh
./build-deb.sh
sudo apt install ../cbr-rar5-converter_<versión>_all.deb
```

## Comprobaciones (para contribuir)

```bash
python3 -m pytest
```

`ruff` no está empaquetado para Ubuntu/Mint, así que el lint no forma parte del flujo estándar de este proyecto.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
