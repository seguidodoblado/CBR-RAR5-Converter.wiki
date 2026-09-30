# Guía de uso

## Convertir un lote de cómics

1. **Añadir archivos** o **Añadir carpeta**. Si añades una carpeta y quieres que también busque dentro de sus
   subcarpetas, marca **Buscar subcarpetas** antes.
2. La aplicación detecta el formato de cada `.cbr` encontrado y lo añade a la lista con su estado: «Preparado»
   (es RAR4) u «Omitido» (ya es RAR5, formato desconocido, o está dentro de una carpeta `Corregido`).
3. Repite el paso 1 tantas veces como quieras para ir añadiendo más archivos o carpetas a la misma lista; los
   ya añadidos no se duplican.
4. Pulsa **Preparar / iniciar**. Se convierten, uno a uno, todos los archivos en estado «Preparado». Las dos
   barras de progreso muestran el avance del archivo actual y del lote completo.
5. Cuando termina, cada fila de la lista queda en «Completado» (con la ruta final bajo `Corregido/`) o «Error»
   (con el motivo).

## Dónde queda el resultado

El archivo convertido se guarda en una carpeta `Corregido` creada junto al original, con el mismo nombre y la
misma ruta relativa (si convertiste una carpeta con subcarpetas, la estructura se conserva dentro de
`Corregido`). El archivo original **nunca se modifica ni se borra**.

## Volver a ejecutar sobre la misma carpeta

Si añades de nuevo la misma carpeta más tarde, los archivos que ya están dentro de `Corregido` no se vuelven a
detectar (quedan excluidos de la búsqueda), y si el destino de un archivo ya existe, la conversión de ese
archivo falla en vez de sobrescribirlo.

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Solución de problemas](es-01-7-solucion-problemas).
