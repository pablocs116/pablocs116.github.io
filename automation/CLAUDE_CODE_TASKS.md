# Encargo para Claude Code — pablocs116.github.io
Generado: 2026-12-14 (actualizado 2026-12-24)

## Contexto
`index.html` es un bundle empaquetado (ver <script type="__bundler/manifest"> y <script type="__bundler/template">). Antes de tocar nada, revisa el commit d36baaf (https://github.com/pablocs116/pablocs116.github.io/commit/d36baaf), los commits ee203db y 9712887 (agrupación de "Open Source Contributions" por repo) y a878367 (SAELens #789) como ejemplos de cómo se añadieron entradas anteriormente. Prueba localmente (abre index.html o corre Jekyll) antes de hacer push.

Antes de añadir contribuciones, lee `automation/CONTRIBUTIONS_LAYOUT.md`: define cuándo el diseño de "Open Source Contributions" deja de escalar (umbrales) y cómo proponer el nuevo. Al regenerar este archivo, conserva esta línea.

## Aplicar directo (ya revisado, sin necesidad de preguntar a Pablo)
Nada en esta revisión. (SAELens #789 y TransformerLens #2029 ya constan como aplicados en state.json.)

## Requiere aprobación
- Rediseño de "Open Source Contributions" (umbral 1 de CONTRIBUTIONS_LAYOUT.md). Con TransformerLens #2119 (LFM3, añadida el 2026-12-24) el grupo TransformerLens tiene 6 PRs mayores (>5). Totales: 2 repos, 10 PRs, así que el umbral 2 no salta. La entrada ya está en el sitio con el diseño v1. Propuesta: opción A, mostrar las 3 PRs más recientes por grupo y un botón "Show N more" que despliega el resto, con el contenido completo disponible sin JS. Prototipar en una rama, comprobar a 375 px y en escritorio, y no fusionar hasta que Pablo lo apruebe.

## Necesita confirmación de Pablo antes de aplicar
- SAELens #832 "test: run the tiny-model eval tests on TransformerBridge too" (https://github.com/decoderesearch/SAELens/pull/832, mergeada por chanind). Cambio solo de tests (parametriza 5 tests de tests/test_evals.py para que corran también con TransformerBridge en transformer-lens 4); no toca código de la librería. Las PRs de tests anteriores (#788, #791, TransformerLens #1998) se clasificaron como menores y no se listan. Pregúntale a Pablo antes de añadirla; si dice que sí, iría en el grupo SAELens de "Open Source Contributions".

## No añadir todavía
TransformerLens #1998 (arreglo de un test float32), SAELens #788 (config de tests), SAELens #791 (tests de cache activations runner): contribuciones menores, guardadas en state.json bajo "minor_contributions".
Forks (TransformerLens, pyvene, SAELens): no se listan. (El fork de pyvene está al día con stanfordnlp:main, sin cambios propios en main.)
chemical-J-spaces y TensorTonic-Solutions: rechazados por Pablo, no incluir nunca.

## Al terminar
Actualiza `automation/state.json` marcando "applied" lo que se haya aplicado (si Pablo aprueba SAELens #832, muévela a "known_contributions" con status "applied").
