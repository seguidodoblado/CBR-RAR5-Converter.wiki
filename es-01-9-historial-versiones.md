# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/CBR-RAR5-Converter/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 0.1.2 (2026-09-30)

## Hitos principales

- **0.1.0** — Primera versión: detección RAR4/RAR5 por cabecera, búsqueda recursiva de `.cbr` con exclusión de
  carpetas `Corregido`, conversión con `rar` (extracción + reempaquetado `-ma5`), validación de la salida,
  sustitución atómica sin sobrescribir, interfaz GTK 4 con progreso por archivo y por lote, y empaquetado DEB.
- **0.1.1** — Documentación de requisitos (incluido el comando `rar`) y `Recommends: rar` en el paquete DEB.
- **0.1.2** — El flujo de desarrollo documentado deja de usar entorno virtual y `pip install`; pasa a apoyarse
  solo en paquetes del sistema (`python3-gi`, `python3-pytest`), igual que en el resto de proyectos del autor.

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
