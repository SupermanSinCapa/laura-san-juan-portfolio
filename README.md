# Laura San Juan — Portfolio

Propuestas de portfolio para **Laura San Juan Guia**, diseñadora gráfica (Tampa, FL).

| Propuesta | Estilo |
|---|---|
| [`propuesta-1/`](propuesta-1/) | **Editorial**: papel cálido, serif grande, tono de revista |
| [`propuesta-2/`](propuesta-2/) | **Suizo / Retícula**: blanco y negro con acento rojo, retícula de 12 columnas |
| [`propuesta-3/`](propuesta-3/) | **Oscuro sereno**: modo oscuro, acentos arena, tarjetas redondeadas |

La página raíz (`index.html`) muestra las tres para compararlas.

## Cómo poner imágenes reales

Los recuadros de proyectos y la foto son ilustraciones provisionales hechas con CSS.
Crea una carpeta `img/` dentro de la propuesta elegida y sustituye cada bloque
`<div class="ph ...">` / `<div class="art ...">` / `.portrait` / `.photo` por:

```html
<img src="img/proyecto.jpg" alt="Descripción del proyecto" style="width:100%;height:100%;object-fit:cover">
```

Cada archivo es HTML estático, sin dependencias ni build.
