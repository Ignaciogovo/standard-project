# WF-VALIDATE — Validar cumplimiento

**Estado:** workflow operativo de la v0.1 (MVP-10, 2026-12-26), adaptado al sistema global en la Fase 7 (R01 T02, 2026-12-31; [ADR-0013](../decisions/0013-checklist-plantillas-ejemplos-y-workflows.md)). **No crea obligaciones nuevas:** toda obligación citada procede de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) o de un perfil adoptado.
**Versión del estándar aplicable:** `standard-project v0.1.0`.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Automatización posible:** **Parcial** (checklist manual + comandos existentes del proyecto + revisión; scripts/CI propios son V1).

---

## 1. Objetivo

Comprobar, con evidencia objetiva y proporcional al nivel, si un proyecto cumple el estándar, y producir un informe/autodeclaración con estados, exenciones, brechas y próximo paso. No certifica ni sustituye una auditoría de seguridad profesional.

## 2. Entradas

- Proyecto y versión del estándar aplicada.
- Registro único de nivel/refuerzos/tecnologías (perfiles)/exenciones: sección «Nivel y estado» del README en L1, o `docs/state.md` / registro equivalente único y localizable en L2/L3.
- Dominios orientativos, contexto `Cliente` si existe y agentes implicados si los hay.
- Evidencia proporcional al nivel: salidas de comandos o comprobaciones, CI si existe, configuración, documentos, revisión de diff, pruebas de restauración, etc.
- [validation/checklist.md](../validation/checklist.md) en su parte aplicable.

## 3. Precondiciones

- El nivel y las tecnologías (perfiles) están declarados; si no, se proponen y se validan con el propietario.
- Los comandos y las pruebas solo se ejecutan si existen en el soporte; si no hay código, `CORE-05`, `CORE-06` y `L2-01` se registran como `No aplica` motivado (provisional, ADR-0010).
- **Comandos de solo lectura:** pueden ejecutarse sobre el proyecto sin modificar archivos.
- **Autorización expresa para pruebas con escritura:** cualquier prueba, comando o proceso que pueda escribir, modificar, eliminar o generar archivos requiere autorización expresa del propietario referida a esa actividad concreta; no constituye una autorización general para ejecutar otros procesos.
- **Aislamiento verificable:** antes de ejecutar una prueba con escritura debe verificarse que se trabaja sobre una copia desechable o entorno equivalente; que no existe acceso a sistemas o recursos de producción; que no se utilizan credenciales de producción; que no existe conectividad de red salvo autorización expresa y justificación específica del propietario; que las rutas de escritura están limitadas al espacio de trabajo aislado; que los cambios pueden descartarse sin afectar al proyecto original ni a otros recursos; y que no existe acceso involuntario a datos o recursos externos al entorno de prueba. No se presume aislamiento por utilizar una copia local o un contenedor.
- **Si no puede verificarse el aislamiento, la prueba debe omitirse.** No se modifican datos de producción ni el proyecto validado ni se usan credenciales de producción.
- Si el proyecto está en auditoría, se aplica el modo solo lectura estricto de la auditoría de `standard-project-adopt`.

## 4. Pasos

1. **Confirmar alcance:** componente(s), nivel efectivo, refuerzos, dominios orientativos, contexto `Cliente`, agentes, tecnologías (perfiles) y estándar aplicado.
2. **Comprobar CORE-01…CORE-10** solo donde su disparador concurra: estado (`Cumple`, `No cumple`, `Exento`, `No aplica`, `Pendiente de evidencia`) y evidencia concreta; `CORE-05`, `CORE-06` y `L2-01` solo si hay código.
3. **Comprobar requisitos L2/L3** aplicables (propios y por refuerzo) y reglas de los perfiles activados **en su fuente** (`profiles/<id>.md`), sin copiarlas.
4. **Ejecutar/verificar comandos** de formato, lint, tests, puerta de calidad `L2-01` (CI si existe) y controles definidos **solo si existen**; registrar comando, fecha y resultado sin datos sensibles. Si no hay código, dejar constancia de `No aplica` motivado.
5. **Revisar documentación mínima** y coherencia (README/entrada, registro único de estado, ADR, `AGENTS.md`, CHANGELOG, tags, solo si existen y según nivel) con [core/documentation-system.md](../core/documentation-system.md).
6. **Revisar seguridad y operación** aplicables: secretos, dependencias, backups/restauración, logs y permisos de agentes. Si hay agentes, remitir autonomía y evidencia a [guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md) §4 y §7. Si hay dominios aplicables, usar su fila «Validación» como orientación sin obligación.
7. **Evaluar quality gates** de [core/maturity-model.md](../core/maturity-model.md) y [validation/checklist.md](../validation/checklist.md) §7 (incluido el gate de tecnologías): un gate solo se supera si todos sus requisitos aplicables están en `Cumple`, `Exento` o `No aplica` justificado; `No cumple` o `Pendiente de evidencia` deja el gate **No superado**. Un plan aprobado o deuda registrada no cambia el estado del requisito ni supera el gate. `Cumple` sin evidencia es `Pendiente de evidencia`.
8. **Emitir el informe** con resumen, tabla de estados, exenciones, brechas, deuda y recomendaciones; declarar explícitamente los «pendientes de evidencia» y las `Exento`/`No aplica` con su motivo.
9. **Registrar** fecha, versión, resultado y enlace al informe en el registro único de estado; el propietario acepta la autodeclaración.

## 5. Salidas

- Informe de validación/autodeclaración con evidencia y estados (formato mínimo en [validation/checklist.md](../validation/checklist.md) §8).
- Lista de brechas y acciones priorizadas.
- Registro actualizado (fecha, versión, resultado, exenciones).

## 6. Validaciones

- Toda regla aplicable tiene estado y evidencia; las exenciones citan su ID y campos completos.
- Las filas cuyo disparador no concurre quedan en `No aplica` con motivo; no se ocultan con `Exento` ni con `Cumple` sin evidencia.
- Los comandos documentados se ejecutaron si existen o se justifica por qué no.
- Las pruebas o comandos con capacidad de escritura ejecutados constan con autorización expresa previa del propietario para esa actividad y con verificación documentada de las condiciones de aislamiento; en caso contrario se registran como omitidos y no como evidencia.
- No se reproducen secretos ni datos sensibles en el informe.
- El resultado es coherente: no se declara «cumple» con requisitos en `No cumple` o `Pendiente de evidencia`; un plan aprobado no convierte esos estados en cumplimiento ni un gate no superado en superado.

## 7. Riesgos y mitigación

- **Checklist teatral:** exigir evidencia verificable, no solo marcas.
- **Seguridad aparente:** el informe indica límites y lo pendiente de evidencia; no sustituye threat modeling/ASVS cuando aplica.
- **Evidencia caducada:** registrar fecha y repetir en cambios de riesgo o revisiones.
- **Sesgo de autoafirmación:** en L3/equipo, revisión por otra persona cuando sea posible; en unipersonal, la auto-revisión guiada (L2) o la alternativa L3 documentada que preserve el control, sin presentarla como revisión independiente (`L3-02`).

## 8. Aprobaciones humanas

- El propietario/responsable acepta el informe y las exenciones.
- Cualquier acción correctiva destructiva o de despliegue requiere aprobación separada (`CORE-09`).
- En L3/equipo, el revisor designado valida los resultados críticos.

## 9. Trazabilidad

`CORE-01`…`CORE-10`; `L2-01`…`L2-09`, `L3-01`…`L3-07`; `validation/checklist.md`; `profiles/*.md`; `dominios/*.md` (orientativo); `guides/contrato-de-agentes.md` (por remisión); decisiones B-1, B-3, DR-08, ADR-0013; necesidades `N-18`, `N-05`, `N-04`, `N-11`, `N-17`. No crea obligaciones nuevas.
