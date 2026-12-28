# ADR-0002 — Integración IA portable y ampliación autorizada de Skills en MVP-08

- **Fecha:** 2026-12-26
- **Estado:** aceptada (alcance base aceptado en MVP-08 y ampliación autorizada por el propietario el 2026-12-26; O-16 resuelta)
- **Referencias:** `core/documentation-system.md` §15; `templates/AGENTS.md`; `templates/SKILL.md`; `guides/opencode.md`; `guides/skills.md`; `skills/project-documentation-audit/SKILL.md`; `decisions/README.md`.

## Contexto

El diseño original de MVP-08 aprobaba el contrato portable `AGENTS.md`, la matriz de autonomía, las reglas de secretos/prompt injection/revisión y la guía breve de OpenCode, pero excluía Skills funcionales, MCP operativo, plantilla SDD y adaptadores ejecutables (DR-10). Durante la ejecución de MVP-08, el propietario autorizó expresamente ampliar el alcance para incorporar la arquitectura portable de Skills, su plantilla, una guía, la adaptación a OpenCode y una Skill funcional de ejemplo. MVP-08 fue validado y aceptado el 2026-12-26 con resultado CONFORME CON OBSERVACIONES NO BLOQUEANTES y O-16 resuelta por decisión del propietario.

## Opciones consideradas

- **Opción A (adoptada):** mantener el contrato portable y añadir Skills portables opcionales en `skills/<skill-id>/SKILL.md` con `templates/SKILL.md`, `guides/skills.md`, `guides/opencode.md` y la Skill funcional de solo lectura `project-documentation-audit`, sin crear obligaciones normativas.
- **Opción B:** mantener Skills completamente fuera de v0.1 (alcance original). Descartada por decisión expresa del propietario.
- **Opción C:** incluir además catálogo general de Skills, MCP operativo, checklist MCP, plantilla SDD y adaptadores ejecutables. Descartada: no autorizada y fuera del alcance.

## Decisión

1. Aplicar DR-10 en su alcance base: `AGENTS.md` portable, autonomía por nivel (L1/L2/L3), secretos fuera del contexto, contenido no confiable/prompt injection, revisión humana del diff y guía de adaptación a OpenCode; `CORE-10`, `L2-08` y `L3-07` se mantienen sin cambios.
2. Incorporar por ampliación autorizada el 2026-12-26 (O-16): arquitectura portable de Skills, `templates/SKILL.md`, `guides/skills.md`, `guides/opencode.md` como adaptación documental (no ejecutable) y Skill funcional `skills/project-documentation-audit/SKILL.md`.
3. Las Skills son **opcionales en todos los niveles** y **no crean obligaciones normativas**; no modifican CORE ni el modelo de madurez.
4. **Excluidos expresamente** y no aprobados: catálogo general de Skills, MCP operativo, checklist funcional de MCP, plantilla SDD, adaptadores ejecutables, automatizaciones, instaladores e integraciones funcionales adicionales. La prueba de portabilidad con segunda herramienta sigue pendiente (O-17; DR-13).

## Consecuencias

- Positivas: integración IA portable sin dependencia de OpenCode; una Skill de ejemplo verificable y de solo lectura; sin obligaciones nuevas para proyectos consumidores; trazabilidad conservada (la decisión histórica no se reescribe).
- Negativas / riesgos: O-17 abierta (descubrimiento/carga en OpenCode CLI/TUI y segunda herramienta no demostrados); la Skill de ejemplo requiere uso real y revisión de mantenimiento; no se declara portabilidad hasta la prueba comparativa (I-2/R-5).
- Seguimiento: pilotos O-17; no ampliar a los elementos excluidos sin decisión del propietario y versión (K-1).
