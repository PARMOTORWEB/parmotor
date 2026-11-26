# Plan de autoridad web (Ola B)

Versión 1 · 26 nov 2026 · Autor: Growth · Estado: **propuesta**. No se contacta con nadie, no se crean cuentas y no se gasta. Todo lo que sale fuera lo publica o envía el dueño, si quiere.

Leyenda: `[CONFIRMADO: fuente]`, `[ESTIMACIÓN: método]`, `[OPINIÓN]`, `[HIPÓTESIS]`, `[A REVISAR]` (no verificado; hay que leer las normas antes de usarlo).

Coordinado con `agencia/seo/plan-90-dias.md` apartado D (prohibido: comprar enlaces, granjas, intercambios masivos, comentarios con enlace, notas de prensa pagadas) y con `competencia.md` (la autoridad es el principal freno: subdirectorio de `github.io`, sin enlaces externos conocidos).

Nota de verificación: en esta ronda se intentó leer las normas de Forocoches y de subreddits de coches en España. Las búsquedas no devolvieron el texto de las normas, así que **ninguna norma de autopromoción de la sección 2 está verificada**. Antes de publicar en cualquier sitio, el dueño lee las normas del propio sitio.

---

## 1. Activos enlazables que ya existen y cómo hacerlos citables

| Activo | Estado hoy | Por qué lo enlazaría alguien |
|---|---|---|
| Radar semanal con fuentes enlazadas | Artículo dentro de la portada (`#radar`); el Nº 02 salió el 23 nov `[CONFIRMADO: 00-diagnostico.md]` | Resumen semanal del mercado con fuente; útil para citar una noticia |
| «Cómo calculamos» | Sección con el método: depreciación, energía, seguro, neumáticos, mantenimiento, impuestos e ITV `[CONFIRMADO: 00-diagnostico.md]` | Método publicado: se puede citar para explicar de dónde sale una cifra |
| Comparador de coste real (`#calculadora`) | Herramienta gratuita, sin registro | Se enlaza como «calcula tu caso»; ideal para blogs de finanzas personales |
| 396 fichas `/tasar/<modelo>/` | Precio orientativo por año `[CONFIRMADO: 00-diagnostico.md, sitemap]` | Se enlaza una ficha concreta cuando alguien pregunta por un modelo |

Problema común `[CONFIRMADO: plan-90-dias.md, competencia.md]`: tres de los cuatro viven como anclas (`#radar`, `#calculadora`) de una sola página. Un ancla no es una URL que se pueda citar o indexar bien.

### Recursos citables propuestos (elegir 2-3)

1. **Radar con URL propia por número y archivo** (`/radar/`, `/radar/2027-06/`; ya es la tarea 24 de SEO). Cada número: título, fecha, fuentes enlazadas y una frase de resumen citable. Es el único activo que se renueva cada semana, y eso da motivos recurrentes para enlazar. Dueño: Web + SEO.
2. **Índice de depreciación por modelo** (en `plan-90-dias.md` es la tarea 16, `/coches-que-menos-se-deprecian/`; el investigador ya lo trata como el recurso citable principal). Tabla con la pérdida de valor estimada por año, calculada **a partir de las fichas**, con:
   - Método explícito y enlace a «Cómo calculamos».
   - Etiqueta `[ESTIMACIÓN]` visible: «precio orientativo, no es una tasación oficial; no son datos de transacciones reales».
   - Fecha de cálculo y versión, y una nota con los límites (hasta 100.000 km, el estado del coche no se tiene en cuenta).
   - Cada modelo enlaza a su ficha.
   - Un bloque «cómo citar esta tabla» con el texto exacto y la URL.
   - Condición: el investigador valida los datos de origen antes de publicar. Si las fichas no permiten calcular una pérdida por año honesta, no se publica.
3. **`/como-calculamos/` como página propia** (tarea 9 de SEO): método citable que cualquiera puede enlazar al hablar de «cuánto cuesta tener un coche». Es lo más barato de hacer y le da credibilidad a los otros dos.

Prioridad `[OPINIÓN]`: 3 (barato) → 2 (el que más enlaces puede atraer) → 1 (recurrencia).
Todo cambio en la web pasa por Web/CRO en rama `web/*`; un push a `main` necesita el sí del dueño.

---

## 2. Sitios y comunidades donde un enlace puede aportar valor

Todos con `[A REVISAR]`: existencia, actividad y normas se comprueban antes. La columna «Normas» queda en «a revisar» salvo que se indique otra cosa; ninguna se ha podido leer. No se cita ningún dato de personas y no se usan cuentas falsas.

| # | Sitio o tipo | Tipo | Por qué encaja | Normas de autopromoción | Enfoque de aportación |
|---|---|---|---|---|---|
| 1 | Forocoches (secciones de coches, compra-venta de consejos, no el subforo de anuncios) | Foro generalista | Mucha gente pregunta «¿cuánto vale mi coche?» | A revisar (hilo «Normas de uso» fijado) | Responder con el dato y, si procede, citar la ficha. Identificarse como Par Motor |
| 2 | Subreddit de coches en español (a localizar) | Reddit | Preguntas de «qué coche compro» | A revisar (cada subreddit tiene las suyas) | Respuesta completa en el comentario; enlace al final solo si aporta |
| 3 | Subreddit de finanzas personales en español (a localizar) | Reddit | El coste real de un coche es tema de dinero | A revisar | Aportar el desglose de coste mensual con la calculadora como apoyo |
| 4 | Subreddit general de España / dudas de España | Reddit | Preguntas ocasionales sobre comprar un coche | A revisar | Solo si preguntan directamente; sin enlace si el hilo no lo permite |
| 5 | Foros de marca y modelo (a localizar: Seat, Volkswagen, BMW, etc.) | Foro de club | Audiencia muy cualificada, por modelo | A revisar; suelen limitar las firmas y los enlaces | Dato de la ficha del modelo concreto, con método. Ver si el foro tiene sección de valoración |
| 6 | Foros de eléctricos e híbridos (a localizar) | Foro temático | El comparador incluye la energía | A revisar | Comparativa de coste mensual para un caso, con supuestos declarados |
| 7 | Grupos de Facebook de compra de usados (a localizar) | Grupo | Preguntas frecuentes de precio | A revisar; muchos prohíben enlaces | Responder en texto; enlace solo si el administrador lo permite |
| 8 | Meneame (sección motor) | Agregador | Se puede enviar contenido propio si es de interés general | A revisar: suele limitar el envío de la propia web | Solo para el índice de depreciación, si es de interés general; nunca votos de amigos |
| 9 | Blogs de finanzas personales (a localizar) | Blog | «Cuánto cuesta tener un coche» es un clásico | No aplica; se contacta por email (plantilla, sección 4) | Ofrecer la calculadora y el índice como recurso, con datos y método |
| 10 | Newsletters y podcasts de ahorro (a localizar) | Newsletter | Mismo público | No aplica | Mismo enfoque que el 9 |
| 11 | Blogs de compra de usados / consejos de mantenimiento (a localizar) | Blog | Complementan el precio con el coste | No aplica | Dato de depreciación a cambio de mención y fuente |
| 12 | Autoescuelas con web o blog (a localizar) | Autoescuela | Primer coche de alumnos | No aplica | «Tu primer coche» con el asesor; recurso para su blog |
| 13 | Talleres independientes con blog o canal | Taller | Autoridad técnica en averías | No aplica | Datos de coste de mantenimiento; pedir validación del método |
| 14 | Clubes de clásicos y asociaciones (a localizar) | Asociación | Encaje con las fichas de `/historia/` | A revisar | Ficha de historia del modelo como recurso para el club |
| 15 | Creadores de coches de segunda mano en YouTube / TikTok | Creador | Misma audiencia | No aplica | Colaboración (plantilla, sección 4); sin pago |
| 16 | Creadores de finanzas personales | Creador | El coste del coche es un gasto grande | No aplica | Desglose de un caso concreto |
| 17 | Wikis y guías de comunidades de coches | Wiki | Lugar de referencias estables | A revisar; suelen exigir fuentes neutrales | Solo si el contenido es útil sin la marca; el dueño decide |
| 18 | Universidades o asociaciones de consumidores (a localizar) | Institución | Guías de consumo | No aplica | Proponer el método publicado como recurso; sin expectativas de enlace |
| 19 | Directorios de herramientas gratuitas de ahorro (a localizar) | Directorio | Herramienta gratuita y sin registro | A revisar; descartar los de pago o de enlaces cruzados | Alta gratuita, solo en directorios con revisión editorial |
| 20 | Comparadores no competidores de seguros o energía (a localizar) | Comparador | Contenido complementario, no sustituto | No aplica | Cruce de recursos con contrapartida clara, uno a uno |

Criterios para descartar un sitio: pide pago, intercambio masivo de enlaces, no tiene moderación o no tiene relación con el coche o el ahorro. Contar solo sitios reales; los marcados «a localizar» necesitan una búsqueda previa del dueño o del investigador (queda como tarea para el Investigador).

Ritmo `[de 3.5 de estrategia-crecimiento.md]`: máximo 2-3 aportaciones por semana, nunca el mismo texto en dos sitios, y UTM `utm_source=comunidad` (o la del propio sitio) en cada enlace.

---

## 3. Cinco borradores de aportación

Los publica el dueño, desde su cuenta y identificándose como Par Motor. Cada uno se adapta a la pregunta real y se ajusta a las normas del sitio. Los datos entre corchetes se rellenan con los de la ficha en el momento de publicar, no se inventan. Todos incluyen el aviso de precio orientativo.

**A. «¿Cuánto vale mi coche para venderlo?»**
> Depende del año, los km y el estado, así que cualquier cifra es orientativa. Si me dices modelo, año y kilometraje, te cuento lo que sale de la herramienta que hemos hecho en Par Motor [precio orientativo de la ficha, con su rango] y cómo se calcula. Es un precio orientativo, no una tasación oficial: para vender, lo realista es comparar con anuncios parecidos y ajustar por estado. Si te sirve, el cálculo es gratis, sin registro y se hace en tu móvil: [enlace a la ficha del modelo].

**B. «¿Qué coche me compro con X euros?»**
> Antes de fijarte en el precio, mira cuánto te cuesta al mes: seguro, impuestos, ITV, neumáticos y mantenimiento pesan más de lo que parece. Yo trabajo en Par Motor y tenemos un comparador de coste real gratuito donde puedes meter dos modelos y ver la diferencia [enlace a `#calculadora`]. Las cifras son estimaciones y se pueden revisar en «Cómo calculamos» [enlace]. Dime tu presupuesto y uso (km al año) y te digo qué conceptos revisaría primero.

**C. «¿Merece la pena un eléctrico usado?»**
> Depende de los km al año y de dónde cargues. En Par Motor (soy de allí) tenemos un comparador que incluye la energía además de seguro, mantenimiento e impuestos; con tus datos puedes ver la diferencia mensual frente a uno de combustión [enlace]. Son estimaciones, no un ahorro garantizado: la batería y el precio de la luz cambian el resultado. Si quieres, pon aquí tus km y tu tarifa y lo miramos juntos.

**D. «¿Cuánto pierde de valor este modelo?»**
> No tengo un dato de transacciones reales, pero en la ficha de Par Motor hay un precio orientativo por año de este modelo [enlace a la ficha] y el método está publicado [enlace a «Cómo calculamos»]. Es una estimación hasta 100.000 km, no una tasación oficial. Para el caso concreto, los anuncios de coches iguales a los tuyos son el mejor termómetro.

**E. Aportación a un blog o hilo de finanzas: «¿Cuánto te cuesta tu coche?»**
> Un coche rara vez es solo la cuota o el combustible. Con la calculadora gratuita de Par Motor (somos un proyecto independiente, no vendemos ni compramos coches) puedes sumar depreciación, energía, seguro, neumáticos, mantenimiento, impuestos e ITV y ver lo que sale al mes [enlace]. Los números son una estimación y el método está explicado aquí [enlace]. Si ves algún supuesto que no te cuadre, dímelo y lo revisamos.

Reglas comunes: no prometer tasación oficial, oferta de compra, contacto, asesoría personalizada ni suscripción por email; no usar «el único»; si la norma del sitio prohíbe el enlace, se responde sin enlace.

---

## 4. Plantilla de email de colaboración (la envía el dueño, si quiere)

**Asunto:** Datos de coste real y depreciación de [modelo/tema] para tu audiencia (gratis)

> Hola [nombre del blog o creador]:
>
> Soy [nombre], de Par Motor, un proyecto independiente que ofrece un tasador orientativo y un comparador de coste real de coches, gratis, sin registro y sin enviar datos.
>
> He visto tu [vídeo/artículo] sobre [tema concreto] y creo que podría encajar con algo que tenemos: [una tabla de precio por año de los modelos que mencionas / el desglose de coste mensual de un caso / la ficha de historia de ese modelo], con el método publicado y las fuentes.
>
> Te lo ofrezco sin contrapartida económica. Si te resulta útil, puedes usarlo o citarlo [con enlace a la fuente]; y si ves algún error en nuestros datos, me ayudas a corregirlo. Las cifras son orientativas, no tasaciones oficiales.
>
> Si te interesa, te mando el material. Si no, sin problema, gracias por leerlo.
>
> Un saludo,
> [nombre] · Par Motor · [URL]

Reglas: un email por persona, personalizado, sin adjuntos pesados ni peticiones de enlace; si hay contraprestación, se etiqueta según la plataforma; si no hay respuesta, un único recordatorio como máximo. Los emails y nombres de contactos no se guardan en este repositorio público (el dueño los lleva fuera).

---

## 5. KPIs (objetivos a 90 días solo como hipótesis)

| KPI | Fuente | Hoy | Objetivo a 90 días `[HIPÓTESIS sin base: no hay línea base]` |
|---|---|---|---|
| Dominios que enlazan | Search Console → Enlaces (mensual) | Sin datos; sin enlaces externos conocidos `[competencia.md]` | De 0 a 5-10 dominios (revisar a los 30 días) |
| Visitas de referencia | WTSO (fuentes de tráfico), por dominio de origen | Sin datos: la analítica se conectó el 25 nov | Referencias identificables y medidas; la meta de visitas se pone tras 4 semanas de datos |
| Aportaciones publicadas por el dueño | Registro interno sin datos personales | 0 | 20-30, con 2-3 por semana como máximo |
| Resultado por sitio | Enlaces y visitas con UTM por sitio | — | Seguir los 3 sitios con más visitas por aportación y dejar los que no aportan |
| Recursos citables publicados (de la sección 1) | Sitemap | 0 | 2 de 3 `[depende de Web y del sí del dueño]` |

Cualidad antes que cantidad: se descuentan los enlaces de sitios sin relación o de baja calidad, y no se cuenta ninguno comprado o intercambiado de forma masiva. Cualquier cifra de la tabla es objetivo de trabajo, no predicción ni promesa.

---

## 6. Dependencias

| Qué | Quién | Necesita |
|---|---|---|
| Búsqueda y verificación de los sitios «a localizar» y sus normas | Investigador | Encargo del Director |
| URL propia de Radar, `/como-calculamos/` y el índice | Web/CRO + SEO | Rama `web/*` y sí del dueño para publicar |
| Publicar aportaciones y enviar emails | Dueño | Decisión suya, caso a caso |
| Dominio propio (antes de que se acumulen los enlaces) | Dueño | Decisión y gasto suyos (SEO lo recomienda) |
| Medición de referencias | Analista + Web | Analítica activa con la fuente identificada |
