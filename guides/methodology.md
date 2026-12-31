# Metodología de desarrollo

**Estado:** guía explicativa de la v0.1; **no crea obligaciones nuevas ni reglas propias**. Las obligaciones aplicables viven en `CORE-*`, en los requisitos `L2-*`/`L3-*` y en los perfiles adoptados; las prácticas sin una regla con ID detrás son recomendaciones o guía operativa.
**Alcance:** proyectos nuevos y existentes que adoptan el estándar, en L1, L2 y L3.
**Relación:** el vocabulario, las capas y la precedencia se rigen por [core/README.md](../core/README.md); las obligaciones universales están en [core/core-rules.md](../core/core-rules.md); los requisitos por nivel, refuerzos y exenciones están en [core/maturity-model.md](../core/maturity-model.md); los mínimos documentales están en [core/documentation-system.md](../core/documentation-system.md). La plantilla de apoyo para el cierre es [templates/definition-of-done.md](../templates/definition-of-done.md), validada y aceptada en MVP-07 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).

---

## 0. Cómo leer esta guía: capas y categorías

Solo las capas normativas crean obligaciones: CORE, requisitos por nivel y perfiles adoptados ([core/README.md](../core/README.md) §2–§3). Esta guía ordena en el tiempo esas reglas y **nunca las sustituye ni las amplía**. Si hay conflicto, prevalece la regla aplicable más exigente.

| Categoría | Significado en esta guía | Dónde se declara |
|---|---|---|
| **Obligatorio** | Práctica exigible cuando la regla aplicable lo es; incumplirla sin exención registrada es una brecha. | Siempre con ID de `CORE-*`, `L2-*`, `L3-*` o perfil adoptado. |
| **Recomendado** | Práctica sugerida que no obliga: si se omite no requiere exención ni bloquea la validación. | Notas y guía operativa; se marca expresamente. |
| **Opcional** | Alternativa o medio admitido que no es exigible; su ausencia no incumple mientras se cumpla el comportamiento obligatorio. | Reglas y guía; las herramientas son ejemplos. |
| **No aplica** | La condición de aplicación no se da (por ejemplo, sin agentes o sin datos no regenerables). Se registra con motivo; **no es una exención**. | [core/maturity-model.md](../core/maturity-model.md) §8.1. |

Esta metodología no impone Scrum, Kanban, Shape Up ni estimaciones por puntos. Las rondas descritas en §4 son una unidad ligera opcional compatible con trabajo continuo.

---

## 1. Principios de la metodología

1. **Proporcionalidad:** un cambio pequeño no recorre un proceso de fases; la profundidad de las actividades depende del nivel efectivo y del riesgo.
2. **Incrementalidad («clean as you code», B-4):** en proyectos existentes, los cambios y prácticas nuevos siguen el estándar; la deuda anterior se registra y se aborda por prioridad, sin normalización retroactiva masiva.
3. **Trazabilidad ligera:** cada cambio relevante queda en Git con commits comprensibles; el estado, la validación y las decisiones significativas quedan registrados cuando corresponda.
4. **Continuidad:** criterio orientativo: el estado actual del proyecto conviene que pueda reconstruirse desde el repositorio sin depender de la memoria del autor; no es una regla adicional.
5. **Validación antes de cerrar:** ningún trabajo se considera terminado sin pasar por las compuertas de su nivel o tener una exención registrada.
6. **Responsabilidad humana:** las acciones irreversibles requieren aprobación humana explícita (`CORE-09`).
7. **Utilidad primero:** no se crean documentos, ceremonias ni métricas que no ayuden a decidir o mantener. Sin problemática real, no se añade burocracia.

---

## 2. Ciclo de vida común

Diez etapas repetibles. La tabla describe un **flujo orientativo de trabajo** para aplicar en el tiempo las reglas ya definidas; no es una cascada ni una secuencia obligatoria de compuertas (§2.1). Los niveles L1/L2/L3 indican la profundidad esperada y las evidencias, no crean requisitos nuevos. Toda obligación concreta es la regla citada en la última columna; las prácticas sin ID se identifican como orientación o guía operativa. La relación entre etapas se resume en §2.1.

| # | Etapa | Qué se hace y aplicación por nivel | Respaldo normativo / evidencia |
|---|---|---|---|
| 1 | **Inicio** | Definir propósito, alcance mínimo, requisitos, licencia/decisión, clasificación de riesgo por componente (8 dimensiones) y nivel —en L1, la clasificación y su registro son prácticas recomendadas, no obligaciones documentales generales—; preparar higiene del repositorio. Aplica en L1 (versión ligera), L2 y L3 con la profundidad documental del nivel. | `CORE-01`…`CORE-04`, `CORE-08`; clasificación y registro en [core/maturity-model.md](../core/maturity-model.md) §3–§4, §9; skill `standard-project-init` (procedimiento de inicio). Evidencia: README o entrada equivalente, `.gitignore` si hay Git, licencia/decisión; en L1, registro de nivel/estado recomendado en la sección «Nivel y estado» del README si se registra (sin documentación de estado adicional); en L2/L3, `docs/state.md` o registro equivalente único y localizable con los campos de §9; exenciones conforme a §8 si existen. |
| 2 | **Análisis** | Entender problema, datos que trata, usuarios/exposición, límites de confianza y dependencias; en proyectos existentes, inventariar estado y deuda. L1: basta notas/estado para cambios no triviales. L2: análisis para cambios no triviales. L3: análisis con riesgos y datos documentados; inventario de datos/riesgos si aplica. | `CORE-03`, `CORE-04`, `CORE-07`; dimensiones en [core/maturity-model.md](../core/maturity-model.md) §3 y deuda en §10; auditoría en solo lectura de la skill `standard-project-adopt` en existentes. Evidencia: notas, plan breve o inventario; en L3, inventario de datos/riesgos si aplica. |
| 3 | **Planificación** | Decidir alcance del cambio, enfoque, pruebas necesarias, riesgos y criterios de cierre. Usar ronda o plan breve; SDD ligero **opcional** (I-5) solo en cambios medios/grandes de L2/L3. L1: recomendado; cuando el cambio toca lógica no trivial o seguridad, el diseño lo considera necesario (orientación sin regla propia con ID, apoyada en `CORE-06`/`CORE-07`). L2/L3: se aplica a cambios no triviales. | Práctica de guía apoyada en `CORE-06`, `CORE-07`, `CORE-08`, `L2-04`/`L3-02` y en el estado (`L2-09`/`L3-01`). Evidencia: ronda/plan breve o descripción del cambio. |
| 4 | **Diseño** | Elegir solución y arquitectura proporcional; registrar decisiones significativas en ADR. L1: ADR recomendado solo si hay decisiones relevantes. L2: ADR para decisiones significativas y arquitectura breve (`L2-03`). L3: ADR obligatorio y arquitectura/riesgos actualizados (`L3-01`). | `L2-03`, `L3-01`; `CORE-07` en límites de confianza. Evidencia: ADR/MADR, diagrama o esquema, decisión registrada. Plantillas: [ADR](../templates/ADR.md), [README](../templates/README.md). |
| 5 | **Implementación** | Cambios pequeños y legibles, en rama corta o principal según la estrategia documentada; código/configuración/documentación en el mismo cambio cuando corresponda; actualizar pruebas. | `CORE-04`, `CORE-05`, `CORE-06`, `CORE-08`; flujo de cambios en `L2-04`/`L3-02`. Evidencia: commits atómicos, diff revisable, salida de comandos. |
| 6 | **Validación** | Ejecutar formato/lint/tests; en L2+ compuerta de calidad reproducible `L2-01` (CI si existe, no obligatoria); comprobar secretos, dependencias y controles del nivel. Revisión del diff real (no solo el resumen de un agente): en L1, sin agentes, auto-revisión recomendada y sin PR obligatorio; con agentes, revisión humana del diff real obligatoria en todos los niveles (`CORE-10(b)`). En L2, con equipo, PR y revisión por pares (la mera apertura de un PR no equivale a revisión por pares); en L2 unipersonal, PR o auto-revisión guiada registrada, sin presentarla como revisión independiente (`L2-04`). L3 según `L3-02`. L1: comandos locales y revisión del diff. L2: compuerta `L2-01` + `L2-02` + `L2-04`. L3: compuertas completas + `L3-02`/`L3-03`/`L3-04` aplicables y controles `L3-05`/`L3-06`/`L3-07` cuando correspondan. | `CORE-03`…`CORE-07`, `CORE-09`, `CORE-10`; `L2-01`, `L2-02`, `L2-04`, `L2-06`; `L3-02`, `L3-03`, `L3-04`, `L3-05`, `L3-06`, `L3-07`. Evidencia: salida de comandos, checklist o resultado de `WF-VALIDATE` (`workflows/VALIDATE.md`). |
| 7 | **Documentación** | Actualizar README y `AGENTS.md` si cambian comandos o límites (en L1, `AGENTS.md` solo si existe y se usan agentes; en L2/L3, obligatorio con agentes, `CORE-10`/`L2-08`); estado; arquitectura/ADR; CHANGELOG si aplica. L2: estado, arquitectura breve, ADR, API/configuración cuando aplique. L3: índice, runbooks, postmortems y documentación legal cuando apliquen. No documentar lo que no existe. | `CORE-02`, `CORE-10`, `L2-03`, `L2-05`, `L2-08`, `L2-09`, `L3-01`, `L3-04`, `L3-05`, `L3-06`; [core/documentation-system.md](../core/documentation-system.md). Evidencia: documentos actualizados y veraces. |
| 8 | **Entrega** | Integrar en la rama principal con aprobación humana registrada (`CORE-09`); etiquetar versión y actualizar CHANGELOG si hay release o consumidores. L1: merge aprobado; si hay release o consumidores y corresponde identificar una versión, se recomienda tag/versión (recomendación de versionado, sin obligación general de etiquetar productos en L1). L2: compuerta de calidad en verde y versión/tag trazables cuando aplique (`L2-05`). L3: CD con aprobaciones, trazabilidad release/despliegue y verificación post-despliegue. Desplegar solo con aprobación humana registrada. | `CORE-08`, `CORE-09`; `L2-01`, `L2-05`, `L3-02`, `L3-05`. Evidencia: merge registrado, tag/versión cuando corresponda, CHANGELOG, evidencia de despliegue y verificación post-despliegue si aplica. |
| 9 | **Mantenimiento** | Revisar dependencias, seguridad, backups, documentación, deuda y exenciones; atender incidencias; aplicar mantenimiento planificado. L1: al retomar o cambiar el proyecto, con checklist de reentrada. L2: revisión periódica y al cerrar ronda/release; actualización de dependencias recomendada. L3: programa de mantenimiento/caducidades, vulnerabilidades con plazos, revisión periódica y anual. | `CORE-02`…`CORE-04`, `CORE-06`, `CORE-08`, `L2-06`, `L2-07`, `L3-04`, `L3-05`; `WF-MAINTAIN` (`workflows/MAINTAIN.md`). Evidencia: registro de revisión/fecha, dependencias actualizadas, exenciones revisadas. |
| 10 | **Evolución** | Cambiar alcance, nivel, arquitectura o el propio estándar de forma controlada; deprecar y retirar lo obsoleto. L1: actualizar nivel/README cuando cambie el proyecto. L2: añadir ADR, evaluación de impacto y actualización de arquitectura. L3: añadir gestión de cambios/deprecación y revisión de riesgos. Cambios de nivel según §7 de [core/maturity-model.md](../core/maturity-model.md); la evolución del estándar sigue K-1 ([README.md](../README.md) §4.2). | `CORE-08`, `L2-03`, `L2-09`, `L3-01`, [core/maturity-model.md](../core/maturity-model.md) §7; `WF-UPDATE` es V1 (el proceso K-1 está activo desde v0.1). Evidencia: ADR/estado actualizado, versión del estándar aplicada, retirada/archivo de lo obsoleto. |

**Nota de capas:** cuando una fila describe una práctica sin un ID de regla detrás, es guía operativa y no requisito. Si una práctica debe ser obligatoria, debe existir previamente como regla en CORE, niveles o perfil adoptado, con su validación y exención.

### 2.1 Relación entre etapas

- Las etapas 1–10 describen un **flujo orientativo de trabajo**; no constituyen una cascada ni una secuencia obligatoria de compuertas.
- Pueden combinarse, solaparse u omitirse cuando no resulten aplicables. En cambios pequeños, las etapas 2–4 pueden caber en el estado o en la descripción del cambio y las etapas 6–7 ejecutarse en el mismo ciclo de validación.
- Las evidencias se producen cuando correspondan según `CORE`, el nivel efectivo y los perfiles adoptados; **no se exige generar una evidencia ni un documento por cada etapa**.
- En un proyecto vivo, las etapas se repiten por cambios y rondas. Como orientación, un proyecto nuevo suele partir de 1→5 y uno existente suele entrar por la auditoría en solo lectura de la skill `standard-project-adopt` (etapa 2) y avanzar con su migración por tandas y cambios incrementales, sin que el orden ni la omisión de etapas funcione como compuerta de proceso.
- La continuidad de §1.4 sigue siendo un criterio orientativo y no añade controles de proceso.
- Los workflows materializan las etapas repetibles de validación y mantenimiento: `WF-VALIDATE` (6), `WF-MAINTAIN` (7/9) y `WF-UPDATE` (10, solo estándar y detalle en V1); el inicio (etapa 1) y la adopción de existentes (etapas 2–7) corresponden a las skills `standard-project-init` y `standard-project-adopt`. No crean controles de proceso nuevos ni exigen un documento de transición.

---

## 3. Proyectos nuevos y proyectos existentes

### 3.1 Proyecto nuevo

1. Skill `standard-project-init`: clasificar (en L1, clasificación y registro recomendados), crear el esqueleto mínimo adaptado al soporte (README o entrada equivalente, `.gitignore` si hay Git, licencia o decisión, `.env.example` si aplica, estrategia de ramas si hay Git, comandos de calidad si hay código) y `AGENTS.md` únicamente si se usan agentes. Sin agentes no aplica; con agentes en L1 es recomendado y con agentes en L2/L3 es obligatorio conforme a `CORE-10` y `L2-08`. La mera previsión de utilizar agentes en el futuro no activa la obligación.
2. Definir el primer cambio y validarlo según el nivel.
3. No crear carpetas ni documentos para funcionalidades futuras: solo lo que existe.

### 3.2 Proyecto existente (B-4)

1. **Auditoría inicial en modo solo lectura** (skill `standard-project-adopt`): no modifica, no commitea, no reescribe historial. Identifica nivel, brechas, secretos, trabajo fuera de control de versiones y deuda.
2. El propietario prioriza y autoriza el alcance de la migración por tandas de `standard-project-adopt`.
3. Normalización incremental: primero lo que evita pérdida o fuga (rotar secretos, commitear trabajo, backups), después higiene y CORE, después requisitos del nivel.
4. Toda **deuda previa** que no se aborde en el momento se registra en el estado con impacto y siguiente paso; no se oculta. El registro de deuda no equivale a cumplimiento ni sustituye una exención cuando un requisito aplicable no se cumple ([core/maturity-model.md](../core/maturity-model.md) §10).
5. Los cambios nuevos cumplen el estándar desde el primer momento.

### 3.3 Regla de no retroactividad

No se exige reescribir la historia, reformatear todo el código ni documentar retroactivamente todos los módulos. El alcance mínimo es:

- seguridad y pérdida de datos (secretos, trabajo fuera de Git, backups);
- artefactos que ya no deberían estar versionados o que exponen datos;
- documentación de entrada mínima (README; en L2/L3, `docs/state.md`; en L1, la clasificación y el registro de nivel/estado son recomendados y, si se registran, viven en la sección «Nivel y estado» del README, sin documentación de estado adicional);
- deuda registrada para el resto.

---

## 4. Rondas y unidades de trabajo

Las rondas son un patrón operativo ligero y **opcional**; no crean obligaciones nuevas. Un proyecto L1 puede trabajar en cambios pequeños directos en la rama principal si su estrategia documentada lo permite (`CORE-08`).

| Elemento | Práctica ligera |
|---|---|
| **Tablero único** | Cuando se registran estado, pendientes y próximo paso, viven en una sola fuente canónica ([core/documentation-system.md](../core/documentation-system.md) §16): en L2/L3, `docs/state.md`, con el README enlazando sin duplicar; en L1, la clasificación y el registro de nivel/estado son recomendados y, si existen, la ubicación canónica es la sección «Nivel y estado» del README, sin exigir documentación de estado adicional. |
| **Ronda / cambio** | Objetivo breve, alcance (docs / código / infra), esfuerzo orientativo opcional (XS/S/M), criterios de cierre y validaciones a ejecutar. |
| **Plan** | Para cambios pequeños basta con el estado o la descripción del PR; para cambios medios/grandes en L2/L3 puede usarse un plan ligero de SDD (opcional, I-5; plantilla detallada en V1). |
| **Cierre** | Commits en rama o integrados; tests y puerta de calidad en verde (CI si existe); documentación actualizada; tag/versión si hay release o consumidores y corresponde identificar una versión (recomendación de versionado en L1; `L2-05` en L2/L3); validación humana registrada cuando corresponda (`CORE-09`); estado actualizado. Las obligaciones concretas son las de `CORE-*`, `L2-*`, `L3-*` y perfil adoptado. |
| **Planes cerrados** | Pasan a histórico con su resultado; no se editan como si siguieran vigentes. |
| **Tamaño orientativo** | Ramas de hasta dos días y PR de hasta 400 líneas son **referencias no bloqueantes** (E-2); no se imponen como compuerta de CI. |

---

## 5. Estado actual del proyecto y continuidad

### 5.1 Dónde se registra

El registro canónico de nivel/estado/exenciones, cuando el proyecto lo mantiene, es único por proyecto (C-5 / `DR-05`). La decisión sobre la fuente única de verdad no añade por sí sola una obligación documental en L1:

- **L1:** la clasificación y su registro son prácticas recomendadas, no obligaciones documentales generales. Si el proyecto registra su nivel y estado en L1, la ubicación canónica es la sección «Nivel y estado» del README; no se exige crear ni mantener documentación de estado adicional. Las exenciones, si existen, se documentan conforme a las reglas aplicables (`C-3`; [core/maturity-model.md](../core/maturity-model.md) §8).
- **L2/L3:** `docs/state.md` es la fuente canónica; el README enlaza y no duplica.

Contenido para la continuidad (ver [core/documentation-system.md](../core/documentation-system.md) §16 y §9 de [core/maturity-model.md](../core/maturity-model.md)):

**L1 — información recomendada para la continuidad** (sin obligaciones documentales adicionales; la clasificación de las ocho dimensiones es recomendada y el registro de exenciones es obligatorio cuando existen exenciones, `C-3`):

- estado actual («estable», «en pausa», «en ronda/cambio»);
- qué está en curso y qué queda pendiente;
- decisiones pendientes con persona o aspecto que decide;
- último cierre y próximo paso;
- fecha de última revisión;
- nivel, perfiles adoptados, exenciones y última validación.

**L2/L3 — contenido exigible** conforme a `L2-09`, `L3-01`, [core/documentation-system.md](../core/documentation-system.md) §16 y §9 de [core/maturity-model.md](../core/maturity-model.md): el registro canónico `docs/state.md` incluye nivel, refuerzos, exenciones (con los campos de §8 del modelo de madurez cuando existan), estado actual, en curso, pendientes/decisiones, último cierre/próximo paso, fecha de última revisión, última validación y deuda técnica si aplica.

El detalle que no cabe en el registro (planes extensos, histórico de rondas) se enlaza o se conserva como histórico.

En L2/L3, las obligaciones de mantener el estado y la documentación se respaldan en `L2-09`, `L2-03`, `L3-01` y `CORE-02`. En todos los niveles, el registro de exenciones, cuando existen exenciones, se respalda en `C-3` y §8 de [core/maturity-model.md](../core/maturity-model.md); en L1 no se exige crear o mantener documentación de estado adicional. La plantilla de apoyo es [templates/project-state.md](../templates/project-state.md).

### 5.2 Antes de pausar (cierre de sesión)

Práctica operativa para dejar el proyecto en condiciones de reanudación:

1. Commitear el trabajo relevante en una rama WIP explícita o en la principal según el flujo; **nunca dejar una ronda entera fuera de Git** (`CORE-08`).
2. Actualizar el registro de estado según el nivel (en L1, recomendado y sin documentación de estado adicional; en L2/L3, `docs/state.md`): qué funciona, qué está a medias y cuál es el siguiente paso.
3. Si se cambió un comando, límite o configuración, actualizar README y, si se usan agentes, `AGENTS.md` (sin agentes no aplica; en L1 recomendado con agentes; en L2/L3 obligatorio con agentes conforme a `CORE-10` y `L2-08`) (`CORE-02`).
4. No dejar secretos activos ni credenciales nuevas sin rotar si están comprometidos o filtrados; si se tocó seguridad, anotar pendientes (`CORE-03`).
5. Si hay datos no regenerables, comprobar que el último backup y la restauración conocidos siguen vigentes (`L2-07`).

### 5.3 Checklist de reentrada tras pausa

Práctica operativa base del workflow `MAINTAIN`:

1. Leer README y registro de estado, si existe (última revisión, en curso, pendientes y próximo paso).
2. Ejecutar los comandos documentados de arranque y tests; si fallan, registrarlo antes de cambiar código (`CORE-02`, `CORE-05`, `CORE-06`).
3. Revisar seguridad: secretos en árbol e historial, dependencias y credenciales a rotar (`CORE-03`, `CORE-04`).
4. Verificar `AGENTS.md` si existe contra la configuración real (comandos, linter, tests, límites) cuando se usen agentes (en L1 es recomendado; en L2/L3 obligatorio con agentes, `CORE-10`, `L2-08`).
5. Comprobar el estado de Git: árbol sucio, ramas, tags y releases coherentes (`CORE-08`).
6. Decidir el siguiente paso y registrarlo en el estado.

Este checklist es una guía de aplicación; las obligaciones concretas son las reglas citadas y los requisitos del nivel efectivo.

---

## 6. Definition of Done ligera

La DoD ligera puede utilizarse como herramienta de comprobación al cerrar un cambio o ronda; si un criterio no aplica, se indica brevemente. Es una comprobación resumida de reglas existentes, no un formulario rígido ni un validador. Su uso no constituye una obligación general en L1/L2; en L3 se aplica el requisito establecido por `L3-02`. La plantilla de apoyo adaptable es [templates/definition-of-done.md](../templates/definition-of-done.md), validada y aceptada en MVP-07 (2026-12-26).

| Criterio de cierre | L1 | L2 | L3 | Respaldo |
|---|---|---|---|---|
| Código cumple CORE y perfil adoptado | Obligatorio | Obligatorio | Obligatorio | `CORE-01`…`CORE-10`; perfil adoptado |
| Formato/lint y tests ejecutados con comando documentado | Obligatorio | Obligatorio | Obligatorio | `CORE-02`, `CORE-05`, `CORE-06` |
| Puerta de calidad en verde (CI si existe, no obligatoria) | Recomendado | Obligatorio | Obligatorio | `L2-01`; `L3` añade sus compuertas |
| Tests nuevos/actualizados para lógica no trivial o bug | Obligatorio | + integración si aplica | + E2E críticos / riesgo aplicable | `CORE-06`; `L2-02`; `L3-03` |
| Revisión del diff real (no solo el resumen de un agente) | Sin agentes: auto-revisión recomendada; sin PR obligatorio. Con agentes: revisión humana del diff real obligatoria en todos los niveles (`CORE-10(b)`), sin PR obligatorio en L1 | Con equipo: PR y revisión por pares (la mera apertura de un PR no equivale a revisión por pares). Unipersonal: PR o auto-revisión guiada registrada (no equivale a revisión independiente). Con agentes: revisión humana del diff real obligatoria (`CORE-10(b)`) | Con equipo: PR con revisión por pares. Unipersonal: alternativa L3 documentada que preserve el control (no se declara revisión independiente). Con agentes: revisión humana del diff real obligatoria (`CORE-10(b)`) | `CORE-10`; `L2-04`; `L3-02` |
| Documentación actualizada (README/estado/ADR/CHANGELOG) | README; `AGENTS.md` solo si existe y se usan agentes (en L1, recomendado y no obligatorio por defecto) | + estado y docs del nivel | + índice, arquitectura y runbooks si cambian | `CORE-02`, `CORE-10`, `L2-03`, `L2-05`, `L2-09`, `L3-01`, `L3-05` |
| Sin secretos nuevos en repositorio, logs o historial; controles de seguridad aplicables cumplidos | Obligatorio | Obligatorio | Obligatorio | `CORE-03`, `CORE-07`, `L2-06`, `L3-04` |
| Trabajo commiteado y en Git; rama limpia y tags/versiones coherentes si existen | Obligatorio; sin obligación general de tag/versión en L1 (recomendado si hay release o consumidores y corresponde identificar una versión) | + tag/versión trazables si hay release (`L2-05`) | + trazabilidad de despliegue | `CORE-08`, `L2-05`, `L3-02`, `L3-05` |
| Aprobación humana registrada de acciones irreversibles | Obligatorio | Obligatorio | Obligatorio + separación de funciones si hay equipo | `CORE-09` |
| Exenciones y deuda actualizadas | Si aplica | Si aplica | Si aplica | [core/maturity-model.md](../core/maturity-model.md) §8 y §10; `L2-03`, `L2-09` |

En L1 no hay obligación general de PR. En L2 con equipo se exige PR y revisión por pares; la mera apertura de un PR no equivale a revisión por pares. En L2 unipersonal se admite PR o auto-revisión guiada registrada, sin presentarla como revisión independiente. Con agentes, la revisión humana del diff real es obligatoria en todos los niveles (`CORE-10(b)`).

El registro y seguimiento de deuda de seguridad se rige por los requisitos de deuda aplicables ([core/maturity-model.md](../core/maturity-model.md) §10; `L2-03`/`L2-09` en L2/L3; `L3-04` cuando aplique); no se exige como obligación general en L1.

La CI es recomendada en L1/L2 cuando exista una opción gratuita y sencilla, pero **no es obligatoria en ningún nivel sin aprobación expresa**. La puerta de calidad `L2-01` se evidencia con CI si existe o con comandos locales registrados.

---

## 7. Aprobaciones humanas y puntos de decisión

| Momento | Aprobación necesaria | Base |
|---|---|---|
| Cambio de nivel o exención | Autor en L1/L2 personal; propietario en L3 o proyectos con equipo. En L3 unipersonal, el desarrollador-propietario puede aprobar con autocontrol reforzado registrado. | `C-3`; [core/maturity-model.md](../core/maturity-model.md) §7 y §8 |
| Merge a rama principal o protegida | Aprobación humana registrada (`CORE-09`), que puede ser el autor en unipersonal; en L3 con equipo, revisión por pares según `L3-02`; en L3 unipersonal, la alternativa documentada de `L3-02` que preserve el control | `CORE-09`; `L3-02` |
| Despliegue a producción | Aprobación humana registrada (`CORE-09`); en L3, además, los controles de `L3-02`, `L3-07` y aprobaciones registradas cuando apliquen | `CORE-09`; `L3-02`, `L3-07` |
| Borrado de datos o recursos, reescritura de historial | Aprobación humana explícita y registrada; si existe un secreto comprometido o filtrado, rotarlo/invalidarlo primero (`CORE-03`); la reescritura de historial sigue el procedimiento documentado y aprobado (`CORE-08`) | `CORE-03`, `CORE-08`, `CORE-09` |
| Instalar dependencia o acceso a red por un agente | Confirmación y controles según nivel en L1/L2 o política de L3 (`I-1`) | `I-1`; `CORE-04`, `CORE-10` |
| Acceso a secretos por un agente | Los secretos permanecen fuera del contexto y del alcance del agente (`CORE-10(c)`); la confirmación humana no habilita el acceso a secretos fuera de su alcance. En L3 no se proporcionan credenciales de producción (`L3-07`) | `CORE-10`; `L3-07` |
| Licencia del proyecto | Decisión humana explícita | `CORE-08` |
| Aceptar resultado de validación o autodeclaración | Práctica operativa del sistema de validación: el responsable del proyecto acepta la autodeclaración; no es una obligación normativa nueva ni equivale a la aprobación de `CORE-09` | `B-1`, `B-3`; [validation/checklist.md](../validation/checklist.md) |

Las aprobaciones humanas exigidas por `CORE-09` y `CORE-10` no pueden ser sustituidas por automatismos o agentes. Las aprobaciones de acciones irreversibles quedan registradas en todos los niveles mediante los mecanismos admitidos por `CORE-09` (PR, commit, estado o registro de operación).

---

## 8. Pausa, retirada y archivo

- **Pausa:** aplicar §5.2; dejar estado y árbol en condiciones de reanudación.
- **Retirada (orientación operativa, no regla nueva):** archivar el proyecto o marcar el componente como histórico; desactivar servicios y credenciales que ya no se usan; no dejar secretos activos ni servicios operando sin responsable; conservar README y estado para entender qué era. Se apoya en `CORE-03`, `CORE-09` y [core/documentation-system.md](../core/documentation-system.md); su concreción es guía operativa.
- **Documentos históricos:** marcar `histórico`, no mezclarlos con lo vigente. La ausencia de carpeta `archive/` se refiere al repositorio del estándar; en proyectos consumidores, el historial Git/CHANGELOG y los criterios documentales del proyecto conservan lo retirado.

---

## 9. Relación con workflows, validación y perfiles

- La metodología dice **qué actividades** corresponden a cada etapa y nivel; los workflows de `workflows/` dicen **cómo ejecutar** la validación y el mantenimiento (`VALIDATE`, `MAINTAIN`; `UPDATE` queda en V1); las skills `standard-project-init` y `standard-project-adopt` guían el inicio y la adopción; el sistema de validación y `validation/checklist.md` dicen **cómo comprobar** el cumplimiento y qué evidencia dejan.
- **No se duplican reglas ni obligaciones:** las obligaciones concretas están en [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) y los perfiles adoptados. Los workflows y el checklist citan reglas existentes y no crean requisitos nuevos.
- Los perfiles tecnológicos son opt-in: solo se consultan y aplican si el proyecto declara adoptar y usar esa tecnología; ninguno obliga a adoptar Docker, PostgreSQL, SQL Server u otra herramienta que no se usa.
- La puerta de calidad y las comprobaciones de L2/L3 pueden evidenciarse con CI si existe o con comandos locales registrados; la ausencia de CI no exime de la puerta de calidad.

| Etapa del ciclo | Workflow principal |
|---|---|
| 1 Inicio | Skill `standard-project-init` |
| 2 Análisis | Skill `standard-project-adopt` (auditoría en solo lectura) |
| 3–7 Planificación a documentación | Skill `standard-project-adopt` (migración por tandas aprobadas) en existentes o flujo normal de cambio, con `WF-VALIDATE` (`workflows/VALIDATE.md`) |
| 8 Entrega | Metodología y aprobaciones humanas; `WF-VALIDATE` como compuerta |
| 9 Mantenimiento | `WF-MAINTAIN` (`workflows/MAINTAIN.md`) |
| 10 Evolución | Cambio de nivel/alcance del proyecto; `WF-UPDATE` (V1) para el estándar |

Un proyecto nuevo usa `standard-project-init`; uno existente usa `standard-project-adopt`. Los workflows y skills no obligan a recorrer todos los pasos en cambios pequeños: rige la proporcionalidad de §2.

---

## 10. v0.1 y evolución

- **v0.1:** ciclo de vida, rondas ligeras, registro canónico de estado, checklist de reentrada y DoD ligera; plantillas de [core/documentation-system.md](../core/documentation-system.md) y workflows materializados en el Incremento 5 (`workflows/INIT.md`, `AUDIT.md`, `NORMALIZE.md`, retirados en la Fase 7 por duplicar las skills, ADR-0013; `VALIDATE.md` y `MAINTAIN.md` vigentes).
- **V1:** ajustes tras pilotos, plantilla ligera de SDD, guías de ramas/Conventional Commits, automatización de recordatorios o fechas de revisión si aporta.
- **FUTURO:** métricas de flujo (DORA u otras) solo donde aporten valor y sin imponerlas a proyectos personales (`K-3`).

---

## 11. Trazabilidad y fuentes

Sin identificadores nuevos ni reglas propias. Toda obligación citada procede de `CORE-*`, `L2-*`, `L3-*` o perfil adoptado. Los identificadores `N-*` y las decisiones se explican en [decisions/provenance.md](../decisions/provenance.md) y [decisions/traceability.md](../decisions/traceability.md); las recomendaciones `DR-*` que no constan como aprobadas se identifican como pendientes o relacionadas. **La matriz siguiente no es exhaustiva:** resume las fuentes principales por bloque y no enumera cada referencia cruzada menor; en caso de duda prevalecen las fuentes normativas citadas.

| Bloque de esta guía | CORE / niveles | Decisiones | Necesidades |
|---|---|---|---|
| Capas, categorías y principios (§0–§1) | CORE universal y agnóstico | B-4, D-1 | N-03, N-09, N-13 (la orientación a utilidad de §1 se alinea con el principio transversal N-24, sin crear relaciones nuevas) |
| Ciclo de vida, relación entre etapas y workflows (§2, §9) | `CORE-01`…`CORE-10`; `L2-*`, `L3-*`; perfiles opt-in | B-4, D-4, E-1, E-2, I-5; DR-06 (aprobada), DR-08 (recomendación pendiente/relacionada); R-02, R-04, R-05 | N-03, N-08, N-13 |
| Proyectos nuevos y existentes, no retroactividad (§3) | CORE; `core/maturity-model.md` §10 | B-4, K-2; DR-11 (recomendación pendiente, relacionada) | N-13 |
| Rondas, estado, pausa y reentrada (§4–§5, §8) | `CORE-02`, `CORE-03`, `CORE-08`, `CORE-10`; `L2-03`, `L2-04`, `L2-05`, `L2-07`, `L2-08`, `L2-09`; `L3-01`, `L3-02`, `L3-05`; `core/maturity-model.md` §8–§9 | B-4, C-3, C-5/DR-05 (R-01), E-1…E-4, H-1 | N-03, N-08 |
| DoD y aprobaciones humanas (§6–§7) | `CORE-01`…`CORE-10`; `L2-01`, `L2-02`, `L2-04`, `L2-06`; `L3-01`…`L3-07`; `core/maturity-model.md` §7–§8 | B-1, B-3, C-3, D-4, E-1…E-4, F-3, F-5, G-1…G-4, H-1, I-1; DR-06 (aprobada); R-02, R-04 | N-03, N-08, N-09 |
| v0.1 y evolución (§10) | — | K-1, K-2, K-3; DR-04 (recomendación pendiente) | N-03, N-13 (contexto; sin nuevas relaciones) |

**Decisiones relacionadas en el plan de construcción:** B-4, D-4, E-1…E-4, F-1, F-2, F-4, I-5, H-1, K-1, K-2; `DR-02` y `DR-06` aprobadas; `DR-04`, `DR-08` y `DR-11` son recomendaciones pendientes de aprobación, relacionadas en el plan y no presentadas aquí como aprobadas. Las correcciones incorporadas son R-01 (fuente única del estado), R-02 (CI no obligatoria), R-04 (alternativa L3 unipersonal sin presentarla como revisión independiente), R-05 (perfiles opt-in, sin tecnología obligatoria) y R-06 (documentos secundarios no crean obligaciones).

**Nota de actualización (2026-12-26):** el plan de validación empírica contiene un protocolo y siete casos representativos de escritorio; no sustituye la validación empírica real y no cambia umbrales.

**Límites:** esta guía no sustituye el sistema de validación ni el checklist, no define perfiles tecnológicos y no convierte en obligación ninguna práctica sin regla con ID. Los workflows (`workflows/INIT.md`, `AUDIT.md`, `NORMALIZE.md`, retirados en la Fase 7 por duplicar las skills, ADR-0013; `VALIDATE.md` y `MAINTAIN.md` vigentes) y `validation/checklist.md` quedaron materializados en el Incremento 5 (2026-12-26).
