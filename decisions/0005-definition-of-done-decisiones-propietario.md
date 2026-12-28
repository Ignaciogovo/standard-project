# ADR-0005 — Decisiones del propietario sobre Definition of Done

- **Fecha:** 2026-12-26
- **Estado:** aceptada
- **Referencias:** `templates/definition-of-done.md`; `guides/methodology.md`; `decisions/README.md`; decisiones D-06, D-07, D-08; `L3-02`; `CORE-09`.

## Contexto

La revisión de MVP-07 concluyó con resultado CONFORME CON OBSERVACIONES NO BLOQUEANTES y el propietario aceptó MVP-07 el 2026-12-26, fijando tres decisiones sobre la ubicación de la referencia DoD, la revisión/aprobación en L3 y los resultados globales de la DoD. Estas decisiones son convenciones prácticas o aclaraciones de reglas existentes; no crean obligaciones normativas nuevas.

## Opciones consideradas

- **D-06:** mantener la referencia DoD y la plantilla copiable en el mismo `templates/definition-of-done.md` (aceptada) frente a crear un documento separado (pospuesto como mejora futura O-14).
- **D-07:** mantener la distinción entre revisión por pares y controles adicionales de aprobación sin ampliar la revisión técnica designada y aprobación del owner a todos los cambios L3.
- **D-08:** aceptar como convención práctica los resultados globales «Terminado», «Terminado con observaciones o deuda registrada» y «No terminado», sin crear obligaciones nuevas.

## Decisión

1. **D-06:** la referencia de la DoD y la plantilla copiable permanecen en `templates/definition-of-done.md`; no se crea documento adicional. O-14 queda como mejora futura no bloqueante.
2. **D-07:** no se amplía a todos los cambios L3 la obligación de revisión técnica designada y aprobación del owner; se respetan las reglas existentes de `L3-02`, `CORE-09` y las disposiciones aplicables a exenciones y aprobaciones. No se crean obligaciones normativas nuevas.
3. **D-08:** los resultados globales de la DoD son una convención práctica de tres estados; no sustituyen las reglas de cumplimiento ni crean obligaciones adicionales.

## Consecuencias

- Positivas: DoD ligera y usable; sin duplicación documental; sin burocracia añadida; coherencia con `guides/methodology.md` validada y aceptada.
- Negativas / riesgos: la separación futura de la referencia DoD queda como mejora opcional (O-14); la DoD no certifica cumplimiento por sí sola.
- Seguimiento: revisar en pilotos si la DoD necesita ajustes; cualquier cambio obligatorio seguiría K-1.
