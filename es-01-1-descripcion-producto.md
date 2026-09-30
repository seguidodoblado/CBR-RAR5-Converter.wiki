# Descripción del producto

## ¿Qué es?

CBR RAR5 Converter es una aplicación de escritorio para Linux (GTK 4 + PyGObject) que convierte archivos `.cbr`
en formato RAR4 al formato RAR5. Está pensada para un uso personal: no tiene servidor, no crea cuentas y toda la
conversión ocurre en el equipo del usuario.

## Público objetivo

Personas con cómics digitales en `.cbr` empaquetados con el formato RAR4 antiguo que necesitan tenerlos en RAR5,
por ejemplo para usarlos con herramientas o lectores que esperan ese formato más reciente, o simplemente para
homogeneizar una colección.

## Problema que resuelve

Convertir manualmente un `.cbr` de RAR4 a RAR5 implica extraerlo con `rar x` y volver a empaquetarlo con
`rar a -ma5`, archivo por archivo, comprobando cada vez que el resultado sea correcto y sin machacar el original
por error. CBR RAR5 Converter automatiza ese proceso para lotes enteros:

- Detecta el formato real por la cabecera del archivo, no por su extensión.
- Solo toca los que están en RAR4; el resto se omite.
- Guarda el resultado en una subcarpeta `Corregido`, sin sobrescribir el original ni el destino si ya existe.
- Valida que el archivo generado tenga cabecera RAR5 antes de darlo por bueno.

## Qué NO hace

- No lee el cómic ni sustituye a un lector.
- No edita metadatos (`ComicInfo.xml`) ni renombra archivos: solo cambia el formato de empaquetado interno.
- No convierte entre otros formatos de archivo de cómic (CBZ, CB7); solo trabaja con `.cbr`.
- No sube ni descarga nada de Internet: toda la conversión es local y usa el programa `rar` instalado en el
  sistema.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
