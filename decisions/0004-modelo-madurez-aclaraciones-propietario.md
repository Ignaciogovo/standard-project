# ADR-0004 — Aclaraciones del modelo de madurez aprobadas por el propietario y limitaciones de trazabilidad

- **Fecha:** 2026-12-25 (decisiones del propietario); formalizado en ADR el 2026-12-26
- **Estado:** aceptada
- **Referencias:** `core/maturity-model.md` §2–§12; `decisions/README.md`; decisiones D-01, D-02, D-03, D-04.

## Contexto

La auditoría de MVP-03 detectó ambigüedades en la aplicación de refuerzos por área, en la aprobación de exenciones en L3 unipersonal y en la titularidad de `AGENTS.md` en `L2-08`/`L2-09`; también detectó reglas sin necesidad `N-*` específica y una referencia incorrecta en la trazabilidad de `L3-01`. El propietario aprobó D-01/D-03/D-04 el 2026-12-25 y aceptó que H-01, H-04 y H-05.2 se formalizaran en el registro de decisiones durante MVP-13 (D-02). Este ADR cumple esa formalización y no crea reglas nuevas.

## Opciones consideradas

- **Opción A (adoptada):** H-01 alternativa A (L3 global cuando cualquier dimensión es alta, herencia íntegra L2/L3 y refuerzos que nunca reducen el nivel base); H-04 (revisión y aprobación diferenciadas; en L3 unipersonal autocontrol reforzado documentado, sin presentarlo como revisión independiente); H-05.2 (`L2-08` titular de `AGENTS.md`; `L2-09` remite). Aceptar la trazabilidad parcial de `L2-03`, `L3-01` y `L3-06` sin inventar `N-*`.
- **Opción B:** mantener refuerzos que limitaban obligaciones por área. Descartada por ambigüedad y riesgo de debilitar el nivel.
- **Opción C:** exigir revisión independiente en L3 unipersonal. Descartada por impracticable y por presentar una revisión inexistente.
- **Opción D:** crear necesidades `N-*` artificiales para `L2-03`/`L3-01`/`L3-06`. Descartada por trazabilidad falsa.

## Decisión

1. **H-01:** cualquier dimensión alta fija el nivel base L3 del componente completo; L3 hereda íntegramente L2 y añade L3; ningún área puede quedar por debajo del nivel base; los refuerzos solo añaden controles/atención y nunca reducen, limitan ni sustituyen el nivel base; si un requisito resulta desproporcionado se usa exención registrada (no automática).
2. **H-04:** separar revisión técnica y aprobación del owner en proyectos con equipo; en L3 unipersonal, el desarrollador-owner puede aprobar con un mecanismo de autocontrol reforzado documentado (motivo, riesgo, alternativa/mitigación, evidencias, owner, fechas y declaración expresa de que no es revisión independiente).
3. **H-05.2:** `L2-08` es la regla titular de `AGENTS.md`; `L2-09` remite a `L2-08` sin duplicar obligación, validación ni exención.
4. **D-03/O-09:** aceptar la trazabilidad parcial de `L2-03`, `L3-01` y `L3-06` documentada en `core/maturity-model.md` §12.2–§12.3, sin crear necesidades ni relaciones artificiales; no reduce su obligatoriedad ni validación.
5. **D-04:** corregir la fila de `L3-01` retirando H-3 (CHANGELOG) y conservando la justificación documental en H-2, K-1 y DR-06.
6. La definición de refuerzo de `core/README.md` §1 se alinea con H-01/D-01.

## Consecuencias

- Positivas: modelo inequívoco y proporcional; exenciones y aprobaciones honestas; trazabilidad sin invenciones; sin cambios en CORE.
- Negativas / riesgos: algunos requisitos L3 pueden resultar costosos en componentes pequeños y requerirán exención registrada; `O-08` sigue abierta para validación empírica de umbrales y refuerzos en pilotos.
- Seguimiento: pilotos O-08; revisión anual. `D-02` queda resuelta con este ADR.
