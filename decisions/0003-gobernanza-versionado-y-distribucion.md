# ADR-0003 — Gobernanza, versionado semántico y distribución por referencia + copia de plantillas

- **Fecha:** 2026-12-26
- **Estado:** **registro no aprobado en su conjunto:** K-1 aprobada en el anexo y aplicada; DR-04 y DR-12 materializadas documentalmente con aprobación formal pendiente; O-02/DR-14 pendientes de decisión del propietario
- **Referencias:** `README.md` §4 y §6; `VERSION`; `CHANGELOG.md`; `decisions/README.md`; `decisions/0006-licencias-por-material.md`.

**Estado por componente (no implica aprobación formal):**

| Componente | Evidencia | Estado |
|---|---|---|
| K-1: gobernanza, proceso de cambio y revisión (ADR, revisión anual, aprobación humana) | Decisión K-1 del anexo y documentación en `README.md` §4 | Aprobada y aplicada |
| DR-04: distribución por referencia de versión + copia inicial de plantillas | Materializada documentalmente en MVP-12; MVP-12 pendiente de aceptación | Implementada materialmente; **aprobación formal pendiente** |
| DR-12: versionado 0.x y política de deprecación | Materializada documentalmente en MVP-12; MVP-12 pendiente de aceptación | Implementada materialmente; **aprobación formal pendiente** |
| B-6 / DR-14: licencia por material | O-02 abierta; `LICENSE` actual MIT sin modificar | **Pendiente de decisión del propietario** |

## Contexto

La v0.1 debía definir cómo se consume, versiona, cambia, depreca y publica el estándar sin instalar herramientas nuevas ni sobrescribir personalizaciones de los proyectos consumidores. La decisión K-1 ya aprobaba SemVer, ADR, revisión anual, aprobación humana y proceso de cambio 1–5. DR-04 proponía el modelo de referencia de versión + copia inicial de plantillas; DR-12 detalla el versionado 0.x; B-6 fija licencias por tipo de material pero O-02/DR-14 seguía pendiente.

## Opciones consideradas

- **Opción A (adoptada):** copia inicial de plantillas + referencia de versión declarada en el registro de estado; actualización manual guiada por CHANGELOG; sin instalador, submódulo ni sincronización automática.
- **Opción B:** copia íntegra de reglas y plantillas. Descartada por duplicación y deriva.
- **Opción C:** git submodule/subtree, starter, instalador/CLI o paquete. Descartadas en v0.1 por coste y mantenimiento; se reevalúan solo con dolor real.
- **Licencias:** texto normativo CC BY 4.0; plantillas CC0 o MIT según naturaleza (B-6). La elección concreta por plantilla queda pendiente de decisión del propietario (no se elige por inferencia).

## Decisión

El contenido siguiente registra las decisiones y su aplicación; su eficacia como decisión aprobada se limita a los componentes indicados en la tabla de estado por componente (arriba). No se declara aprobado el conjunto por estar materializado.

1. Adoptar el modelo de distribución **referencia de versión + copia inicial de plantillas** y documentarlo en `README.md` §4 (DR-04 materializado; su aprobación formal queda pendiente de la aceptación de MVP-12).
2. Usar **SemVer** con `VERSION` como fuente única; antes de 1.0 los cambios incompatibles incrementan MINOR y se marcan «Cambio incompatible» con notas de migración; IDs estables no se reutilizan ni renumeran (DR-12 materializado; aprobación formal pendiente).
3. Documentar el proceso K-1 (propuesta, evidencia, piloto, aprobación, publicación), los ADR en `decisions/`, la revisión anual/extraordinaria, la compatibilidad, la deprecación con ventana de aviso y la evolución v0.1/V1/FUTURO en `README.md` §4.
4. Mantener `VERSION` en `0.1.0` como versión preparada para aprobación del propietario; **no publicar ni crear tag** en esta intervención.
5. Registrar la propuesta de licencias (texto normativo CC BY 4.0; plantillas CC0 o MIT) y **no modificar `LICENSE`** (actualmente MIT) hasta decisión expresa del propietario. O-02/DR-14 permanece pendiente.

### Clasificación de materiales para O-02/DR-14 (propuesta; sin decisión de licencia)

La tabla clasifica los materiales del repositorio para que el propietario pueda evaluar las alternativas de O-02/DR-14. No elige ni aprueba licencia alguna; `LICENSE` actual (MIT) no se modifica y O-02/DR-14 sigue pendiente.

| Categoría | Tipo de contenido | Ubicación / patrón | Naturaleza del material | ¿Forma parte de la propuesta? | Ambigüedad que debe resolver el propietario |
|---|---|---|---|---|---|
| 1. Documentación normativa, arquitectónica y de gobernanza | Reglas CORE, niveles, perfiles, decisiones, portada, versión y changelog | `core/*.md`, `profiles/*.md`, `decisions/*.md`, `README.md`, `VERSION`, `CHANGELOG.md` | Normativa o de soporte de gobernanza; define obligaciones o registra decisiones y cambios | Sí; B-6 propone CC BY 4.0 para el texto del estándar; la decisión concreta sigue pendiente | Determinar si `README.md`, `VERSION`, `CHANGELOG.md` y `decisions/` se incluyen en el «texto del estándar» CC BY 4.0 o conservan la licencia actual del repositorio (MIT) |
| 2. Guías y documentación explicativa | Guías de metodología, OpenCode y Skills | `guides/*.md` | Explicativa y no normativa; no crea obligaciones | Sí, como material del estándar a clasificar | Determinar si se licencian como texto del estándar (CC BY 4.0) o con otra categoría/licencia |
| 3. Workflows | Procedimientos operativos de proyecto | `workflows/*.md` | Operativo y no normativo; no crea obligaciones | Sí | Determinar si comparten la licencia del texto del estándar o reciben otra licencia |
| 4. Checklists y documentación de validación | Checklist manual y documentos de validación | `validation/*.md` | Operativo y no normativo; verifica reglas existentes | Sí | Confirmar si comparte licencia con el texto normativo o con guías/workflows |
| 5. Skills funcionales e instrucciones | Skill funcional de ejemplo e instrucciones de Skills | `skills/*/SKILL.md`; `templates/SKILL.md` (plantilla); `guides/skills.md` (guía) | Opcional; no crea obligaciones; puede contener instrucciones y ejemplos | Sí | Decidir si la Skill funcional sigue licencia de plantilla (CC0/MIT), de texto del estándar (CC BY 4.0) o propia; aclarar si los fragmentos de código embebidos siguen la licencia del documento o la categoría de código |
| 6. Plantillas | Plantillas copiables | `templates/*.md` (incluida `templates/SKILL.md`) | Soporte copiable y adaptable | Sí; B-6 propone CC0 o MIT según naturaleza; elección por plantilla pendiente (DR-14) | Elegir CC0 o MIT por plantilla y si las notas de uso dentro de las plantillas siguen la misma licencia |
| 7. Evidencias y registros históricos | Investigación, análisis, diseño histórico y control de construcción | Material histórico conservado fuera de la distribución | Evidencia, diseño histórico y registros de control no normativos | Sujeta a revisión; no relicenciar fuentes de terceros sin permiso | Preservar las licencias de terceros y mantener este material fuera de la distribución pública |
| 8. Código o scripts | Código ejecutable, scripts, validadores o automatizaciones | No existen en v0.1; futuros scripts, `validation/checks/` o adaptadores en V1/FUTURO | Ejecutable | No forma parte de la v0.1 actual; se clasifica para evitar un vacío en la propuesta | Si se incorporan en V1, el propietario deberá decidir la licencia del código; los ejemplos de código dentro de documentos siguen la licencia del documento que los contiene salvo indicación expresa |

## Consecuencias

- Positivas: consumo simple sin herramientas nuevas; el proyecto conserva sus personalizaciones; actualización trazable por CHANGELOG; gobernanza proporcional a un solo mantenedor.
- Negativas / riesgos: la actualización manual puede olvidarse; el modelo de licencias queda bloqueado hasta O-02/DR-14; DR-04/DR-12 requieren aprobación formal del propietario.
- Seguimiento: aceptación de MVP-12; decisión de licencias; registro de la primera revisión anual y de cualquier cambio de versión posterior.
