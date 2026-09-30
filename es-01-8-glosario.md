# Glosario

**CBR**
: Extensión de archivo para un cómic digital (Comic Book RAR): un archivo RAR que contiene las páginas del
cómic como imágenes.

**RAR4**
: Versión clásica del formato de archivo RAR, con cabecera `Rar!\x1a\x07\x00`.

**RAR5**
: Versión más reciente del formato RAR (desde WinRAR 5.0), con cabecera `Rar!\x1a\x07\x01\x00`.

**Cabecera (header)**
: Bytes iniciales de un archivo que identifican su formato. La aplicación usa la cabecera, no la extensión del
archivo, para decidir si un `.cbr` es RAR4 o RAR5.

**Carpeta `Corregido`**
: Subcarpeta que la aplicación crea junto al archivo original para guardar la versión convertida a RAR5, sin
tocar el original. Cualquier `.cbr` que ya esté dentro de una carpeta `Corregido` se excluye de la búsqueda.

**Sustitución atómica**
: Técnica de escritura segura: el resultado se genera primero en un archivo temporal y solo se renombra al
destino final (`os.replace`) cuando ya se ha comprobado que es válido, evitando dejar un archivo a medias si algo
falla a mitad de la conversión.

**`rar` (programa)**
: Herramienta de línea de comandos de RARLAB usada para extraer (`rar x`) y volver a empaquetar (`rar a -ma5`)
los archivos. Es software propietario, no se instala automáticamente.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
