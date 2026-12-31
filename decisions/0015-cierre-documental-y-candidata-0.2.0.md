# ADR-0015 — Cierre documental de la migración y candidata 0.2.0

- **Fecha:** 2026-12-31
- **Estado:** aceptada solo para cerrar documentalmente la migración a la candidata 0.2.0: aclaraciones de umbral D3 y D1 como cambio de semántica declarado pendiente de validación empírica (O-08), destino de `CORE-04`/`CORE-05`/`CORE-06`, mantenimiento de etiquetas D1–D8 y «componente desplegable», fricciones atendidas y deuda declarada. No cambia `VERSION` (sigue `0.1.0`), no crea tags ni publicación, no promueve dominios ni el adaptador OpenCode y no crea obligaciones ni identificadores normativos nuevos.
- **Referencias:** `MIGRATION.md`; `validation/pilotos-fase8-2026-12-31.md`; `core/maturity-model.md`; `core/core-rules.md`; `core/README.md`; `guides/ejemplos.md`; `guides/methodology.md`; `dominios/README.md`; `dominios/documentacion-y-formacion.md`; `validation/checklist.md`; `skills/standard-project-adopt/references/auditoria.md`; `decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md`; `decisions/0011-riesgo-universal-y-documentacion-proporcional.md`; `decisions/0014-pilotos-controlados-y-friccion.md`; `decisions/README.md`; `decisions/traceability.md`; `README.md`; `CHANGELOG.md`.

## Contexto

Las Fases 1–8 dejaron el sistema global adaptado y una evidencia sintética de cinco pilotos (ADR-0014) con fricción observada F8-01…F8-09. Las decisiones F8-07 y F8-08 no se cerraron, el encaje de `CORE-05`/`CORE-06` (ADR-0010) y la ampliación de `CORE-04` (ADR-0011) tenían plazo en la Fase 9 y faltaban la reconciliación documental, la nota de migración desde 0.1.0 y el cierre de trazabilidad. La propuesta de T01 fue aprobada por el propietario con las decisiones siguientes.

## Decisión

1. **F8-07 — Exposición D3:** D3 **alto** exige que la interacción o el aporte de datos personales aumente materialmente la exposición (datos sensibles, cuentas de usuario, pagos, contenido aportado por usuarios, tratamiento a escala o perjuicio real). Un formulario básico de contacto queda en D3 **medio**; G-4 fija el suelo de **al menos L2** para cualquier dato personal. Es un cambio de semántica de clasificación declarado (MINOR en 0.x según la gobernanza), pendiente de validación empírica (O-08); se elimina la contradicción con el caso 4 de `guides/ejemplos.md`, que mantiene L2 con justificación ajustada. Alternativa conservadora descartada en T01 (corregir el ejemplo 4 a L3): todo formulario público escalaría a L3.
2. **F8-08 — Obligaciones con terceros y D1:** D1 **alto** exige «obligaciones con terceros cuyo incumplimiento cause daño real», con el mismo calificador ya aprobado para D6 en ADR-0011; la mera existencia de una obligación con terceros no eleva a alto. Cambio de semántica declarado pendiente de validación empírica (O-08). El caso P8-04 queda D1 medio y, con F8-07, la clasificación converge a L2.
3. **CORE-04:** se mantiene en el núcleo común sin ampliar su disparador; se cierra como **«no ampliar»** la ampliación diferida a proyectos no software (ADR-0011), sin texto, ID, alcance ni evidencia de la regla modificados.
4. **CORE-05 y CORE-06:** permanecen en el núcleo común con alcance condicional **definitivo** («solo si hay código» / «lógica no trivial»); se cierra el encaje provisional de ADR-0010 sin traslado ni deprecación y sin cambiar texto, ID, alcance ni evidencia.
5. **Etiquetas y término:** se mantienen D1–D8 y «componente desplegable», con las definiciones neutrales vigentes; se cierra su reconsideración aplazada en ADR-0011.
6. **Fricciones atendidas:** F8-01 (nota de versión en migración), F8-03 (estados parciales en requisitos compuestos), F8-04 (ejemplo no obligatorio de línea base sin Git), F8-05 (disparador de `L2-04` sin control de versiones), F8-06 (frontera de investigación en Documentación y formación), F8-07, F8-08 y la mención histórica de workflows retirados en `guides/methodology.md`. F8-09 se mantiene sin cambio. **F8-02** (redacción software de `CORE-01`/`CORE-02`/`CORE-08`), los campos de formato de regla, O-07, O-08, O-17/DR-13 y las DR legacy quedan como deuda abierta declarada.
7. **Estatuto de la candidata:** la migración documental queda **cerrada** y la 0.2.0 queda preparada como **candidata local sin publicar**. `VERSION` sigue en `0.1.0`; sin tags, commits, push, merge, publicación ni cambio de rama. **Cierre de migración documental** y **autorización de lanzamiento de versión** son decisiones distintas y la segunda queda reservada al propietario.
8. **Estados experimentales:** dominios (los cinco), adaptador OpenCode, skills en vivo, umbrales sin validación y categorías del taller/base de conocimiento viva se mantienen en su estado; ningún piloto sintético promueve.
9. **Alcance documental exacto:** creados `MIGRATION.md` y `decisions/0015-cierre-documental-y-candidata-0.2.0.md`; modificados `core/maturity-model.md`, `guides/ejemplos.md`, `core/core-rules.md` (solo notas), `CHANGELOG.md`, `README.md`, `decisions/README.md`, `decisions/traceability.md`, `validation/checklist.md`, `skills/standard-project-adopt/references/auditoria.md`, `dominios/documentacion-y-formacion.md`, `dominios/README.md`, `guides/methodology.md`, `validation/pilotos-fase8-2026-12-31.md` (solo addendum) y `core/README.md` (solo retirar «por ahora»). Ningún otro archivo versionado.

## Fuera de esta decisión

- No cambia `VERSION`, no crea tags, no publica, no hace commit, push ni merge.
- No valida empíricamente los umbrales D1/D3/D6 ni cierra O-08/O-17/DR-13 (evidencia sintética, un ejecutor).
- No promueve dominios ni el adaptador OpenCode; no declara compatibilidad con agentes no probados.
- No modifica el texto, ID, alcance ni evidencia de `CORE-*`, `L2-*`, `L3-*` ni de los perfiles; no crea obligaciones ni IDs normativos nuevos.
- No resuelve F8-02, los campos de formato de regla ni las DR legacy.

## Consecuencias

- **Positivas:** el sistema queda documentalmente coherente (caso 4 y normativa alineados; D1/D3 sin contradicción literal), con decisiones de encaje cerradas, nota de migración desde 0.1.0, trazabilidad de Fase 9 y deuda explícita.
- **Negativas / deuda:** cambios de semántica de clasificación sin validación empírica (O-08) que pueden reclasificar proyectos; F8-02 y los campos de regla siguen pendientes; dominios y adaptador experimentales.
- **Seguimiento:** la autorización de cambio de `VERSION` a 0.2.0, tag, publicación o push queda reservada al propietario; la validación en proyectos reales y el piloto en vivo de OpenCode requieren autorización expresa.
