# ADR-0001 — Arquitectura por capas, CORE de diez reglas y versión inicial 0.1.0

- **Fecha:** 2026-12-26 (formaliza decisiones de diseño aprobadas del 2026-12-23 y aceptaciones de MVP-01 a MVP-08)
- **Estado:** parcialmente aceptada: DR-02, DR-05, DR-06 y DR-07 aprobadas expresamente en la autorización del Incremento 1 (O-03, 2026-12-23); **DR-01 aplicada y vinculada a la aceptación histórica de MVP-01, pendiente de ratificación expresa del propietario** (no consta acto expreso separado de ratificación)
- **Referencias:** `core/README.md`; `core/core-rules.md`; `core/maturity-model.md`; `core/documentation-system.md`; `decisions/README.md`.

## Contexto

La construcción de la v0.1 necesitaba fijar un lenguaje común, separar las capas que pueden crear obligaciones de las que solo explican o verifican, y materializar un núcleo universal aplicable a proyectos personales, unipersonales y equipos pequeños sin acoplarlo a tecnologías concretas. Las decisiones DR-02, DR-05, DR-06 y DR-07 fueron autorizadas expresamente para el Incremento 1 (O-03, 2026-12-23). DR-01 se aplicó en `core/README.md` y quedó vinculada a la validación y aceptación histórica de MVP-01 (2026-12-23/25), que se conserva; no consta un acto expreso separado de ratificación de DR-01, por lo que su ratificación expresa sigue pendiente del propietario. Los componentes resultantes fueron validados y aceptados por el propietario en sus respectivos componentes.

## Opciones consideradas

- **Opción A (adoptada):** modelo de capas 0–10 donde solo CORE, niveles y perfiles adoptados crean obligaciones; regla de dependencia y precedencia por la más exigente; CORE de diez reglas agnósticas; modelo L1/L2/L3 por riesgo y componente; perfiles opt-in.
- **Opción B:** reglas repartidas sin capas, donde cualquier documento puede crear obligaciones. Descartada por riesgo de obligaciones invisibles y crecimiento descontrolado.
- **Opción C:** CORE como única fuente sin modelo de niveles ni perfiles. Descartada por falta de proporcionalidad y de detalle práctico.
- **Opción D:** perfiles obligatorios o CORE con dependencias tecnológicas. Descartada por B-7, R-03 y R-05.

## Decisión

El contenido siguiente registra las decisiones aplicadas; el estado de aprobación de cada una es el indicado en la cabecera y en `decisions/README.md`.

1. Adoptar el modelo de capas de `core/README.md` §2–§3: solo las capas 0–3 (vocabulario/modelo de madurez, CORE, requisitos L2/L3 y perfiles adoptados) crean obligaciones; guías, plantillas, workflows, validación e integración IA/adaptadores no crean obligaciones nuevas. (DR-01 aplicada; ratificación expresa pendiente.)
2. Mantener `CORE-01`…`CORE-10` (D-1), con las aclaraciones de D-2/D-3/D-5 y la CI recomendada, no obligatoria en ningún nivel sin aprobación expresa (R-02/DR-06).
3. Adoptar el modelo de madurez por componente desplegable con ocho dimensiones, regla C-1, C-2 y exenciones explícitas (C-3), con `L2-01`…`L2-09` y `L3-01`…`L3-07`, fuente única de estado (C-5/DR-05) y alternativa documentada para L3 unipersonal (R-04/DR-06).
4. Adoptar los perfiles MVP opt-in: Python, Docker (solo si se usan contenedores), PostgreSQL preferente con MariaDB/MySQL como extensiones compatibles, y SQL Server/T-SQL secundario solo si el proyecto lo usa (DR-07, R-03).
5. La versión inicial del estándar es `0.1.0` (coherente con DI-05), sin publicar ni crear tag en esta intervención.

## Consecuencias

- Positivas: lenguaje y límites normativos inequívocos; obligaciones proporcionales al riesgo; CORE portable; perfiles sin sesgo obligatorio; trazabilidad verificable en `decisions/traceability.md` y `decisions/provenance.md`.
- Negativas / riesgos: exige disciplina para no introducir obligaciones en capas no normativas; los perfiles PostgreSQL y SQL Server/T-SQL no tienen evidencia directa en proyectos reales y se validarán en pilotos (N-16/O-08); la estructura documental requiere confirmación formal del propietario sobre O-11/DR-03; O-16 (Skills) está resuelta y se mantiene separada.
- Seguimiento: mantener actualizado `decisions/traceability.md`; cualquier cambio de regla sigue K-1 y SemVer.
