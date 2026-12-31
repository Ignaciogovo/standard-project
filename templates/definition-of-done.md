<!--
Plantilla y referencia breve de Definition of Done (DoD) — MVP-07 (v0.1), simplificada en la Fase 7 (R01 T02, 2026-12-31)

Documento de apoyo (capa 5): no crea obligaciones nuevas ni relaja las existentes.
Las obligaciones proceden de CORE, del nivel efectivo y de los perfiles adoptados; esta DoD solo resume su comprobación.
Fuentes: core/README.md; core/core-rules.md; core/maturity-model.md; core/documentation-system.md; validation/checklist.md; guides/contrato-de-agentes.md (por remisión).

Cómo usar:
1. La Parte 1 (bloque entre «INICIO PLANTILLA COPIABLE» y «FIN PLANTILLA COPIABLE») es la plantilla adaptable. Copia solo ese bloque y adáptalo a la naturaleza y al idioma del proyecto.
2. La Parte 2 es la referencia breve del estándar: no se copia al proyecto.
3. Evalúa cada criterio como cumple / exento / no aplica / no cumple / pendiente de evidencia con los estados de validation/checklist.md. Un «no aplica» lleva motivo; una exención cita su ID.
4. No es un formulario rígido ni un validador. No dupliques el registro de estado, ADR o CHANGELOG: enlaza la fuente.
5. Su uso no es una obligación general en L1/L2; en L3 aplica el requisito de DoD de L3-02. En cualquier nivel, las obligaciones son las reglas aplicables.
6. Elimina este comentario y las notas de uso al copiar la plantilla.
-->

<!-- ═══ INICIO PLANTILLA COPIABLE ═══ -->
# Definition of Done — <cambio o ronda>

- **Cambio o ronda:** <identificador breve o descripción>
- **Componente / alcance:** <componente o alcance del cambio>
- **Nivel efectivo:** <L1 | L2 | L3>
- **Tecnologías activadas (perfiles):** <lista o «ninguna»>
- **Dominios orientativos / contexto Cliente / agentes:** <solo si existen>
- **Fecha de cierre:** <YYYY-MM-DD>
- **Resultado global:** <Terminado | Terminado con observaciones o deuda registrada | No terminado>

## Comprobaciones

| Criterio | Respaldo | Cuándo aplica | Resultado / evidencia breve |
|---|---|---|---|
| Reglas aplicables cumplidas (CORE, nivel efectivo y perfiles adoptados) | `CORE-01`…`CORE-10`; `L2-01`…`L2-09`; `L3-01`…`L3-07`; reglas del perfil adoptado | Siempre, en la parte cuyo disparador concurre | <cumple / exento / no aplica / no cumple / pendiente de evidencia — evidencia breve> |
| Evidencia verificable y proporcional al nivel | `validation/checklist.md` §1; `core/documentation-system.md` §12 | Siempre | <qué se comprobó, cómo y cuándo; sin secretos> |
| Comprobaciones y comandos aplicables ejecutados o registrados (tests, lint, build, operación) | `CORE-02`, `CORE-05`, `CORE-06`, `L2-01`, `L2-02`, `L3-03`, `L3-05`, según disparador | Solo si hay código, servicio, datos o lógica que lo requiera | <resultado o «no aplica» motivado> |
| Documentación necesaria actualizada (entrada, registro único de estado, `AGENTS.md`, decisiones, operación) | `CORE-02`, `CORE-10`, `L2-03`, `L2-05`, `L2-07`, `L2-08`, `L2-09`, `L3-01`, `L3-04`, `L3-05`, `L3-06`; `core/documentation-system.md` | Si el cambio lo afecta y el nivel lo exige; sin imponer `docs/` ni Git | <documentos actualizados o «no aplica»> |
| Sin secretos nuevos en repositorio, logs o historial; controles de seguridad aplicables | `CORE-03`, `CORE-07`, `L2-06`, `L3-04`; `CORE-10(c)` si hay agentes | Si hay secretos, datos, límites de confianza o superficie de ataque | <revisión o evidencia sin reproducir secretos> |
| Revisión humana y aprobaciones exigibles registradas | `CORE-09`, `CORE-10(b)`, `L2-04`, `L3-02`, `L3-07` | Aprobaciones siempre que existan acciones irreversibles; revisión según nivel y agentes | <quién revisó o aprobó y enlace> |
| Exenciones, deuda y pendientes actualizados | `core/maturity-model.md` §8, §8.1 y §10; `C-3` | Si existen exenciones, deuda o pendientes | <IDs o enlace al registro único; «no aplica» si nada aplica> |
| Estado único y siguiente paso registrados | `L2-09`, `L3-01`; `core/maturity-model.md` §9 | Según nivel y soporte: README, `docs/state.md` o registro equivalente | <enlace o «no aplica»> |

**Estados por criterio:** `cumple` / `exento` (citar ID de exención vigente) / `no aplica` (indicar motivo; no es exención) / `no cumple` / `pendiente de evidencia`. Un `no aplica` sin motivo, un `cumple` sin evidencia o un `exento` sin aprobación no son válidos.

**Resultado global** (marca uno y añade motivo o enlace):
- [ ] **Terminado** — todas las obligaciones aplicables están en `cumple`, `exento` (con exención vigente) o `no aplica` justificado, con evidencia y revisiones/aprobaciones exigibles.
- [ ] **Terminado con observaciones o deuda registrada** — igual que Terminado, pero quedan observaciones, deuda o trabajo diferido registrados que no incumplen una obligación aplicable sin exención. Detalle: <...>.
- [ ] **No terminado** — hay un `no cumple` sin exención vigente, un `pendiente de evidencia` en obligación aplicable, falta evidencia, documentación, revisión o aprobación exigible, o un riesgo relevante no declarado. Motivo y siguiente paso: <...>.

**Nota de cierre (opcional):** <enlaces a evidencia, informe de validación o registro único; sin secretos.>

<!-- ═══ FIN PLANTILLA COPIABLE ═══ -->

---

# Referencia breve de la Definition of Done — no copiar al proyecto

> Documento de apoyo (capa 5). No crea obligaciones nuevas ni relaja las existentes. Toda obligación citada procede de `CORE-*`, `L2-*`/`L3-*` o de un perfil adoptado; las recomendaciones no obligan. Ante conflicto prevalece la regla aplicable más exigente ([core/README.md](../core/README.md) §3.2).

## 1. Concepto y propósito

La DoD es un criterio de cierre que permite comprobar y declarar cuándo un cambio o ronda está terminado para su nivel efectivo sin ocultar incumplimientos ni riesgos. No es una regla nueva: resume la comprobación de reglas existentes. No sustituye los criterios de aceptación funcionales ni es una lista de tareas.

Un trabajo está terminado cuando, para su nivel, alcance y riesgo: cumple las reglas aplicables o tiene exención vigente o `no aplica` justificado; deja evidencia verificable y proporcional; la documentación que corresponde al cambio está actualizada; las revisiones y aprobaciones humanas exigibles están registradas; y las exenciones, deuda y riesgos residuales relevantes quedan registrados por los mecanismos existentes.

## 2. Aplicación por nivel

| Nivel | Requisitos aplicables | Implicación para la DoD |
|---|---|---|
| **L1** | `CORE-01`…`CORE-10` y refuerzos/condiciones que correspondan. | Comprueba solo las reglas cuyo disparador concurre. No exige PR general ni DoD como obligación adicional. |
| **L2** | CORE + `L2-01`…`L2-09`. | Añade los requisitos L2 aplicables (calidad, seguridad, operación, estado y revisión). |
| **L3** | CORE + L2 + `L3-01`…`L3-07`. | Añade los controles L3 aplicables; `L3-02` exige DoD. |

- **Nivel efectivo:** máximo entre el nivel base y los refuerzos por área; los refuerzos no rebajan el nivel ([core/maturity-model.md](../core/maturity-model.md) §5).
- **Tecnologías:** los perfiles son opt-in; sus reglas se comprueban en su fuente (`profiles/<id>.md`) solo si el proyecto los declara y usa la tecnología.
- **No aplica:** la condición no concurre; se registra con motivo y no es exención ([core/maturity-model.md](../core/maturity-model.md) §8.1).
- **Exención:** solo para una regla obligatoria concreta y aplicable, con los campos de [core/maturity-model.md](../core/maturity-model.md) §8, registrada en el registro único de estado.
- **Categorías:** `obligatorio` (regla aplicable), `condicional` (solo si concurre la condición), `recomendado` (no obliga; anota hecho/omitido/no aplica) y `opcional` (medio admitido no exigible).

## 3. Validación, evidencia y estados

- La evidencia indica **qué** se comprobó, **cómo** (comando, CI si existe, revisión, documento o configuración), **cuándo** y con qué **resultado**, sin secretos.
- Los comandos, tests, CI y puertas de calidad solo aplican si existen y su disparador concurre; `CORE-05`, `CORE-06` y `L2-01` se anotan «solo si hay código» de forma provisional (ADR-0010). La ausencia de CI no exime de la puerta cuando hay código.
- **Estados:** los cinco de [validation/checklist.md](../validation/checklist.md) (`cumple`, `no cumple`, `exento`, `no aplica`, `pendiente de evidencia`); la DoD no crea otro sistema. «Cumple» sin evidencia es «pendiente de evidencia».
- **Correspondencia con agentes** ([guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md) §7): solo `validado` con evidencia fundamenta `cumple`; `no verificable` → `pendiente de evidencia`; `propuesto` y `simulado` no fundamentan `cumple`.

## 4. Documentación, revisión y excepciones

- **Documentación:** se actualiza solo la que corresponde al cambio y al nivel ([core/documentation-system.md](../core/documentation-system.md)). Entrada (README o equivalente) y registro único de estado (README en L1; `docs/state.md` o registro equivalente único y localizable en L2/L3), sin duplicar. No se crean documentos ni carpetas vacías.
- **Revisión y aprobaciones:** las acciones irreversibles requieren aprobación humana registrada (`CORE-09`); con agentes, revisión humana del diff real (`CORE-10(b)`). La revisión según nivel y equipo sigue `L2-04` y `L3-02`; en unipersonal no se presenta la auto-revisión como independiente.
- **Excepciones y deuda:** se usan los mecanismos de [core/maturity-model.md](../core/maturity-model.md) §8 y §10; la deuda registrada no equivale a cumplimiento ni sustituye una exención. El resultado global distingue Terminado, Terminado con observaciones o deuda registrada y No terminado.

## 5. Límites y fuentes

- **Límites:** la DoD no crea obligaciones, no sustituye al checklist ni al informe de validación y no certifica. La plantilla es una ayuda de trabajo; su formato no es obligatorio.
- **Fuentes:** `core/core-rules.md`, `core/maturity-model.md`, `core/documentation-system.md`, `validation/checklist.md`, `profiles/*.md`, `guides/contrato-de-agentes.md`, `templates/project-state.md` y `guides/methodology.md` §6. La decisión de simplificación está en [decisions/0013](../decisions/0013-checklist-plantillas-ejemplos-y-workflows.md).
