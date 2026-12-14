# Laura San Juan — Portfolio

Portfolio de **Laura San Juan Guia**, diseñadora gráfica y desarrolladora web (Tampa, FL).

Web: https://supermansincapa.github.io/laura-san-juan-portfolio/

Sigue el estilo de su portfolio en PDF: rosa empolvado (`#EBB8AA`), titulares en
Poppins Bold con punto final, texto en EB Garamond y etiquetas con espaciado amplio.

## Estructura

- `index.html`: toda la web (HTML, CSS y JS en un solo archivo, sin build).
- `img/`: imágenes de los proyectos a 1600 px, usadas en la vista de cada proyecto.
- `img/thumb/`: las mismas imágenes a 800 px, para la cuadrícula y la portada.

## Añadir o editar un proyecto

Los proyectos están en el array `PROJECTS` al final de `index.html`:

```js
{ id:"natures-bean", cat:"Packaging Design", title:"Nature’s Bean", client:"Nature’s Bean",
  date:"March 2025", desc:"…", cover:"naturesbean-1",
  imgs:[["naturesbean-1",1396,1104], ["naturesbean-2",1056,752]] }
```

`cat` debe ser una de: `Branding`, `Packaging Design`, `Web Design`, `Social Media`.
Cada imagen va como `[nombre, ancho, alto]` y necesita `img/<nombre>.jpg`; la portada
(`cover`) necesita además `img/thumb/<nombre>.jpg`.

Cada proyecto tiene enlace propio: `…/#project/<id>`.
