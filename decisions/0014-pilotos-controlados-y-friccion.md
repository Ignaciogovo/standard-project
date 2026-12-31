# ADR-0014 — Pilotos controlados sintéticos de la Fase 8 y registro de fricción

- **Fecha:** 2026-12-31
- **Estado:** aceptada solo para ejecutar y registrar los cinco pilotos controlados sintéticos de la Fase 8 y crear su registro de evidencia; no declara validados los umbrales D3/D6, no promueve dominios ni el adaptador OpenCode (que sigue Experimental), deja O-08 como máximo con evidencia parcial y no crea obligaciones, reglas ni identificadores nuevos.
- **Referencias:** `validation/pilotos-fase8-2026-12-31.md`; `core/core-rules.md`; `core/maturity-model.md`; `core/documentation-system.md`; `dominios/README.md`; `guides/contrato-de-agentes.md`; `guides/opencode.md`; `guides/ejemplos.md`; `skills/standard-project-init/SKILL.md`; `skills/standard-project-adopt/SKILL.md`; `validation/checklist.md`; `workflows/VALIDATE.md`; `decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md`; `decisions/0011-riesgo-universal-y-documentacion-proporcional.md`; `decisions/0012-contrato-de-agentes-y-adaptadores.md`; `decisions/0013-checklist-plantillas-ejemplos-y-workflows.md`; `decisions/traceability.md`; `README.md`; `CHANGELOG.md`.

## Contexto

Las Fases 1–7 de la candidata 0.2.0 adaptaron el sistema global: constitución y núcleo común, dominios experimentales, modelo de riesgo universal con correcciones de umbral D3/D6 pendientes de pilotos (O-08; ADR-0011), contrato multiagente con OpenCode como adaptador Experimental (ADR-0012) y checklist, plantillas, workflows y ejemplos universales (ADR-0013). K-2/DR-11 mantenían pendiente el diseño formal de pilotos, y la Fase 8 debía comprobar la utilidad práctica del sistema y detectar fricción real mediante casos sintéticos. La propuesta de T01 fijó cinco pilotos independientes, un registro de fricción sencillo y un diff mínimo; T02 ejecuta y registra.

## Decisión

1. **Ejecutar cinco pilotos sintéticos aislados** en `/tmp/opencode/fase8-pilotos/`, fuera del repositorio y sin tocar proyectos reales: P8-01 init no software; P8-02 adopt en solo lectura sin Git; P8-03 software L2; P8-04 Contexto Cliente; P8-05 varios dominios. Sin red, sin instalación, sin hardware, sin secretos ni datos reales y sin operaciones Git de escritura.
2. **Registrar resultados y fricción** en `validation/pilotos-fase8-2026-12-31.md`, en `validation/` y no en `guides/` por el precedente de `validation/pilotos-skills-2026-12-29.md`. El registro usa el vocabulario de evidencia de `guides/contrato-de-agentes.md` §7, distingue evidencia prevista de observada y clasifica la fricción en tipo 1 (observada), 2 (prevista no observada), 3 (diseño del piloto) y 4 (limitación del entorno).
3. **Resultados registrados:** P8-01 propone L1 sin carpetas ni tecnologías innecesarias; su sonda D3 (publicación unidireccional) da D3 medio y L2 por C-1. P8-02 audita sin modificar el objetivo (árbol, sha256 y mtimes idénticos antes y después; sin exigencia de Git) y detecta entrada no veraz e información ausente. P8-03 clasifica L2, cumple `CORE-06` con 6 tests reales y deja `CORE-05`, `PY-03` y `L2-01` en `No cumple` por falta de linter, con varios pendientes por herramientas no disponibles y gates no superados; no se declara cumplimiento. P8-04 aplica Contexto Cliente como contexto transversal (no dimensión ni dominio); la lectura literal de D3 (web pública con formulario) da L3, en contradicción con el ejemplo 4 de `guides/ejemplos.md` que dice L2, registrada como fricción F8-07 sin resolver. P8-05 combina hardware, infraestructura, software y documentación con una sola entrada y registro único, L2 y sin perfil combinado; ningún dominio se promueve.
4. **Límites:** cinco casos sintéticos con ejecutor único y propietarios ficticios guionizados; O-08 queda **como máximo con evidencia parcial y no se cierra**; los umbrales D3/D6 no se declaran validados ni se cambian; los dominios siguen experimentales; el adaptador OpenCode sigue Experimental; O-17 y DR-13 no se tocan y no se declara compatibilidad ni capacidad no probada.
5. **Ajustes derivados:** las propuestas de mejora de la tabla de fricción (F8-01…F8-09) quedan solo como propuestas; ninguna se aplica en este turno. Cualquier cambio se decidirá en Fase 9 o en un turno autorizado, con proceso K-1 y evidencia suficiente.
6. **Alcance documental exacto:** creados `validation/pilotos-fase8-2026-12-31.md` y `decisions/0014-pilotos-controlados-y-friccion.md`; modificados `decisions/README.md`, `decisions/traceability.md`, `CHANGELOG.md` y `README.md`. Ningún otro archivo versionado. `VERSION` sigue en `0.1.0`; sin commits, push, merge, tags ni publicación.

## Fuera de esta decisión

- No valida umbrales D3/D6 ni cierra O-08 (evidencia parcial); no cambia `core/maturity-model.md` ni interpreta umbrales en firme.
- No promueve dominios (siguen experimentales) ni el adaptador OpenCode (sigue Experimental); no cierra O-17 ni DR-13; no declara compatibilidades ni capacidades no verificadas.
- No modifica reglas `CORE-*`, `L2-*`, `L3-*` ni perfiles, ni `core/`, `dominios/`, `profiles/`, `templates/`, `workflows/`, `skills/`, `guides/` ni `validation/checklist.md`.
- No aplica las mejoras propuestas por fricción observada, no crea obligaciones ni identificadores nuevos, no adelanta la Fase 9.
- No cambia `VERSION`, no crea tags ni publica, y no autoriza operaciones Git de escritura.

## Consecuencias

- **Positivas:** existe registro empírico inicial de la candidata 0.2.0 en casos sintéticos; la fricción observada queda separada de la prevista y de las limitaciones del entorno; se detectaron una incoherencia concreta entre el ejemplo 4 y la fuente D3 (F8-07) y ambigüedades de D1 y de redacción CORE; el comportamiento provisional de `CORE-05`/`CORE-06` se observó con código real; la normativa no se ha tocado.
- **Negativas / deuda:** O-08 sigue abierto con evidencia parcial; las fricciones F8-01…F8-09 quedan pendientes de decisión en Fase 9; la evidencia es limitada (casos sintéticos, un ejecutor, sin OpenCode en vivo) y los directorios temporales no son durables.
- **Seguimiento:** Fase 9 (coherencia final y candidata 0.2.0) decidirá las correcciones propuestas; pilotos adicionales o de adaptador solo con autorización expresa.
