# Insight del lunes 14-dic-2026: licencias médicas × salud mental × fiscalización × gasto en subsidios

Publicado en `editorial_approved.json` (formato v2, ancla 2026-12-14, vence 2026-12-21). El insight del 30-nov (isapres) quedó en `archive/2026-11-30.json`.
Redactor: Claude (corrida programada del domingo 13-dic). Revisión independiente: subagente revisor, 4 rondas (PASS final en las rondas 3 y 4).

## Ancla estadística
`run_weekly_insight_a.py --offline --as-of 2026-12-14`: `no_stats_new_period_in_week`. Tema normal, sin `stats_anchor`.

## Tesis evaluadas (noticias del 7 al 13-dic)

| # | Tesis | Gatillante | Cruces | Resultado |
|---|---|---|---|---|
| 1 | **La baja de licencias médicas se concentra en salud mental, que sigue siendo la primera causa** | Suseso, 7-dic (octubre −14%; enero–octubre −13,1%) | Informe mensual de la Suseso (cuadros 6, 7 y 8: diagnósticos, rechazos, pendientes), informe anual 2025 (8.051.261 → 7.016.470), Suseso de julio (peso de salud mental 34,2% → 29,8%), Contraloría vía El Mostrador (25.078 funcionarios, 35.585 licencias), Superintendencia de Salud (costo en licencias de isapres −23%), gasto en subsidios estimado por la Suseso ($556 mil millones) | **Elegida** |
| 2 | Estándares de información en salud v4.0 (Norma Técnica aprobada el 9-dic) e interoperabilidad | Diario Oficial, 9-dic | — | Descartada: sin cifras verificables de adopción esta semana (evaluada por título) |
| 3 | Nueva norma de vigilancia de tos convulsiva | Diario Oficial, 11-dic | — | Descartada: no verificamos datos de casos recientes (evaluada por título) |
| 4 | Medidas por el brote de ébola Bundibugyo | Diario Oficial, 9-dic | — | Descartada: sin exposición local cuantificable |
| 5 | Nuevo Superintendente de Salud | Diario Oficial, 10-dic | — | Descartada: nombramiento sin datos para cruzar; isapres fue el tema del 30-nov |
| 6 | Isapres suben su fuerza de ventas al mayor nivel en 5 años | La Tercera, 9-dic | — | Descartada: prensa de pago (solo título) y tema de isapres reciente |

Temas de las últimas 4 semanas: isapres (30-nov), trasplantes (23-nov), natalidad (16-nov); candidato no publicado del 7-dic: bariátricas en Fonasa. Licencias y salud mental no se repiten; la única cifra compartida con el 30-nov (23% en isapres) se declara en el texto («como contamos el 30 de noviembre»).

Por qué la 1: es un dato oficial de la semana con una lectura no obvia. El titular de la Suseso habla de una caída general; el cuadro 7 muestra que el 55,8% de esa caída (estimación Alicanto, un mismo universo) viene de trastornos mentales, que siguen siendo la primera causa. Los rechazos casi no cambian, así que la baja está sobre todo en la emisión; y la propia Suseso advierte que fiscalizar no debe significar restringir reposos.

## Titular (3 candidatos, revisor ciego)
Hecho + tensión 17/20; corto con contraste 16/20; consecuencia de negocio 14/20 («ahorra» exagera un menor gasto estimado y la bajada pasaba a otra idea). Ganó hecho + tensión.

## Verificación
`verify_candidate(weekly, candidates/2026-12-14-licencias-evidence.json, 2026-12-14)`: PASS sin errores ni advertencias. Ensayo de 858 palabras; bajada de 28 palabras en una oración; titular de 74 caracteres; 6 fuentes. Pantalla 390×844 (Chromium local, reloj al 15-dic): el primer párrafo empieza en y≈441 px. Los gráficos pasaron de pares de barras a barras simples porque en el celular las leyendas y etiquetas se superponían.

`free_value.json` se regeneró con fecha de corte 14-dic: hoy domingo no había insight vigente (el del 30-nov venció el 7-dic) y la web filtra por fecha en el navegador, así que el nuevo se muestra recién el lunes.

## Revisión independiente
- Ronda 1 (PASS_WITH_CORRECTIONS, 2 bloqueantes): «se emitieron» sobre cifras de licencias pronunciadas; lectura de rechazos sin los 48.487 pendientes ni el alza del rechazo final (6,1% → 6,9%), con un subtítulo que presentaba la inferencia como hecho; cierre que vigilaba algo ya ocurrido; faltaba la frase de julio que vincula la baja con la fiscalización; cita del superintendente recortada; cifras de isapres repetidas del 30-nov y fecha de la fuente no confirmada; una cifra sin atribución. Todo aplicado.
- Ronda 2 (PASS_WITH_CORRECTIONS): advertencia de la Suseso de que la tasa de rechazo final puede cambiar por apelaciones; «se tramitaron» en vez de «las aseguradoras se pronunciaron» (en Fonasa resuelve la COMPIN). Aplicado.
- Ronda 3: PASS. Ronda 4 (solo gráficos): PASS.

## Límites conocidos
- La página de la Superintendencia de Salud del primer trimestre no abrió para el revisor; el 23% está corroborado por prensa (BioBioChile, 7-jul) y por el paquete verificado del 30-nov. Se quitó la fecha «15 jun» de la etiqueta porque la prensa la publicó el 7-jul.
- Del PDF mensual solo se leyó completa la primera parte (hasta el cuadro 10). La asignación de columnas de la fila «Pendiente de resolución» (38 y 48.487) se confirmó por suma de las demás filas del cuadro 8.
- El revisor no confirmó letra por letra la frase de El Mostrador «y trabajadores de entidades financiadas con fondos públicos»; el número 25.078 sí.
- La ley que aumentó las sanciones no se nombra: el informe de la Suseso no la nombra y la página de bcn.cl no cargó en esta corrida.
- Localmente, `tests/test_weekly_insight_stats_anchor.py` (10 fallas) y `tests/test_weekly_freshness.py` (sin el paquete `openai`) fallan igual en `origin/staging` sin cambios; se dejan al CI.
