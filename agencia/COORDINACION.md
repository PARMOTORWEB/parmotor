# Coordinación entre sesiones y chats que trabajan en Par Motor

Última actualización: 26 nov 2026, por el Director General (sesión «Equipo de agentes autónomos para asesoría vehicular»).

## Quién hace qué
| Sesión o chat | Qué lleva | Dónde trabaja |
|---|---|---|
| **Director General + 10 agentes** (esta sesión) | Estrategia, contenido (ideas, verificación, guiones, producción, textos por red), SEO, mejoras de la web en ramas `web/*`, KPI, informes escritos y decisiones | Carpeta `/Users/tomas/PARMOTOR CLAUDE`, rama `agencia` (en GitHub) |
| **Panel de métricas** | Paneles visuales en vivo con Metricool (artifacts «Redes de Par Motor» y «Métricas de la web») | claude.ai (artifacts), sin tocar el repositorio |
| **Agente Director de Eficiencia y Optimización** | Creó el agente de eficiencia y sus reglas (`agencia/eficiencia/`) | Esta misma carpeta (sesión parada) |
| **Par Motor · Informe diario** (tarea programada) | Informe diario a las 9:10 | Esta carpeta |
| **Fábrica de vídeos del dueño** | Monta y sube los vídeos (`herramientas/redes.mjs`, `video.py`) y calibra el tasador cada día | Entorno en la nube del dueño → `main` |
| **Segundo Cerebro** | *Por confirmar con el dueño* | No visible desde esta sesión |

## Para Segundo Cerebro: estado en tres frases
Par Motor tiene una agencia de 10 agentes (más el de eficiencia) que ha entregado auditoría web, competencia, estrategia, plan SEO de 90 días, banco de 60 ideas, 14 guiones con cifras sacadas de las herramientas de la web y el calendario hasta el 28 de diciembre (opción B: las tardes, para la agencia, desde el 15 dic). Ahora mismo se trabaja en el enlazado interno historia↔fichas, en mejoras de las fichas /tasar/ y en la segunda tanda de guiones (29 dic – 4 ene). Antes de investigar, escribir guiones o tocar la web, mira `agencia/ENTREGABLES.md`, `agencia/eficiencia/indice-reutilizable.md` y `agencia/tablero/` para no repetir trabajo, y avisa al Director de lo que vas a hacer.

## Reglas comunes
- Nada sale fuera sin el sí del dueño: publicar, programar en Metricool, push o merge a `main`.
- Las mismas definiciones de métricas para todos: `agencia/datos/cuadro-de-mando.md`.
- Ningún archivo ajeno se reescribe entero: se edita o se añade.
- Antes de cualquier push se comprueba el destino. Las ramas `web/*` se crean sin destino de subida.
