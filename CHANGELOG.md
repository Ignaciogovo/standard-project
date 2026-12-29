# Changelog

Todos los cambios relevantes del estándar `standard-project` se documentan aquí. El formato sigue Keep a Changelog y el versionado sigue SemVer (ver `README.md` §4).

## [Sin publicar] — Skills init/adopt y pilotos

**Estado:** preparado el 2026-12-29 en rama de integración local. No fusionado, no etiquetado y no publicado. Versión propuesta orientativa: `0.2.0`, pendiente de validación del propietario y de prueba en su OpenCode/sandbox real. `VERSION` sigue en `0.1.0`.

### Añadido

- Skill `standard-project-init` para proyectos nuevos: entrevista por bloques, clasificación por riesgo, propuesta cerrada y creación mínima tras aprobación.
- Skill `standard-project-adopt` para proyectos existentes: auditoría en solo lectura, priorización por riesgo y migración incremental por tandas aprobadas, validadas y reversibles.
- Guía de integración OpenCode para enlazar ambas skills desde el clon del estándar sin copiarlas a cada proyecto.
- Pilotos controlados L1, L2 simulado, existente de bajo riesgo con tanda reversible y fixture desordenada.
- ADR-0007 propuesto sobre skills init/adopt y distribución para OpenCode.

### Pendiente

- Verificar descubrimiento e invocación en el OpenCode/sandbox real del propietario.
- Validación final, fusión, versión y publicación solo con autorización expresa.

## [0.1.0] — Documentación completada y validada; cierre formal pendiente de versionado Git (no publicada)

**Fecha de preparación:** 2026-12-26.
**Estado (actualizado 2026-12-27):** documentación completada y validada; **no publicada ni etiquetada**. El cierre formal de Fase 2 está pendiente de versionado Git (`commit`/tag `v0.1.0`) con autorización expresa. No existe tag ni release; no se declara publicada.
**Nota histórica:** las referencias de esta sección a `DCK-01`…`DCK-07` y a licencias pendientes describen el estado preparado el 2026-12-26 y se conservan como registro. La **serie histórica** de reglas Docker preparada en esa fecha es `DCK-01`…`DCK-07`; la **serie normativa vigente** es `DCK-01`…`DCK-03` y `DCK-05`…`DCK-12`; `DCK-04` queda retirada y no se reutiliza. La decisión de licencias O-02/DR-14 de 2026-12-27 se registra en esta sección (`[0.1.0]`) y en `decisions/0006-licencias-por-material.md`. Ver también `decisions/README.md`.

### Añadido

- **CORE y modelo de madurez:** `core/README.md` (vocabulario, capas 0–10, dependencia y precedencia), `core/core-rules.md` (`CORE-01`…`CORE-10`) y `core/maturity-model.md` (8 dimensiones, L1/L2/L3, refuerzos, `L2-01`…`L2-09`, `L3-01`…`L3-07`, exenciones y registro canónico).
- **Sistema documental:** `core/documentation-system.md` (taxonomía, mínimos L1/L2/L3, no duplicación, mantenimiento y trazabilidad; archivo independiente aceptado en MVP-04, O-11 armonizada el 2026-12-26).
- **Plantillas:** `templates/README.md`, `templates/ADR.md`, `templates/project-state.md`, `templates/definition-of-done.md`, `templates/AGENTS.md` y `templates/SKILL.md`.
- **Guías:** `guides/methodology.md`, `guides/opencode.md` y `guides/skills.md`.
- **Perfiles tecnológicos opt-in (MVP-09):** `profiles/python.md` (`PY-01`…`PY-10`), `profiles/docker.md` (`DCK-01`…`DCK-07`, opt-in, sin obligar a Docker, verificación J-1/D-05), `profiles/postgresql.md` (`PG-01`…`PG-08`, preferente; MariaDB/MySQL como extensiones compatibles) y `profiles/sql-server.md` (`SQL-01`…`SQL-05`, secundario; obligaciones relacionales por referencia a `PG-*`).
- **Workflows operativos (MVP-10):** `workflows/INIT.md`, `workflows/AUDIT.md`, `workflows/NORMALIZE.md`, `workflows/VALIDATE.md` y `workflows/MAINTAIN.md`. No crean obligaciones; `WF-UPDATE` queda en V1.
- **Validación manual (MVP-11):** `validation/checklist.md` con estados Cumple / No cumple / Exento / No aplica / Pendiente de evidencia, evidencia, gates, informe y cobertura de CORE, L2/L3, documentación, seguridad, perfiles, exenciones y DoD. Sin scripts.
- **Integración IA portable:** `templates/AGENTS.md`, `templates/SKILL.md`, `guides/skills.md`, `guides/opencode.md` y la Skill funcional opcional de solo lectura `skills/project-documentation-audit/SKILL.md` (ampliación autorizada de MVP-08, O-16, 2026-12-26). Las Skills son opcionales y no crean obligaciones.
- **Gobernanza y distribución (MVP-12):** `README.md` raíz, `VERSION` (`0.1.0`), este `CHANGELOG.md`, documentación de SemVer, proceso K-1, ADR, revisión anual, distribución por referencia de versión + copia de plantillas, compatibilidad, deprecación y evolución.
- **Decisiones y trazabilidad (MVP-13):** `decisions/README.md`, ADR iniciales y matriz viva de trazabilidad `decisions/traceability.md`. Se formalizan decisiones aprobadas relevantes (D-02, H-01/H-04/H-05.2, D-06/D-07/D-08) sin crear ADR de decisiones pendientes.
- **Documentación de construcción:** planes y registros de construcción, pilotos y validación empírica preparados durante la elaboración del estándar (no forman parte de la distribución pública).

### Cambiado / armonizado

- O-04: corregida la ruta `core/01-core-rules.md` → `core/core-rules.md` en la documentación de diseño.
- O-05: aclarada la diferencia entre las capas locales de integración IA (1–8) y las capas arquitectónicas 0–10; no se renumeraron artefactos.
- O-06: corregida una errata de referencia de evidencia en la documentación de diseño.
- O-12: corregidas las referencias internas al contenido mínimo de `AGENTS.md`.
- O-11: armonizada la documentación de diseño y construcción con `core/documentation-system.md` como archivo independiente aceptado en MVP-04.
- O-16: armonizada la documentación de diseño y construcción para reflejar la ampliación autorizada de MVP-08, conservando la trazabilidad histórica.
- O-05/O-10: `core/README.md` alinea la definición de refuerzo por área con H-01/D-01 (no reduce el nivel base; si el nivel base es L3, todas las áreas mantienen L3).
- `guides/methodology.md`: actualizada la referencia a workflows y checklist ya materializados y la mención a la DoD validada (O-15).

### Compatibilidad y migración

- Primera versión: no hay versiones anteriores ni migración necesaria.
- Los consumidores declaran `standard-project v0.1.0` en su registro de estado.
- ID estables desde el inicio: `CORE-01`…`CORE-10`, `L2-01`…`L2-09`, `L3-01`…`L3-07`, `PY-01`…`PY-10`, `DCK-01`…`DCK-07`, `PG-01`…`PG-08`, `SQL-01`…`SQL-05`. No se renumeran ni reutilizan.
- CI no es obligatoria en ningún nivel sin aprobación expresa; la puerta de calidad `L2-01` se evidencia con CI si existe o con comandos locales registrados.
- Docker, PostgreSQL, SQL Server/T-SQL y Python son perfiles opt-in: ningún proyecto adopta una tecnología que no usa.

### Limitaciones conocidas y pendientes

- **O-02 / DR-14 (licencias):** durante la preparación del 2026-12-26 estaba pendiente de decisión del propietario y `LICENSE` era MIT. **Resuelta el 2026-12-27:** CC BY 4.0 para contenido original no ejecutable, CC0 1.0 limitado a `templates/**` y `skills/project-documentation-audit/**`, exclusión de terceros y MIT reservado para código futuro; ver esta sección y `decisions/0006-licencias-por-material.md`.
- **O-07:** `CORE-01` carece de necesidad `N-*` específica; se recomienda aceptar la limitación como en O-09.
- **O-08:** validación empírica de umbrales L1/L2/L3, refuerzos y clasificaciones pendiente de pilotos; se preparó el plan y casos representativos.
- **O-17:** pilotos de Skills: Piloto A (descubrimiento/carga en OpenCode CLI/TUI) limitado a comprobaciones sintácticas o ejecución disponible según entorno; Piloto B (segunda herramienta) pendiente de elección del propietario (DR-13).
- **DR-04/DR-08/DR-09/DR-12:** implementados materialmente; aprobación formal del propietario pendiente. La aceptación de los MVP correspondientes no se interpreta como aprobación formal de estas DR.
- Sin automatizaciones, scripts, adaptadores ejecutables, MCP operativo, catálogo general de Skills, plantilla SDD ni instaladores en v0.1.

### Cambios de cierre previos a v0.1.0 (2026-12-27/2026-12-28)

- **Limpieza y separación de la distribución pública (2026-12-28, intervención documental; sin operaciones Git):** el producto público queda limitado a los doce componentes del estándar (`README.md`, `LICENSE`, `VERSION`, `CHANGELOG.md`, `core/`, `profiles/`, `workflows/`, `validation/`, `templates/`, `guides/`, `skills/`, `decisions/`); el material histórico de investigación, análisis, diseño y construcción se conserva fuera de la distribución. Se añade `decisions/provenance.md`, se retiran las referencias editoriales a material interno y a evidencias de proyectos privados, se sustituyen los enlaces afectados y se revisa `guides/opencode.md` para no reproducir documentación de terceros. No se modifica `VERSION`, el contenido normativo aceptado, los estados de decisiones ni la aceptación de los MVP; siguen documentadas las limitaciones de terceros y de validación funcional.
- **Licencias por material y terceros (O-02/DR-14, decisión del propietario 2026-12-27):** nuevo `LICENSE` raíz CC BY 4.0 para aportaciones originales no ejecutables; `templates/LICENSE` y `skills/project-documentation-audit/LICENSE` con CC0 1.0 limitado a esas carpetas; exclusión global de material de terceros, que conserva su licencia o términos originales y no queda autorizado para redistribución por el solo hecho de la exclusión; MIT reservado para código futuro inexistente; sin licencias ni avisos por carpeta fuera de las excepciones indicadas; sustituir el `LICENSE` MIT no revoca permisos concedidos sobre copias anteriores. Registrada en `decisions/0006-licencias-por-material.md` y `README.md` §6. Pendiente antes de publicar: revisar permisos y limitaciones de terceros; no se ha eliminado ni alterado contenido histórico.
- **Cierre documental de Fase 2 y aceptaciones (2026-12-27):** documentación **completada y validada**; `MVP-10`, `MVP-12` y `MVP-13` **VALIDADO Y ACEPTADO POR EL PROPIETARIO** tras verificar criterios y dependencias; `MVP-01`…`MVP-13` quedan aceptados en sus alcances. **No existe commit, tag `v0.1.0`, release ni publicación**; el cierre formal de Fase 2 está pendiente de versionado Git con autorización expresa. Se conserva `MVP-11` como **VALIDADO Y ACEPTADO POR EL PROPIETARIO CON OBSERVACIONES (2026-12-27)**; su registro se precisa para separar observaciones del proyecto (O-02, O-07, O-08, O-11, O-17; O-02 resuelta, resto abiertas), limitaciones documentales y ausencia de pruebas dinámicas, sin inventar observaciones ni reasignar IDs. O-07, O-08, O-11 y O-17 siguen abiertas; DR-01, DR-03/O-11, DR-04, DR-08, DR-09, DR-11, DR-12 y DR-13 mantienen su estado pendiente (DR-14 resuelta). Sin operaciones Git. Ver `decisions/README.md`.
- **Reglas Docker `DCK-08` a `DCK-12` (decisiones del propietario 1A–5A, 2026-12-27):** materializadas en `profiles/docker.md`, `validation/checklist.md` y registros de trazabilidad. `DCK-04` queda **retirada** y no se reutiliza; su contenido se descompone en `DCK-08` (mínimo privilegio, concreto de `CORE-07`), `DCK-09` (exposición de red), `DCK-10.1`/`DCK-10.2` (control equivalente al host y concesiones de alto riesgo), `DCK-11` (red del host) y `DCK-12.1`/`DCK-12.2`/`DCK-12.3.a`–`e` (acceso al plano de control y controles del intermediario). Las referencias históricas de `[0.1.0]` a `DCK-01`…`DCK-07` se conservan como registro; la serie vigente es `DCK-01`…`DCK-03` y `DCK-05`…`DCK-12`. No implica aceptación de MVP-09 ni MVP-11, no cierra incrementos y no publica el estándar.
- **Estados de validación:** corregida la definición de los estados y alineada en `validation/checklist.md`, workflows de validación/auditoría y plantilla DoD: `Cumple`, `No cumple`, `Pendiente de evidencia`, `Exento` y `No aplica` tienen significados diferenciados; la falta de evidencia no fundamenta `No cumple` y la ausencia de comprobación no se convierte en `Cumple` ni en `No aplica`.
- **Precisiones del propietario (2026-12-27, intervención documental definitiva):** alcance de `DCK-12` con la administración de confianza (Docker CLI/Compose/CI de administradores, propietarios o pipelines de confianza) fuera de la clasificación A/B/C/D y no como exención, conservando los límites frente a montaje de `docker.sock` en cargas, daemon expuesto, acceso administrativo indirecto y evaluación de la capacidad efectiva en caso de duda; proporcionalidad de evidencia de `DCK-08`/`DCK-11` por nivel (L1 básica suficiente, L2 documentada, L3 reforzada) sin reducir requisitos sustantivos, campos de exención reforzada ni la no eximibilidad de `DCK-08`; regularización del criterio de aceptación de MVP-09 (diez requisitos, con trazabilidad histórica del criterio sustituido) y de la cobertura/registros de MVP-11 (18 filas DCK vigentes, cinco estados, caso documental C1–C6); preservación íntegra de 1A–5A; sin aceptación de MVP, sin cierre de observaciones/incrementos, sin validación dinámica y sin operaciones Git. Ver `decisions/README.md` (P-1/P-2/P-3).

## [Unreleased]

Cambios posteriores a 0.1.0 (pendientes de decisión y versión). Sin entradas por ahora.
