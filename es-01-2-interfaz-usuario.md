# Interfaz de usuario

## Ventana principal

Una sola ventana (1100×600 por defecto, redimensionable) con:

- **Añadir archivos**: abre un selector para elegir uno o varios `.cbr` sueltos.
- **Añadir carpeta**: abre un selector para elegir una carpeta completa.
- **Buscar subcarpetas** (casilla): si está marcada, la búsqueda en una carpeta recorre también sus subcarpetas;
  si no, solo mira el primer nivel.
- **Preparar / iniciar**: arranca la conversión de todos los archivos de la lista que estén en estado
  «Preparado».
- Una línea de información con el resumen de la lista (total, preparados, omitidos, con error).
- Dos barras de progreso: **Archivo actual** (porcentaje que reporta `rar` mientras extrae/empaqueta ese
  archivo) y **Progreso del lote** (posición dentro del conjunto que se está convirtiendo).
- Una lista con una fila por archivo añadido: `Archivo: <ruta> | Formato: <RAR4/RAR5/Desconocido> | Estado: <...>
  | Destino: <ruta en Corregido>`. La fila se actualiza sola conforme avanza la conversión.

## Menú de la cabecera

Un botón de menú a la derecha de la barra de título («Menú principal») con dos entradas, cada una con su icono del
sistema:

- **Preferencias**: el idioma de la interfaz (Sistema, Español o English) y el tema (Sistema, Claro u Oscuro). Se
  guardan y se aplican reiniciando la aplicación; mientras hay una conversión en marcha el botón «Aplicar y
  reiniciar» está desactivado.
- **Acerca de CBR RAR5 Converter**: ventana estándar de GNOME con el logotipo, la versión, el autor (con el correo
  como enlace), el enlace al repositorio, la licencia GPL-3.0 o posterior y, con la interfaz en inglés, los
  créditos de traducción.

## Tema e iconos

«Claro» y «Oscuro» cambian al tema GTK hermano del que tenga el sistema, conservando el acento (`Mint-Y-Aqua` ↔
`Mint-Y-Dark-Aqua`); «Sistema» deja el del escritorio. Los botones (Añadir archivos, Añadir carpeta, Preparar /
iniciar) y el menú de la cabecera llevan iconos del tema de iconos del usuario: simbólicos (monocromos, que GTK
recolorea) con el tema oscuro y de color con el claro, y una alternativa si el tema no tiene el icono.

## Estados de un archivo en la lista

- **Detectado / Preparado**: es RAR4, está en la cola, listo para convertir.
- **Omitido**: no es RAR4 (ya es RAR5, o la cabecera no se reconoce), o ya estaba bajo una carpeta `Corregido`.
- **Convirtiendo**: en proceso ahora mismo.
- **Completado**: el archivo RAR5 ya existe en `Corregido/` y ha pasado la validación de cabecera.
- **Error**: algo falló (ver [Solución de problemas](es-01-7-solucion-problemas)); el mensaje de qué ocurrió
  se guarda en la fila.

## Selección de archivos

Al añadir archivos o una carpeta, la aplicación busca `.cbr` (o `.CBR`, sin distinguir mayúsculas), excluye
cualquier ruta que pase por una carpeta llamada `Corregido` (para no volver a procesar sus propias salidas) y
descarta duplicados ya presentes en la lista. Cada archivo nuevo se analiza en el momento (detección de formato +
planificación del destino) antes de añadirse a la lista.

Ver también: [Guía de uso](es-01-5-guia-uso).
