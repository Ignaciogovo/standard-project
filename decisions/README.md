# Registro de decisiones del estándar

Registro vivo de decisiones (ADR) y trazabilidad de `standard-project` v0.1. **No crea reglas ni obligaciones normativas nuevas**; las obligaciones viven en [`core/`](../core/README.md), [`profiles/`](../profiles/) y el modelo de madurez.

**Materializado en:** MVP-13 (2026-12-26).
**Fuentes:** [`provenance.md`](provenance.md), [`traceability.md`](traceability.md) y los ADR de este directorio.

## Índice de ADR

| ADR | Título | Estado | Fecha | Origen |
|---|---|---|---|---|
| [0001](0001-arquitectura-capas-y-version-inicial.md) | Arquitectura por capas, CORE de diez reglas y versión inicial 0.1.0 | Parcialmente aceptada: DR-02/05/06/07 aprobadas; DR-01 aplicada, ratificación expresa pendiente | 2026-12-26 | DR-01, DR-02, DR-05, DR-06, DR-07; decisiones B–K; K-1 |
| [0002](0002-integracion-ia-portable-y-ampliacion-skills.md) | Integración IA portable y ampliación autorizada de Skills en MVP-08 | Aceptada (alcance base y ampliación O-16) | 2026-12-26 | DR-10; I-1…I-7; O-16; autorización del propietario 2026-12-26 |
| [0003](0003-gobernanza-versionado-y-distribucion.md) | Gobernanza, versionado semántico y distribución por referencia + copia de plantillas | No aprobada en su conjunto: K-1 aplicada; DR-04 y DR-12 implementadas materialmente, aprobación formal pendiente; O-02/DR-14 resuelta posteriormente por ADR-0006 (estado histórico del ADR conservado) | 2026-12-26 | K-1, B-6, DR-04 (implementación material, aprobación formal pendiente), DR-12 (implementación material, aprobación formal pendiente), DR-14 (resuelta por ADR-0006 el 2026-12-27) |
| [0004](0004-modelo-madurez-aclaraciones-propietario.md) | Aclaraciones del modelo de madurez aprobadas por el propietario (H-01, H-04, H-05.2) y limitaciones de trazabilidad | Aceptada | 2026-12-25 / formalizada 2026-12-26 | D-01, D-02, D-03, D-04; H-01, H-04, H-05.2; O-09 |
| [0005](0005-definition-of-done-decisiones-propietario.md) | Decisiones del propietario sobre Definition of Done (D-06, D-07, D-08) | Aceptada | 2026-12-26 | D-06, D-07, D-08; MVP-07 |
| [0006](0006-licencias-por-material.md) | Licencias por material y límites de redistribución de terceros | Aceptada por el propietario | 2026-12-27 | B-6; O-02/DR-14; autorización del propietario 2026-12-27 |
| [0007](0007-skills-init-adopt-y-distribucion-opencode.md) | Skills `standard-project-init` y `standard-project-adopt` y distribución para OpenCode | Propuesta pendiente de validación final | 2026-12-29 | Plan de dos skills aprobado por el propietario; fases 1–6 |

## Decisiones pendientes (no se crean ADR aprobados)

Estas cuestiones están pendientes de decisión expresa del propietario y se gestionan en este registro. **No se registran como ADR aceptados** hasta que exista decisión expresa; la implementación material o la aceptación histórica de un MVP no sustituyen esa decisión. **O-02/DR-14 quedó resuelta el 2026-12-27** (ver ADR-0006 y «Decisiones resueltas por el propietario» más abajo) y ya no figura como pendiente. La aceptación de MVP-10, MVP-11, MVP-12 y MVP-13 no se interpreta como aprobación formal de DR-04, DR-08, DR-09 ni DR-12.

| ID | Cuestión | Recomendación / nota |
|---|---|---|
| **DR-01** | Ratificación expresa del modelo de capas y precedencia descrito en [core/README.md](../core/README.md) §3. | Aplicada en `core/README.md` y vinculada a la aceptación histórica de MVP-01 (que se conserva); no consta acto expreso separado de ratificación. Pendiente de ratificar, mantener pendiente o reabrir; no reabre MVP-01. |
| **O-07** | Aceptación formal de la limitación de trazabilidad de `CORE-01` (sin `N-*` específica). | Recomendación: aceptar la limitación como en O-09, sin reducir obligatoriedad ni validación de `CORE-01`; no inventar `N-*`. O-07 sigue abierta. |
| **O-11 / DR-03** | Confirmación formal de la estructura documental con `core/documentation-system.md` independiente, su relación con `core/maturity-model.md` y el mapeo diseño→producto. | Armonización documental realizada el 2026-12-26; falta confirmación expresa del propietario. O-16 (Skills) está resuelta y se mantiene separada; no forma parte de esta confirmación. |
| **DR-04** | Aprobación formal del modelo de distribución por referencia de versión + copia inicial de plantillas (sin instalador, submódulos, subtree ni sincronización automática). | Implementado materialmente en MVP-12 (aceptado por el propietario el 2026-12-27, `README.md` §4.5); aprobación formal de la DR pendiente. Decisión separada de DR-12 y DR-14; no se presume aprobada por ADR-0003 ni por la aceptación del entregable. |
| **DR-08** | Aprobación formal de la validación v0.1 como checklist manual con estados y evidencia + comandos existentes, sin scripts. | Método usado durante la construcción; `validation/checklist.md` materializado y aceptado con observaciones en MVP-11 (2026-12-27); prueba de escritorio registrada en el expediente de construcción del estándar. Sin validación empírica del modelo (O-08). Aprobación formal pendiente. |
| **DR-09** | Aprobación formal del catálogo de cinco workflows MVP (`INIT`, `AUDIT`, `NORMALIZE`, `VALIDATE`, `MAINTAIN`; `UPDATE` en V1). | Implementación materializada en `workflows/` y aceptada en MVP-10 (2026-12-27). Aprobación formal de la DR pendiente; no se modifica el catálogo para anticipar la decisión. |
| **DR-12** | Aprobación formal del versionado 0.x y la política de deprecación. | Implementado materialmente en MVP-12 (`README.md` §4 y §4.6; `CHANGELOG.md`; MVP-12 aceptado 2026-12-27); aprobación formal de la DR pendiente. Decisión separada de DR-04 y DR-14; no se presume aprobada por ADR-0003 ni por la aceptación del entregable. |
| **DR-13** | Elección de segunda herramienta para el piloto de portabilidad (Claude Code o Codex CLI). | Recomendación basada en portabilidad de `AGENTS.md`/`SKILL.md` y disponibilidad; requiere decisión antes del Piloto B (O-17). Fuera del alcance de preparación de esta intervención. |
| **DR-11** | Aprobación formal del diseño de pilotos de la Fase 3 (K-2). | Este encargo autoriza pilotos concretos de O-17 y la preparación de O-08; el diseño formal permanece pendiente. Fuera del alcance de preparación de esta intervención. |

## Decisiones resueltas por el propietario

| Fecha | Decisión | Registro | Alcance |
|---|---|---|---|
| 2026-12-27 | **O-02/DR-14 — licencias por material:** CC BY 4.0 para contenido original no ejecutable; CC0 1.0 limitado a `templates/**` y `skills/project-documentation-audit/**`; terceros excluidos y sujetos a su licencia original; MIT reservado para código futuro inexistente; sin licencias ni avisos por carpeta fuera de las excepciones delimitadas; publicación no autorizada. | [`ADR-0006`](0006-licencias-por-material.md); `LICENSE`; `templates/LICENSE`; `skills/project-documentation-audit/LICENSE`; `README.md` §6 | Resuelve O-02/DR-14. **No resuelve** los permisos de redistribución de material de terceros ni autoriza su publicación: la exclusión no concede permiso. No aprueba DR-04/DR-08/DR-09/DR-12 ni modifica `VERSION`. |
| 2026-12-27 | **Aceptación de MVP-10, MVP-12 y MVP-13** conforme a criterios y dependencias verificados; se conserva la aceptación de MVP-09 y MVP-11 (esta última con observaciones). | `decisions/traceability.md` §2 y §4 | No implica cierre formal de Fase 2, versionado Git, tag, publicación ni aprobación formal de las DR pendientes. |

## Orientaciones de trabajo del propietario (no normativas)

Registro de decisiones de método que no aprueban reglas, no crean obligaciones ni modifican estados de decisiones existentes. No tienen identificador ADR/DR.

| Fecha | Decisión de trabajo | Alcance y límites | Referencia |
|---|---|---|---|
| 2026-12-27 | Adoptar la **Alternativa C como modelo de trabajo**, dejando explícitamente pendiente la clasificación normativa individual de cada control. | Es una decisión de método, no normativa. No aprueba la clasificación de ningún control; no declara ningún control eximible ni no eximible; no establece criterios definitivos de exención; no modifica `CORE-07` ni `core/maturity-model.md` §8; no crea obligaciones ni modifica estados de decisiones existentes. La clasificación normativa individual de cada control de `DCK-04` y su relación con `CORE-07` permanecen pendientes de decisión expresa del propietario. | Análisis de alternativas A (DCK-04 íntegramente no eximible), B (separación entre CORE y reglas técnicas de perfil) y C (modelo mixto de análisis individual), preparado para la decisión del propietario (2026-12-27); `profiles/docker.md` `DCK-04`; `core/core-rules.md` `CORE-07`; `core/maturity-model.md` §8. |

## Decisiones normativas del propietario sobre `DCK-08`…`DCK-12` (2026-12-27)

Registro de las decisiones expresas del propietario 1A–5A que materializan la propuesta técnica y normativa definitiva de las reglas Docker `DCK-08` a `DCK-12`. Quedan trazadas a su materialización en `profiles/docker.md`, `validation/checklist.md` y `decisions/traceability.md`. No crean una taxonomía nueva de decisiones ni un procedimiento de aprobación; se conservan los identificadores 1A–5A usados por el propietario.

| ID | Decisión | Alcance materializado | Trazabilidad |
|---|---|---|---|
| **1A** | `DCK-08` como concreción del mínimo privilegio de `CORE-07`: cada proceso dispone solo de identidades, grupos, capacidades y accesos necesarios; no admite `Exento`; UID 0 es presunción de riesgo que exige expediente suficiente (no prohibición universal); UID distinto de 0 no garantiza cumplimiento; misma acreditación en rootless/user namespaces cuando corresponda. Regla determinista UID 0: expediente inexistente/incompleto → `Pendiente de evidencia`; expediente completo con privilegios excesivos o escalada no justificada → `No cumple`; expediente completo que acredita mínimo privilegio → `Cumple`. | `profiles/docker.md` §3; `validation/checklist.md` §5.2 | `decisions/traceability.md` §3; `CHANGELOG.md` |
| **2A** | División `DCK-10.1` (prohibición de `Privileged=true` y equivalentes de control del host/kernel/otros contenedores, sin exención) y `DCK-10.2` (concesiones de alto riesgo que no alcanzan necesariamente ese umbral; exención individual conforme a §8 con los seis requisitos aprobados; lista de concesiones orientativa y no exhaustiva; la exención de `DCK-10.2` no autoriza `Privileged=true` ni equivalente de control del host, no subsiste si `DCK-10.1` no está en `Cumple` y no convalida `CORE-07`). | `profiles/docker.md` §3; `validation/checklist.md` §5.2 | `decisions/traceability.md` §3; `CHANGELOG.md` |
| **3A** | `DCK-12.2`: modalidad C-restringida permitida exclusivamente en L3 y bajo las ocho condiciones aprobadas (plantillas controladas en servidor, campos sensibles fijados/listas permitidas, cliente sin control libre de parámetros protegidos, validación íntegra de `DCK-08`/`DCK-09`/`DCK-10`/`DCK-11`, evitación de bypass, solo L3, evidencia suficiente de configuración y comportamiento efectivo y prohibición de convertirse en acceso libre al daemon o modalidad D encubierta). La modalidad D continúa como no conforme. | `profiles/docker.md` §3; `validation/checklist.md` §5.2 | `decisions/traceability.md` §3; `CHANGELOG.md` |
| **4A** | `DCK-11`: exenciones reforzadas conforme a §8 para `network_mode: host` o namespaces de red del host, limitadas al proceso o contenedor concreto y con necesidad funcional, alternativas evaluadas, justificación, inventario de listeners/servicios expuestos, evaluación de `DCK-09` y `DCK-10`, revisión de listeners loopback, riesgos/medidas compensatorias, responsable y fecha o condición de revisión; no global/genérica; no exime `DCK-09`, `DCK-10` ni `CORE-07`. Un proceso fuera de contenedores es cambio arquitectónico o supuesto de no aplicabilidad, no cumplimiento automático. | `profiles/docker.md` §3; `validation/checklist.md` §5.2 | `decisions/traceability.md` §3; `CHANGELOG.md` |
| **5A** | `DCK-12.3`: clasificación de controles autónomos del intermediario: `DCK-12.3.a` control de acceso efectivo obligatorio por cliente/operación o equivalente (sin `Exento`; equivalente acreditado = `Cumple`); `DCK-12.3.b` minimización de respuestas, `DCK-12.3.c` auditoría y `DCK-12.3.d` límites operativos con exención individual §8 y límites de CORE (los registros nunca incorporan secretos/credenciales); `DCK-12.3.e` obligación no eximible de reevaluación ante cambios relevantes de versión de API, con mecanismo equivalente acreditado como `Cumple`. | `profiles/docker.md` §3; `validation/checklist.md` §5.2 | `decisions/traceability.md` §3; `CHANGELOG.md` |

**Nota histórica de la alternativa C:** la orientación de trabajo «Alternativa C» registrada el 2026-12-27 se conserva íntegra como decisión de método de ese momento. Las decisiones 1A–5A resuelven después la clasificación normativa individual que allí figuraba pendiente y retiran `DCK-04`, cuyo contenido se descompone en `DCK-08`…`DCK-12`; `DCK-04` no se reutiliza como identificador vigente.

### Precisiones del propietario para la intervención documental definitiva (2026-12-27)

Precisiones vinculantes adoptadas por el propietario tras el informe de revisión. No reabren ni modifican el contenido sustantivo de 1A–5A, no crean reglas nuevas, no aceptan MVP y no cierran observaciones. Se registran separadas para preservar su trazabilidad.

| ID | Precisión | Alcance materializado | Límites conservados | Trazabilidad |
|---|---|---|---|---|
| **P-1** | **Alcance de `DCK-12`:** excluir del ámbito y de la clasificación A/B/C/D la administración de confianza (Docker CLI/Compose/CI/CD de administradores, propietarios o pipelines de confianza); no es una exención; `DCK-12` sigue aplicando a cargas de trabajo, aplicaciones que acceden al daemon, intermediarios/proxies/API expuestas, servicios que proporcionan acceso al plano de control y cualquier mecanismo que permita a una carga o tercero operar Docker. | `profiles/docker.md` §3 y §3.3; `validation/checklist.md` §5.2 | No autoriza montar `/var/run/docker.sock` en cargas, exponer el daemon a redes/clientes no confiables, acceso administrativo indirecto sin controles, elusión de `DCK-08`/`DCK-10`/`DCK-11` ni etiquetar como administración de confianza a un intermediario real; en duda se evalúa la capacidad efectiva concedida, no solo la herramienta. | No modifica 3A; C-restringida sigue opcional, solo L3 y con las ocho condiciones; D sigue no conforme. |
| **P-2** | **Proporcionalidad de evidencia `DCK-08`/`DCK-11`:** la profundidad y extensión de la evidencia se escalan al nivel: L1 evidencia básica suficiente; L2 documentada; L3 reforzada. | `profiles/docker.md` §3.1 y §5; `validation/checklist.md` §5.2 | Se mantienen íntegramente 1A y 4A, la no eximibilidad de `DCK-08`, la prohibición por defecto de `network_mode: host`, todos los campos/condiciones de la exención reforzada de `DCK-11`; no se reducen requisitos sustantivos; UID distinto de 0 no es cumplimiento automático; no hay `Exento` para `DCK-08`; no hay exenciones globales/genéricas; la falta de evidencia no es `Cumple` ni `No aplica`; no se exigen expedientes exhaustivos cuando basta evidencia breve y verificable. | No modifica 1A ni 4A; proporcionalidad de demostración, no eliminación de obligaciones. |
| **P-3** | **Regularización de MVP-09/MVP-11:** actualizar el criterio de aceptación de MVP-09 a los diez requisitos vigentes con trazabilidad del criterio original; actualizar registros/cobertura de MVP-11 a la serie Docker vigente, cinco estados y alcance de `DCK-12`; preservar el dictamen y las observaciones abiertas de MVP-11. | `validation/checklist.md` | No acepta MVP-09 ni MVP-11, no cierra observaciones ni incrementos, no cambia estados O/DR/MVP, no introduce obligaciones nuevas, no declara validación dinámica Docker. | `decisions/traceability.md` §2 y §4; `CHANGELOG.md` |

**Nota de estado posterior:** la intervención P-1/P-2/P-3 se conserva como registro histórico de lo que decidió en su fecha. Con posterioridad, el propietario aceptó MVP-09 y MVP-11 el 2026-12-27 (MVP-11 con observaciones) y, en la intervención documental de licencias y cierre documental del 2026-12-27, aceptó MVP-10, MVP-12 y MVP-13 tras verificar criterios y dependencias (ver `decisions/traceability.md`). Sin operaciones Git ni publicación.

## Licencias por material (decisión vigente)

La propuesta de O-02/DR-14 quedó **resuelta por decisión expresa del propietario el 2026-12-27** en [`ADR-0006`](0006-licencias-por-material.md). La clasificación histórica y el análisis de alternativas se conservan en `decisions/0003` (sin reescribirlo).

| Material (aportaciones originales) | Ubicación / patrón | Licencia vigente | Límite |
|---|---|---|---|
| Texto del estándar, guías, workflows, validación, decisiones, README, CHANGELOG y demás contenido no ejecutable | Alcance general del `LICENSE` raíz | CC BY 4.0 | Terceros excluidos; atribución, enlace a la licencia e indicación de cambios |
| Plantillas copiables | `templates/**` | CC0 1.0 | Terceros excluidos; solo esta carpeta y la Skill funcional son excepción CC0 |
| Skill funcional | `skills/project-documentation-audit/**` | CC0 1.0 | Terceros excluidos; no se extiende a otras Skills o carpetas |
| Evidencia histórica y control de construcción | Material histórico conservado fuera de la distribución | CC BY 4.0 solo para obra original | Terceros excluidos; sin licencias ni avisos por carpeta; revisión de permisos y confidencialidad antes de publicar |
| Código ejecutable futuro | Scripts, validadores, adaptadores (no existen en v0.1) | Reservado para MIT cuando exista | No licenciado por el `LICENSE` actual |
| Terceros | Cualquier ubicación | Licencia o términos originales | Excluidos de CC BY 4.0 y CC0 1.0; **la exclusión no concede permiso de redistribución** |

**Publicación pendiente de revisión:** las licencias están resueltas, pero la publicación no está autorizada y requiere revisar los permisos y limitaciones de terceros identificados en ADR-0006 (guías, plantillas, Skills y demás material público). No se ha eliminado ni alterado contenido histórico.

**Separación de O-16:** O-16 (ampliación autorizada de Skills en MVP-08) fue **resuelta por decisión expresa del propietario el 2026-12-26**; no es una decisión pendiente ni se agrupa con O-11/DR-03. DR-10 se mantiene aprobada en su alcance base y en la ampliación O-16, con los elementos excluidos no aprobados.

## Cómo se mantiene

- Se añade un ADR nuevo para cada decisión importante; un ADR aceptado no se reescribe salvo erratas o enlaces (se reemplaza por otro ADR y se actualiza el estado).
- Los cambios de reglas siguen el proceso K-1 y se reflejan en `CHANGELOG.md` y en la versión.
- La matriz de trazabilidad viva está en [`traceability.md`](traceability.md) y relaciona necesidades, evidencias, decisiones, reglas, niveles, perfiles, entregables, validaciones, exenciones y cambios **solo cuando la relación existe**; no inventa relaciones.
