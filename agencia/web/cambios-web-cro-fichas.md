# Cambios web CRO, ola A: fichas /tasar/ (26 nov 2026)

Rama `web/cro-fichas` (sin upstream, sin push), worktree `.worktrees/web-cro-fichas`. Nada publicado.

## Commits
| Commit | Contenido |
|---|---|
| `0bd534d` | 396 fichas + `generar-modelos.mjs`: propuestas 8 y 14 |
| `2392ac7` | Enlace tasar -> historia (Range Rover) + alias en `generar-historia.py` |
| `296dfad` | Índice `/tasar/`: buscador y saltos a marca (propuesta 13) + generador |

## 1. Propuesta 8
- El botón ya no fuerza `y=2026`. Lleva el **año central de la generación más reciente** (p. ej. León: 2023; la media de `y0` e `y1`, con `hoy`=2026). Motivo: un coche de 2026 casi no existe de segunda mano y el tasador, sin `y`, arrastraría el año del modelo anterior (2014 si existe), que es arbitrario. Es una heurística, no un dato de ventas [OPINIÓN]. Se puede sustituir por el año más vendido cuando el analista lo tenga.
- Solo 1 ficha conserva `y=2026` (generación de un solo año; su año central es 2026).
- Bajo el botón: «¿Cómo calculamos este precio?» -> `../../#metodo` + «Precio orientativo, no es una tasación oficial.» **El ancla real es `#metodo`** (`<section id="metodo">`, index.html l. 858); `#como` no existe.

## 2. Historia desde las fichas
Ya había 17 fichas enlazadas (generador automático). Revisé los 53 artículos «4 cosas…» contra las fichas: solo **1 equivalencia nueva y segura**, `land-rover-range-rover` -> `/historia/range-rover/` (en sitemap). Lo hace el alias en `generar-historia.py` (`ALIAS`), que regenerará `historia/enlaces.json`. Sin tocar `historia/`. Total ahora: 18 fichas con enlace; las 18 URLs verificadas contra `sitemap.xml`.
Descartadas a propósito (no son el mismo coche): Renault 5 (ficha = solo 5 E-Tech 2024), Mini (ficha 2001-hoy, el artículo es el original), VW Escarabajo vs Beetle, Nissan GT-R (R35) vs Skyline R32, GR Supra vs MK4, GR86 vs AE86. Texto usado: el de las demás fichas («Historia y curiosidades» + «4 cosas que no sabías del Range Rover»).

## 3. Propuesta 14 (solo fichas)
- Migas en `<nav aria-label>` con `aria-current="page"`.
- `<th scope="col">`; cada tabla con scroll en `role="region"` + `aria-label` + `tabindex=0` (se puede desplazar con teclado).
- Imagen principal con `fetchpriority="high"` (ya no era lazy).
- Pendiente (fuera de fichas, en `index.html`): `#tStL`/`#ageL` siguen siendo `<label>` sin control (el `role=group`, `aria-labelledby` y `aria-pressed` ya existen). No tocado por el alcance.
- No hice enlace «saltar al contenido» ni caption porque requieren CSS en `assets/modelos.css`, que no está en este checkout.

## 4. Propuesta 13: buscador en `/tasar/`
- Sin JS: se ve la lista entera, igual que antes, más una lista de saltos `#marca` (41 marcas). El formulario viene `hidden`.
- Con JS (14 líneas inline, sin librerías, sin enviar nada): aparece «Busca tu modelo», filtra por marca+modelo ignorando mayúsculas y tildes («leon», «seat leon»), oculta marcas vacías y anuncia el resultado con `role=status` / `aria-live`. Estilos en un `<style>` del `<head>` del índice (parámetro nuevo `head` de `pagina()`).
- JS comprobado solo por sintaxis y normalización con `jsc` (no hay navegador ni node en este equipo). Falta una prueba manual en móvil.

## Fichas tocadas
396 fichas + `tasar/index.html` (+ 3 archivos de `herramientas/`: generador, ya cambiado). Diff por ficha: ~11 líneas (migas, imagen, botón+nota, tablas). Verificado con `git diff` en seat-leon; las 396 aplican el mismo script (con aserciones de coincidencia exacta).

## Cómo probar
```
mkdir /tmp/srv && ln -s "<worktree>" /tmp/srv/parmotor && cd /tmp/srv && python3 -m http.server 8765
# http://localhost:8765/parmotor/tasar/  y  /parmotor/tasar/seat-leon/
```
Hecho: 396 fichas + índice responden 200; todos los `#metodo` presentes; enlaces a historia en sitemap. Nota: en el worktree no está `assets/`, así que sin estilos; para ver el diseño conviene probar con la copia completa.

## Riesgos y sí del dueño
- Necesita **sí del dueño** para merge a `main` (publica la web). Sin cambios de privacidad (nada recoge datos).
- **Regenerar con node**: `node herramientas/generar-modelos.mjs` debería dar el mismo HTML. No se pudo ejecutar; si el resultado difiere, prevalece el generador (comparar con `git diff`). Primero ejecutar `generar-historia.py` (requiere `historia/`).
- La hipótesis de la propuesta 8 se mide con `tasador_resultado` por ficha; hoy sin medición (propuesta 7).
