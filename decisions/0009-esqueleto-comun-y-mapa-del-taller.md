# ADR-0009 — Esqueleto común orientativo y mapa del taller

- **Fecha:** 2026-12-30
- **Estado:** aceptada solo para la guía orientativa, la separación entre mapa externo y organización interna, la ausencia de migración física y la ausencia de identificadores nuevos. No valida empíricamente las categorías del taller ni crea obligaciones.
- **Referencias:** `guides/mapa-taller-y-esqueleto.md`; `core/constitucion.md`; `core/nucleo-comun.md`; `core/documentation-system.md`; `core/maturity-model.md`; `decisions/0008-sistema-global-zonas-constitucion-nucleo-comun.md`.

## Contexto

La Fase 1 fijó el objeto global, las zonas y el Núcleo Común, pero no existía una pieza orientativa que explicara dónde pueden vivir las partes de un proyecto de cualquier naturaleza ni cómo clasificar proyectos en el taller sin imponer una estructura interna común. El sistema documental y las plantillas ya cubren taxonomía documental, mínimos por nivel y piezas copiables; duplicarlos o convertirlos en estructura universal obligatoria añadiría burocracia y contradiría la Constitución.

## Decisión

1. **Guía orientativa:** crear `guides/mapa-taller-y-esqueleto.md` como guía no normativa que explica lugares posibles, disparadores, límites, un mapa del taller y ejemplos breves. No crea obligaciones ni identificadores nuevos.
2. **Separación de organizaciones:** distinguir la organización interna adaptable de cada proyecto del mapa externo del taller. El mapa no presupone Git, ni una única ubicación física o tecnológica, ni impone cómo se estructura cada proyecto.
3. **Sin migración física:** la propuesta no autoriza ni propone mover, renombrar o reorganizar carpetas reales.
4. **Categorías adaptables:** las categorías del taller (activos, clientes, laboratorio, infraestructura y servicios propios, archivo) son una propuesta conceptual adaptable, no una taxonomía obligatoria ni validada empíricamente.
5. **Sin duplicación:** la guía enlaza el Núcleo Común, el sistema documental, el modelo de madurez, las plantillas y la metodología; no copia sus contenidos, la taxonomía documental, los mínimos por nivel ni las siete preguntas.
6. **Referencias y trazabilidad:** registrar la guía en `README.md`, `CHANGELOG.md`, `decisions/README.md` y `decisions/traceability.md` mediante añadidos mínimos.

## Fuera de esta decisión

- No modifica el texto, identificador ni alcance de `CORE-01`…`CORE-10`, `L2-*`, `L3-*` ni de los perfiles.
- No crea reglas, IDs, obligaciones de checklist, dominios, perfiles tecnológicos, Skills, modelo de riesgo universal, contrato multiagente, adaptadores ni automatizaciones.
- No altera plantillas, workflows, validación ni `VERSION`.
- No valida empíricamente el mapa del taller ni los ejemplos.

## Consecuencias

- Positivas: existe una referencia común y ligera para organizar proyectos de distintas naturalezas sin imponer estructura; el Núcleo Común y el sistema documental conservan su responsabilidad canónica; el taller puede clasificarse sin migrar carpetas ni exigir Git.
- Negativas / deuda: las categorías del taller y los ejemplos son orientativos y quedan pendientes de validación empírica cuando corresponda; el CORE mantiene redacción orientada a software y su neutralización corresponde a fases posteriores.
- Seguimiento: revisar la guía si cambian el Núcleo Común, el sistema documental o el modelo de madurez; cualquier obligación nueva seguiría el proceso K-1 y requeriría regla con ID, disparador y evidencia.
