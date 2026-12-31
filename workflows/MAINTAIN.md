# WF-MAINTAIN — Mantener, revisar y retomar

**Estado:** workflow operativo de la v0.1 (MVP-10, 2026-12-26), adaptado al sistema global en la Fase 7 (R01 T02, 2026-12-31; [ADR-0013](../decisions/0013-checklist-plantillas-ejemplos-y-workflows.md)). **No crea obligaciones nuevas:** toda obligación citada procede de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) o de un perfil adoptado.
**Versión del estándar aplicable:** `standard-project v0.1.0`.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Automatización posible:** **Parcial** (recordatorios y comprobaciones programadas son V1; en v0.1 el disparador y la revisión son humanos).

---

## 1. Objetivo

Mantener el proyecto sano a lo largo del tiempo, revisar la vigencia de decisiones/exenciones y permitir retomar el trabajo tras una pausa sin depender de la memoria.

## 2. Entradas

- Registro único de estado (sección «Nivel y estado» del README en L1; `docs/state.md` o registro equivalente único y localizable en L2/L3), README o entrada equivalente, `AGENTS.md` si hay agentes, y docs de operación/arquitectura/ADR si existen.
- Historial de cambios y releases si existen (Git u otro control), y última validación.
- Disparador: revisión periódica, cierre de ronda/release, cambio de riesgo, incidente o reentrada tras pausa.

## 3. Precondiciones

- Acceso al proyecto o soporte; si hay comandos, acceso a ellos; si hay agentes, permisos configurados.
- No se necesita una rama para revisar; cualquier cambio posterior sigue el flujo normal. No se presupone Git, Docker, tests ni CI.

## 4. Pasos

1. **Leer estado y entrada:** último cierre, en curso, pendientes, próximo paso y fecha de revisión en el registro único y en la entrada del proyecto.
2. **Comprobar comandos solo si existen:** ejecutar arranque, tests y lint documentados y registrar fallos antes de cambiar código (`CORE-02`, `CORE-05`, `CORE-06`); si no hay código, dejar constancia de `No aplica` motivado.
3. **Revisar seguridad:** secretos en árbol/historial, dependencias, credenciales a rotar, permisos de agentes (`CORE-03`, `CORE-04`, `CORE-10`); si hay agentes, remitir a [guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md) §4.
4. **Revisar datos y operación:** backups/restauración vigentes si hay datos no regenerables; logs, healthchecks, alertas y rollback si hay servicio u operación (`L2-07`, `L3-04`, `L3-05`).
5. **Revisar documentación:** que README/entrada, `AGENTS.md` si existe, arquitectura y estado sigan siendo veraces y que no haya documentos obsoletos sin marcar (`CORE-02`, `L2-09`, `L3-01`).
6. **Revisar exenciones y deuda:** fecha de revisión, motivo vigente, próximo paso; si una exención se repite, proponer revisión del estándar (`core/maturity-model.md` §8–§10).
7. **Revisar el nivel y el contexto:** si cambiaron datos, exposición, integraciones, equipo, dominio, tecnologías o superficie de IA, reclasificar y registrar (`core/maturity-model.md` §7); reevaluar las filas del checklist cuyo disparador cambió.
8. **Planificar** el siguiente paso o ronda en el registro único de estado; si hay acciones, seguirlas con el workflow correspondiente (`VALIDATE`) o con la skill `standard-project-init` o `standard-project-adopt` según el caso.

## 5. Salidas

- Registro de estado actualizado (revisión, hallazgos, próximo paso).
- Acciones correctivas priorizadas (seguridad/datos primero).
- Nivel/exenciones revisados o propuesta de cambio.

## 6. Validaciones

- Resultado de los comandos ejecutados.
- Evidencia de backups/restauración si aplica.
- Registro de fecha de revisión y de exenciones revisadas.

## 7. Riesgos y mitigación

- **Revisión superficial:** usar [validation/checklist.md](../validation/checklist.md) y registrar evidencia.
- **Deriva documental:** comparar `AGENTS.md`/README con comandos reales.
- **Deuda olvidada:** estado único con pendientes y responsable/próximo paso.
- **Exenciones eternas:** fecha de revisión obligatoria; si no se revisa, deja de ser válida.

## 8. Aprobaciones humanas

- Cambios de nivel, nuevas exenciones o retirada de exenciones.
- Acciones correctivas destructivas, rotación de secretos y despliegues (`CORE-09`).
- Planificación de cambios que salgan del mantenimiento rutinario.

## 9. Trazabilidad

`CORE-02`…`CORE-04`, `CORE-06`, `CORE-08`; `L2-06`, `L2-07`, `L3-04`, `L3-05`; `validation/checklist.md`; `guides/contrato-de-agentes.md` (por remisión); decisiones B-4, K-1, ADR-0013; necesidades `N-03`, `N-08`, `N-13`, `N-17`, `N-18`. No crea obligaciones nuevas. El estándar no se revisa solo: la revisión anual del estándar es parte de la gobernanza (K-1; `WF-UPDATE` detallado es V1).
