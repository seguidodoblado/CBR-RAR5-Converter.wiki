# Especificaciones técnicas

## Detección de formato

La detección lee los primeros 64 bytes del archivo y compara con la firma de cabecera de RAR:

| Formato | Firma (hexadecimal) |
|---|---|
| RAR4 | `52 61 72 21 1A 07 00` (`Rar!\x1a\x07\x00`) |
| RAR5 | `52 61 72 21 1A 07 01 00` (`Rar!\x1a\x07\x01\x00`) |
| Desconocido | Cualquier otra cabecera, o el archivo no se puede leer |

No se usa la extensión del archivo para decidir el formato: un `.cbr` puede llevar dentro RAR4, RAR5 o ni
siquiera ser un RAR válido, y la detección lo refleja tal cual.

## Búsqueda de archivos

Recorre las rutas indicadas (archivos sueltos o carpetas) buscando `.cbr`/`.CBR`, excluye cualquier ruta que
contenga un componente `Corregido` y, en carpetas, puede limitarse al primer nivel o recorrer subcarpetas según
la opción **Buscar subcarpetas**. El resultado se ordena alfabéticamente (sin distinguir mayúsculas) y sin
duplicados.

## Planificación

Para cada archivo se calcula un destino: la misma ruta relativa, pero bajo una subcarpeta `Corregido` creada
junto al original. Solo los archivos detectados como RAR4 quedan en estado «Preparado»; el resto pasa
directamente a «Omitido» con el motivo («No es RAR4», o similar).

## Conversión

La conversión usa el programa externo `rar` (no incluido, ver
[Instalación y configuración](es-01-4-instalacion-configuracion)) en dos pasos, sobre un directorio temporal:

1. `rar x -idq -o- <origen> <temporal>` — extrae el contenido del `.cbr` original.
2. `rar a -ma5 -r <destino_temporal> .` — vuelve a empaquetar ese contenido con el modificador `-ma5` (formato
   RAR5).

El progreso que reporta `rar` en su salida (líneas con un porcentaje) se traduce a las barras de progreso de la
interfaz.

## Escritura segura

`ConversionService` no escribe nunca directamente sobre el destino final:

1. Comprueba que el archivo sea RAR4 y que el destino no exista ya (si existe, falla sin tocar nada).
2. Convierte a un archivo temporal dentro de la misma carpeta que el destino final.
3. Verifica que ese temporal tenga cabecera RAR5 válida (vuelve a pasar por el detector).
4. Sustituye de forma atómica con `os.replace` y hace `fsync` del directorio destino, para que la escritura
   quede confirmada en disco.
5. Si cualquier paso falla, el archivo pasa a estado «Error» con el motivo, y ni el original ni un posible
   destino previo se ven afectados.

## Idioma de la interfaz

La interfaz está en español y en inglés con `gettext`: el español es el idioma fuente y el inglés se lee del
catálogo `po/en.po` (compilado a `.mo` al construir el paquete y en el CI, no se versiona). El idioma se elige en
**Preferencias** (Sistema, Español o English); con «Sistema» se toma el del escritorio o la variable `$LANGUAGE`,
y cualquier otro idioma cae en español. La elección se guarda en `~/.config/cbr-rar5-converter/settings.json` y
se aplica reiniciando la aplicación.

Los estados y formatos de `models.py` (`Preparado`, `Omitido`, `RAR4`…) son claves estables que usa el código;
lo que ve el usuario es su propiedad `.label`, que sí se traduce. No se traducen las rutas, los nombres de
archivo ni la salida del programa `rar`.

## Tema

El tema se elige en **Preferencias** (Sistema, Claro u Oscuro) y se guarda como `dark_mode` en `settings.json`
(`true`, `false` o ausente para seguir el sistema). Se aplica al arrancar, antes de crear la ventana: en
Cinnamon/Mint cambiar el tema con la ventana ya presentada no la repinta, por eso cambiarlo reinicia la
aplicación. El tema hermano se deriva del que tenga el sistema (`ui/theming.py`: convención `Mint-Y[-Dark]-<Acento>`
y, para el resto, `<tema>[-<acento>]-dark`).

## Formato de archivo

Solo se procesan archivos con extensión `.cbr` (comic book RAR, sin distinguir mayúsculas/minúsculas). No se
tocan `.cbz`, `.cb7` ni ningún otro formato de cómic.

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
