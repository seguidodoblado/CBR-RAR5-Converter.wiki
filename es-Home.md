# CBR RAR5 Converter

Aplicación de escritorio (GTK 4 + PyGObject, interfaz en español e inglés) que convierte de forma segura archivos `.cbr`
en formato RAR4 al formato RAR5, sin modificar los originales.

---

## 🚀 Visión general

**CBR RAR5 Converter** busca archivos `.cbr`, detecta por cabecera si están en formato RAR4 o RAR5, y convierte
los RAR4 extrayéndolos y volviéndolos a empaquetar con `rar -ma5`. El resultado se guarda en una subcarpeta
`Corregido`, junto al original, que nunca se toca ni se sobrescribe. Es una herramienta personal, sin servidor ni
cuenta: todo ocurre en tu equipo.

---

## 🌟 Características principales

- **Detección por cabecera**: distingue RAR4 y RAR5 leyendo la firma del archivo, no la extensión.
- **Búsqueda de archivos o carpetas**, con opción de recorrer subcarpetas.
- **Conversión segura**: trabaja sobre un temporal, valida que el resultado tenga cabecera RAR5 y hace la
  sustitución con `os.replace` atómico; nunca sobrescribe un destino que ya exista.
- **No modifica los originales**: el archivo convertido se guarda en `Corregido/`, preservando la ruta relativa.
- **Progreso por archivo y por lote** durante la conversión de varios cómics a la vez.

---

## 📘 Documentación

1. [Descripción del producto](es-01-1-descripcion-producto)
2. [Interfaz de usuario](es-01-2-interfaz-usuario)
3. [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)
4. [Instalación y configuración](es-01-4-instalacion-configuracion)
5. [Guía de uso](es-01-5-guia-uso)
6. [Estructura de archivos](es-01-6-estructura-archivos)
7. [Solución de problemas](es-01-7-solucion-problemas)
8. [Glosario](es-01-8-glosario)
9. [Historial de versiones](es-01-9-historial-versiones)

---

## 🛠️ Primeros pasos

1. **Instalación**: consulta [Instalación y configuración](es-01-4-instalacion-configuracion).
2. **Uso básico**: consulta la [Guía de uso](es-01-5-guia-uso).
3. **Detalle técnico**: consulta las [Especificaciones técnicas](es-01-3-especificaciones-tecnicas) para saber
   cómo se detecta el formato y cómo funciona la conversión segura.

---

## 🤝 Contribuir

El proyecto es personal, pero el código es público. Los informes de fallos y las propuestas pueden abrirse como
[issues en GitHub](https://github.com/seguidodoblado/CBR-RAR5-Converter/issues).

---

## 📄 Licencia

Este proyecto se distribuye bajo la GNU General Public License, versión 3 o posterior (`COPYING` en el repositorio).

---

## ❓ ¿Necesitas ayuda?

1. Consulta [Solución de problemas](es-01-7-solucion-problemas).
2. Revisa el [Glosario](es-01-8-glosario) para los términos técnicos.
3. Abre un issue en el repositorio si no encuentras respuesta.

---

## 📅 Historial de versiones

Consulta [Historial de versiones](es-01-9-historial-versiones) o el `CHANGELOG.md` completo del repositorio.

---

**Última actualización**: 2026-09-30
