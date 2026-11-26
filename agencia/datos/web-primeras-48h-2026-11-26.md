# Web: primeras 48 h de datos (24-26 nov 2026)

Fuente: Metricool, marca `8158748`, Europe/Madrid, solo lectura, consulta del 26 nov. Con 23 páginas vistas en total, todo es **tendencia, no hecho**.

## 1. Web por día
| Día | Páginas vistas (WTEV01) | Visitas (WTEV02) | Visitantes (WTEV03) | Páginas por visita |
|---|---|---|---|---|
| 24 nov | 11 | 7 | 4 | 1,6 |
| 25 nov | 12 | 10 | 7 | 1,2 |
| 26 nov | sin dato (día en curso, la API no devuelve fila) | sin dato | sin dato | sin dato |
| Total 24-25 | 23 | 17 | 11 (suma de días; puede repetir personas) | 1,35 |

## 2. Fuentes (WTSO, 24-26 nov)
| Fuente | Valor | Nota |
|---|---|---|
| Directo | 22 | |
| l.instagram.com | 1 | Tráfico social, desde Instagram |

Los valores suman 23, igual que las páginas vistas, así que WTSO parece contar páginas vistas y no visitas `[ESTIMACIÓN: coincidencia de totales]`.

## 3. Páginas (WTPA, 24-26 nov)
| Página | Valor |
|---|---|
| /parmotor/ | 22 |
| /parmotor/tasar/seat-leon/ | 1 |

Fichas /tasar/ vistas: 1. No aparece `/parmotor/enlaces/`.

## 4. UTM
- Sin evidencia todavía: ninguna visita llega a `/parmotor/enlaces/` y la fuente solo muestra dominio (`l.instagram.com`, «Directo»). WTSO y WTPA devuelven solo dominio de referencia y ruta, sin parámetros `utm_*`. No se ha visto ningún conector ni métrica de campaña web en esta consulta (no se consultó getAnalyticsAvailableMetrics para eso).
- Para comprobarlo: abrir un enlace con `?utm_source=...` y mirar si WTPA lo muestra con parámetros o si WTSO cambia la fuente.

## 5. Redes (línea base de la semana)
| Red | Seguidores | Última publicación |
|---|---|---|
| Instagram | 0 (IGEV01, 20-25 nov) | sin dato: IGEV37 devuelve null |
| TikTok | 1 (TKEV07, intermitente; null los días 22, 23 y 25) | sin dato: TKPO01/TKPO07 sin filas del 16 al 26 nov |
| YouTube | 0 (YTEV01, 20-25 nov) | sin dato: YTEV04 devuelve null |

La fila del 26 nov llega con valores desplazados (null/0,0); es día en curso y no se interpreta. El 1 de TikTok puede ser la propia cuenta.

## 6. Conclusiones
1. La web recibe unas 10-12 páginas vistas diarias, casi todas a la portada y casi todas directas. Confianza: baja (23 páginas vistas).
2. Instagram ya envía visitas medibles (1 desde l.instagram.com), pero es un solo dato; no sirve para comparar. Confianza: muy baja.
3. El tasador de portada no se mide y /tasar/ solo suma 1 vista; el uso real de la herramienta es «sin medición». UTM y /enlaces/: sin evidencia todavía. Confianza: media en la ausencia de /enlaces/, baja en lo demás.
