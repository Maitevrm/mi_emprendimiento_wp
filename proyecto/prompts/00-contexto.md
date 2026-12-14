# Contexto del proyecto — Construcciones Maibru

## Prompt
Estoy construyendo el sitio web en WordPress para mi emprendimiento **Construcciones Maibru** (servicios de construcción, remodelaciones, ampliaciones y obras civiles). 

Reglas y restricciones del proyecto:
- Uso el **Camino 1: Tema de WordPress** con el tema oficial **Twenty Twenty-Four** (sin constructores visuales pesados como Elementor ni plugins de pago).
- El diseño debe respetar las secciones de mi prototipo de Stitch del Parcial 02: Hero con propuesta de valor clara e imagen propia, beneficios, servicios, galería de obras realizadas con ampliación (lightbox), formulario de contacto (Forminator) y pie de página con políticas legales.
- Debe verse bien en celular sin hacer scroll en el hero, cumplir contraste accesible y mantener puntajes en verde en Lighthouse móvil en alojamiento gratuito (InfinityFree).
- No uses textos de relleno ("Lorem ipsum") ni agregues plugins innecesarios.

## Qué respondió
La IA propuso una estructura de bloques nativos de Gutenberg compatible con Twenty Twenty-Four, separando cada sección del prototipo con jerarquía de encabezados (`H1`, `H2`, `H3`), botones de llamado a la acción hacia el formulario de contacto y recomendaciones de peso máximo para las imágenes.

## Qué corregí o rechacé, y por qué
Rechacé la sugerencia inicial de instalar plugins externos para crear sliders o galerías animadas, porque en entregas anteriores comprobé que los plugins extra ralentizan el servidor gratuito de InfinityFree y bajan el rendimiento en Lighthouse. En su lugar, decidí usar el bloque nativo de Galería de WordPress con la opción "Ampliar al hacer clic".
