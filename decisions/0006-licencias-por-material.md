# ADR-0006 — Licencias por material y límites de redistribución de terceros

- **Fecha:** 2026-12-27
- **Estado:** **Aceptada por el propietario** (decisión expresa en la autorización de la intervención documental definitiva del 2026-12-27)
- **Origen:** B-6; O-02; DR-14
- **Sustituye en esta materia:** el estado pendiente de O-02/DR-14 registrado en `decisions/0003-gobernanza-versionado-y-distribucion.md`, que se conserva sin modificar como registro histórico
- **Referencias:** `LICENSE`; `templates/LICENSE`; `skills/project-documentation-audit/LICENSE`; `README.md` §6; `decisions/README.md`; `decisions/traceability.md`.

## Contexto

La v0.1 tenía un `LICENSE` MIT único mientras B-6/DR-14 recomendaba licenciar por tipo de material y O-02 seguía abierta. La decisión debía conciliar tres cosas: máxima reutilización de las plantillas copiables, atribución del texto del estándar y protección de material de terceros que no es propiedad del autor del repositorio. No existe código ejecutable en la v0.1.

La decisión de licencias no autoriza publicar ni crear tags. Tampoco presupone que el material de terceros pueda redistribuirse.

## Decisión

1. **Contenido original no ejecutable — CC BY 4.0.** Las aportaciones originales no ejecutables del repositorio se publican bajo **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**, con atribución razonable, enlace a la licencia e indicación de cambios. El alcance general y las excepciones constan en el [`LICENSE`](../LICENSE) raíz.
2. **Excepciones CC0 1.0 delimitadas.** Solo las aportaciones originales de `templates/**` y `skills/project-documentation-audit/**` se publican bajo **CC0 1.0 Universal**, mediante `templates/LICENSE` y `skills/project-documentation-audit/LICENSE`. No se crean excepciones CC0 en otras carpetas.
3. **Exclusión global de terceros.** Todo material de terceros queda excluido de CC BY 4.0 y de CC0 1.0 y se rige por su licencia o términos originales. Esto incluye textos, normas, documentación, esquemas, marcas, datos, código y fragmentos citados, enlazados, descritos o adaptados. La exclusión **no concede permiso** para redistribuir: solo evita atribuir al autor una licencia que no puede otorgar sobre obra ajena. Antes de publicar debe verificarse si el material puede redistribuirse o si requiere autorización, anonimización o retirada con autorización expresa del propietario; no se elimina ni altera contenido histórico en esta intervención.
4. **MIT reservado para código futuro inexistente.** La v0.1 no contiene código ejecutable. El código que se incorpore en el futuro (scripts, validadores, adaptadores, automatizaciones) se reserva para una licencia **MIT** que se añadirá cuando exista, con aviso y versión propios; no queda licenciado por este ADR ni por el `LICENSE` actual.
5. **Sin licencias ni avisos indiscriminados.** No se añaden licencias o avisos por carpeta fuera de las excepciones delimitadas. Las aportaciones originales del material histórico conservado fuera de la distribución se rigen por el alcance general del `LICENSE` raíz y quedan excluidas las obras de terceros. No se relicencia evidencia histórica.
6. **Versión etiquetada y permisos anteriores.** La nueva licencia rige la versión que se etiquete en el futuro. Sustituir el `LICENSE` MIT no revoca permisos MIT ya concedidos sobre copias obtenidas con anterioridad; las copias del commit anterior conservan los términos con los que se obtuvieron.
7. **Publicación condicionada.** La publicación y el versionado Git (commit/tag `v0.1.0`) son actuaciones posteriores sujetas a autorización expresa. Antes de publicar deben quedar resueltas o expresamente asumidas por el propietario las limitaciones de terceros de la tabla siguiente.

## Matriz de licencias por material

| Material | Ubicación / patrón | Licencia aplicable a aportaciones originales | Límites |
|---|---|---|---|
| Núcleo normativo, perfiles, gobernanza, guías, workflows, validación, índice y decisiones | `core/**`, `profiles/**`, `guides/**`, `workflows/**`, `validation/**`, `decisions/**`, `README.md`, `VERSION`, `CHANGELOG.md` | CC BY 4.0 | Excluye terceros; incluye la atribución y el enlace a la licencia |
| Plantillas copiables | `templates/**` | CC0 1.0 | Excluye terceros; no se aplica a otras carpetas |
| Skill funcional de auditoría documental | `skills/project-documentation-audit/**` | CC0 1.0 | Excluye terceros; no se aplica a otras Skills o carpetas |
| Investigación, análisis, diseño y control de construcción | Material histórico conservado fuera de la distribución | CC BY 4.0 solo para obra original | Excluye terceros y evidencia histórica ajena; sin licencias ni avisos por carpeta; revisión previa a publicar |
| Código ejecutable futuro | Scripts, validadores, adaptadores o automatizaciones (inexistentes en v0.1) | Reservado para MIT cuando exista | No licenciado por este ADR; se añadirá con su propio aviso y versión |
| Material de terceros | Cualquier ubicación | Su licencia o términos originales | Excluido de CC BY 4.0 y CC0 1.0; exclusión ≠ permiso de redistribución |

## Material de terceros identificado y pendiente de revisión antes de publicar

La revisión es documental y de solo lectura; no se han verificado licencias ni se han obtenido permisos en esta intervención.

| Ámbito | Material de terceros o potencialmente sujeto a derechos ajenos | Situación | Acción pendiente antes de publicar |
|---|---|---|---|
| Investigación de fuentes (material histórico conservado fuera de la distribución) | Nombres, títulos, URLs, descripciones breves y citas de estándares, frameworks, documentación de herramientas y publicaciones de terceros. Las citas y descripciones son referencias a obras de terceros. | No relicenciado; no constan permisos de reproducción de texto de terceros. | Revisar cada cita o fragmento; mantener solo citas breves o enlaces; obtener permiso si se reproduce contenido protegido. Las normas de pago no se reproducen. |
| Análisis comparativo (material histórico conservado fuera de la distribución) | Análisis de proyectos de referencia: nombres, mensajes de commit, rutas, fragmentos breves de documentación, descripciones de código y dependencias. Incluye referencias a material de terceros o compartido. | No consta autorización de publicación ni verificación de la licencia de cada proyecto o fragmento citado; pueden existir datos internos o derechos de terceros. | Confirmar titularidad y permisos; revisar confidencialidad y datos personales; mantener este material fuera de la distribución mientras no exista autorización. |
| Documentos de diseño históricos (conservados fuera de la distribución) | Documentos que sintetizan o adaptan ideas de marcos, normas y documentación de terceros (SemVer, Keep a Changelog, MADR, Conventional Commits, Agent Skills, MCP, OpenCode y otros). | No se ha verificado reproducción literal de obras de terceros; las ideas y adaptaciones originales son del autor, pero cualquier texto o esquema ajeno sigue excluido. | Revisar citas, esquemas y ejemplos; mantener atribución cuando corresponda y permiso si hay reproducción susceptible de protección. |
| `guides/`, `templates/`, `skills/**` | Referencias a documentación de OpenCode y a especificaciones de Skills/MCP; ejemplos de configuración y descripciones de comportamiento de herramientas. Los archivos de `templates/` y la Skill funcional son mayoritariamente redacción original, pero pueden contener ejemplos o nomenclatura de terceros. | No consta permiso específico de terceros para reproducir texto ajeno; las licencias CC0 no se extienden a ese material. | Verificar si los ejemplos son suficientemente originales o si reproducen documentación de terceros; si procede, obtener permiso o marcarlos como excluidos. |
| Registros de construcción (material histórico conservado fuera de la distribución) | Registros internos de construcción con referencias a proyectos de referencia, ramas, commits, fechas, decisiones de proceso y, potencialmente, información operativa. | No se ha evaluado su idoneidad para publicación ni derechos de terceros en las referencias. | Mantener fuera de la distribución; revisar confidencialidad, datos personales y referencias a terceros antes de cualquier otro uso. |
| Todo el repositorio | Dependencias, herramientas, nombres comerciales y marcas citadas | No se distribuyen binarios ni código de terceros en v0.1. | Mantener la exclusión y no presentar la inclusión de una referencia como endoso ni como concesión de licencia. |

La anterior lista es de identificación; **no sustituye asesoramiento legal** y no afirma que existan o no permisos. Su función es impedir que la exclusión de terceros se interprete como autorización de publicación.

## Consecuencias

- **Positivas:** se cierra O-02/DR-14 con una regla clara por material; plantillas y Skill funcional se pueden reutilizar sin fricción; el texto del estándar conserva atribución; el código futuro no queda hipotecado a una licencia documental; terceros no quedan relicenciados por error.
- **Negativas y riesgos:** la publicación sigue condicionada a revisión de permisos de terceros; el texto de licencias CC BY/CC0 no se reproduce íntegro en el repositorio (se enlaza a los textos oficiales); la coexistencia de CC BY 4.0, CC0 1.0 y futuros archivos MIT exige que cada archivo nuevo indique su licencia cuando corresponda.
- **Seguimiento:** aplicar el `LICENSE` y los archivos CC0; actualizar `README.md`, `CHANGELOG.md`, `decisions/README.md` y `decisions/traceability.md`; antes de publicar, completar la revisión de terceros; no modificar `decisions/0003` (conserva el estado histórico) ni los criterios normativos aceptados.
