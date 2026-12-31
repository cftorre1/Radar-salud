# Insight 21-dic-2026 · Plan Nacional de Inversiones en Salud 2026-2030

**Titular:** Salud acumula proyectos para 30 años presupuestarios y prioriza modernizar antes que construir
**Bajada:** Según el ministerio, 1.464 iniciativas requieren más de $19.900.000 millones en infraestructura; frente a esa cartera, el plan 2026-2030 prevé evaluar equipamiento y mejoras de lo existente antes de levantar recintos nuevos.

## Selección del tema (noticias del 14 al 20 de diciembre)

| Tesis | Gatillante (7 días) | Cruces | Decisión |
|---|---|---|---|
| Plan de inversiones: cartera de 30 años presupuestarios y regla «equipar antes de construir» | Minsal, 17–18 dic | Hospital del Salvador (Minsal 15 dic, MOP 2015 y 2024), OCDE camas por 1.000 hab., partida 2027 (Minsal 21 oct) | **Elegida**: 4 fuentes independientes, todas abiertas y oficiales salvo Pauta |
| Andes Salud busca el control de Isamédica (Rancagua) | LT/DF 16 dic | consolidación regional de clínicas | Descartada: prensa de pago, sin datos abiertos |
| Suseso: balance de fiscalizaciones de accidentes laborales | Suseso 18 dic | estadísticas Ley 16.744 | Descartada: el comunicado no trae cifras |
| Isapres con casi medio millón de cotizantes menos que en 2019 | DF 17 dic | serie de beneficiarios | Descartada: pago y tema repetido (30-nov) |
| Licencias maternales no rechazables por errores de fecha | Suseso 16 dic | — | Descartada: licencias fue tema del 14-dic |
| Cierre de fondo de salud de LarrainVial por orden de la CMF | DF 16 dic | — | Descartada: pago, caso aislado |

Sin ancla de ficha estadística (`run_weekly_insight_a.py --offline --as-of 2026-12-21`: `no_stats_new_period_in_week`).

## Verificación

- `verify_candidate`: PASS, sin errores ni advertencias. Ensayo de 780 palabras; bajada de 32 palabras; titular de 94 caracteres; 7 fuentes, sin prensa de pago.
- Primera pantalla 390×844 (Playwright con reloj al 22-dic): el primer párrafo empieza en y≈494 px; 1440×900: y≈413 px. Sin rótulos «Oficial»/«Prensa»; nota a pie «a».
- Estimación única: 3.021 / 26.000 × 100 ≈ 12% (alza de camas de la red asistencial hospitalaria), marcada como cálculo de Alicanto.

## Revisión independiente (subagente, 3 rondas)

1. PASS_WITH_CORRECTIONS (3 bloqueos): bajada con universos mezclados (red pública vs OCDE nacional) y sin la idea del titular; titular ambiguo («30 años de presupuesto»); fecha del 17-dic solo respaldada por Pauta. Además 14 correcciones y detalles (atribuciones, 2,5 millones, cobertura OCDE, presupuesto 2027, plazo PSP pendiente, «26 mil»). Todas aplicadas; «exige» se cambió por «prevé» (más fiel a la fuente).
2. PASS_WITH_CORRECTIONS: monto 2027 del cierre, cierre partido, dos extractos literales más, subtítulo «servicio provisorio». Aplicadas.
3. **PASS final.**

Títulos puntuados a ciegas: hecho + tensión 12/20, consecuencia de negocio 14/20, corto con contraste 15/20 (ganador, con «años presupuestarios»).

## Límites conocidos

- El documento completo del plan no estaba publicado al 20-dic; el comunicado lo titula 2026-2030, pero la cita del subsecretario Montt dice 2026–2036.
- No se verificó el estado final del trámite de la Ley de Presupuestos 2027; el 4,7% no se precisa como real o nominal.
- Extractos copiados como fragmentos literales breves (límite de citas de WebFetch para sitios no preaprobados).
