# Encargo para Claude Code — pablocs116.github.io
Generado: 2026-12-24

## Contexto
`index.html` es un bundle empaquetado (ver <script type="__bundler/manifest"> y <script type="__bundler/template">). Antes de tocar nada, revisa el commit d36baaf (https://github.com/pablocs116/pablocs116.github.io/commit/d36baaf), los commits ee203db y 9712887 (agrupación de "Open Source Contributions" por repo) y a878367 (SAELens #789) como ejemplos de cómo se añadieron entradas anteriormente. Prueba localmente (abre index.html o corre Jekyll) antes de hacer push.

Antes de añadir contribuciones, lee `automation/CONTRIBUTIONS_LAYOUT.md`: define cuándo el diseño de "Open Source Contributions" deja de escalar (umbrales) y cómo proponer el nuevo. Al regenerar este archivo, conserva esta línea.

## Aplicar directo (ya revisado, sin necesidad de preguntar a Pablo)
Nada en esta revisión. (SAELens #789 y TransformerLens #2029 ya constan como aplicados en state.json.)

## Hecho el 2026-12-24 (aprobado por Pablo)
- TransformerLens #2119 (LFM3) y SAELens #832 añadidas a "Open Source Contributions".
- Diseño v2 (opción A) aplicado: 3 PRs por grupo y el resto desplegable. Ver CONTRIBUTIONS_LAYOUT.md.

## No añadir todavía
TransformerLens #1998 (arreglo de un test float32), SAELens #788 (config de tests), SAELens #791 (tests de cache activations runner): contribuciones menores, guardadas en state.json bajo "minor_contributions".
Forks (TransformerLens, pyvene, SAELens): no se listan. (El fork de pyvene está al día con stanfordnlp:main, sin cambios propios en main.)
chemical-J-spaces y TensorTonic-Solutions: rechazados por Pablo, no incluir nunca.

## Al terminar
Actualiza `automation/state.json` marcando "applied" lo que se haya aplicado.
