# Insight del lunes 7-dic-2026: cirugías bariátricas y de abdomen flácido × gasto PAD de Fonasa × presupuesto × semaglutida

**NO PUBLICADO.** Candidato en `candidates/2026-12-07-bariatrica.json` (formato v2, ancla 2026-12-07). `editorial_approved.json` sigue con el insight del 30-nov, que vence el lunes 7-dic: desde ese día la web no muestra insight (falla cerrada) hasta que se publique uno nuevo.

## Por qué no se publicó
1. **Política de prensa de pago (bloqueante).** `config/paywalled_press.json` (Dirección, 28-oct) trata todo `latercera.com` como prensa de pago: solo se pueden usar el título y la bajada públicos. El ensayo usa el cuerpo de la nota del 2-dic (34% y 37% del gasto PAD, 98% por libre elección, citas de César Oyarzo y Francisco León, cifras del estudio de EFKT) y de la nota del 21-oct (precio de Ozempic, cinco productos en evaluación). En el CI, `tests/test_paywall_rights_v2_20261028.py::test_weekly_outputs_carry_only_public_or_reviewed_text[editorial_approved.json]` falla: `redact_public_payload` vacía el cuerpo, la bajada y el teaser. La nota se leyó completa sin muro, pero la regla de Dirección cubre el dominio entero. Ni la verificación determinista ni la revisión independiente revisaron esta política; la detectó el CI.
2. **CI de staging rojo en la base.** `qa / staging` (18 pruebas Playwright: Datos, ficha F1, tarjetas) y `qa / tests` (81 pytest: `test_stats_fichas`, `test_stats_ficha_f1_yoy_f2_margin`, `test_weekly_insight_stats_anchor`, `test_provider_newsroom_repairs`) fallan igual en la corrida «Alicanto staging preview» del 6-dic sobre `33c9f152`, y «staging preview» está en rojo desde el 24-nov. Ningún PR puede quedar verde hasta arreglar eso; no es parte de este cambio.

Para publicarlo haría falta una de dos: (a) una revisión de derechos (`rights_review`) aprobada por un QA independiente, fijada al texto exacto, o una excepción de Dirección para esta nota; o (b) rehacerlo con fuentes abiertas (Fonasa, Minsal, Dipres) que publiquen las mismas cifras. Con solo el título y la bajada de La Tercera el ensayo pierde su dato central.
Redactor: Claude (corrida programada del domingo 6-dic). Revisión independiente: subagente revisor, 3 rondas (PASS final en la ronda 3).

## Ancla estadística
`run_weekly_insight_a.py --offline --as-of 2026-12-07`: `no_stats_new_period_in_week`. Tema normal, sin `stats_anchor`. El selector del radar también puso primera la nota de La Tercera del 2-dic.

## Tesis evaluadas (noticias del 30-nov al 6-dic)

| # | Tesis | Gatillante | Cruces | Resultado |
|---|---|---|---|---|
| 1 | **Las cirugías bariátricas y de abdomen flácido ya son 37% del gasto PAD de Fonasa, y el asegurador aún no ha podido seguir sus resultados** | La Tercera, 2-dic (datos de Fonasa, director de Fonasa, estudio EFKT) | Proyecto de Ley de Presupuestos 2026 (Dipres: informes trimestrales de cirugías bariátricas y listas de espera; informe de costos y beneficios en marzo de 2026), aranceles PAD 2024–2026 (Minsal vía 24horas; Meganoticias), primer genérico de Ozempic y precio en farmacias (La Tercera, 21-oct), ENS 2016-2017 (Minsal, 74,2%) | **Elegida** |
| 2 | Plan Nacional de Resistencia a los Antimicrobianos 2026–2030 | Minsal, 4-dic | — | Descartada: borrador sin metas, presupuesto ni cifras publicadas |
| 3 | Isapres suman más suscripciones que desafiliaciones; Patria entra al directorio de Help | Diario Financiero 1 y 3-dic; estadísticas SIS 3-dic | — | Descartada: isapres fue el tema del 30-nov; DF es de pago |
| 4 | SUSESO sanciona a emisores de licencias (97 oficios en 90 días) | SUSESO, 30-nov | — | Descartada: sin serie comparable para cruzar esta semana; licencias ya pesó en el 30-nov |
| 5 | Revés municipal al centro de salud mental de Clínica Alemana | Diario Financiero, 2-dic | — | Descartada: prensa de pago, solo título público |

Temas de las últimas 4 semanas: isapres (30-nov), trasplantes (23-nov), natalidad (16-nov), residencias (9-nov). Obesidad/PAD no se repite.

Por qué la 1: cruza un dato de gasto (34% → 37% del PAD) con la admisión del propio director de Fonasa, con lo que ya pedía el presupuesto y con la economía de la alternativa farmacológica. Aporta además una corrección útil: el 39% del título de La Tercera se refiere, en el cuerpo, a las operaciones de abdomen flácido, no a las bariátricas.

## Titular (3 candidatos, revisor ciego)
Hecho + tensión 16/20; corto con contraste 15/20; consecuencia de negocio 13/20 (bajada que encadenaba normas de Fonasa y un estudio privado). Ganó hecho + tensión; la bajada se corrigió a una sola idea en la ronda 1.

## Verificación
`verify_candidate(weekly, candidates/2026-12-07-bariatrica-evidence.json, 2026-12-07)`: PASS sin errores ni advertencias. Ensayo de 824 palabras; bajada de una oración (23 palabras); titular de 76 caracteres. Pantalla 390×844 (Chromium local, reloj al 8-dic): el primer párrafo empieza en y≈373 px; sin desborde horizontal; una nota al pie (a).

## Revisión independiente
- Ronda 1 (FAIL): bajada con dos hechos sin conexión demostrada; titular impreciso («cirugías por obesidad»); estimación sin advertir copago ni dosis en el texto; tres inferencias presentadas como hecho; proyecto de presupuestos en presente y con destinatarios imprecisos; 34%/37% atribuidos a Fonasa sin que la nota lo diga; normas atribuidas a Oyarzo sin marca de hablante. Todo aplicado.
- Ronda 2 (PASS_WITH_CORRECTIONS): «la que más crece» sin respaldo; título del gráfico; un límite del método; cierre y subtítulo categóricos. Aplicado.
- Ronda 3: PASS, sin correcciones pendientes.

## Límites conocidos (del candidato)
- Extractos copiados con WebFetch en fragmentos de hasta 125 caracteres; la cita de Oyarzo une dos fragmentos contiguos (el revisor confirmó que es una sola cita continua en la página).
- Las páginas de cobertura de Fonasa (bypass, manga, adjuntos) devolvieron error; los aranceles vienen de prensa que cita al Minsal (2024–2025) y de Meganoticias (2026).
- El PDF de Dipres es el proyecto de Ley de Presupuestos 2026; no se verificó el texto de la ley aprobada ni si los informes se entregaron.
- `web/data/free_value.json` no se modifica: al no publicarse, se mantiene el de `staging`.
- Localmente, `tests/test_weekly_freshness.py` y `tests/test_weekly_insight_stats_anchor.py` no cargan (entorno sin el paquete `openai`); se dejan al CI.
