# Procedencia del estándar

**Estado:** documento de apoyo, no normativo; no crea obligaciones ni reglas nuevas.
**Alcance:** explica la procedencia y evolución de `standard-project` a efectos de interpretación y trazabilidad.

## 1. Origen y evolución

`standard-project` procede de la investigación de buenas prácticas profesionales de desarrollo, documentación y validación de proyectos de software, y de su contraste con documentación técnica pública y experiencias reales de construcción de proyectos.

Su arquitectura por capas, el CORE universal, el modelo de madurez L1/L2/L3, los perfiles tecnológicos opt-in, las plantillas, los workflows, el sistema de validación y la integración con agentes se desarrollaron mediante análisis y diseño evolutivo, con decisiones registradas y revisiones sucesivas.

## 2. Dónde está la información vigente

- **Decisiones:** las decisiones vigentes y su estado se registran en [`decisions/README.md`](README.md) y en los ADR `0001`–`0006`.
- **Trazabilidad:** las relaciones entre necesidades, decisiones, reglas, entregables y validaciones están en [`traceability.md`](traceability.md).
- **Reglas normativas:** las obligaciones vigentes están en [`core/`](../core/README.md), en los perfiles opt-in de [`profiles/`](../profiles/) y, como garantías operativas, en [`workflows/`](../workflows/) y [`validation/checklist.md`](../validation/checklist.md), según corresponda.
- **Guías y plantillas:** explican o soportan las reglas y no crean obligaciones nuevas.

Los materiales de investigación, análisis y evidencia que sustentan la procedencia se conservan fuera de esta distribución y no son necesarios para comprender, adoptar, ejecutar, validar ni mantener el estándar.

## 3. Identificadores históricos

En documentos normativos, decisiones y referencias de trazabilidad pueden aparecer identificadores históricos. Su significado es el siguiente:

| Familia de identificadores | Significado | Carácter |
|---|---|---|
| `CORE-*`, `L2-*`, `L3-*`, `PY-*`, `DCK-*`, `PG-*`, `SQL-*` | Reglas y requisitos vigentes | Normativo; definición en `core/` y `profiles/` |
| `DR-*`, `D-*`, `H-*`, `B-*`, `C-*`, `G-*`, `I-*`, `J-*`, `K-*`, `E-*`, `F-*` | Decisiones y recomendaciones registradas durante el diseño y la gobernanza | Metadatos de decisión; estado en `decisions/` |
| `N-*` | Necesidades que originaron las reglas | Trazabilidad; tabla en `decisions/traceability.md` |
| `REC-*`, `STD-*`, `FW-*`, `OP-*`, `CONV-*` | Fuentes de investigación y buenas prácticas que inspiraron el diseño | Referencia no normativa |
| `O-*`, `MVP-*`, `R-*`, `A-1` | Observaciones, entregables, revisiones y líneas abiertas de la construcción del estándar | Registro de proceso, no normativo |

Los identificadores históricos son metadatos de procedencia y trazabilidad: no crean obligaciones por sí mismos ni sustituyen a las reglas vigentes. Las obligaciones aplicables son exclusivamente las definidas en `core/`, en los perfiles adoptados y en las garantías operativas correspondientes.

No se publican correspondencias entre identificadores históricos y evidencias privadas de proyectos concretos.
