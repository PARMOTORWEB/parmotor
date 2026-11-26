# Cambios web SEO: enlazado historia → tasar (Ola A, 26 nov 2026)

Rama `web/seo-historia` (sin upstream, sin push). Commit `331ba09`.

## Qué cambió
- 7 fichas `/historia/<x>/` que tenían ficha de precio equivalente sin enlazar ahora llevan CTA a su `/tasar/<slug>/` (además del `#tasador` de la cabecera).
  Los 7 slugs existen en `sitemap.xml` [CONFIRMADO: grep local].
  - Mismo modelo: `mini` → `mini-mini-3-y-5-puertas`, `renault-5` → `renault-renault-5`, `range-rover` → `land-rover-range-rover`.
  - Modelo relacionado (el clásico no tiene ficha): `toyota-supra-mk4` → `toyota-gr-supra`, `volkswagen-escarabajo` → `volkswagen-beetle`, `bmw-m3-e30` → `bmw-serie-3`, `nissan-skyline-gt-r-r32` → `nissan-gt-r`. El texto lo dice con honestidad: «El X es un clásico y no tiene ficha propia. Mira lo que cuesta hoy el Y».
- `historia/enlaces.json`: 7 entradas añadidas (lo usa el enlace de vuelta de /tasar/).
- `herramientas/generar-historia.py`: nuevo diccionario `OVERRIDES` (validado contra `MODELOS`) y texto del CTA para modelos relacionados.
- Fichas tocadas: 7 HTML (1 línea cada una) + enlaces.json + generador.
- Resultado: fichas de curiosidades con enlace a ficha de precio pasan de 17 a 24. Con las 9 páginas de marca, que enlazan solo a `/tasar/` (índice), el total comparable al «26» del plan pasa a 33.

## Regeneración
NO se regeneró: el checkout parcial no tiene `tasar/`, y el generador lo necesita (`MODELOS`). Se aplicó el cambio con un script de reemplazo acotado (una sola cadena por HTML, `assert` de una única coincidencia). El generador queda alineado; en un clon completo, `python3 -I herramientas/generar-historia.py` y `git diff --stat` deberían dar solo estos 7 HTML (comprobar antes de fusionar).

## Pendiente, fuera de esta ola
- Otras equivalencias dudosas que NO se enlazaron (decide el Investigador): `toyota-ae86` → `toyota-gt86-y-gr86`, `datsun-240z` → `nissan-370z-y-z` (sucesores espirituales, no el mismo coche), `ford-gt40`, `citroen-2cv` y `lancia-stratos` → `lancia-delta` (no equivalentes). El resto de clásicos no tiene ficha de precio.
- Las 9 páginas `historia-de-<marca>` enlazan solo a `/tasar/`: acción Q1 nº 5 (enlazar a las fichas de la marca).
- El enlace de vuelta en `/tasar/` lo hace Web/CRO en su rama.

## Datos estructurados (propuesta, no implementada)
Las fichas de historia ya tienen `Article` + `BreadcrumbList` + `ImageObject` (muestra de 3 [CONFIRMADO en el diagnóstico]; no se han revisado las 63). Propuestas:
1. Añadir `BreadcrumbList` y `CollectionPage`/`ItemList` al índice `/historia/` (hoy sin ninguno).
2. Revisar las 9 páginas de marca con la misma muestra.
3. Si algún día se añade el enlace a la ficha de precio, se puede citar en `Article.about` o `mentions` (opcional, bajo impacto).

## Cómo probar
`cd .worktrees/web-seo-historia && python3 -m http.server 8765`, luego `curl -s localhost:8765/historia/mini/ | grep -o 'href="../../tasar/[^"]*"'`. Hecho con mini, bmw-m3-e30 y toyota-supra-mk4 (enlaces correctos); los 7 slugs verificados contra el sitemap.

## Para publicar
Requiere el sí del dueño en el chat: fusionar `web/seo-historia` con `main` (publica la web). Sin sí, no hay push ni merge.

## Revisión del Director (26 nov 2026)
- El Mini clásico y el Renault 5 de los 70 **no son el mismo coche** que las fichas `/tasar/` del MINI actual y del R5 eléctrico (Web/CRO llegó a la misma conclusión). Los botones de esas dos fichas dicen ahora «¿Y el MINI actual? Su precio de segunda mano →» y «¿Y el Renault 5 actual? Su precio de segunda mano →» (commit 22e7d7c).
- **Ojo:** el generador construye el texto del botón con una plantilla genérica. Si se regenera `/historia/`, hay que añadir esta excepción al generador o volver a aplicarla.
