# ADR-0013 — Checklist por disparador, plantillas mínimas, workflows de validación/mantenimiento y ejemplos universales

- **Fecha:** 2026-12-31
- **Estado:** aceptada solo para la adaptación documental del checklist, las plantillas, los workflows y los ejemplos descrita en esta decisión. No crea obligaciones ni IDs nuevos, no cambia reglas `CORE-*`, `L2-*`, `L3-*` ni perfiles, no toca `VERSION` y no autoriza operaciones Git de escritura.
- **Referencias:** `validation/checklist.md`; `workflows/VALIDATE.md`; `workflows/MAINTAIN.md`; `templates/definition-of-done.md`; `templates/README.md`; `templates/project-state.md`; `templates/AGENTS.md`; `skills/standard-project-init/SKILL.md`; `skills/standard-project-adopt/SKILL.md`; `guides/ejemplos.md`; `core/maturity-model.md`; `core/documentation-system.md`; `core/constitucion.md`; `dominios/README.md`; `guides/contrato-de-agentes.md`; `decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md`; `decisions/0011-riesgo-universal-y-documentacion-proporcional.md`; `decisions/0012-contrato-de-agentes-y-adaptadores.md`; `decisions/traceability.md`.

## Contexto

La capa operativa del estándar (checklist, workflows y plantillas) conservaba la redacción de la v0.1 orientada a software y a repositorio, mientras el núcleo normativo de la candidata 0.2.0 ya contemplaba proyectos de cualquier naturaleza, registro equivalente localizable y contrato de agentes común. En concreto: el checklist fijaba README/`docs/state.md`, aplicaba `CORE-05`, `CORE-06` y `L2-01` sin anotar su disparador real, copiaba en §5 las reglas de `PY`, `DCK`, `PG` y `SQL` ya definidas en `profiles/`, y no representaba dominios, contexto `Cliente` ni agentes. Las plantillas mantenían secciones de software como si fueran universales y la DoD era extensa. Los workflows `INIT`, `AUDIT` y `NORMALIZE` reproducían procedimientos ya contenidos en las skills `standard-project-init` y `standard-project-adopt`.

## Decisión

1. **Checklist por disparador y nivel:** `validation/checklist.md` evalúa cada fila solo cuando su disparador concurre, con los cinco estados existentes (`Cumple`, `No cumple`, `Exento`, `No aplica`, `Pendiente de evidencia`), su responsable, el efecto del cambio de contexto, medidas anti-abuso de `Exento`/`No aplica` y la correspondencia con el vocabulario de evidencia de agentes. No crea IDs ni reglas nuevas.
2. **Perfiles y matriz por remisión:** el checklist no copia las reglas de `profiles/` ni la matriz de autonomía de `guides/contrato-de-agentes.md` §4; las cita y remite a su fuente. Se conservan las secciones §5.1–§5.4 como encabezados de remisión.
3. **Bloques orientativos sin IDs:** dominios (fila «Validación» de cada ficha), contexto `Cliente` (evidencia orientativa; no añade comprobaciones) y agentes (reglas existentes y vocabulario del contrato) se incorporan como orientación sin obligaciones ni identificadores nuevos.
4. **`CORE-05`, `CORE-06` y `L2-01`:** se anotan «solo si hay código» de forma provisional (ADR-0010), sin cambiar su texto, ID ni alcance.
5. **Plantillas mínimas condicionales:** `templates/README.md`, `templates/AGENTS.md` y `templates/project-state.md` marcan como condicionales las secciones que dependen de que existan tests, configuración, comandos o código, usan «tecnologías activadas (perfiles)», añaden dominios orientativos y contexto `Cliente` como opcionales y admiten el registro equivalente único y localizable. `templates/definition-of-done.md` se simplifica: criterios genéricos con condición de aplicación y referencia breve, sin presuponer Git, Docker, tests ni CI. `templates/ADR.md` y `templates/SKILL.md` no cambian.
6. **Workflows:** se retiran `workflows/INIT.md`, `workflows/AUDIT.md` y `workflows/NORMALIZE.md` porque duplican los procedimientos de las skills; se mantienen `workflows/VALIDATE.md` y `workflows/MAINTAIN.md` adaptados al registro equivalente, a los disparadores y a la remisión de perfiles, agentes y dominios. No se convierten otros procedimientos en workflows.
7. **Ejemplos universales:** se crea `guides/ejemplos.md` con cuatro ejemplos sintéticos compactos (software; documentación con Cliente; hardware con infraestructura; web con Cliente), cada uno con nueve campos, y contraejemplos. Las referencias de ejemplos de las skills enlazan a esa guía sin copiarla. Los ejemplos ilustran aplicaciones; no establecen requisitos.
8. **Referencias mínimas:** se actualizan solo las remisiones afectadas en `README.md`, `core/README.md`, `guides/methodology.md`, `decisions/traceability.md`, `decisions/README.md`, `CHANGELOG.md`, `skills/standard-project-init/SKILL.md`, `skills/standard-project-init/references/ejemplos.md`, `skills/standard-project-adopt/SKILL.md` y `skills/standard-project-adopt/references/ejemplos.md`. No se reescriben documentos completos ni se crean plantillas nuevas de dominio o tecnología.

## Alcance documental exacto

- **Creados:** `guides/ejemplos.md`; `decisions/0013-checklist-plantillas-ejemplos-y-workflows.md`.
- **Eliminados:** `workflows/INIT.md`; `workflows/AUDIT.md`; `workflows/NORMALIZE.md`.
- **Modificados:** `validation/checklist.md`; `workflows/VALIDATE.md`; `workflows/MAINTAIN.md`; `templates/definition-of-done.md`; `templates/README.md`; `templates/project-state.md`; `templates/AGENTS.md`; `skills/standard-project-init/SKILL.md`; `skills/standard-project-init/references/ejemplos.md`; `skills/standard-project-adopt/SKILL.md`; `skills/standard-project-adopt/references/ejemplos.md`; `README.md`; `core/README.md`; `guides/methodology.md`; `decisions/traceability.md`; `decisions/README.md`; `CHANGELOG.md`.
- **Ningún otro archivo versionado.**

## Fuera de esta decisión

- No modifica reglas `CORE-*`, `L2-*`, `L3-*` ni perfiles; no crea IDs, obligaciones, dominios ni perfiles nuevos.
- No toca `core/` normativo, `dominios/`, `profiles/`, `guides/contrato-de-agentes.md`, `guides/mapa-taller-y-esqueleto.md` ni las referencias de skill fuera del alcance exacto.
- No adelanta las Fases 8 y 9; no cambia `VERSION` (sigue en `0.1.0`), no crea tags, no publica y no hace commit, push ni merge.

## Consecuencias

- **Positivas:** el checklist y las plantillas dejan de presuponer software, Git, Docker, tests o CI; desaparece la copia de reglas de perfil; la duplicación de procedimientos entre workflows y skills se elimina; existe un conjunto único de ejemplos y contraejemplos; los agentes se citan por remisión sin duplicar la matriz canónica.
- **Negativas / deuda:** las etiquetas D1–D8 y «componente desplegable» se mantienen tal como están en `core/maturity-model.md` y `core/README.md` (revisión futura en Fase 8/9, ADR-0011). Quedan referencias textuales a `WF-INIT`, `WF-AUDIT` y `WF-NORMALIZE` en `skills/standard-project-init/references/entrevista.md` y `salida-y-validacion.md`, y en `skills/standard-project-adopt/references/auditoria.md` (fuera del alcance exacto de esta fase) y menciones históricas a la v0.1 en `guides/methodology.md`; se corregirán en Fase 9 o en una intervención posterior. `CORE-05`, `CORE-06` y `L2-01` siguen provisionales con plazo en Fase 8/9.
- **Seguimiento:** Fase 8 (pilotos y validación empírica de umbrales y dominios); Fase 9 (coherencia final y candidata 0.2.0, incluida la limpieza de referencias residuales).
