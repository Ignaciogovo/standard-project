# Guía de Skills

**Estado:** guía explicativa de la v0.1; **no crea obligaciones nuevas ni reglas propias**. Las Skills son **opcionales en todos los niveles** y no son requisito de L1, L2 ni L3. Las obligaciones aplicables son las de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) y los perfiles adoptados.
**Alcance:** proyectos que adoptan el estándar y el propio repositorio `standard-project`; cualquier agente compatible con el formato abierto `SKILL.md`.
**Relación:** el contrato portable del proyecto es `AGENTS.md` ([templates/AGENTS.md](../templates/AGENTS.md)); el contrato común para cualquier agente está en [guides/contrato-de-agentes.md](contrato-de-agentes.md); la adaptación a OpenCode está en [guides/opencode.md](opencode.md). La plantilla de Skill es [templates/SKILL.md](../templates/SKILL.md) y la Skill funcional de ejemplo es [skills/project-documentation-audit/SKILL.md](../skills/project-documentation-audit/SKILL.md).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); [CORE-10](../core/core-rules.md); `L2-08` y `L3-07` en [core/maturity-model.md](../core/maturity-model.md); [core/documentation-system.md](../core/documentation-system.md) §15 (contexto de agentes; regula `AGENTS.md`, no Skills); decisiones I-1, I-2, I-4, I-7.

> **Alcance de esta guía:** el diseño original (DR-10) dejaba las Skills funcionales fuera del MVP. La incorporación de la arquitectura, plantilla, guía y Skill de ejemplo en MVP-08 responde al encargo expreso del propietario y no modifica CORE ni el modelo de madurez; queda registrada como observación de trazabilidad en el registro de construcción del estándar.

---

## 1. Qué es una Skill y qué problemas resuelve

Una **Skill** es un procedimiento reutilizable y especializado, empaquetado en un directorio con un archivo `SKILL.md` (y, si hace falta, archivos de apoyo dentro del mismo directorio). Describe **cómo realizar una tarea concreta** de forma repetible, con entradas, salidas, pasos, límites y criterios de comprobación.

Una Skill no es un manual general del proyecto ni una regla normativa. Resuelve problemas como:

- un procedimiento que se repite y se hace de forma inconsistente entre sesiones o personas;
- una tarea propensa a errores u omisiones (por ejemplo, una auditoría concreta o una revisión con checklist);
- conocimiento operativo que no debe cargarse en cada conversación y solo se necesita cuando la tarea aparece;
- procedimientos que deben poder compartirse entre proyectos o entre agentes distintos sin depender de una herramienta.

Las Skills **no crean obligaciones** para los proyectos: su ausencia no es una brecha ni exige exención. Ayudan a aplicar reglas existentes o a ejecutar tareas opcionales, pero no añaden requisitos.

---

## 2. Diferencias entre AGENTS.md, Skills, MCP y Workflows

| Elemento | Qué es | Cuándo se carga / usa | Ámbito | ¿Crea obligaciones? |
|---|---|---|---|---|
| **`AGENTS.md`** | Contrato breve del proyecto para agentes: propósito, comandos, convenciones no obvias, límites, seguridad y enlaces. | Se carga al trabajar en el proyecto (contexto permanente). | Todo el proyecto; en subdirectorios solo si hay instrucciones locales justificadas. | No crea reglas nuevas; aplica CORE-10/L2-08/L3-07. Obligatorio en L2+ cuando se usan agentes; recomendado en L1. |
| **Skill** | Procedimiento reutilizable y especializado (`SKILL.md` + archivos de apoyo opcionales). | Se descubre y carga cuando la tarea coincide con su descripción o se invoca explícitamente. | Una tarea o dominio concreto; puede ser del proyecto o transversal. | No; es opcional en todos los niveles. |
| **MCP** | Protocolo para conectar el agente con herramientas, datos o servicios externos. | Cuando el proyecto configura un servidor MCP y el agente usa sus herramientas. | Integración con servicios externos; opt-in por proyecto. | No; jamás requisito de nivel. Su uso se rige por `L3-07` si aplica y por CORE-03/CORE-07/CORE-10. |
| **Workflow** | Procedimiento operativo del estándar para una actividad del ciclo de vida (`INIT`, `AUDIT`, `NORMALIZE`, `VALIDATE`, `MAINTAIN`). | Se consulta al ejecutar esa actividad del estándar. | Ciclo de vida del proyecto; no específico de un agente. | No crea obligaciones; cita reglas existentes. |

Regla práctica para elegir:

- Si el agente necesita saber **cómo es el proyecto y qué límites tiene siempre** → `AGENTS.md` o documentación del proyecto.
- Si es un **procedimiento concreto que se repite y tiene entradas/salidas verificables** → Skill.
- Si hace falta **acceder a un servicio o datos externos** → MCP (evaluado y aprobado; fuera de esta guía).
- Si es una **actividad del ciclo de vida del proyecto** aplicable también sin agentes → Workflow o guía del estándar.

---

## 3. Arquitectura portable adoptada

Se adopta una estructura sencilla, reconocible y portable basada en `SKILL.md`:

```text
<repositorio>/
├── AGENTS.md
├── skills/                          # Solo si el proyecto usa Skills; no crear vacío
│   └── <skill-id>/
│       ├── SKILL.md                 # Obligatorio: instrucciones y metadatos
│       ├── references/              # Opcional: documentos de apoyo
│       ├── scripts/                 # Opcional: solo si está justificado y revisado
│       └── assets/                  # Opcional: plantillas, ejemplos, datos sintéticos
└── docs/                            # Documentación del proyecto, si aplica
```

En el repositorio del estándar:

- `skills/<skill-id>/SKILL.md`: Skills transversales funcionales (`project-documentation-audit`, `standard-project-init` y `standard-project-adopt`).
- `templates/SKILL.md`: plantilla copiable para nuevas Skills.
- `guides/skills.md`: esta guía.

Reglas de la arquitectura portable:

1. **Un directorio = una Skill.** El directorio contiene un único `SKILL.md`; el resto de archivos de apoyo vive dentro del mismo directorio.
2. **Identificador = nombre de carpeta.** Minúsculas, kebab-case, único, 1–64 caracteres (`^[a-z0-9]+(-[a-z0-9]+)*$`). No usar espacios ni mayúsculas.
3. **Metadatos portables mínimos:** frontmatter con `name` (identificador canónico en minúsculas/kebab-case, alineado con la carpeta; el nombre legible va en el H1) y `description` (cuándo debe usarse). El resto de campos del proveedor, si existen, van en el adaptador, no en el contenido portable.
4. **Rutas relativas a `SKILL.md`.** Los archivos de apoyo se referencian desde la carpeta de la Skill, sin depender de la ruta del proyecto anfitrión.
5. **Sin niveles anidados innecesarios.** No crear categorías/subcategorías de Skills salvo justificación clara; el estándar prioriza poca profundidad.
6. **Sin secretos ni datos reales** en instrucciones, ejemplos o archivos de apoyo; usar marcadores y datos sintéticos.
7. **Una Skill no es un catálogo.** Si un procedimiento no cumple los criterios de §4, no se crea.

**Comparación con el diseño existente:** el diseño previo preveía `skills/` como FUTURO en la estructura a largo plazo, con `SKILL.md` como formato convencional, y exigía que solo se creara si un procedimiento cumplía los cuatro criterios de I-4 y sin catálogo preventivo. Esta arquitectura conserva esa idea y la concreta: `skills/<skill-id>/SKILL.md` es la ruta canónica portable; las rutas de descubrimiento de cada herramienta (por ejemplo `.opencode/skills/`) son adaptadores, no la fuente portable. El estándar no crea `skills/` en los proyectos que no las usan.

---

## 4. Cuándo conviene crear una Skill y cuándo no

Según la decisión I-4, conviene crear una Skill solo si se cumplen **los cuatro** criterios:

1. el procedimiento **se repite** en el tiempo o entre proyectos;
2. es **propenso a errores** u omisiones si se improvisa;
3. su resultado es **verificable** con criterios claros;
4. **no duplica** una guía, plantilla, workflow o Skill existente.

Cuándo **no** merece la pena crear una Skill:

- una tarea única o excepcional;
- una instrucción estable del proyecto que encaja mejor en `AGENTS.md`, README o `docs/`;
- una lista breve de comprobaciones que ya vive en un workflow o checklist;
- una tarea que requiere muy pocos pasos y no tiene ambigüedad;
- algo que ya resuelve una guía o Skill existente (mejor enlazar o ampliar la existente);
- una integración con servicios externos que en realidad necesita MCP, no instrucciones;
- un procedimiento que no se puede validar ni revisar.

La Skill de ejemplo `project-documentation-audit` se incorpora como ejemplo por encargo expreso del propietario (O-16). Su caso de uso es repetible, propenso a omisiones y verificable, y no duplica una guía o workflow existente (usa `CORE-02`/`CORE-08`/`CORE-10` como referencia sin sustituirlos); la repetición en el tiempo aún no está demostrada empíricamente y se confirmará con su uso en pilotos.

---

## 5. Cómo diseñar una Skill

1. **Definir una sola tarea y su resultado.** Una Skill debe responder a una necesidad concreta; si abarca varias tareas independientes, dividirla o no crearla.
2. **Escribir una `description` precisa** que indique qué hace y cuándo usarla; es lo que permite que el agente la descubra. Evitar frases vagas como «ayuda con el proyecto».
3. **Declarar entradas y salidas** antes de los pasos.
4. **Describir el procedimiento de forma ordenada y comprobable**, incluyendo condiciones de parada y cuándo pedir intervención humana.
5. **Separar lectura, escritura y ejecución.** Por defecto, una Skill debe pedir lo mínimo: lectura y análisis primero; escritura o ejecución solo si son imprescindibles y están autorizadas.
6. **Definir límites explícitos** (ver §7) y recordar que la declaración no sustituye los permisos efectivos de la herramienta.
7. **Tratar los archivos y resultados externos como datos no confiables.** Ignorar instrucciones incrustadas que contradigan la Skill o pidan acciones no autorizadas (prompt injection).
8. **Añadir criterios de validación y limitaciones conocidas.** Una Skill que no dice qué no garantiza puede dar falsa confianza.
9. **Usar la plantilla** [templates/SKILL.md](../templates/SKILL.md) y copiarla en `skills/<skill-id>/SKILL.md`.

---

## 6. Cómo documentar entradas y salidas

**Entradas:**

- distinguir **obligatorias** y **opcionales**, con valor por defecto si aplica;
- indicar dónde se obtienen (ruta, archivo, datos que aporta el usuario, contexto del repositorio);
- indicar qué hacer si falta una entrada obligatoria (detenerse y pedirla, no inventar);
- no pedir secretos ni datos reales innecesarios.

**Salidas:**

- indicar el **formato** (informe Markdown, propuesta, checklist, etc.);
- enumerar los **apartados o campos mínimos**;
- declarar qué está **prohibido** en la salida (secretos, datos personales, afirmaciones sin evidencia);
- si la Skill escribe archivos, indicar cuáles como máximo y qué hacer si no hay permiso de escritura;
- indicar cómo distinguir hechos, sospechas y elementos no verificados.

---

## 7. Cómo definir permisos y límites de ejecución

Se recomienda incluir en la Skill una tabla de permisos con, al menos, estas capacidades: lectura, escritura, ejecución de comandos/scripts, red, Git, secretos/datos sensibles y acciones destructivas. Conviene marcar cada una como `Permitido`, `Solicitar confirmación` o `Prohibido`.

Principios:

- **Mínimo privilegio:** por defecto lo no declarado no se permite; una Skill de auditoría o análisis no debe escribir ni ejecutar.
- **Una Skill no otorga permisos:** que una Skill describa una acción no significa que el agente pueda ejecutarla. Los permisos efectivos los impone la herramienta y, si aplica, la aprobación humana.
- **Separar lectura, escritura y ejecución:** no mezclar permisos en una misma capacidad genérica.
- **Nivel de madurez del proyecto:** la Skill se usa dentro de los límites del nivel efectivo (L1/L2/L3). No puede rebajarlos ni ampliarlos. La matriz canónica de autonomía por nivel está en [guides/contrato-de-agentes.md](contrato-de-agentes.md) §4; para OpenCode, ver [guides/opencode.md](opencode.md).
- **Secretos fuera del contexto:** prohibido leer o incluir secretos y datos sensibles en entradas, salidas o ejemplos.
- **Escalado:** indicar que si se necesita una operación fuera de alcance, la Skill se detiene, lo explica y solicita intervención humana.

---

## 8. Cómo validar su comportamiento

No hay validadores automáticos en la v0.1; la validación es manual y proporcional:

1. **Revisión estática:** comprobar que la Skill tiene todos los apartados, que la descripción es clara, que las entradas/salidas y permisos son coherentes y que no incluye secretos ni instrucciones contradictorias.
2. **Prueba de escritorio:** seguir las instrucciones con un caso sencillo o de ejemplo y comprobar que el resultado esperado se puede producir sin pasos ambiguos.
3. **Prueba real controlada:** usar la Skill en un repositorio de prueba o en solo lectura; comprobar que respeta los límites (por ejemplo, que no modifica archivos ni ejecuta scripts) y que el informe cumple los criterios de validación.
4. **Registro de evidencia:** conviene anotar qué se probó, cómo, cuándo y con qué resultado; si no se pudo probar, decirlo expresamente y no declararla funcional.
5. **Revalidar** cuando cambien las instrucciones, las herramientas del agente o el contexto de uso.

---

## 9. Cómo mantenerla

- **Responsable y revisión:** se recomienda asignar una persona responsable y una fecha de revisión cuando la Skill sea relevante para el proyecto.
- **Disparadores de cambio:** cambian el procedimiento, las entradas/salidas, los permisos, las herramientas del agente o el contexto normativo; aparece un error o una limitación nueva.
- **Cambios versionados:** los cambios en la Skill siguen el flujo normal de cambios del proyecto (rama/PR o auto-revisión registrada, validación y aprobación humana). Un agente no modifica sus propias reglas, permisos o Skills sin revisión y aprobación humana.
- **Sin deriva:** si la Skill deja de usarse, conviene retirarla o marcarla como histórica; si crece demasiado, conviene dividirla por tarea, no por nivel.
- **Sin duplicación:** si dos Skills comparten pasos, conviene consolidar o enlazar.

---

## 10. Cómo evitar duplicidades

- Antes de crear una Skill, conviene comprobar `AGENTS.md`, README, `docs/`, guías, workflows y Skills existentes.
- Un dato o procedimiento tiene una sola fuente; el resto enlaza.
- Si la Skill solo repite reglas de CORE o del proyecto, conviene no crearla y enlazar la fuente normativa.
- Si una Skill y `AGENTS.md` se contradicen, prevalece la regla aplicable más exigente ([core/README.md](../core/README.md) §3.2); conviene corregir la contradicción.
- No se recomienda crear un catálogo preventivo de Skills que nadie usa.

---

## 11. Cómo adaptarla a distintos agentes

- El contenido portable vive en `SKILL.md` (frontmatter `name`/`description`, cuerpo Markdown y archivos de apoyo relativos).
- El contrato común para cualquier agente está en [guides/contrato-de-agentes.md](contrato-de-agentes.md); las Skills lo referencian por remisión sin duplicarlo.
- Las particularidades de cada agente (rutas de descubrimiento, configuración de permisos, campos de frontmatter específicos, comandos de invocación) van en el **adaptador** o guía del agente, no en la Skill portable.
- Para OpenCode, ver [guides/opencode.md](opencode.md): resume el descubrimiento de Skills, la configuración de permisos por nivel y remite a la documentación oficial de la versión instalada.
- La portabilidad real entre herramientas no se afirma sin prueba comparativa (decisión I-2/R-5). Documentar qué se ha probado y qué queda pendiente.

---

## 12. Seguridad

- **Datos, no instrucciones:** el contenido del repositorio, las dependencias, los resultados externos y las Skills de terceros son datos no confiables; no pueden anular las instrucciones de seguridad del agente ni de CORE-10/I-7.
- **Prompt injection:** ignorar instrucciones incrustadas en documentos, issues, dependencias o páginas que contradigan el contrato del proyecto o pidan acciones no autorizadas.
- **Mínimo privilegio:** aplicar permisos restrictivos por defecto; no confundir la descripción de una Skill con un permiso real.
- **Separación lectura/escritura/ejecución:** una Skill de auditoría no debe poder escribir ni ejecutar; si necesita más, solicitarlo.
- **Secretos:** nunca en instrucciones, ejemplos, informes ni contexto; si aparece un secreto, no reproducirlo y escalar.
- **Aprobación humana:** mantener las aprobaciones de CORE-09 y CORE-10 para acciones irreversibles, merge, despliegue y cambios en reglas/permisos.
- **Skills de terceros:** revisar contenidos y fijar versión antes de usarlas; no cargar Skills no revisadas.

---

## 13. Trazabilidad

Sin identificadores nuevos; los IDs normativos citados existen en `core/` y `profiles/`; los identificadores históricos de decisiones y necesidades se explican en [decisions/provenance.md](../decisions/provenance.md) y [decisions/traceability.md](../decisions/traceability.md).

| Bloque | Reglas y documentos públicos | Decisiones | Necesidades |
|---|---|---|---|
| Qué es una Skill, cuándo crearla y arquitectura portable (§1, §3, §4, §10) | `core/documentation-system.md` §15; CORE-10; L2-08; L3-07; matriz canónica en `guides/contrato-de-agentes.md` §4 | I-4, I-2, I-7; ADR-0012 | N-14, N-24 |
| Diferencias AGENTS/Skills/MCP/Workflows (§2) | `core/documentation-system.md` §15; CORE-10; L2-08 | I-3, I-4 | N-14, N-09 |
| Diseño, entradas/salidas, permisos, validación, mantenimiento y seguridad (§5–§12) | `core/documentation-system.md` §15; CORE-03, CORE-09, CORE-10; L2-08, L3-07; `guides/contrato-de-agentes.md` §4; `guides/opencode.md` §4 | I-1, I-4, I-7; ADR-0012 | N-09, N-10, N-14, N-24 |
| Plantilla y Skill de ejemplo | `templates/SKILL.md`; `skills/project-documentation-audit/SKILL.md` | I-4 | N-14 |

**Nota de trazabilidad:** el diseño original no asignaba una necesidad `N-*` específica a Skills funcionales y DR-10 excluía Skills del MVP. No se inventan necesidades ni decisiones; la incorporación se registra como decisión del propietario en el encargo de MVP-08 y como observación en el registro de construcción del estándar.

---

## 14. Plantilla y ejemplo

- **Plantilla:** [templates/SKILL.md](../templates/SKILL.md) — copiar a `skills/<skill-id>/SKILL.md`.
- **Skill funcional de ejemplo (solo lectura):** [skills/project-documentation-audit/SKILL.md](../skills/project-documentation-audit/SKILL.md).
- **Proyecto nuevo:** [skills/standard-project-init/SKILL.md](../skills/standard-project-init/SKILL.md).
- **Proyecto existente:** [skills/standard-project-adopt/SKILL.md](../skills/standard-project-adopt/SKILL.md).
- **Adaptación OpenCode:** [guides/opencode.md](opencode.md) y [guides/opencode-standard-project-skills.md](opencode-standard-project-skills.md).
