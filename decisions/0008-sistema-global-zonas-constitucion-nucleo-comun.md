# ADR-0008 — Sistema global, zonas con nombre y política de identificadores

- **Fecha:** 2026-12-30
- **Estado:** aceptada para el objeto global, las zonas con nombre, la política de identificadores y la no-centralidad de OpenCode. No aprueba en bloque decisiones legacy ni declara validados dominios, umbrales o portabilidad.
- **Referencias:** `core/constitucion.md`; `core/nucleo-comun.md`; `core/README.md`; `README.md`; `decisions/README.md`; `decisions/traceability.md`; `VERSION`.

## Contexto

`standard-project` nació en 0.1.0 como estándar centrado en proyectos de software. La migración a la candidata 0.2.0 necesita fijar el objeto del sistema, nombrar sus zonas sin renumerar en silencio la arquitectura heredada de capas 0–10, ordenar la política de identificadores y evitar que un consumidor concreto se convierta en centro arquitectónico. Parte del CORE actual sigue redactado en términos de software y la validación empírica de dominios y umbrales está pendiente.

## Decisión

1. **Objeto global:** `standard-project` pasa a ser un sistema común de organización, desarrollo, documentación, operación y colaboración multiagente para proyectos personales de distinta naturaleza, sin imponer una estructura interna idéntica a todos los proyectos. La especialización se conserva mediante capas, dominios y perfiles opt-in.
2. **Zonas con nombre:** la arquitectura se organiza en las zonas Constitución, Núcleo común, Dominios, Tecnologías, Adaptadores de agente y Plantillas/skills. Las zonas no llevan numeración propia. La arquitectura heredada de capas 0–10 se conserva como referencia histórica con correspondencia explícita en `core/README.md`, sin renumerarla en silencio.
3. **Política de identificadores:** los identificadores existentes se conservan sin reutilizar ni renumerar; un identificador retirado, dividido o cambiado de alcance debe declarar su estado y correspondencia. No se inventan identificadores nuevos sin haber comprobado los existentes. Los invariantes se numeran solo en el texto y no reciben ID de regla.
4. **OpenCode no es centro:** OpenCode es un adaptador/consumidor sustituible, no una dependencia arquitectónica del estándar.

## Fuera de esta decisión

- No cierra en bloque las decisiones legacy pendientes (DR-01, DR-03/O-11, DR-04, DR-08, DR-09, DR-11, DR-12, DR-13) ni las observaciones abiertas (O-07, O-08, O-11, O-17).
- No declara validados dominios, umbrales del modelo de madurez ni portabilidad a otras herramientas.
- No modifica el texto, identificador ni alcance de `CORE-01`…`CORE-10`, `L2-*`, `L3-*`, `PY-*`, `DCK-*`, `PG-*` ni `SQL-*`.
- No crea obligaciones de checklist a partir de la Constitución o del núcleo común.

## Consecuencias

- Positivas: objeto y zonas explícitos; trazabilidad conservada entre capas heredadas y zonas; la puerta de entrada distingue candidata en migración de versión publicada; el estándar no queda acoplado a OpenCode.
- Negativas / deuda: el CORE existente aún no es neutral en contenido; faltan campos del nuevo formato en las reglas vigentes; las referencias a capas heredadas en documentos excluidos de esta fase deberán revisarse cuando se aborden sus contenidos.
- Seguimiento: mantener la correspondencia de zonas e identificadores en `core/README.md` y `decisions/traceability.md`; cualquier cambio de regla sigue el proceso K-1 y SemVer.
