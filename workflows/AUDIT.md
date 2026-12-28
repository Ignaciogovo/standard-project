# WF-AUDIT — Auditar un proyecto existente

**Estado:** workflow operativo de la v0.1 (MVP-10, 2026-12-26). **No crea obligaciones nuevas:** toda obligación citada procede de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) o de un perfil adoptado.
**Versión del estándar aplicable:** `standard-project v0.1.0`.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Automatización posible:** **Parcial** (comandos de solo lectura del proyecto y tests en entorno seguro; escaneos/validadores son V1).

---

## 1. Objetivo

Obtener un diagnóstico reproducible y en **solo lectura** del estado de un proyecto frente al estándar: nivel propuesto, brechas, riesgos, deuda y prioridades. Es la puerta de entrada para proyectos existentes (B-4, K-2).

## 2. Entradas

- Acceso de lectura al repositorio, historial y documentación.
- Versión del estándar y perfiles candidatos.
- Autorización y alcance de la auditoría.
- Contexto del propietario: uso real, datos, exposición y operación.

## 3. Precondiciones

- **Modo solo lectura:** no modificar archivos, no commitear, no reescribir historial, no desplegar, no ejecutar acciones destructivas.
- **Autorización expresa para pruebas con escritura:** cualquier prueba, comando o proceso que pueda escribir, modificar, eliminar o generar archivos (caché, archivos temporales, bases de datos, descargas, etc.) requiere autorización expresa del propietario referida a esa actividad concreta; no constituye una autorización general para ejecutar otros procesos.
- **Aislamiento verificable:** antes de ejecutar una prueba con escritura debe verificarse que se trabaja sobre una copia desechable o entorno equivalente; que no existe acceso a sistemas o recursos de producción; que no se utilizan credenciales de producción; que no existe conectividad de red salvo autorización expresa y justificación específica del propietario; que las rutas de escritura están limitadas al espacio de trabajo aislado; que los cambios pueden descartarse sin afectar al proyecto original ni a otros recursos; y que no existe acceso involuntario a datos o recursos externos al entorno de prueba. No se presume aislamiento por utilizar una copia local o un contenedor.
- **Si no puede verificarse el aislamiento, la prueba debe omitirse** y registrarse como «Pendiente de evidencia». No se ejecutan pruebas en producción ni sobre el proyecto original ni con datos o credenciales de producción.
- No imprimir secretos en la salida.
- No copiar valores de secretos hallados en el informe: solo ubicación, tipo y acción recomendada.

## 4. Pasos

1. **Inventariar** estructura, componentes desplegables, documentación, ramas, tags y estado de Git (incluido trabajo fuera de Git), si el entorno autorizado lo permite.
2. **Clasificar preliminarmente** las ocho dimensiones y proponer nivel base/refuerzos con justificación (`core/maturity-model.md` §3–§4).
3. **Revisar CORE** con evidencia: estructura/`.gitignore`, README y comandos, secretos en árbol e historial, dependencias, linter, tests, límites de confianza, commits/ramas/licencia, aprobaciones humanas y uso de agentes (`CORE-01`…`CORE-10`).
4. **Revisar requisitos del nivel propuesto:** puerta de calidad `L2-01` (CI si existe), tests de integración, arquitectura/ADR, seguridad, backups/restauración, operación, documentación y estado (`L2-*`/`L3-*` aplicables).
5. **Revisar perfiles candidatos** (`PY`, `DCK`, `PG`, `SQL`): solo aplican si el proyecto usa esa tecnología ([profiles/](../profiles/)).
6. **Registrar evidencia** de cada punto en [validation/checklist.md](../validation/checklist.md): Cumple / No cumple / Exento / No aplica / Pendiente de evidencia, con referencia y sin secretos.
7. **Priorizar brechas** por riesgo: primero fuga de secretos/pérdida de datos/trabajo fuera de Git; después CORE; después requisitos de nivel; después mejoras.
8. **Proponer exenciones y deuda** que no se vayan a resolver, con motivo, alcance, fecha y revisión (`core/maturity-model.md` §8 y §10). No se aprueban en la auditoría sin decisión del propietario.
9. **Elaborar informe de auditoría** y propuesta de normalización (sin ejecutarla).

## 5. Salidas

- Informe de auditoría con evidencia, nivel propuesto, refuerzos, brechas y riesgos.
- Lista priorizada de acciones y propuesta de alcance para `WF-NORMALIZE`.
- Deuda/exenciones candidatas y preguntas para el propietario.
- Confirmación de que no se modificó el proyecto.

## 6. Validaciones

- Revisión de que no hubo escrituras/cambios en el repositorio (estado de Git igual al inicio, si se puede comprobar); si no puede garantizarse la ausencia de modificaciones, no se ejecutaron pruebas/comandos con capacidad de escritura sobre el proyecto.
- Toda prueba o comando con capacidad de escritura ejecutado consta con autorización expresa previa del propietario para esa actividad concreta y con constancia de la verificación de las condiciones de aislamiento; si no, se registra como omitido.
- Evidencia suficiente por regla; los «pendientes de evidencia» se declaran como tales.
- Ningún secreto real reproducido en el informe.
- Coherencia entre dimensiones, nivel y prioridades.

## 7. Riesgos y mitigación

- **Exposición de secretos durante la auditoría:** no mostrar valores; rotar primero si hay fuga real; redactar el informe.
- **Auditoría que se convierte en normalización:** separar workflows y pedir autorización.
- **Falsa sensación de seguridad:** marcar lo pendiente de evidencia; la auditoría no es certificación.
- **Sesgo por datos incompletos:** registrar supuestos y validar exposición/datos con el propietario.

## 8. Aprobaciones humanas

- El propietario autoriza el acceso y el alcance.
- El propietario revisa y acepta el informe, el nivel propuesto y el alcance de normalización.
- Cualquier acción correctiva urgente (por ejemplo rotar un secreto) se autoriza y se hace fuera de la auditoría de solo lectura (`CORE-03`, `CORE-09`).

## 9. Trazabilidad

`CORE-01`…`CORE-10`; `L2-*`/`L3-*`; `validation/checklist.md`; decisiones B-4, K-2; necesidades `N-11`, `N-13`, `N-18`, `N-21`. No crea obligaciones nuevas.
