# Cifras de la tanda 2 (29 dic – 4 ene), calculadas por el Director el 26-11-2026

Todas son **[ESTIMACIÓN Par Motor]**, sacadas de la web publicada el 26-11 (motor de `origin/main`, calibración «Precios del 26/11… MARKET 1,09»). **Se recalculan el día de grabación.**

| Idea | Cifra | Valor | Cómo |
|---|---|---|---|
| 06 · RAV4 híbrido a 5 años | RAV4 V 2.5 Hybrid 218 CV, 2021, 80.000 km (km normales) | **26.700 €**. Costaba 36.000 € nuevo: conserva el **74 %** (pierde 9.300 €). AWD 222 CV: 28.900 € de 39.000 € | `herramientas-agencia/tasador.py`. No usar el RAV4 VI (2026): la ficha lo da por encima del precio de nuevo |
| 44 · Kona eléctrico de 3 años | Kona II Eléctrico 156 CV | Nuevo (2026, 5.000 km): **33.300 €** · de 3 años (2023, 50.000 km): **24.800 €** → **−8.500 € (−26 %)** para el primer dueño. Kona I 64 kWh 2023: 27.400 € | Réplica del tasador. Ojo (verificación): en la ficha, el eléctrico usado cuesta más que el gasolina |
| 50 · Octavia de 2019 | Octavia III, 2019, 100.000 km | 1.0 TSI 115 CV: **12.200 €** · 1.5 TSI 150 CV: **14.700 €** · 2.0 TDI 150 CV: **17.300 €** · RS 2.0 TDI: 20.600 € | Réplica del tasador |
| 15 · Model 3 frente a Serie 3 | 2022, 60.000 km cada uno | Model 3 SR+ RWD 283 CV: **485 €/mes** · 320i 184 CV: **604 €/mes** · 330i 258 CV: **729 €/mes**. Corte con el 320i: el Model 3 sigue siendo más barato hasta unos **0,73 €/kWh** | Comparador real: 4 años, 15.000 km/año, conductor de 30 años o más, kWh a 0,15 €, gasolina 95 a 1,55 €/l y 98 a 1,73 €/l (valores por defecto), y precio de compra del tasador (29.700 / 30.400 / 35.400 €). Corte = 0,15 + (28.988 − 23.265) / (60.000 × 16,4 / 100) |
| 19 · SUV por menos de 15.000 € | Asesor: 15.000 € (el deslizador va en saltos de 500 €), «SUV pequeño» + «SUV mediano o grande» | **84 modelos · 105 generaciones · 467 motores**. Tres primeras tarjetas («Más coche por tu dinero»): SsangYong Tivoli 1.6 128 CV (15.000 €, ≈398 €/mes) · Kia Stonic 1.4 100 CV (15.000 €, ≈377 €/mes) · MG ZS 1.0 T-GDI 111 CV (14.900 €, ≈397 €/mes) | Asesor real. **La verificación decía que el asesor no admite 15.000 €; es un error: los botones rápidos son 8/12/20/30/50 mil, pero el deslizador sí lo permite** |
| 29 y 32 | — | Sin cifras de herramienta. Los datos legales de la 32 están en `investigacion/2026-W53-verificacion-tanda2.md` | — |

## Pendientes resueltos por el Director (26-11)
- **19 · qué incluye el «€/mes» del asesor:** el coste total de tener el coche **4 años** dividido entre 48: depreciación + energía + seguro + mantenimiento + neumáticos + impuestos e ITV, con los km/año del asesor (15.000 por defecto) y los precios de carburante del comparador (función `monthCost` de `index.html`). Locución válida: «lo que te costaría al mes, contando todo».
- **15 · comparador:** ya operado a mano por el Director con los dos modelos (ver la tabla de arriba). No queda pendiente.
- Los 7 `.guion.json` validados como JSON el 26-11.
- **15 · carburante del Serie 3:** el comparador usa gasolina 95 (1,55 €/l) en coches de menos de 200 CV, como el 320i de 184 CV, y 98 (1,73 €/l) desde 200 CV, como el 330i de 258 CV (función `estimate` de `index.html`).
