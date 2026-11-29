# Insight del lunes 30-nov-2026: isapres × licencias médicas × precios × deuda con afiliados

Publicado en `editorial_approved.json` (formato v2, ancla 2026-11-30, vence 2026-12-07). El insight del 23-nov (trasplantes) quedó en `archive/2026-11-23.json`.
Redactor: Claude (corrida programada del domingo 29-nov). Revisión independiente: subagente revisor, 3 rondas (PASS final en la ronda 3).

## Ancla estadística
`run_weekly_insight_a.py --offline --as-of 2026-11-30`: `no_stats_new_period_in_week`. Tema normal, sin `stats_anchor`.

## Tesis evaluadas (noticias del 23 al 29-nov)

| # | Tesis | Gatillante | Cruces | Resultado |
|---|---|---|---|---|
| 1 | **Las isapres ganaron en el semestre, pero toda la utilidad se hizo entre enero y marzo; entre abril y junio el sistema perdió** | Superintendencia de Salud, 26-nov ($32.794 millones entre enero y junio) | Primer trimestre de la SIS ($34.091 millones; licencias −23%), balance 2025 de la SIS (licencias −13,6% nominal), techo de precios APB 2026 (3,5%: prestaciones +9,1%, licencias −11,6%), restitución por tablas de factores (21,2% pagado al 30-jun; Ley 21.674 impide retirar utilidades), cartera de beneficiarios 2019–2025, El Dínamo (7 abiertas por trimestre) | **Elegida** |
| 2 | Proyecto que regula la venta de medicamentos y sanciona su venta ilegal | Senado, 24 y 25-nov (despacho) | — | Descartada: hito de tramitación sin datos de mercado verificables esta semana |
| 3 | Calor laboral: medidas de SUSESO | SUSESO, 27-nov | — | Descartada: orientación sin cifras de impacto |
| 4 | Término anticipado del contrato del Hospital de Linares | Minsal, 24-nov | — | Descartada: sin cifras de inversión ni plazos verificables para cruzar |
| 5 | Clínica Las Condes vuelve a utilidades; inversión de US$ 20 millones en centro de salud regional | Diario Financiero, 25 y 26-nov | — | Descartada: prensa de pago, solo títulos públicos |

Temas de las últimas 4 semanas: trasplantes (23-nov), natalidad (16-nov), residencias (9-nov), sarampión (2-nov). Isapres no se repite.

Por qué la 1: es un hecho oficial de la semana con una lectura no obvia. El titular de la Superintendencia muestra una ganancia, pero la resta con la utilidad del primer trimestre revela un segundo trimestre en pérdida; el ahorro en licencias del primer trimestre (más de $45.000 millones) supera toda la utilidad; esa misma baja en licencias pesó en el techo de precios de 2026, y la deuda con afiliados impide repartir las ganancias.

## Titular (3 candidatos, revisor ciego)
Corto con contraste 17/20; hecho + tensión 15/20; consecuencia de negocio 13/20 («sostiene» afirma una causa más fuerte que el «explicaría» de la fuente). Ganó el corto con contraste; «invierno» pasó a «otoño» por precisión (abril a junio).

## Verificación
`verify_candidate(weekly, candidates/2026-11-30-isapres-evidence.json, 2026-11-30)`: PASS sin errores ni advertencias. Ensayo de 745 palabras; bajada de una oración (32 palabras); titular de 45 caracteres. Pantalla 390×844 (Chromium local, reloj al 1-dic): el primer párrafo empieza en y≈381 px; el gráfico de beneficiarios pasó de columnas a barras porque las etiquetas de 7 dígitos se montaban en el celular.

## Revisión independiente
- Ronda 1 (PASS_WITH_CORRECTIONS): bajada con causalidad implícita (temporada de enfermedades respiratorias) y repetición del titular; «el mismo ahorro frenó el alza de precios» atribuía al índice de marzo el ahorro del primer trimestre de 2026; fecha del 21,2% (30-jun, no agosto); atribución de la prohibición a la ley; cambio a título C. Todo aplicado.
- Ronda 2 (PASS_WITH_CORRECTIONS): «invierno» en el cierre contradecía «otoño». Aplicado.
- Ronda 3: PASS, sin correcciones pendientes.

## Límites conocidos
- Del comunicado del 26-nov solo se leyó el título y la bajada (listado de noticias y portada de la Superintendencia): la página completa pidió un permiso que no se pudo responder en una corrida desatendida. Las cifras de ingresos y costos del segundo trimestre que resumió el radar no se usan.
- La pérdida de abril a junio ($1.297 millones) es una estimación: resultado de enero a junio menos utilidad de enero a marzo publicada en junio; puede variar si esa cifra se corrigió (la página muestra una modificación del 15-jul). El Dínamo informa el mismo signo para las 7 isapres abiertas.
- La página del primer trimestre tiene una dirección con el nombre de otra noticia («la-posta-central…»), pero su contenido es el comunicado de resultados del 15-jun.
- `insights.json` y la página para compartir del 30-nov no se incluyen: los genera la exportación diaria cuando el insight entra en vigencia. `free_value.json` sigue sirviendo el 23-nov hasta el lunes.
- Localmente, `tests/test_weekly_insight_stats_anchor.py` falla igual en `origin/staging` sin cambios (entorno sin el paquete `openai`); se deja al CI.
