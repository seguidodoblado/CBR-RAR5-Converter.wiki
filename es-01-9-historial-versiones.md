# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/CBR-RAR5-Converter/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 0.2.2 (2026-10-05)

Identificador de aplicación real (`io.github.seguidodoblado.CbrRar5Converter`, en lugar del de ejemplo) y todos los
badges del README enlazados a su destino. No cambia ningún dato guardado.

## 0.2.1 (2026-10-05)

Selector de tema (Sistema, Claro u Oscuro) en Preferencias, e iconos del sistema en los botones y el menú de la
cabecera (simbólicos en el tema oscuro, de color en el claro). `CODE_OF_CONDUCT.md` en español e inglés.

## 0.2.0 (2026-10-05)

Interfaz en español e inglés, con un menú de cabecera (Preferencias, con selector de idioma, y «Acerca de»
estándar). Empaquetado conforme a Debian (se instala en `/usr/share/cbr-rar5-converter`, con `copyright`,
manuales y `md5sums`, y pasa lintian sin errores), integración continua (ruff, pytest y lintian) y un despliegue
que solo deja la release en borrador si el CI pasa. El código pasa a `src/` con la interfaz en `ui/`, hay 28
pruebas, política de privacidad y documentos de comunidad en español e inglés, y la licencia es GPL-3.0 o
posterior.

## Hitos principales

- **0.1.0** — Primera versión: detección RAR4/RAR5 por cabecera, búsqueda recursiva de `.cbr` con exclusión de
  carpetas `Corregido`, conversión con `rar` (extracción + reempaquetado `-ma5`), validación de la salida,
  sustitución atómica sin sobrescribir, interfaz GTK 4 con progreso por archivo y por lote, y empaquetado DEB.
- **0.1.1** — Documentación de requisitos (incluido el comando `rar`) y `Recommends: rar` en el paquete DEB.
- **0.1.2** — El flujo de desarrollo documentado deja de usar entorno virtual y `pip install`; pasa a apoyarse
  solo en paquetes del sistema (`python3-gi`, `python3-pytest`), igual que en el resto de proyectos del autor.
- **0.1.3** — Documentación reestructurada con la plantilla bilingüe (wiki de 9 páginas por idioma y README breve) y
  `__version__` sincronizado con `pyproject.toml`.
- **0.1.4** — README en inglés, archivos de comunidad (código de conducta, contribución, seguridad, soporte y
  plantilla de Pull Request), logotipo y captura en el README.
- **0.2.0** — Interfaz en español e inglés con selector de idioma, menú de cabecera con «Acerca de», empaquetado
  conforme a Debian, CI y CD, `src/` con `ui/`, más pruebas, política de privacidad y licencia GPL-3.0 o posterior.
- **0.2.1** — Selector de tema (Sistema, Claro u Oscuro) e iconos del sistema en los botones y el menú.
- **0.2.2** — Identificador de aplicación real (`io.github.seguidodoblado.CbrRar5Converter`).

Ver también: [Solución de problemas](es-01-7-solucion-problemas).