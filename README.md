# Laura San Juan — Portfolio

Portfolio de **Laura San Juan Guia**, diseñadora gráfica (Tampa, FL).

Web: https://supermansincapa.github.io/laura-san-juan-portfolio/

Diseño en modo oscuro con acentos color arena (Fraunces + Manrope). Es un único
`index.html` estático, sin dependencias ni build.

## Cómo poner imágenes reales

Los recuadros de proyectos y la foto son ilustraciones provisionales hechas con CSS.
Crea una carpeta `img/` y sustituye:

- cada `<div class="art art-N"></div>` (proyectos) por
  `<img class="art" src="img/proyecto.jpg" alt="Descripción" style="width:100%;height:100%;object-fit:cover">`
- el `<div class="photo ...">ls</div>` (retrato) por
  `<img class="photo" src="img/laura.jpg" alt="Laura San Juan" style="object-fit:cover">`
