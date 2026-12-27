# Insight 28-dic-2026 · Mapocho: revisión editorial

**Titular:** El cierre de bocatomas del Mapocho alcanza a 432 pequeños agricultores de Indap
**Bajada:** Salud mantiene cerradas 18 de 19 tomas de riego mientras no mejore la calidad del agua, aunque asegura que el agua potable es 100% segura.
**Palabras del ensayo:** 856 · **Fuentes:** 8 (3 oficiales: Minsal ×2, Cámara; 5 de prensa abierta) · **Estimaciones:** 1 (142/410 hectáreas)

## Tesis evaluadas (noticias del 21 al 27 de diciembre)

1. **Elegida: Mapocho / Los Bronces.** Minsal restringe la venta de lechugas regadas por surcos (24-dic) dos días después de asegurar en el Senado que el agua potable y los alimentos son seguros (22-dic). Cruce: Minsal (muestras, bocatomas, sumarios, vigilancia ETA), Cámara (Sernageomin, Minagri), catastro de Indap, mediciones de manganeso del Gobierno de Santiago, cargos de la SMA. Es la noticia sanitaria más grande de la semana y tiene consecuencia de negocio concreta (pequeña agricultura, sanitarias, minera).
2. Isapres contra la Superintendencia (Res. Ex. IF/N°14842 rechaza recursos de 3 isapres contra la Circular IF/N°540; impugnación del deducible CAEC según DF; circulares 546–548). Descartada: el tema isapres se trató el 30-nov y la nota de DF es de pago.
3. Garantías GES de oportunidad en el sector público con enfoque de género (Superintendencia, 22-dic). Descartada: el informe no se pudo leer (permiso de lectura no respondido en una corrida desatendida).
4. SUSESO: Circular 3940 sobre accidentes graves y fatales (vigente el 1-ene-2027) y $1.884 millones en proyectos de investigación. Descartada por la misma razón: las páginas no se pudieron leer.
5. Fonasa delega en directores zonales las sanciones a prestadores de la Modalidad Libre Elección (Res. 1G/242). Descartada: una sola fuente, sin datos que cruzar.

## Verificación

- `verify_candidate(weekly, evidence, 2026-12-28)`: PASS, sin errores ni advertencias.
- Revisión independiente (subagente, 3 rondas; abrió las 8 páginas):
  - Ronda 1, PASS_WITH_CORRECTIONS: la bajada ligaba la lechuga con las descargas (el Minsal dice que no hay certeza de que el cobre provenga del riego con agua del Mapocho) y encadenaba dos hechos; gráfico con proporción fuera de una estimación; 10 correcciones de atribución, universo y redacción. Todas aplicadas.
  - Ronda 2, PASS_WITH_CORRECTIONS: «El origen» precisado; «no hay ningún paciente» → «no ha reportado ningún paciente». Aplicadas.
  - Ronda 3: **PASS**.
- Títulos a ciegas: Z (consecuencia de negocio) 16/20, X (corto con contraste) 14/20, Y (hecho + tensión) 13/20.

## Límites

- Extractos de prensa y del Minsal: fragmentos literales de hasta 125 caracteres (política de WebFetch para páginas no preaprobadas).
- Manganeso: agua del río, estudio del Gobierno de Santiago (4-dic) citado por El Desconcierto; NCh 1333 se usa como referencia del medio.
- La cifra de cerca de 2.000 afectados es del gremio, no verificada.
- No se pudieron leer senado.cl ni radioagricultura.cl; La Tercera, Emol y DF son de pago y no se usan.
- Revisor y redactor son el mismo modelo (claude-opus-5-5) en subagentes separados.
