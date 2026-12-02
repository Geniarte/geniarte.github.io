![GenIArte](https://github.com/user-attachments/assets/71c93486-2c54-4eb6-b0b2-d1fe763e4a02)

# GenIArte · Contenidos interactivos en abierto para la docencia activa

Contenidos interactivos (exportados desde Genially) del proyecto de innovación educativa **GenIArte: repositorio de recursos digitales en abierto para la docencia activa**, de la Universidad Rey Juan Carlos (URJC). Están pensados para el Grado en Bellas Artes y para trabajar con metodologías activas como el aula invertida. El proyecto lo han desarrollado José Antonio Vertedor-Romero y Andrea de la Rubia Gómez-Moran; la autoría de cada recurso se indica en la tabla.

- **Web:** https://geniarte.github.io/
- **Colección del proyecto en el repositorio institucional (BURJC Digital):** https://hdl.handle.net/10115/33874
- **Archivo en Zenodo:** [https://doi.org/10.5281/zenodo.24750522](https://doi.org/10.5281/zenodo.24750522) (DOI general: lleva siempre a la última versión)

## Recursos

| Recurso | Autoría | Dirección pública | Carpeta | Estado |
|---|---|---|---|---|
| Inteligencia artificial y creación artística | José Antonio Vertedor-Romero | https://geniarte.github.io/ia/ | `ia/` | Publicado |
| Fotomontaje y creación de imagen: entre analógico y digital | José Antonio Vertedor-Romero | https://geniarte.github.io/fotomontaje/ | `fotomontaje/` | Publicado |
| Anatomía de la Imagen Digital | José Antonio Vertedor-Romero | https://geniarte.github.io/imagen_digital/ | `imagen_digital/` | Publicado |
| Gestión de color para la imagen digital | José Antonio Vertedor-Romero | https://geniarte.github.io/color_digital/ | `color_digital/` | Publicado |
| Fundamentos básicos de la imagen vectorial | José Antonio Vertedor-Romero | https://geniarte.github.io/vectorial/ | `vectorial/` | Publicado |
| Comunicación Gráfica, herramientas y técnicas | José Antonio Vertedor-Romero | https://geniarte.github.io/comunicacion_grafica/ | `comunicacion_grafica/` | Publicado |

Cada recurso vive en su propia carpeta, con un `index.html` en la raíz. Así la dirección pública es siempre `https://geniarte.github.io/NOMBRE_DE_LA_CARPETA/`.

## Cómo incrustar un recurso
En Aula Virtual (Moodle), en BURJC Digital o en cualquier web:

```html
<iframe src="https://geniarte.github.io/ia/" width="100%" height="600"
        style="border:0" allowfullscreen loading="lazy"
        title="Inteligencia artificial y creación artística"></iframe>
```

## Cómo añadir un recurso nuevo
1. En Genially: *Compartir › Descargar › HTML*.
2. Descomprime el zip en una carpeta nueva con un nombre corto, en minúsculas y sin espacios ni tildes (p. ej., `arte-sonoro/`). Genially llama `genially.html` al archivo principal: cámbiale el nombre a `index.html` y deja el resto de archivos y carpetas como están.
3. Sustituye el vídeo de carga (`videos/loader-default-rebranding.mp4`) y `favicon.ico` por los de GenIArte: cópialos de otra presentación del repositorio, con el mismo nombre de archivo. Copia también en `index.html`, justo después de `<body>`, el bloque `GENIARTE-LOADER` de otra presentación y ajusta en él la ruta del vídeo si es distinta.
4. Añade una fila a la tabla de **Recursos** de este README y una tarjeta en `index.html`.
5. *Commit* y *push*. En un par de minutos estará en `https://geniarte.github.io/arte-sonoro/`.
6. **No cambies el nombre de una carpeta ya publicada**: romperías los enlaces e incrustaciones que ya existen.

## Versiones y DOI
Los cambios normales (*push*) actualizan la web, pero no Zenodo. Cuando quieras archivar una versión, publica una *release* en GitHub (`v1.0.0`, `v1.1.0`…): Zenodo creará una versión nueva con el mismo DOI general.

## Licencia
Contenidos con licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es); véase [`LICENSE`](LICENSE). Los archivos del reproductor exportados desde Genially (scripts, fuentes e interfaz) pertenecen a Genially y no están cubiertos por esta licencia. Las imágenes, vídeos y obras de terceros que aparecen en las presentaciones conservan los derechos de sus titulares, se usan con fines docentes y tampoco están cubiertos por esta licencia.

## Cómo citar
Vertedor-Romero, J. A., y de la Rubia Gómez-Moran, A. (2026). *GenIArte: contenidos interactivos en abierto para la docencia activa en Bellas Artes (URJC)*. Zenodo. https://doi.org/10.5281/zenodo.24750522
