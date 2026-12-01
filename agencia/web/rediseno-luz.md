# Rediseño «Luz» y optimización de carga (1 dic 2026)

Rama `web/rediseno` (sin destino de subida), commits 37df6f9 y 2591981. **Sin publicar: requiere el sí del dueño.**

## Qué cambia
| Zona | Antes | Ahora |
|---|---|---|
| Apartados (asesor, tasador, comparador, radar, sala, método, precios, legal) | Fondo casi negro, tarjetas oscuras sobre oscuro, controles apretados | Marfil y gris perla alternos, tarjetas blancas con sombra suave, mucho más espacio entre secciones y bloques |
| Formularios del asesor y el tasador | Una columna densa de controles | Dos columnas (una en móvil), bloques separados por líneas, chips grandes (42 px), selectores de 50 px y foco visible |
| Tasador | Todo oscuro | Formulario claro y **resultado como pieza oscura de contraste** |
| Comparador | Cifras poco destacadas | El más barato con borde oscuro y etiqueta lima, cifra mensual grande, desglose separado |
| Radar | Bloque oscuro | Estética de revista: titular grande, fecha en etiqueta y cifras en tarjetas |
| Museo del box | Oscuro | Se mantiene **oscuro a propósito**, como galería de contraste, con años en lima |
| Cabecera dentro de un apartado | Oscura | Clara y translúcida, con «Volver a la sala» en negro |
| Lima de la marca | Usado como color de texto | Como fondo o subrayado; sobre claro, los textos de acento pasan a oliva oscuro, legible |

## Introducción: intacta
- **Sin tocar:** el HTML de `section.cine`, la hoja de estilos interna, los fotogramas (`assets/cine/`), la escena 3D (`assets/sala3d/`) y `puerta.js`. Las huellas SHA-256 coinciden antes y después.
- **Estilos:** con `luz.css` activada y desactivada, el estilo calculado de los 108 elementos de la intro y la cabecera es idéntico (0 diferencias), también tras abrir un apartado y volver a la sala.
- **Único cambio en un archivo de la intro:** `cine.js`, solo en *cuándo* se cargan los recursos (ver abajo). El aspecto y la animación no cambian.

## Rendimiento
| Caso | Antes | Ahora |
|---|---|---|
| Entrada por la portada | Fotogramas y 3D al cargar | **Igual** (comprobado: 200 fotogramas en 4 s y escena 3D) |
| Entrada directa a un apartado (`/?mk=…#tasador` desde fichas o redes) | Se descargaban todos los fotogramas aunque no se vieran: 16 MB en móvil, 23 MB en móvil de alta resolución, 30 MB en escritorio y 45 MB en pantallas de alta resolución | **0 fotogramas**. La imagen de la sala se carga, y el 3D (unos 7–11 MB) en segundo plano cuando la página ya está lista. Los fotogramas se cargan al volver a la sala (comprobado) |
| Imágenes de los apartados | — | Ya tenían carga diferida y dimensiones (36 de 36): no hacía falta tocarlas |
| CSS añadido | — | `luz.css`: 13 KB, 3,6 KB comprimida |

## No hecho, y por qué
- **Comprimir los modelos 3D (GLB) y pasar fotogramas a AVIF:** hacen falta herramientas (gltf-transform o avifenc) que no están instaladas en este Mac. Es la siguiente mejora de peso grande, para hacerla en el entorno de la fábrica.
- **Lighthouse o Core Web Vitals medidos:** no hay herramienta de medición en este Mac. Las cifras de arriba son peticiones reales contadas en el navegador.

## Comprobado
- Tasador con modelo precargado: calcula (Seat León 2023: 18.961 €). Asesor y comparador funcionan. Ida y vuelta entre la sala y los apartados.
- Móvil (375 px): sin desplazamiento horizontal; el formulario del asesor queda en una columna con chips grandes.
- Archivos modificados: `index.html` (1 línea para enlazar `luz.css` y la versión de `cine.js`), `assets/luz.css` (nuevo) y `assets/cine.js` (carga diferida).
