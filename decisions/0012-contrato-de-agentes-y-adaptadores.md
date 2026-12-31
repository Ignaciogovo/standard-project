# ADR-0012 — Contrato común de agentes y adaptadores finos

- **Fecha:** 2026-12-31
- **Estado:** aceptada solo para el contrato común multiagente en `guides/contrato-de-agentes.md`, la formalización de `guides/opencode.md` como adaptador en estado Experimental y la corrección de remisiones de matriz en `guides/opencode.md` y `guides/skills.md`. No crea obligaciones ni IDs nuevos, no cambia reglas `CORE-*` y no verifica capacidades ni compatibilidades.
- **Referencias:** `guides/contrato-de-agentes.md`; `decisions/0008-sistema-global-zonas-constitucion-nucleo-comun.md`; `decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md`; `decisions/0011-riesgo-universal-y-documentacion-proporcional.md`; `core/core-rules.md`; `core/constitucion.md`; `core/README.md`; `guides/opencode.md`; `guides/skills.md`; `templates/AGENTS.md`; `decisions/traceability.md`; `validation/checklist.md`.

## Contexto

ADR-0008 fijó la colaboración multiagente como objeto del sistema y la zona «Adaptadores de agente»; ADR-0009 y ADR-0010 excluyeron el contrato multiagente y los adaptadores de sus alcances, y `dominios/documentacion-y-formacion.md` remitió su detalle a esta fase. Hasta ahora el comportamiento esperado de un agente estaba disperso entre `CORE-09`/`CORE-10`, `L2-08`/`L3-07`, la plantilla `templates/AGENTS.md` y la guía específica `guides/opencode.md`; la matriz de autonomía estaba repetida en tres documentos y no existía una referencia portable única ni un estado declarado de capacidad y verificación por agente. OpenCode era el único agente documentado; OpenClaw, Hermes, un agente en Raspberry y Alfred no tienen documentación ni prueba registrada en el repositorio.

## Decisión

1. **Contrato común portable:** se crea `guides/contrato-de-agentes.md` como guía de aplicación que obliga solo por remisión a `CORE-09`, `CORE-10`, `L2-08`, `L3-07`, `CORE-03` y los invariantes 4, 5 y 6 de `core/constitucion.md`. No crea obligaciones ni IDs nuevos, no menciona ningún agente como centro y no impone herramienta, proveedor ni mecanismo de coordinación.
2. **Contenido mínimo:** niveles A (contrato escrito), B (capacidad real del entorno) y C (verificación) sin prometer obediencia; lectura previa proporcional; estado único sin registros paralelos; matriz canónica de autonomía con capacidades ordinarias por L1/L2/L3 y capacidades sensibles constantes con aprobación humana (`CORE-09`); aprobación humana explícita, previa, registrada y acotada, distinguiendo proponer, preparar y ejecutar; secretos separados en obligaciones de comportamiento y medidas de entorno; vocabulario de evidencia (`realizado`, `propuesto`, `simulado`, `validado`, `no verificable`); traspaso proporcional sobre el registro de estado único.
3. **Matriz canónica única:** la matriz de autonomía pasa a vivir en `guides/contrato-de-agentes.md` §4. `guides/opencode.md` §4.5 y `guides/skills.md` §7 remiten a ella en lugar de duplicarla; las particularidades de OpenCode permanecen en su adaptador.
4. **Adaptadores finos:** un adaptador explica cómo usa un agente concreto el sistema, vive en `guides/`, es reemplazable y nunca redefine reglas. Su ficha mínima incluye descubrimiento, contexto, permisos y capacidades, limitaciones verificadas, invocación, evidencias, estado de madurez y fecha de última comprobación.
5. **Estados de madurez por evidencia:** Experimental (ficha o revisión documental, sin uso real verificado), Probado (una intervención real completa con evidencia registrada), Estable (uso repetido en contextos distintos con evidencia y sin incumplimientos), Deprecado (retirado o con incumplimiento estructural; conserva trazabilidad). No se asigna estado por popularidad, disponibilidad teórica ni documentación del proveedor.
6. **OpenCode como adaptador en estado Experimental:** `guides/opencode.md` se formaliza como adaptador con estado Experimental en el repositorio, limitaciones verificadas (permisos del usuario del host, inspección de comandos orientativa, portabilidad no demostrada) y descubrimiento de skills en vivo sin confirmar. No se cita el proceso interno de migración como evidencia pública. OpenCode sigue siendo consumidor sustituible, no centro arquitectónico.
7. **Candidatos sin ficha:** OpenClaw, Hermes, agente en Raspberry, Alfred y futuros agentes figuran solo como nombres en el registro de candidatos del contrato, sin ficha, estado ni compatibilidad inventada, hasta que exista prueba real.
8. **Base de conocimiento viva:** se recoge únicamente como patrón opcional breve en `guides/contrato-de-agentes.md` §10, sin herramienta impuesta y sin skill en esta fase; su detalle y validación quedan para los pilotos.
9. **Plantilla y skills:** `templates/AGENTS.md` se mantiene como plantilla del contrato por proyecto y solo cita el contrato común; las skills lo referencian por remisión sin duplicarlo.
10. **Alcance documental de la fase:** se crean `guides/contrato-de-agentes.md` y este ADR, y se modifican solo `guides/opencode.md`, `guides/skills.md`, `templates/AGENTS.md`, `core/README.md`, `README.md`, `CHANGELOG.md`, `decisions/README.md` y `decisions/traceability.md`. No se crean identificadores nuevos ni se cambia el texto, ID, alcance o evidencia de `CORE-01`…`CORE-10`.

## Fuera de esta decisión

- No modifica `CORE-09` ni `CORE-10` ni ninguna otra regla o perfil; no crea IDs, dimensiones, plantillas, checklists ni skills.
- No verifica capacidades ni compatibilidades de OpenCode, OpenClaw, Hermes, agente en Raspberry, Alfred ni futuros agentes; no crea adaptadores para candidatos no verificados.
- No cierra O-17 ni DR-13; no adelanta las Fases 6 a 9 (init/adopt, checklist y plantillas generales, pilotos, cierre 0.2.0).
- No cambia `VERSION`, no crea tags, no publica y no autoriza operaciones Git de escritura.

## Consecuencias

- Positivas: existe una referencia portable única del comportamiento esperado de cualquier agente; la matriz de autonomía deja de estar triplicada; la capacidad real y la verificación quedan separadas del contrato escrito; los adaptadores son finos y reemplazables; los candidatos sin prueba no reciben estado ni ficha.
- Negativas / deuda: OpenCode queda en estado Experimental hasta contar con verificación en vivo; el descubrimiento de skills en OpenCode y la portabilidad a una segunda herramienta siguen pendientes (O-17, DR-13); la base de conocimiento viva queda sin validar hasta pilotos.
- Seguimiento: Fase 6 (`init`/`adopt` citan el contrato), Fase 7 (checklist y plantillas pueden remitir a la matriz canónica), Fase 8 (pilotos: verificación y promoción de estados de adaptadores), Fase 9 (coherencia final y candidata 0.2.0).
