# Solución de problemas

## «No se encontró el comando 'rar'»

Falta el programa `rar` (software propietario de RARLAB), necesario para extraer y volver a empaquetar el
archivo. El paquete DEB lo declara como `Recommends`, así que APT lo instala si está disponible en tus
repositorios, pero no falla si falta. Instálalo manualmente según las instrucciones de RARLAB para tu
distribución y vuelve a intentarlo.

## «El destino ya existe»

La aplicación nunca sobrescribe un archivo que ya esté en `Corregido/`. Si necesitas volver a generarlo, borra o
mueve manualmente el archivo existente en `Corregido/` antes de convertir de nuevo.

## «El resultado no tiene cabecera RAR5 válida»

El archivo temporal que generó `rar` no pasó la validación de cabecera. Suele indicar un problema con el propio
archivo de origen (dañado o con un formato que `rar` no puede reempaquetar). Comprueba que el `.cbr` original se
puede abrir y extraer manualmente con `rar` o `unrar`.

## No aparecen archivos al añadir una carpeta

- Si los `.cbr` están en subcarpetas, marca **Buscar subcarpetas** antes de añadir la carpeta.
- Los archivos que ya están dentro de una carpeta `Corregido` (de cualquier nivel) se excluyen siempre de la
  búsqueda, por diseño: son las propias salidas de conversiones anteriores.

## «GTK 4/PyGObject no está instalado»

Faltan las bibliotecas del sistema. Instálalas con:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## El icono no aparece tras actualizar una instalación anterior

Reinstala el paquete para forzar el refresco de la caché de iconos:

```bash
sudo apt install --reinstall ../cbr-rar5-converter_<versión>_all.deb
```

## Otras limitaciones conocidas

- Solo se procesan archivos `.cbr`; otros formatos de cómic (`.cbz`, `.cb7`) no se detectan ni se convierten.
- La conversión no edita metadatos ni renombra archivos: solo cambia el formato de empaquetado interno.
- El progreso mostrado depende de que `rar` reporte un porcentaje en su salida; si no lo hace, la barra del
  archivo actual puede no avanzar aunque la conversión siga en marcha.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
