# WF-NORMALIZE — Normalizar un proyecto existente de forma incremental

**Estado:** workflow operativo de la v0.1 (MVP-10, 2026-12-26). **No crea obligaciones nuevas:** toda obligación citada procede de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) o de un perfil adoptado.
**Versión del estándar aplicable:** `standard-project v0.1.0`.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Automatización posible:** **Parcial y creciente** (comandos del proyecto y revisión manual; scripts/CI son V1; nunca se automatiza sin aprobación la rotación de secretos, el borrado ni la reescritura de historial).

---

## 1. Objetivo

Adaptar un proyecto existente al estándar **sin normalización retroactiva masiva** (B-4): primero reducir riesgos graves, después cumplir CORE y el nivel efectivo, registrando la deuda que no se aborde.

## 2. Entradas

- Informe de `WF-AUDIT` aprobado.
- Alcance priorizado y autorización del propietario.
- Estrategia de ramas y comandos de calidad existentes.
- Punto de restauración/checkpoint (rama, commit o backup) si va a haber cambios.

## 3. Precondiciones

- El propietario aprobó el alcance; no se amplía sin nueva aprobación.
- Antes de tocar secretos filtrados, **rotar/invalidar**; la limpieza del historial es un paso posterior autorizado (`CORE-03`).
- Los cambios nuevos se harán en rama o según la estrategia documentada; commits/merges solo con autorización.
- No se sobrescriben personalizaciones ni documentación válida del proyecto; se adapta, no se reemplaza a ciegas.

## 4. Pasos

1. **Prioridad 0 — seguridad y pérdida de datos:** rotar secretos expuestos, asegurar trabajo fuera de Git, verificar backups/restauración si hay datos no regenerables (`CORE-03`, `CORE-08`, `L2-07`).
2. **Prioridad 1 — higiene y CORE:** `.gitignore`, README veraz, configuración separada/`.env.example`, manifiesto de dependencias, linter/formato, tests de lógica no trivial y bugs, estrategia de ramas/licencia, uso responsable de agentes (`CORE-01`…`CORE-10`).
3. **Prioridad 2 — requisitos del nivel efectivo:** puerta de calidad `L2-01` y gates (CI recomendada si existe, no obligatoria), integración/ADR/arquitectura, seguridad, operación, documentación mínima y estado (`L2-*`/`L3-*`).
4. **Prioridad 3 — refuerzos por área:** aplicar los requisitos L2/L3 activados por dimensiones altas o datos personales (`core/maturity-model.md` §5).
5. **Deuda restante:** registrarla en el estado con impacto, riesgo y siguiente paso; no ocultarla ni declarar cumplimiento donde no lo hay (`core/maturity-model.md` §10).
6. **Exenciones:** registrar solo las justificadas según `core/maturity-model.md` §8; las que no se justifican se convierten en tareas.
7. **Validar cada cambio** con los gates de su nivel; ejecutar `WF-VALIDATE` al cerrar el alcance.
8. **Actualizar el estado** (nivel, perfiles, deuda, exenciones, próximo paso) y dejar evidencia.
9. **Cierre:** commits/merge según autorización, con mensajes comprensibles; si hay release, tag/CHANGELOG cuando aplique (`CORE-08`, `L2-05`).

## 5. Salidas

- Proyecto con las brechas priorizadas cerradas o registradas como deuda/exención.
- Registro de estado actualizado y evidencia de validación.
- Informe de cambios y riesgos residuales.

## 6. Validaciones

- Cada cambio cumple CORE + nivel efectivo + perfil o tiene exención registrada ([validation/checklist.md](../validation/checklist.md)).
- Tests/lint y puerta de calidad en verde (CI si existe); comandos del README funcionan.
- No se introdujeron secretos ni artefactos no deseados.
- La deuda previa no abordada está registrada.

## 7. Riesgos y mitigación

- **Alcance excesivo o reformateo masivo:** cambios pequeños, prioridad por riesgo, no exigir deuda retroactiva.
- **Romper el proyecto:** checkpoint, tests, cambios incrementales.
- **Sobrescribir personalizaciones:** no copiar encima; revisar diff y adaptar.
- **Falsa declaración de cumplimiento:** estados honestos y «pendiente de evidencia» donde falte evidencia.
- **Manejo de secretos:** rotar primero; nunca pegar secretos en issues/commits/informes.

## 8. Aprobaciones humanas

- Alcance y prioridades de normalización.
- Rotación de secretos, reescritura de historial, borrado de datos/archivos y cambios de infraestructura (`CORE-09`).
- Commits, push, merge y despliegues según autorización y estrategia.
- Exenciones y cambios de nivel.

## 9. Trazabilidad

`CORE-01`…`CORE-10`; `L2-*`/`L3-*`; `validation/checklist.md`; decisiones B-4, K-2; necesidades `N-13`, `N-03`, `N-09`, `N-18`. No crea obligaciones nuevas.
