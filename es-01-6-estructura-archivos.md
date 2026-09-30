# Estructura de archivos

## Datos de usuario

CBR RAR5 Converter no guarda configuración, índices ni registros en el sistema: no crea nada bajo `~/.config`,
`~/.local/share` ni `~/.cache`. El único rastro que deja son los propios archivos convertidos, en la carpeta
`Corregido` junto a cada original.

## Carpeta `Corregido`

Se crea automáticamente junto al primer archivo que se convierte en cada carpeta de origen, replicando la ruta
relativa cuando la búsqueda es recursiva. Es la única carpeta que la aplicación escribe, y solo contiene los
`.cbr` ya convertidos a RAR5.

## Código fuente (repositorio)

```
cbr_rar5_converter/
├── __main__.py      # Punto de entrada, lanza la GUI
├── gui.py            # Interfaz GTK4: ventana, lista, progreso
├── detector.py        # Detección de formato por cabecera (RAR4/RAR5)
├── discovery.py        # Búsqueda de archivos .cbr, exclusión de "Corregido"
├── planning.py          # Cálculo del destino y estado inicial de cada archivo
├── conversion.py         # RarConverter (llama a `rar`) y ConversionService (escritura segura)
├── models.py              # RarFormat, ConversionStatus, ConversionItem
└── queue.py                # ConversionQueue: ejecuta el servicio sobre una lista de items
```

`queue.py` y los estados de `models.py` están pensados como puntos de extensión para futuras funciones (por
ejemplo, arrastrar y soltar, integración con Nemo o un registro de conversiones), aunque hoy la GUI llama
directamente a `ConversionService` sin pasar por la cola.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
