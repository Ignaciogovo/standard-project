# Checklist de validación manual (v0.1)

**Estado:** checklist manual de apoyo de la v0.1; **no crea obligaciones ni reglas nuevas**. Comprueba reglas existentes de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md), [core/documentation-system.md](../core/documentation-system.md) y los perfiles adoptados.
**Materializado en:** MVP-11 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); decisiones B-1, B-3 y DR-08 (método manual; aprobación formal pendiente).
**Uso:** lo ejecuta una persona (o un agente en modo solo lectura que prepare evidencia) en `WF-VALIDATE` o `WF-AUDIT`. No hay scripts ni validadores automáticos; los comandos que se citan son los que el propio proyecto debe tener documentados (`CORE-02`, `CORE-05`, `CORE-06`).

---

## 1. Reglas de uso y estados

Estados admitidos para cada requisito:

| Estado | Significado | Evidencia / efecto |
|---|---|---|
| **Cumple** | Existe evidencia suficiente de que la obligación se satisface. | Debe citar evidencia concreta: comando y fecha, CI, documento, configuración efectiva o revisión. |
| **No cumple** | Existe evidencia suficiente de que la obligación se incumple. | Debe registrar brecha y acción. La falta de evidencia no fundamenta este estado. El requisito no cambia de estado por existir un plan aprobado; el gate obligatorio del nivel queda **No superado**. Solo una exención registrada (estado **Exento**) permite superar el gate cuando la obligación admite exención. |
| **Exento** | Existe una exención formal, vigente, registrada y aplicable a la obligación concreta, cuando dicha obligación admite exención. | Debe citar ID y campos de [core/maturity-model.md](../core/maturity-model.md) §8 (motivo, alcance, fecha, revisión, aprobador; en L3 unipersonal, autocontrol reforzado). No se marca por una mera justificación técnica ni para una regla que no admite exención. |
| **No aplica** | El supuesto de aplicación de la regla no concurre realmente (sin agentes, sin dependencias externas, sin datos no regenerables, perfil no adoptado, etc.). | Se registra el motivo; no es exención y no exige aprobación de exención. No oculta falta de evidencia ni de acceso al runtime. |
| **Pendiente de evidencia** | No se dispone todavía de información o comprobaciones suficientes para determinar el cumplimiento. | Se declara como tal; **no cuenta como cumplimiento ni como incumplimiento** y deja el gate correspondiente **No superado**. La evidencia que falte o esté caducada vuelve a este estado. La falta de acceso al runtime o de evidencia necesaria se registra aquí; no se convierte automáticamente en **No aplica**. |

Reglas de reporte:

- Una evidencia indica **qué** se comprobó, **cómo** (comando/CI/revisión), **cuándo** y **resultado**, con enlace o ruta si existe; nunca reproduce secretos ni datos sensibles. Cuando la regla lo exija, distingue configuración declarada, renderizada, efectiva de runtime, estado real de los procesos y comportamiento observable; la disponibilidad de una configuración no demuestra que se aplique.
- Solo se marca **Cumple** con evidencia verificable y comprobación suficiente; sin evidencia se marca **Pendiente de evidencia**. La ausencia de comprobación no se convierte en **Cumple** ni en **No aplica**.
- **No cumple** exige evidencia suficiente de incumplimiento; la falta de evidencia no se usa como fundamento para **No cumple** (se registra **Pendiente de evidencia**).
- **Exento** solo procede si la regla concreta admite exención y existe exención formal, vigente y registrada conforme a `core/maturity-model.md` §8; una mera justificación técnica no convierte un incumplimiento en **Exento**.
- **No aplica** exige que el supuesto de aplicación no concurra realmente; no se usa para ocultar falta de evidencia o de acceso al runtime.
- Una exención de un control no subsana el incumplimiento de otro ni anula obligaciones de CORE.
- No se declara cumplimiento del nivel (`Cumple el nivel efectivo`) si algún requisito obligatorio aplicable está en **No cumple** o **Pendiente de evidencia**. Un plan de corrección aprobado o la deuda registrada no cambian el estado del requisito ni convierten un gate **No superado** en superado; solo pueden sustentar un cierre global con deuda registrada cuando el propietario acepta expresamente esa deuda y el plan (ver §7), sin declarar cumplimiento pleno.
- Las evidencias caducan al cambiar riesgo, configuración, dependencias críticas o nivel; se repite la validación.
- En L3/equipo, la revisión de resultados críticos la realiza otra persona cuando sea posible; en unipersonal, se aplica la alternativa documentada de `L3-02` sin presentarla como revisión independiente.
- El informe final sigue el formato de §6 y no es certificación externa (B-1/B-3).

## 2. Datos de la validación

| Campo | Valor |
|---|---|
| Proyecto / componente(s) | |
| Fecha de validación | |
| Versión del estándar aplicada | `standard-project v0.1.0` (o versión declarada) |
| Nivel base y refuerzos | |
| Perfiles adoptados | `PY` / `DCK` / `PG` / `SQL` / ninguno |
| Registro canónico de estado | Sección «Nivel y estado» del README (L1) o `docs/state.md` (L2/L3) |
| Responsable de la autodeclaración | |

## 3. Checklist CORE (`CORE-01`…`CORE-10`)

Aplica en L1, L2 y L3; usa «No aplica» solo cuando la condición de aplicación no concurre (por ejemplo, sin agentes en `CORE-10` o sin dependencias en `CORE-04`).

| ID | Comprobación (qué mirar) | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|
| `CORE-01` | Estructura comprensible, `.gitignore`, sin artefactos generados ni copias de trabajo versionadas. | Revisión del árbol y archivos versionados. | | |
| `CORE-02` | README veraz con propósito, requisitos, ejecución, configuración (o indicación) y tests (o justificación); comandos ejecutables. | README y ejecución de comandos documentados. | | |
| `CORE-03` | Configuración separada, `.env.example` si aplica, secretos fuera de repo/historial/logs; rotación si hubo fuga. | Revisión de configuración; escaneo de secretos redactado; registro de rotación si aplica. | | |
| `CORE-04` | Dependencias declaradas y fijadas/lock; revisión de dependencias nuevas; sin instalaciones no verificadas. | Manifiesto/lock; revisión del diff; comprobación de dependencias. | | |
| `CORE-05` | Formateador y linter aplicables con comando documentado; código nuevo/modificado cumple. | Comando y salida; en L2+ evidencia de `L2-01`. | | |
| `CORE-06` | Tests de lógica no trivial y regresión, deterministas, con comando documentado; sin umbral global de cobertura. | Comando y salida de tests; revisión de casos; justificación si script lineal. | | |
| `CORE-07` | Validación en límites de confianza, fallo cerrado, errores sin detalles internos, mínimo privilegio, logs sin datos sensibles. | Revisión de puntos de entrada/errores/permisos; tests de casos límite. | | |
| `CORE-08` | Commits legibles, estrategia de ramas documentada, trabajo relevante en Git, licencia/decisión, tags trazables si aplica. | Historial; documento de estrategia; licencia o decisión; estado de Git. | | |
| `CORE-09` | Aprobación humana registrada para acciones irreversibles; permisos coherentes. | Configuración de permisos; registro de aprobaciones; muestreo de cambios. | | |
| `CORE-10` | Si hay agentes: `AGENTS.md` (L2+ obligatorio, L1 recomendado), permisos efectivos, secretos fuera del contexto, contenido no confiable, revisión del diff real, gates aplicados. | `AGENTS.md`; configuración de permisos; diff revisado; evidencia de puerta de calidad/validación. | | |

## 4. Checklist de madurez y documentación

### 4.1 Requisitos L2 (`L2-01`…`L2-09`)

Solo si el componente tiene nivel efectivo L2 o L3.

| ID | Comprobación | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|
| `L2-01` | Puerta de calidad reproducible: formato/lint, tests, secretos y dependencias ejecutados y registrados antes de integrar; CI recomendada, no obligatoria; si hay CI, no se integra en rojo. | Evidencia de la puerta (CI o comandos locales con fecha/resultado); muestra de cambio. | | |
| `L2-02` | Pruebas de integración deterministas con servicios desechables o stubs cuando hay persistencia/integraciones; estrategia breve por riesgo. | Suite de integración y ejecución; revisión de flujos críticos. | | |
| `L2-03` | Estructura modular y documentación técnica: arquitectura breve (contexto/contenedores o equivalente + integraciones/datos), ADR/MADR para decisiones significativas, deuda registrada. | Documentos de arquitectura y ADR; deuda con responsable/próximo paso. | | |
| `L2-04` | Flujo de cambios y revisión acorde al nivel: ramas cortas/estrategia, PR o auto-revisión guiada registrada en unipersonal, PR con revisión por pares con equipo; evidencia de puerta de calidad. | PR/checklist, historial de ramas y evidencia de `L2-01`. | | |
| `L2-05` | Versiones y changelog: SemVer cuando hay consumidores/artefactos versionados; CHANGELOG cuando hay releases o consumidores (recomendado en L2); tags trazables. | Versión/tag/CHANGELOG coherentes y tag ancestro de la rama principal. | | |
| `L2-06` | Seguridad de aplicación y cadena de suministro: secretos, auth/authz si aplica, entradas, errores, dependencias; SAST/escaneo en la puerta de calidad; rotación documentada; controles L2 si hay datos personales. | Evidencia de puerta de calidad, configuración y revisión de datos personales. | | |
| `L2-07` | Datos, backups y operación: logs sin datos sensibles; healthchecks si es servicio; backups y restauración comprobada si hay datos no regenerables; rollback documentado. | Revisión de logs/config; prueba o fecha de restauración; documento de rollback. | | |
| `L2-08` | Uso de agentes (titular de `AGENTS.md`): `AGENTS.md` si se usan agentes, planificación previa en cambios no triviales, autonomía y límites efectivos, defensa frente a prompt injection. | `AGENTS.md`, permisos de la herramienta, plan/diff de cambio no trivial. | | |
| `L2-09` | Documentación mínima y continuidad: README completo, guía de configuración/API si aplica, registro de estado/decisiones/próximo paso; remite a `L2-08` para `AGENTS.md`. | Revisión contra `core/documentation-system.md` §3.2 y prueba de reentrada. | | |

### 4.2 Requisitos L3 (`L3-01`…`L3-07`)

Solo si el componente tiene nivel efectivo L3.

| ID | Comprobación | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|
| `L3-01` | Arquitectura y decisiones: documentación de arquitectura con riesgos, ADR para decisiones significativas, índice documental con estados/fecha, política de mantenimiento/deprecación. | Documentos, ADR, fechas e índice; comprobación de que refleja el estado real. | | |
| `L3-02` | Flujo de cambios y revisión reforzada: trunk-based/ramas cortas o estrategia justificada; PR con revisión por pares con equipo; en L3 unipersonal, alternativa documentada que preserve el control (sin presentarla como revisión independiente); DoD, triaje y trazabilidad de release/despliegue. | Muestreo de PR/checklists y alternativa unipersonal, historial de despliegues, DoD. | | |
| `L3-03` | Testing por riesgo: estrategia por riesgo, E2E críticos, gestión de flaky, pruebas de seguridad/carga si aplica; sin umbral global de cobertura. | Estrategia, resultados y E2E críticos. | | |
| `L3-04` | Seguridad avanzada y respuesta: threat modeling en cambios significativos; ASVS 1–2 como referencia si hay exposición; SAST/DAST según superficie; plazos de vulnerabilidades en L3 expuesto; auditoría, respuesta a incidentes/postmortem; SBOM si aplica. | Threat model, configuración SAST/DAST, registro de vulnerabilidades/plazos, runbook de incidentes. | | |
| `L3-05` | Operación, infraestructura y observabilidad: IaC cuando hay infraestructura propia (PaaS con configuración reproducible y justificación si no hay IaC); entornos separados; CD con aprobaciones; métricas/logs/alertas/runbook; SLOs si aplica; backups con RTO/RPO y restauración ensayada; mantenimiento/caducidades; gestor de secretos. | Repositorio IaC/config, pipeline, dashboards/alertas, runbook, prueba de restauración, gestor de secretos. | | |
| `L3-06` | Privacidad y datos sensibles: evaluación humana de obligaciones legales aplicables, minimización, retención, control de acceso y cifrado cuando corresponda; inventario de tratamientos; no confundir con certificación jurídica. | Inventario de datos, retención, accesos, medidas y evaluación humana. | | |
| `L3-07` | Gobernanza de agentes: sandbox/entorno aislado, sin credenciales de producción, auditoría sin datos sensibles, aprobación humana para merge/despliegue, revisión reforzada; MCP/skills opt-in justificados y con versión fijada; SDD selectivo opcional. | Configuración de sandbox/permisos, auditoría, aprobaciones, evidencia de revisión. | | |

### 4.3 Documentación mínima y seguridad (apoyo transversal)

| Comprobación | Regla / referencia | Estado | Evidencia / nota |
|---|---|---|---|
| README como puerta de entrada y comandos verificados | `CORE-02`; `core/documentation-system.md` §4 | | |
| Decisión de licencia documentada (`LICENSE` válido o decisión en README) | `CORE-08`; `core/documentation-system.md` §4 | | |
| Estado canónico único: README en L1 o `docs/state.md` en L2/L3, sin duplicar | `C-5`/`DR-05`; `L2-09`; `core/documentation-system.md` §16 | | |
| AGENTS.md mínimo y veraz si se usan agentes | `CORE-10`; `L2-08`; `core/documentation-system.md` §15 | | |
| Sin secretos en repo, historial, logs ni contexto de agentes | `CORE-03`; `L2-06`; `L3-04` | | |
| Backups/restauración comprobada si hay datos no regenerables | `L2-07`; `L3-05` | | |
| Deuda y exenciones honestas, sin declarar cumplimiento donde no lo hay | `core/maturity-model.md` §8 y §10; `L2-03`; `L2-09` | | |
| Documentación sin contradicciones ni referencias rotas relevantes | `core/documentation-system.md` §17–§18 | | |

## 5. Checklist de perfiles adoptados

Aplica **solo** si el proyecto declara el perfil y usa la tecnología (perfiles opt-in). Si no se usa la tecnología, cada regla se registra como **No aplica**; no se exige exención.

### 5.1 Python (`PY-01`…`PY-10`)

| ID | Comprobación resumida | Estado | Evidencia / nota |
|---|---|---|---|
| `PY-01` | Dependencias declaradas en manifiesto/lock; sin entorno virtual versionado. | | |
| `PY-02` | Entorno virtual/proyecto reproducible documentado; sin paquetes globales no declarados. | | |
| `PY-03` | Formateador y linter con comando documentado; código nuevo/modificado cumple. | | |
| `PY-04` | Tests deterministas con comando documentado; stubs/fixtures. | | |
| `PY-05` | Estructura comprensible, punto de entrada, configuración por entorno, sin `sys.path` hacks. | | |
| `PY-06` | Seguridad básica: sin `eval`/`exec`/`pickle`/`shell=True` con datos no confiables; entradas, logs y excepciones. | | |
| `PY-07` | Pruebas de integración con servicios desechables/stubs si hay persistencia/integraciones (L2+). | | |
| `PY-08` | Dependencias dev/prod separadas y escaneo en puerta de calidad (L2+). | | |
| `PY-09` | Estrategia de pruebas por riesgo y E2E críticos cuando corresponda (L3). | | |
| `PY-10` | Servicio en producción: logging sin datos sensibles, configuración separada, errores y healthcheck. | | |

### 5.2 Docker (`DCK-01`…`DCK-03`, `DCK-05`…`DCK-12`; `DCK-04` retirada)

> `DCK-04` quedó retirada por las decisiones del propietario 1A–5A (2026-12-27) y su contenido se descompuso en `DCK-08`…`DCK-12`; no se reutiliza. Para `DCK-08` a `DCK-12`, comprobar separando configuración declarada, renderizada, efectiva de runtime, estado real de procesos y comportamiento observable; la disponibilidad de una configuración no demuestra que se aplique. Escala de madurez: L1 inventario/comprobación efectiva básica; L2 análisis/evaluación conjunta/pruebas de restricciones; L3 auditoría profunda, pruebas negativas y validación reforzada. **Proporcionalidad de evidencia (`DCK-08` y `DCK-11`):** L1 exige comprobación efectiva, configuración relevante, evidencia verificable, justificación breve cuando corresponda y registro de conclusión; L2 añade análisis documentado, necesidad/alternativas, riesgos y justificación; L3 añade análisis profundo, pruebas y escenarios de abuso. Se mantienen la no eximibilidad de `DCK-08` y todos los campos de la exención reforzada de `DCK-11`; los campos pueden documentarse de forma concisa en L1 cuando el riesgo y la arquitectura lo permitan; no se exigen expedientes exhaustivos cuando basta evidencia breve y verificable. La falta de acceso al runtime o de evidencia necesaria produce `Pendiente de evidencia`, no `No aplica`. No se rebajan obligaciones para cerrar un nivel ni se confunde el coste de cumplir con el coste de demostrar el cumplimiento. `DCK-08` es la obligación de mínimo privilegio de `CORE-07`; `DCK-06` y otras recomendaciones de endurecimiento son adicionales y no la sustituyen. Fronteras: `DCK-09` expone servicios de aplicación; `DCK-11` solo red del host; `DCK-12` acceso al plano de control desde cargas de trabajo, aplicaciones, intermediarios, proxies, API expuestas, servicios o terceros (sockets/proxies del daemon en `DCK-12`; sockets de aplicación en `DCK-09`). **Alcance de `DCK-12`:** la administración de confianza (Docker CLI, Compose y CI/CD de administradores, propietarios o pipelines de confianza) queda fuera de la clasificación A/B/C/D y no es exención; no autoriza montar `/var/run/docker.sock` en cargas, exponer el daemon, acceso administrativo indirecto sin controles ni eludir `DCK-08`/`DCK-10`/`DCK-11`; en duda se evalúa la capacidad efectiva, no solo la herramienta. C-restringida sigue siendo opcional, solo L3 y con sus ocho condiciones. **Exenciones:** no admiten `Exento` `DCK-08`, `DCK-10.1`, `DCK-12.1`, `DCK-12.2` ni `DCK-12.3.a`; la obligación de reevaluación de `DCK-12.3.e` no es eximible. Admiten exención individual conforme a §8 `DCK-09`, `DCK-10.2` (condiciones adicionales), `DCK-12.3.b`–`d` (con sus límites); `DCK-11` solo exención reforzada con los campos exigidos. Una exención de un control no subsana otro control ni obligaciones de CORE.

| ID | Comprobación resumida | Estado | Evidencia / nota |
|---|---|---|---|
| `DCK-01` | Imágenes fijadas por tag/digest; imágenes mantenidas; multi-stage si reduce tamaño/superficie. | | |
| `DCK-02` | `.dockerignore` presente; sin secretos, datos personales ni artefactos innecesarios en el contexto de build. | | |
| `DCK-03` | Sin secretos en Dockerfile/imagen/Compose; configuración y secretos en runtime. | | |
| `DCK-05` | Healthcheck o equivalente, logs sin secretos y reinicio/recursos proporcionales al entorno (L2+). | | |
| `DCK-06` | Endurecimiento adicional L3: imagen mínima, identidad y mínimo privilegio acreditados conforme a `DCK-08`, solo lectura si es posible, capabilities/límites mínimos, escaneo de vulnerabilidades de imagen y digest. No sustituye `DCK-08` ni `DCK-10`; no se exime el endurecimiento básico. | | |
| `DCK-07` | Volúmenes con backup y restauración probada; Compose en producción solo en proyecto personal de baja criticidad con backups y rollback (J-3). | | |
| `DCK-08` | **Mínimo privilegio de procesos y usuarios (concreción de `CORE-07`):** cada proceso dispone exclusivamente de identidades, grupos, capacidades y accesos necesarios. Comprobar identidad efectiva, UID/GID y grupos, mapeo de usuarios y namespaces, capacidades efectivas/permitidas/heredables/ambientales, privilegios adicionales por setuid o file capabilities, posibles vías de escalada, restricciones de syscall/LSM/dispositivos cuando el riesgo lo requiera e interacción con `DCK-10` y `DCK-12`. **UID 0 no es infracción automática:** es presunción de riesgo; UID 0 comprobado con expediente inexistente o incompleto → `Pendiente de evidencia`; expediente completo y suficiente que demuestra privilegios excesivos o vías de escalada no justificadas → `No cumple`; expediente completo y suficiente que acredita el resultado de mínimo privilegio → `Cumple`. L1: identidad efectiva, privilegios relevantes y justificación de UID 0 en evidencia breve y verificable; L2: análisis documentado de mínimo privilegio; L3: auditoría profunda de procesos, helpers, escalada y desviaciones. UID distinto de 0 no garantiza cumplimiento por sí solo; la misma acreditación se aplica a rootless o user namespaces cuando sea necesaria. **No admite `Exento`**; `No aplica` solo si el perfil/supuesto no concurre (la falta de evidencia o de acceso al runtime es `Pendiente de evidencia`). | | |
| `DCK-09` | **Publicación y exposición de red de servicios de aplicación:** inventariar y comprobar exposición efectiva en puertos publicados, listeners alcanzables, proxies, balanceadores, sidecars, rutas, sockets compartidos de aplicación, redes compartidas, macvlan/ipvlan y exposición directa o indirecta. `EXPOSE` por sí solo no demuestra publicación ni ausencia de exposición; la ausencia de `ports` en Compose no demuestra ausencia de exposición por otras vías. L1 inventario efectivo; L2 comprobaciones de conectividad; L3 escaneo y detección de desviaciones. No incluye el plano de control (`DCK-12`) ni absorbe `DCK-11`. Exención individual conforme a §8 solo para exposición concreta identificada y justificada; no exime CORE ni convierte exposición desconocida en `Cumple`; una mera justificación técnica no es `Exento`. | | |
| `DCK-10.1` | **Prohibición de `Privileged=true` y equivalentes de control del host/kernel/otros contenedores:** inspeccionar configuración declarada, renderizada y efectiva (`docker compose config`, `docker inspect`, OCI/runtime) y detectar el efecto efectivo aunque no se use literalmente `privileged=true` (p. ej. capacidades o combinaciones equivalentes). Detección efectiva → `No cumple`. **No admite `Exento`**; ninguna exención de `DCK-10.2` u otra regla lo subsana. Sin acceso al runtime/evidencia → `Pendiente de evidencia`. L1 inspección efectiva; L2 evaluación conjunta; L3 pruebas negativas y auditoría de runtime. | | |
| `DCK-10.2` | **Concesiones de alto riesgo** que no alcanzan necesariamente el umbral de control equivalente del host de `DCK-10.1`: capacidades añadidas no imprescindibles (p. ej. `NET_ADMIN`, `SYS_PTRACE`, `SYS_CHROOT`, `SETUID`/`SETGID`, `DAC_OVERRIDE`, `MKNOD`, `SYS_RESOURCE`), dispositivos especiales del host, namespaces del host distintos de red (`pid`, `ipc`, `uts`, `cgroup`, `userns`), relajación/desactivación de seccomp/AppArmor/SELinux, montajes sensibles del host y combinaciones que eleven privilegios. La lista es orientativa y no exhaustiva: la ausencia en la lista no elude la regla si el efecto es equivalente. **Solo exención individual conforme a §8** si: concesión concreta identificada; necesidad funcional real; alcance mínimo justificado; riesgos y mitigaciones documentados; responsable y revisión; y `DCK-10.1` sigue en `Cumple`. Nunca autoriza `Privileged=true` ni equivalente de control del host; no subsiste si `DCK-10.1` no está en `Cumple`; no convalida incumplimiento de `CORE-07`; no es global/genérica. Sin exención registrada válida → `No cumple`; falta de evidencia → `Pendiente de evidencia`. L1 necesidad funcional básica; L2 evaluación conjunta; L3 pruebas negativas/auditoría runtime. | | |
| `DCK-11` | **Uso de red del host:** comprobar `network_mode: host`, `--network host`, `hostNetwork` o compartición del namespace de red del host en configuración y runtime (comparación de namespaces); inventariar listeners y servicios expuestos, revisar listeners asociados a loopback, evaluar alternativas y `DCK-09`/`DCK-10`. Sin exención válida → `No cumple`; falta de evidencia/runtime → `Pendiente de evidencia`. **Solo exención reforzada conforme a §8**, limitada al proceso o contenedor concreto y documentando como mínimo: necesidad funcional; alternativas evaluadas y motivos de descarte; justificación de la solución elegida; inventario de listeners y servicios expuestos; evaluación de `DCK-09` y `DCK-10`; revisión de listeners asociados a loopback; riesgos y medidas compensatorias; responsable; fecha o condición de revisión. Todos los campos son exigibles; en L1 pueden documentarse de forma concisa cuando el riesgo y la arquitectura lo permitan, en L2 con análisis documentado y en L3 con auditoría reforzada y evidencia de comportamiento. No es global ni genérica; **no exime `DCK-09`, `DCK-10` ni `CORE-07`**. Un proceso fuera de contenedores es cambio arquitectónico o supuesto de no aplicabilidad, no cumplimiento automático. | | |
| `DCK-12.1` | **Acceso controlado al plano de control:** inventariar accesos al daemon, socket, API, runtime o plano de control y sus proxies **desde cargas de trabajo, aplicaciones, intermediarios, proxies, API expuestas, servicios o terceros**; clasificar modalidad efectiva. Solo se admiten modalidades A, B o C-restringida de `DCK-12.2`; modalidad D (acceso amplio, passthrough o gestión libre) → `No cumple`. La administración de confianza (Docker CLI/Compose/CI de administradores, propietarios o pipelines de confianza) queda **fuera de la clasificación A/B/C/D** y no es exención; en caso de duda se evalúa la capacidad efectiva concedida, no solo la herramienta. **No admite `Exento`**. Sockets/proxies del daemon pertenecen a `DCK-12`; sockets de aplicación a `DCK-09`. Sin acceso al runtime/evidencia → `Pendiente de evidencia`; no presumir ausencia de acceso sin comprobar. L1 inventario/clasificación; L2 pruebas de restricciones/matriz de operaciones; L3 validación reforzada. | | |
| `DCK-12.2` | **Modalidades del plano de control desde cargas de trabajo e intermediarios:** A solo lectura; B gestión limitada de recursos existentes; C-restringida creación/modificación mediante plantillas controladas en servidor; D acceso amplio/passthrough/gestión libre, **`No conforme` (`No cumple`)**. La administración de confianza no se clasifica en A/B/C/D ni es exención. **C-restringida solo en L3** y solo con las 8 condiciones: (1) plantillas controladas en servidor; (2) campos sensibles fijados o listas permitidas; (3) cliente no controla libremente parámetros protegidos; (4) validación íntegra de `DCK-08`, `DCK-09`, `DCK-10` y `DCK-11`; (5) evitar bypass por canonicalización, parámetros alternativos, endpoints secundarios, WebSocket u equivalentes; (6) solo L3; (7) evidencia suficiente de configuración y comportamiento efectivo; (8) no acceso libre al daemon ni modalidad D encubierta. C en L1/L2 → `No cumple`; condición incumplida/D encubierta → `No cumple`; falta de evidencia → `Pendiente de evidencia`. **No admite `Exento`.** | | |
| `DCK-12.3.a` | **Control de acceso efectivo del intermediario:** obligatorio por cliente y operación o mecanismo equivalente acreditado; probar autorización, denegaciones, ausencia de acceso anónimo/compartido y bypass. **No admite `Exento`**; mecanismo técnico equivalente que acredite el mismo resultado → `Cumple`, no `Exento`. Sin control efectivo → `No cumple`; falta de evidencia → `Pendiente de evidencia`. | | |
| `DCK-12.3.b` | **Minimización de respuestas del intermediario:** solo información necesaria; sin secretos, credenciales, detalles internos ni datos sensibles innecesarios. Exención individual conforme a §8; no elimina obligaciones de CORE sobre protección de información, secretos o datos sensibles. Exceso sin exención → `No cumple`; falta de evidencia → `Pendiente de evidencia`. | | |
| `DCK-12.3.c` | **Auditoría del intermediario:** registrar accesos y operaciones con trazabilidad suficiente; los registros **nunca** incorporan secretos ni credenciales. Exención individual conforme a §8; no permite incumplir obligaciones de CORE relativas a trazabilidad, seguridad o protección de información; los registros nunca incorporan secretos/credenciales. Ausencia sin exención o secretos en registros → `No cumple`; falta de evidencia → `Pendiente de evidencia`. | | |
| `DCK-12.3.d` | **Límites operativos del intermediario:** límites por control concreto (tasa, concurrencia, tamaño, tiempo, cuota u otros). Exención individual conforme a §8 **por control concreto**, no global ni genérica; no exime CORE. Límite ausente sin exención → `No cumple`; falta de evidencia → `Pendiente de evidencia`. | | |
| `DCK-12.3.e` | **Versión de API y reevaluación del intermediario:** inventariar versión/dependencias y comprobar mecanismo de detección, registro o gestión de cambios y reevaluación efectiva del intermediario ante cambios relevantes de versión de API. La obligación de reevaluación es obligatoria y **no anulable por exención**; mecanismo técnico alternativo equivalente que preserve el resultado → `Cumple`, no como `Exento`. Cambio sin reevaluación → `No cumple`; falta de evidencia/runtime → `Pendiente de evidencia`. | | |

### 5.3 PostgreSQL / MariaDB / MySQL (`PG-01`…`PG-08`)

| ID | Comprobación resumida | Estado | Evidencia / nota |
|---|---|---|---|
| `PG-01` | Esquema, vistas, funciones, procedimientos y permisos versionados y reproducibles. | | |
| `PG-02` | SQL parametrizado; SQL dinámico con parámetros y allowlist de identificadores. | | |
| `PG-03` | Errores claros sin detalles internos; transacciones y manejo consistente. | | |
| `PG-04` | Credenciales fuera de scripts; usuario de aplicación con mínimo privilegio; secretos fuera de logs. | | |
| `PG-05` | Nombres claros, comentarios útiles y sin lógica duplicada innecesaria. | | |
| `PG-06` | Backup, copia fuera del host cuando aplique y restauración probada si hay datos no regenerables (L2+). | | |
| `PG-07` | Datos personales/sensibles: minimización, permisos, retención y no usar datos reales en pruebas (L2+/L3). | | |
| `PG-08` | Despliegue L3: migraciones probadas, rollback/forward-fix, rendimiento/índices y permisos auditados. | | |

Para MariaDB/MySQL se marcan las mismas reglas `PG-*` adaptando dialecto y herramientas, y se verifica que las diferencias están documentadas.

### 5.4 SQL Server / T-SQL (`SQL-01`…`SQL-05`)

Las obligaciones relacionales compartidas se registran y evidencian **una sola vez** con `PG-01`…`PG-08` adaptadas a SQL Server. Las reglas `SQL-01`…`SQL-05` son concreciones dialectales/operativas de `PG-02`, `PG-03`, `PG-04`, `PG-06` y `PG-08` respectivamente: **no son obligaciones independientes ni exigen doble evidencia**; usan la misma evidencia de la regla `PG-*` correspondiente adaptada al motor.

| ID | Comprobación resumida | Estado | Evidencia / nota |
|---|---|---|---|
| `SQL-01` | SQL dinámico parametrizado; `EXEC`/`sp_executesql` con parámetros y allowlist (concreción de `PG-02`; misma evidencia adaptada). | | |
| `SQL-02` | Errores y transacciones consistentes (`TRY/CATCH` o equivalente); sin ocultar fallos (concreción de `PG-03`; misma evidencia adaptada). | | |
| `SQL-03` | Credenciales fuera de scripts; usuario de aplicación sin `sa` ni admin; permisos mínimos (concreción de `PG-04`; misma evidencia adaptada). | | |
| `SQL-04` | Concreción T-SQL de `PG-06` (misma evidencia adaptada; no obligación independiente): backup, copia fuera del host y restauración probada para datos no regenerables (L2+). | | |
| `SQL-05` | Concreción T-SQL de `PG-08` (misma evidencia adaptada; no obligación independiente): despliegue L3 con migraciones probadas, rollback/forward-fix, rendimiento y permisos auditados. | | |

## 6. Trazabilidad, exenciones y DoD

| Comprobación | Referencia | Estado | Evidencia / nota |
|---|---|---|---|
| Cada regla aplicable (`CORE`/`L2`/`L3`/perfiles adoptados) tiene estado y evidencia en este checklist o en el informe | `core/documentation-system.md` §12; `core/README.md` §3 | | |
| Cada exención vigente cita ID de regla y todos los campos exigidos | `core/maturity-model.md` §8 | | |
| Las exenciones están registradas en el registro canónico del nivel y tienen fecha de revisión | `core/maturity-model.md` §8–§9; `C-3` | | |
| Los «no aplica» tienen motivo y no se usan para eludir reglas aplicables | `core/maturity-model.md` §8.1 | | |
| La deuda técnica está registrada con impacto, responsable y próximo paso y no equivale a cumplimiento | `core/maturity-model.md` §10; `L2-03`/`L2-09` | | |
| DoD aplicable al nivel revisada al cierre del cambio/ronda | `templates/definition-of-done.md`; `L3-02` si aplica | | |
| Referencias a decisiones, versiones del estándar y perfiles coherentes con el registro de estado | `core/documentation-system.md` §16–§18 | | |

## 7. Gates y resultado global

| Gate | Composición | L1 | L2 | L3 | Resultado del gate | ¿Permite cerrar? |
|---|---|---|---|---|---|---|
| Gate CORE | `CORE-01`…`CORE-10` aplicables en `Cumple`/`Exento`/`No aplica` | Obligatorio | Obligatorio | Obligatorio | | |
| Gate L2 | `L2-01`…`L2-09` aplicables en `Cumple`/`Exento`/`No aplica` | No aplica | Obligatorio | Obligatorio | | |
| Gate L3 | `L3-01`…`L3-07` aplicables en `Cumple`/`Exento`/`No aplica` | No aplica | No aplica | Obligatorio | | |
| Gate perfiles | Reglas del perfil adoptado en `Cumple`/`Exento`/`No aplica` | Si aplica | Si aplica | Si aplica | | |

Reglas de gate (no crean obligaciones nuevas):

- Un gate se supera si **todos** sus requisitos aplicables están en **Cumple**, **Exento** o **No aplica** justificado. Si algún requisito aplicable está en **No cumple** o **Pendiente de evidencia**, el gate queda **No superado**.
- Si un requisito obligatorio aplicable está en **No cumple** o **Pendiente de evidencia**, **no se declara «Cumple el nivel efectivo»** del nivel. El informe lo marca como brecha o pendiente y el propietario decide si corrige, exime o asume la deuda.
- **Existencia de deuda aprobada:** hay un plan de corrección aprobado para deuda de un proyecto existente (B-4) con acción, responsable y siguiente paso. Su existencia o aprobación no convierte el requisito en **Cumple**, no sustituye una exención y no transforma un gate **No superado** en superado.
- **Aceptación de la deuda por el propietario:** consta decisión expresa del propietario aceptando la deuda y el plan; es un hecho distinto de la mera existencia del plan y no se presume. El resultado global **Cumple con observaciones o deuda registrada** puede reflejar observaciones no bloqueantes o un cierre global con deuda registrada cuando el propietario acepta expresamente la deuda; no equivale a **Cumple el nivel efectivo**, no supera gates pendientes y no convierte requisitos en cumplidos.
- La ausencia de CI no exime de la puerta de calidad `L2-01`; si existe CI roja, no se integra en L2/L3.

**Resultado global:** `Cumple el nivel efectivo` (todos los requisitos aplicables en Cumple/Exento/No aplica y todos los gates superados) / `Cumple con observaciones o deuda registrada` (observaciones no bloqueantes o deuda con plan aprobado y aceptación expresa del propietario; distinto del cumplimiento pleno) / `No cumple` / `Pendiente de evidencia` (seleccionar y justificar; el estándar no certifica).

## 8. Informe de validación / autodeclaración (formato mínimo)

1. **Identificación:** proyecto, componente(s), fecha, versión del estándar, perfiles.
2. **Nivel efectivo:** dimensiones, nivel base, refuerzos y justificación (enlace al registro canónico).
3. **Resultado por bloques:** CORE, L2, L3 y perfiles; tabla de estados con evidencia y exenciones.
4. **Gates:** resultado por gate y si permite integrar/cerrar.
5. **Brechas y deuda:** prioridad, impacto, acción y siguiente paso.
6. **Exenciones vigentes:** ID, regla, motivo, alcance, fecha, revisión y aprobador.
7. **Evidencia:** comandos, evidencia de la puerta de calidad (CI si existe), fechas y enlaces (sin secretos).
8. **Límites de la validación:** qué no se verificó y por qué; declaración expresa de que no es certificación ni auditoría profesional.
9. **Aceptación:** responsable y fecha de la autodeclaración.

El informe se guarda versionado en el proyecto consumidor (enlace desde el registro de estado; en L2/L3 puede ser documento o sección del estado) y se actualiza tras cada validación relevante; no se duplica en varios sitios (`core/documentation-system.md` §16).

## 9. Trazabilidad

| Bloque | Regla / documento público | Decisiones / necesidades existentes |
|---|---|---|
| Estados, evidencia y reporte (§1, §8) | `core/README.md` §1; `core/documentation-system.md` §12 | B-1, B-3; DR-08; N-18 |
| CORE (§3) | `core/core-rules.md`; `CORE-01`…`CORE-10` | D-1…D-5, G-1…G-4; N-01…N-10 |
| Madurez y documentación (§4) | `core/maturity-model.md`; `L2-01`…`L2-09`, `L3-01`…`L3-07`; `core/documentation-system.md` | C-1…C-5, H-1…H-4; N-03, N-04, N-08, N-11, N-12, N-17 |
| Perfiles (§5) | `profiles/*.md` | DR-07; decisiones del propietario 1A–5A (DCK-08…DCK-12) y precisiones de alcance/evidencia (2026-12-27); N-15, N-16, N-04, N-06, N-07 |
| Exenciones, deuda y gates (§6–§7) | `core/maturity-model.md` §8–§10 | C-3, B-4, K-2; N-11, N-13 |

**Límites:** checklist manual; no ejecuta comandos ni corrige el proyecto; no certifica cumplimiento; no verifica enlaces externos ni servicios; no inventa reglas ni exenciones. El método se aplicó en la prueba de escritorio de los casos L1/L2/L3 durante la construcción del estándar.
