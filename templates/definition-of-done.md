<!--
Plantilla y referencia de Definition of Done (DoD) — MVP-07 (v0.1)

Documento de apoyo (capa 5): no crea obligaciones nuevas ni relaja las existentes.
Las obligaciones proceden de CORE, del nivel efectivo y de los perfiles adoptados; esta DoD solo resume su comprobación.
Fuentes principales: core/README.md; core/core-rules.md; core/maturity-model.md; core/documentation-system.md; guides/methodology.md §6–§7; validation/checklist.md.

Cómo usar este archivo:
1. La Parte 1 (bloque entre los marcadores «INICIO PLANTILLA COPIABLE» y «FIN PLANTILLA COPIABLE») es la plantilla adaptable. Copia solo ese bloque al proyecto o úsalo como referencia al cerrar un cambio o ronda y adapta la redacción al idioma del proyecto.
2. La Parte 2 es la referencia del estándar: no se copia al proyecto.
3. Indica el nivel efectivo y evalúa cada criterio como cumple / exento / no aplica / no cumple / pendiente de evidencia (con motivo o ID de exención cuando corresponda). En criterios recomendados usa hecho / omitido / no aplica.
4. No es un formulario rígido ni un validador. No añadas campos innecesarios ni copies contenido del registro de estado, ADR o CHANGELOG: enlaza la fuente.
5. No uses la plantilla para crear obligaciones nuevas, duplicar reglas ni sustituir criterios de aceptación funcionales o el checklist de validación.
6. Su uso no es una obligación general en L1/L2; en L3 aplica el requisito de DoD de L3-02. En cualquier nivel, las obligaciones son las reglas aplicables.
7. Elimina este comentario y las notas de uso al copiar la plantilla.
-->

<!-- ═══ INICIO PLANTILLA COPIABLE ═══ -->
# Definition of Done — <cambio o ronda>

- **Cambio o ronda:** <identificador breve o descripción>
- **Componente / alcance:** <componente desplegable o alcance del cambio>
- **Nivel efectivo:** <L1 | L2 | L3>
- **Perfiles adoptados:** <lista de perfiles aplicables o «ninguno»>
- **Fecha de cierre:** <YYYY-MM-DD>
- **Resultado global:** <Terminado | Terminado con observaciones o deuda registrada | No terminado>

## Comprobaciones

| Criterio | Respaldo | L1 | L2 | L3 | Resultado / evidencia breve |
|---|---|---|---|---|---|
| Cumplimiento de las reglas aplicables (CORE, nivel efectivo y perfiles adoptados) | `CORE-01`…`CORE-10`; `L2-01`…`L2-09`; `L3-01`…`L3-07`; reglas del perfil adoptado | Obligatorio | Obligatorio | Obligatorio | <cumple / exento / no aplica / no cumple / pendiente de evidencia — evidencia breve> |
| Formato/lint y tests ejecutados con comando documentado | `CORE-02`, `CORE-05`, `CORE-06` | Condicional: si hay código o lógica que lo requiera | Igual que L1 | Igual que L1 | <resultado o comando> |
| Puerta de calidad en verde (gates definidos; CI si existe, no obligatoria) | `L2-01`; `L3-03`, `L3-04`, `L3-05` aplicables | Recomendado | Obligatorio | Obligatorio | <resultado o evidencia local/CI> |
| Tests nuevos/actualizados para lógica no trivial o bug | `CORE-06`; `L2-02`; `L3-03` | Condicional: lógica no trivial o bug | Condicional: + integración si hay persistencia o integraciones | Condicional: + E2E críticos / estrategia por riesgo aplicable | <resultado; sin umbral global de cobertura> |
| Revisión del diff real (no solo el resumen de un agente) | `CORE-10(b)`; `L2-04`; `L3-02` | Sin agentes: Recomendado (sin PR obligatorio). Con agentes: Obligatorio revisión humana del diff real | Equipo: Obligatorio PR + revisión por pares. Unipersonal: Obligatorio PR o auto-revisión guiada registrada (no es revisión independiente). Con agentes: Obligatorio revisión humana del diff real | Equipo: Obligatorio PR + revisión por pares. Unipersonal: Obligatorio alternativa documentada de `L3-02` que preserve el control (no es revisión independiente). Con agentes: Obligatorio revisión humana del diff real | <quién revisó, alcance y enlace> |
| Documentación actualizada (README/estado/ADR/CHANGELOG, solo si corresponde al cambio) | `CORE-02`, `CORE-10`; `L2-03`, `L2-05`, `L2-08`, `L2-09`; `L3-01`, `L3-04`, `L3-05`, `L3-06`; `core/documentation-system.md` | Condicional: README veraz; `AGENTS.md` si se usan agentes (Recomendado en L1); registro de exenciones si existen | Condicional: + `docs/state.md`, arquitectura breve, ADR/MADR en decisiones significativas, configuración/API, operación y CHANGELOG cuando apliquen | Condicional: todo L2 + índice, arquitectura completa, ADR obligatorios, runbooks/operación, estrategia de pruebas/mantenimiento y docs legales/privacidad cuando apliquen | <documentos actualizados o «no aplica»> |
| Sin secretos nuevos en repositorio, logs o historial; controles de seguridad aplicables cumplidos | `CORE-03`, `CORE-07`; `L2-06`; `L3-04`; `CORE-10(c)` si hay agentes | Obligatorio | Obligatorio | Obligatorio | <revisión/evidencia sin reproducir secretos> |
| Trabajo commiteado y en Git; rama limpia y tags/versiones coherentes si existen | `CORE-08`; `L2-04`, `L2-05`; `L3-02`, `L3-05` | Obligatorio; sin obligación general de tag/versión (Recomendado si hay release o consumidores y corresponde identificar versión) | Obligatorio + tag/versión trazables y CHANGELOG si hay release o consumidores | Obligatorio + trazabilidad de release/despliegue | <estado de Git; tag/versión si existe> |
| Aprobación humana registrada de acciones irreversibles | `CORE-09`; `L3-02`, `L3-07` | Obligatorio | Obligatorio | Obligatorio + separación de funciones si hay equipo | <aprobación y registro> |
| Exenciones, deuda y pendientes actualizados | `core/maturity-model.md` §8, §8.1 y §10; `C-3`; `L2-03`, `L2-09`; `L3-01` | Condicional: exenciones registradas si existen; deuda/observaciones si el proyecto las registra (sin obligación general de registro de deuda en L1) | Condicional: exenciones y deuda/riesgos registrados si existen | Condicional: exenciones, deuda, riesgos y pendientes registrados si existen | <IDs o enlace al registro canónico; «no aplica» si nada aplica> |

**Estados por criterio:** `cumple` / `exento` (citar ID de exención vigente y registrada) / `no aplica` (indicar motivo; no es exención) / `no cumple` / `pendiente de evidencia`. En criterios `Recomendado`, anota `hecho`, `omitido` o `no aplica`; omitir una recomendación no exige exención ni bloquea. En criterios `Condicional`, si la condición no se da, registra `no aplica` con el motivo. Un `no cumple` en obligación aplicable solo se acepta como `exento` con exención vigente registrada; un `pendiente de evidencia` no cuenta como cumplimiento.

**Resultado global** (marca uno y añade el motivo o enlace):
- [ ] **Terminado** — todas las obligaciones aplicables están en `cumple`, `exento` (con exención vigente) o `no aplica` justificado, con evidencia, documentación y revisiones/aprobaciones exigibles.
- [ ] **Terminado con observaciones o deuda registrada** — igual que Terminado, pero quedan observaciones, deuda técnica o trabajo diferido registrados que no incumplen una obligación aplicable sin exención. Detalle: <...>.
- [ ] **No terminado** — hay un `no cumple` sin exención vigente, un `pendiente de evidencia` en obligación aplicable, falta evidencia, documentación, revisión o aprobación exigible, o se detecta un incumplimiento o riesgo relevante no declarado. Motivo/brecha y siguiente paso: <...>.

**Nota de cierre (opcional):** <enlaces a evidencia, PR/checklist, informe de validación o registro de estado; no dupliques contenido ni incluyas secretos.>

<!-- ═══ FIN PLANTILLA COPIABLE ═══ -->

---

# Referencia de la Definition of Done (DoD) — no copiar al proyecto

> Documento de apoyo (capa 5). No crea obligaciones nuevas ni relaja las existentes. Toda obligación citada procede de `CORE-*`, `L2-*`/`L3-*` o de un perfil adoptado; las recomendaciones no obligan. Ante conflicto prevalece la regla aplicable más exigente ([core/README.md](../core/README.md) §3.2).

## 1. Concepto y propósito

**Definition of Done (DoD):** criterio de cierre que permite comprobar y declarar cuándo un cambio, tarea o incremento está terminado para su nivel efectivo, sin ocultar incumplimientos ni riesgos. No es una regla nueva: es una comprobación resumida de reglas ya existentes.

Un trabajo está terminado cuando, para su nivel efectivo, alcance y riesgo:

- cumple las reglas aplicables de CORE, nivel efectivo y perfiles adoptados, o cuenta con exención registrada vigente o declaración justificada de «no aplica»;
- deja evidencia verificable y reproducible de la validación;
- la documentación que corresponde al cambio está actualizada y es veraz;
- las revisiones y aprobaciones humanas exigibles están registradas;
- según el nivel y las reglas aplicables, las exenciones, la deuda técnica, los pendientes y los riesgos residuales relevantes quedan registrados por los mecanismos existentes, sin ocultamientos.

**Problemas que evita:** declarar terminado por intuición o por el resumen de un agente; olvidar pruebas, documentación o controles de seguridad; ocultar deuda, defectos o riesgos; aplicar exigencias de L3 a un proyecto L1/L2 o rebajar las de L3; duplicar documentación; convertir el cierre en un formulario burocrático; presentar una auto-revisión como revisión independiente.

**Diferencias con otros conceptos:**

| Concepto | Qué define | Relación con la DoD |
|---|---|---|
| **Criterios de aceptación funcionales** | Qué debe hacer o cumplir un cambio concreto para ser aceptado funcionalmente (comportamiento, alcance, casos). | Complementarios: los criterios de aceptación verifican la funcionalidad concreta; la DoD comprueba que el trabajo puede cerrarse conforme a reglas, evidencia, documentación y aprobaciones. La DoD no valida por sí sola la funcionalidad ni sustituye los criterios de aceptación. |
| **Lista de tareas** | Qué pasos o actividades hay que realizar. | La DoD no es una lista de tareas: evalúa el estado final, no el plan de trabajo. |
| **Procedimiento o metodología** | Cómo y en qué orden se trabaja ([guides/methodology.md](../guides/methodology.md) §2; `workflows/`). | La metodología y los workflows ordenan el proceso; la DoD comprueba el resultado al cerrar. No impone fases ni secuencia. |

**Relación con el estándar:**

- **CORE:** fija las obligaciones universales `CORE-01`…`CORE-10` ([core/core-rules.md](../core/core-rules.md)).
- **Modelo de madurez:** determina nivel base, refuerzos, nivel efectivo y exenciones ([core/maturity-model.md](../core/maturity-model.md)).
- **Perfiles tecnológicos:** añaden reglas opt-in solo si el proyecto adopta y usa la tecnología; nunca obligan a adoptar una tecnología que no se usa.
- **Metodología:** ordena el ciclo de vida, las rondas, el estado y la reunión de cierre ([guides/methodology.md](../guides/methodology.md) §4–§7).
- **Sistema de validación:** define evidencia, estados y reglas de reporte ([validation/checklist.md](../validation/checklist.md) y [core/documentation-system.md](../core/documentation-system.md) §12); la DoD reutiliza esos estados y no crea un sistema paralelo.
- **Plantilla DoD:** es apoyo (capa 5); no crea obligaciones ni sustituye al checklist de validación.

## 2. Aplicación por nivel y categorías

Las condiciones proceden del CORE, del nivel efectivo y de los perfiles adoptados; la DoD no añade una lista universal. Cada nivel incluye íntegramente los requisitos del anterior ([core/maturity-model.md](../core/maturity-model.md) §2):

| Nivel | Requisitos aplicables | Implicación para la DoD |
|---|---|---|
| **L1** | `CORE-01`…`CORE-10` y refuerzos/condiciones que correspondan. | Comprueba las reglas aplicables (incluidas las condicionales, como `L2-07` si hay datos no regenerables o G-4 si hay datos personales). No exige PR general ni checklist DoD como obligación adicional. |
| **L2** | CORE + `L2-01`…`L2-09`. | Añade puerta de calidad `L2-01`, pruebas/seguridad/operación, `docs/state.md`, PR o auto-revisión guiada registrada y el resto de requisitos L2 aplicables. |
| **L3** | CORE + `L2-01`…`L2-09` + `L3-01`…`L3-07`. | Añade compuertas y controles L3; `L3-02` exige DoD; revisión por pares en equipo o alternativa documentada en unipersonal; arquitectura, seguridad, operación y gobernanza de agentes aplicables. |

- **Nivel efectivo y refuerzos:** es el máximo entre el nivel base del componente y los refuerzos aplicables al área ([core/maturity-model.md](../core/maturity-model.md) §5). Si una dimensión es alta, todo el componente es L3; los refuerzos no rebajan el nivel. La comprobación incluye las reglas que se activen por refuerzo o por condición (por ejemplo, datos personales G-4; datos no regenerables `L2-07`; agentes `CORE-10`, `L2-08`, `L3-07`).
- **Perfiles tecnológicos:** son opt-in; solo aplican sus reglas si el proyecto adopta el perfil y usa la tecnología. Un proyecto sin contenedores no adopta Docker; uno sin base de datos no adopta `PG-*`/`SQL-*`. Las reglas de perfil aplicables se comprueban en su nivel efectivo.

**Categorías (no intercambiables):**

| Categoría | Significado | Efecto en la DoD |
|---|---|---|
| **Obligatorio** | Exigido por una regla `CORE-*`, `L2-*`, `L3-*` o de perfil adoptado cuya condición de aplicación concurre. | Incumplirlo sin exención registrada es una brecha y no permite declarar terminado. |
| **Condicional** | La regla solo aplica si se da una condición (por ejemplo, hay agentes, hay datos no regenerables, hay API expuesta). | Si la condición no se da, se registra «no aplica» con motivo; no es exención. |
| **Recomendado** | Práctica sugerida que no obliga. | Si se omite no exige exención ni bloquea; si se adopta no se convierte en requisito. |
| **Opcional** | Alternativa o medio admitido no exigible. | Su ausencia no incumple mientras se cumpla el comportamiento obligatorio. La herramienta concreta es un ejemplo. |

**Reglas de aplicación:**

- Las obligaciones se rigen por [core/README.md](../core/README.md) §2–§4: solo CORE, requisitos de nivel y perfiles adoptados crean obligaciones; esta plantilla no.
- **No aplica** (la condición no concurre) no es una exención; se registra con motivo y no requiere aprobación de exención ([core/maturity-model.md](../core/maturity-model.md) §8.1).
- **Exención:** solo para una regla obligatoria concreta, con motivo, alcance, alternativa/mitigación, fecha y revisión, aprobador y demás campos de [core/maturity-model.md](../core/maturity-model.md) §8; nunca implícita. Se registra en el registro canónico de estado (sección «Nivel y estado» del README en L1; `docs/state.md` en L2/L3; C-5/DR-05).
- La DoD no relaja obligaciones: ante dos reglas aplicables se cumple la más exigente ([core/README.md](../core/README.md) §3.2).
- El uso de la checklist como herramienta de trabajo **no es una obligación adicional en L1/L2**. En L3, `L3-02` exige DoD; la plantilla concreta es una forma de cumplirla, no una exigencia de formato adicional.

## 3. Validación, pruebas y evidencia

Se comprueban las validaciones y pruebas exigidas por CORE, nivel efectivo y perfiles adoptados, con evidencia suficiente y reproducible:

- **Formato y linting:** comando documentado y ejecutable cuando hay código fuente o equivalente del ecosistema (`CORE-05`); si no hay herramienta aplicable, se aplica la exención o «no aplica» que corresponda.
- **Tests y regresión:** `CORE-06` exige pruebas deterministas y comando documentado para lógica no trivial y al menos un test por bug corregido; un script estrictamente lineal puede eximirse con justificación escrita. `L2-02` añade integración cuando hay persistencia o integraciones; `L3-03` añade estrategia por riesgo, E2E críticos, gestión de flaky y pruebas de seguridad/carga cuando aplique. **No se inventan umbrales ni porcentajes globales de cobertura** (`CORE-06`, `L3-03`; decisión F-3).
- **Puerta de calidad:** en L2+ la puerta `L2-01` se evidencia con CI si existe o con comandos locales registrados; la CI es recomendada cuando es gratuita y sencilla, nunca obligatoria sin aprobación expresa (D-3; R-02). Las compuertas comprueban reglas existentes y no crean requisitos nuevos.
- **Seguridad:** si el cambio afecta a límites de confianza, entradas, permisos, datos, secretos o superficie de agentes, se aplican `CORE-03`, `CORE-07`, `L2-06`, `L3-04` y G-4 cuando corresponda; los datos no regenerables activan backup y restauración probada (`L2-07`/`L3-05`); con agentes aplican `CORE-10` y los requisitos de nivel (`L2-08`, `L3-07`).
- **Evidencia:** indica qué se comprobó, cómo (comando, CI si existe, revisión, documento o configuración), cuándo y con qué resultado; enlaza o registra la ruta si existe. Los comandos se registran con su resultado real; los escaneos de secretos se registran sin reproducir valores sensibles. «Cumple» sin evidencia es «pendiente de evidencia» ([core/documentation-system.md](../core/documentation-system.md) §12; [validation/checklist.md](../validation/checklist.md)).
- **Reproducibilidad:** los comandos documentados deben existir y ser ejecutables (`CORE-02`); las pruebas deben ser deterministas y el resultado debe poder repetirse. Las evidencias caducan si cambia el riesgo, la configuración, las dependencias críticas o el nivel.

## 4. Documentación

La documentación se actualiza cuando el cambio la afecta y según el nivel y las reglas aplicables ([core/documentation-system.md](../core/documentation-system.md) §2–§3, §16–§18). No se exige documentación que no corresponda al proyecto o al cambio, ni se crean documentos vacíos o «para el futuro».

- **README:** mantiene veraz el contrato mínimo (`CORE-02`, `CORE-08`): propósito, requisitos, ejecución, configuración, tests y licencia/decisión; enlaza a `docs/` sin copiar guías extensas.
- **`AGENTS.md`:** se actualiza si cambian comandos, convenciones o límites cuando se usan agentes; obligatorio en L2/L3 con agentes (`L2-08`, `CORE-10`), recomendado en L1. Sin agentes no aplica.
- **Registro canónico de estado:** en L2/L3, `docs/state.md` se actualiza cuando cambia nivel, estado, pendientes, próximo paso, exención o deuda que corresponda (`L2-09`, `L3-01`; `C-5/DR-05`). En L1 no hay obligación general de mantener registro de estado: la sección «Nivel y estado» del README es la ubicación canónica si se registra (clasificación recomendada), y el registro de exenciones es obligatorio cuando existen exenciones.
- **Arquitectura y ADR:** arquitectura breve en L2 y completa en L3; ADR/MADR para decisiones significativas (`L2-03`, `L3-01`); en L1 es recomendado si hay decisiones relevantes.
- **CHANGELOG y versión:** cuando hay releases versionadas o consumidores externos (`L2-05`, `H-3`); recomendado en todo L2; no obligatorio en L1.
- **Operación, API, testing, documentación legal:** cuando existan y apliquen (`L2-07`, `L2-09`, `L3-04`, `L3-05`, `L3-06`).
- **Sin duplicación:** un dato, un lugar; README enlaza en L2/L3 a `docs/state.md` y no copia su tabla; la arquitectura se documenta una vez (el ADR registra la decisión y no repite el diagrama); el CHANGELOG registra qué cambió y no sustituye al estado/pendientes; no se escriben cifras manuales que puedan contradecir la salida real ([core/documentation-system.md](../core/documentation-system.md) §2.1, §18).

## 5. Revisión y aprobación

Se respetan las reglas existentes; una recomendación de revisión no se convierte en obligación nueva:

- **L1:** no hay obligación general de PR (D-4; R-04). La auto-revisión es recomendada; sin agentes no es obligatoria. Con agentes, la revisión humana del diff real es obligatoria en todos los niveles (`CORE-10(b)`).
- **L2 unipersonal:** PR o auto-revisión guiada del diff registrada (checklist/PR), según `L2-04`; no equivale a revisión independiente y no se presenta como tal.
- **L2 en equipo:** PR y revisión por pares antes de integrar en la principal (`L2-04`); la mera apertura de un PR no equivale a revisión por pares. Protección de rama si hay equipo (`L2-01`).
- **L3 en equipo:** PR con revisión por pares (`L3-02`); aprobaciones humanas registradas para acciones irreversibles (`CORE-09`, `L3-07`). Para exenciones y decisiones que lo exigen, revisión técnica por la persona designada y aprobación del owner, diferenciadas y registradas ([core/maturity-model.md](../core/maturity-model.md) §8; H-04); la revisión no sustituye automáticamente la aprobación del owner.
- **L3 unipersonal:** si no hay revisor independiente, se aplica la alternativa documentada de `L3-02` que preserve el control (auto-revisión reforzada con checklist, aprobación registrada, protección de rama/merge controlado y evidencia). En exenciones se aplica el autocontrol reforzado documentado de §8 (motivo, riesgo, alternativa, evidencias, owner, fechas y declaración expresa). **Nunca se presenta como revisión independiente.**
- **Aprobaciones humanas:** las acciones irreversibles o de alto impacto requieren aprobación humana explícita y registrada (PR, commit, estado o registro de operación); agentes y automatismos no la sustituyen (`CORE-09`). En L3 con equipo se añade separación de funciones cuando corresponda.
- **Agentificación:** con agentes, el cambio generado pasa por las mismas puertas de validación que el código humano y por revisión humana del diff real (`CORE-10(b)`); `AGENTS.md` no es una barrera de seguridad por sí sola (`CORE-10`).

## 6. Excepciones, deuda y trabajo pendiente

La DoD nunca permite declarar terminado un cambio ocultando incumplimientos o riesgos relevantes. Se usan los mecanismos existentes, sin crear un sistema paralelo:

| Situación | Tratamiento | Base |
|---|---|---|
| **Requisito no aplicable** | Registrar «no aplica» con motivo cuando la condición de aplicación no se da; no es exención ni requiere aprobación de exención. | [core/maturity-model.md](../core/maturity-model.md) §8.1 |
| **Exención autorizada** | Solo para una regla obligatoria concreta y aplicable; registrar ID, regla, motivo, alcance, alternativa/mitigación, fecha y revisión, aprobador y campos de revisión que correspondan (equipo: revisión técnica designada + aprobación del owner; L3 unipersonal: autocontrol reforzado con riesgo, evidencias y declaración). Nunca implícita. | [core/maturity-model.md](../core/maturity-model.md) §8; C-3 |
| **Deuda técnica conocida** | Registrar con impacto, acción, responsable y próximo paso en el estado/docs cuando el nivel lo exija o el proyecto lo mantenga; en proyectos existentes, la deuda previa se registra sin normalización retroactiva masiva (B-4). El registro de deuda **no equivale a cumplimiento** ni sustituye una exención cuando un requisito aplicable no se cumple. | [core/maturity-model.md](../core/maturity-model.md) §10; `L2-03`, `L2-09`, `L3-01`; B-4 |
| **Defectos o incidencias pendientes** | Si afectan a una obligación aplicable, son brecha: no se declara terminado salvo exención vigente. Si no afectan a una obligación aplicable, se registran como observación/pendiente con impacto y siguiente paso según el nivel, sin ocultarlos. | [validation/checklist.md](../validation/checklist.md); [core/maturity-model.md](../core/maturity-model.md) §10 |
| **Riesgos residuales** | Los riesgos residuales relevantes deben quedar explícitos; si afectan a una obligación aplicable, bloquean el cierre salvo exención vigente. Se registran por el mecanismo existente que corresponda (exención de §8, estado cuando el nivel lo exija o informe de validación), sin crear aprobaciones nuevas. | `CORE-09`; [core/maturity-model.md](../core/maturity-model.md) §8, §10; [validation/checklist.md](../validation/checklist.md) |
| **Trabajo aplazado** | Si forma parte del alcance obligatorio del cambio, impide declararlo terminado. Si es trabajo futuro fuera de alcance, se registra como pendiente/próximo paso en el registro canónico cuando corresponda; no se presenta como hecho. | [guides/methodology.md](../guides/methodology.md) §4–§5; `CORE-08`; `L2-09` |

En L1 no existe una obligación general de mantener un registro de deuda técnica; esta excepción no autoriza a ocultar un requisito aplicable incumplido ni un riesgo relevante.

## 7. Resultado de la comprobación

La evaluación por criterio usa los estados de validación existentes: `cumple`, `exento`, `no aplica`, `no cumple` y `pendiente de evidencia` ([validation/checklist.md](../validation/checklist.md)). En criterios recomendados se anota hecho/omitido/no aplica, sin efecto de bloqueo ni exención.

El **resultado global** de la DoD distingue:

| Resultado | Significado | Condición |
|---|---|---|
| **Terminado** | Todas las obligaciones aplicables están cumplidas o válidamente exentas/no aplicables, con evidencia, documentación y revisiones/aprobaciones exigibles. | Todas las obligaciones aplicables en `cumple`, `exento` (con exención vigente) o `no aplica` justificado; sin observaciones/deuda pendiente que registrar. |
| **Terminado con observaciones o deuda registrada** | El cambio puede cerrarse, pero quedan observaciones, deuda técnica, riesgos residuales o trabajo diferido registrados por los mecanismos existentes que no incumplen una obligación aplicable sin exención. | Todas las obligaciones aplicables en `cumple`, `exento` o `no aplica` con evidencia; lo pendiente está registrado y no sustituye una exención. |
| **No terminado** | No puede declararse terminado. | Hay `no cumple` sin exención vigente, `pendiente de evidencia` en obligación aplicable, falta evidencia/documentación/revisión/aprobación exigible, o un incumplimiento/riesgo relevante no declarado. Se indica motivo/brecha y siguiente paso. |

Esta distinción no contradice la metodología ni el sistema de madurez: el registro de deuda no equivale a «cumple» y no sustituye una exención (§6). Los estados globales son un criterio práctico de cierre propuesto para esta plantilla, no una nueva regla normativa ni un sustituto del informe de validación.

## 8. Trazabilidad

No existe una necesidad `N-*` específica para la Definition of Done en la matriz de trazabilidad; la DoD materializa la metodología y las plantillas H-1. Las `N-*` citadas son las existentes que respaldan los bloques; no se inventan identificadores.

| Bloque | Fuentes normativas y decisiones | Tipo |
|---|---|---|
| Concepto, propósito, diferencias con aceptación/tareas/procedimiento (§1) | [core/README.md](../core/README.md) §2–§4; [guides/methodology.md](../guides/methodology.md) §6; H-1; N-03, N-24; distinción con criterios de aceptación: criterio práctico propuesto | Decisión aprobada y materialización; distinción práctica sin regla con ID |
| Aplicación por nivel, capas, categorías y uso no obligatorio de la checklist (§2) | [core/core-rules.md](../core/core-rules.md) `CORE-01`…`CORE-10`; [core/maturity-model.md](../core/maturity-model.md) §2, §5–§6, §8, §8.1; [core/README.md](../core/README.md) §2–§4; C-1, C-3, C-5/DR-05, R-01, R-05; `L3-02`; [guides/methodology.md](../guides/methodology.md) §6; H-1 | Normativo y decisiones aprobadas |
| Validación, pruebas, puerta de calidad y evidencia (§3) | `CORE-02`, `CORE-03`, `CORE-05`, `CORE-06`, `CORE-07`, `CORE-10`; `L2-01`, `L2-02`, `L2-06`, `L2-07`, `L3-03`, `L3-04`, `L3-05`, `L3-07`; [validation/checklist.md](../validation/checklist.md); D-2, D-3, D-5, F-3, F-5, G-4, I-1…I-7, R-02, R-04; N-01, N-04, N-05, N-07, N-09, N-12, N-18 | Normativo, decisiones y sistema de validación |
| Documentación y no duplicación (§4) | `CORE-02`, `CORE-08`, `CORE-10`; `L2-03`, `L2-05`, `L2-07`, `L2-08`, `L2-09`; `L3-01`, `L3-04`, `L3-05`, `L3-06`; [core/documentation-system.md](../core/documentation-system.md) §2, §2.1, §3, §16–§18; D-5, H-1…H-4, C-5/DR-05; N-02, N-03 | Normativo y decisiones |
| Revisión y aprobación (§5) | `CORE-09`, `CORE-10(b)`; `L2-01`, `L2-04`; `L3-02`, `L3-07`; [core/maturity-model.md](../core/maturity-model.md) §8; D-4, H-04, I-1; R-04; DR-06(d); [guides/methodology.md](../guides/methodology.md) §7 | Normativo y decisiones aprobadas |
| Excepciones, deuda, defectos, riesgos y pendientes (§6) | [core/maturity-model.md](../core/maturity-model.md) §8, §8.1, §10; C-3, B-4; `L2-03`, `L2-09`, `L3-01`; [validation/checklist.md](../validation/checklist.md); [guides/methodology.md](../guides/methodology.md) §6; N-03, N-13, N-18 | Normativo, decisiones y criterios de aplicación |
| Resultados de la comprobación (§7) | [validation/checklist.md](../validation/checklist.md); [core/maturity-model.md](../core/maturity-model.md) §8.1, §10; [guides/methodology.md](../guides/methodology.md) §6; nombres y condiciones de los tres resultados globales: criterio práctico propuesto | Normativo y criterio práctico propuesto (no aprobado como regla) |
| Tabla de comprobaciones de la plantilla | [guides/methodology.md](../guides/methodology.md) §6 (criterios y respaldo); H-1; D-4; `CORE-01`…`CORE-10`; `L2-01`…`L2-09`; `L3-01`…`L3-07` | Materialización de metodología y decisiones; sin reglas nuevas |

## 9. Propuestas y cuestiones pendientes (no aprobadas)

- **Propuesta 1 — nombre y definición de los resultados globales:** confirmar los términos «Terminado», «Terminado con observaciones o deuda registrada» y «No terminado» como criterio práctico de cierre de la plantilla. No sustituyen los estados `cumple`/`no cumple`/`exento`/`no aplica`/`pendiente de evidencia` de `validation/checklist.md`.
- **Propuesta 2 — ubicación de la referencia:** este archivo reúne la plantilla copiable y la referencia de DoD porque el único artefacto previsto para MVP-07 es `templates/definition-of-done.md` y `guides/methodology.md` está validado y congelado en esta ejecución. Confirmar si la referencia debe mantenerse aquí o trasladarse en una futura intervención a `guides/methodology.md` .
- **Propuesta 3 — actualizaciones diferidas tras la aceptación:** actualizar las menciones «pendiente de validación en MVP-07» de `guides/methodology.md` y registrar la aceptación de MVP-07 en el registro correspondiente; no se hicieron en esta ejecución por restricción expresa.
- **Cuestión abierta de revisión:** la exigencia de revisión técnica por persona designada y aprobación del owner está regulada para exenciones y decisiones que lo requieren (`core/maturity-model.md` §8; H-04; `guides/methodology.md` §7); para cambios generales en L3 con equipo rige la revisión por pares de `L3-02` y las aprobaciones humanas de `CORE-09`/`L3-07`. Si el propietario desea extender la revisión designada + aprobación del owner a todo cambio L3 en equipo, requeriría una decisión y una regla nuevas; esta DoD no lo introduce.
