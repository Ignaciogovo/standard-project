# ADR-0007 — Skills `standard-project-init` y `standard-project-adopt` y distribución para OpenCode

- **Fecha:** 2026-12-29
- **Estado:** propuesta preparada tras ejecutar las fases 3–6 del plan de skills; pendiente de validación final del propietario antes de fusionar, versionar o publicar.
- **Referencias:** `skills/standard-project-init/SKILL.md`; `skills/standard-project-adopt/SKILL.md`; `guides/opencode-standard-project-skills.md`; `validation/pilotos-skills-2026-12-29.md`; ADR-0002; ADR-0006.

## Contexto

El estándar v0.1.0 ya incluía arquitectura portable de skills y una skill funcional de solo lectura, pero no un procedimiento guiado para crear proyectos nuevos ni para adaptar proyectos existentes. El propietario aprobó un plan en dos skills: entrevista y creación mínima para proyectos nuevos; auditoría en solo lectura y migración por tandas para existentes.

Las fases 1 y 2 crearon `standard-project-init` y `standard-project-adopt` en modo auditoría. Las fases 3–6 añaden migración por tandas, guía de integración con OpenCode, pilotos controlados y cierre documental.

## Opciones consideradas

- **Opción A (propuesta):** dos skills finas en `skills/` del clon del estándar, enlazadas globalmente en OpenCode, sin copiarlas a cada proyecto y sin instalador.
- **Opción B:** copiar las skills a cada proyecto. Descartada: desincronización y mantenimiento repetido.
- **Opción C:** crear CLI o instalador. Descartada por ahora: la fricción observada está en descubrimiento y contexto, no en copiar archivos.
- **Opción D:** una sola skill para nuevo y existente. Descartada: mezclar creación con auditoría/migración debilita la puerta de solo lectura.

## Decisión propuesta

1. Mantener `standard-project-init` para proyectos nuevos: entrevista por bloques, clasificación por riesgo, propuesta cerrada y creación solo tras aprobación.
2. Mantener `standard-project-adopt` para existentes: auditoría siempre en solo lectura primero; migración solo por tanda aprobada, validada y reversible.
3. Las skills consultan el estándar en su fuente y citan IDs; no copian CORE, perfiles ni workflows completos.
4. Distribución recomendada para OpenCode: enlaces desde `~/.config/opencode/skills/` al clon de `standard-project`, o fuente declarada en configuración si el entorno no admite enlaces. No usar ambas vías para los mismos IDs.
5. Sin instalador, CLI, sincronización automática ni catálogo general hasta que el uso real demuestre fricción que lo justifique.
6. Licencia: sin licencia propia nueva para estas skills en esta propuesta; les aplica la licencia general del repositorio salvo decisión expresa distinta. La excepción CC0 sigue limitada a `templates/**` y `skills/project-documentation-audit/**` según ADR-0006.

## Consecuencias

- Positivas: un solo sitio que mantener; proyectos nuevos y existentes comparten modelo mental; migración existente protegida por auditoría y tandas; OpenCode es consumidor, no dependencia.
- Negativas / riesgos: el descubrimiento en vivo en OpenCode v2.5.1 no quedó verificado en entorno temporal; sigue pendiente probarlo en el OpenCode/sandbox real del propietario. Los pilotos fueron controlados, no proyectos reales.
- Seguimiento: validar en sandbox real, usar en un proyecto nuevo pequeño y en un existente de bajo riesgo, manteniendo `VERSION` en `0.1.0` por decisión del propietario, y solo después valorar si las skills merecen licencia propia.
