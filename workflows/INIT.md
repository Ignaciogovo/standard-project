# WF-INIT — Iniciar un proyecto nuevo

**Estado:** workflow operativo de la v0.1 (MVP-10, 2026-12-26). **No crea obligaciones nuevas:** toda obligación citada procede de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) o de un perfil adoptado ([profiles/](../profiles/)).
**Versión del estándar aplicable:** `standard-project v0.1.0` (el proyecto declara la versión aplicada en su registro de estado).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Automatización posible:** **Manual en v0.1** (un starter es V1 tras validar plantillas en pilotos).

---

## 1. Objetivo y alcance

Crear un proyecto nuevo cumpliendo el estándar desde el primer cambio, con la mínima estructura y documentación que necesita su nivel. Aplica a proyectos nuevos; un proyecto existente entra por `WF-AUDIT` y `WF-NORMALIZE`.

## 2. Entradas

- Propósito y alcance inicial.
- Stack previsto y perfiles candidatos.
- Datos que tratará, exposición, integraciones y criticidad previstas.
- Propietario responsable y licencia/decisión legal.

## 3. Precondiciones

- Autorización para crear el repositorio/archivos.
- Decisión del propietario sobre el alcance del primer cambio.
- No se crean carpetas ni documentos para funcionalidades futuras (CORE).

## 4. Pasos

1. **Clasificar** el componente con las ocho dimensiones y la regla de [core/maturity-model.md](../core/maturity-model.md) §3–§4; anotar nivel base y refuerzos. En L1 la clasificación es recomendada; las exenciones, si existen, son obligatorias y se registran según §8.
2. **Seleccionar perfiles** adoptados solo si el proyecto usa la tecnología (por ejemplo `PY`; `DCK` solo con contenedores; `PG` si hay persistencia relacional; `SQL` solo si usa SQL Server/T-SQL) y consultar sus reglas en [profiles/](../profiles/).
3. **Crear el esqueleto mínimo:** solo los directorios que el proyecto necesita y `.gitignore` adecuado (`CORE-01`).
4. **Crear README** con los bloques mínimos de [core/documentation-system.md](../core/documentation-system.md) §4: propósito, requisitos, ejecución, configuración, tests y licencia/decisión (`CORE-02`, `CORE-08`).
5. **Configurar** `.env.example` si hay configuración; decidir licencia o declarar «uso interno/sin licencia» (`CORE-03`, `CORE-08`).
6. **Definir la estrategia de ramas** (puede ser solo rama principal en L1) y documentarla brevemente; desde L2, ramas cortas/trunk-based recomendado (`CORE-08`; E-1/E-2).
7. **Habilitar comandos** de formato/lint y tests (aunque inicialmente no haya lógica no trivial); documentarlos en el README (`CORE-05`, `CORE-06`).
8. **Si se usan agentes:** crear `AGENTS.md` breve con propósito, comandos, convenciones no obvias, límites y enlaces (recomendado en L1, obligatorio en L2+ con agentes, `CORE-10`/`L2-08`) y configurar permisos reales según [guides/opencode.md](../guides/opencode.md) o el adaptador de la herramienta. Si no se usan agentes, no aplica.
9. **Registrar** en el registro canónico (sección «Nivel y estado» del README en L1; `docs/state.md` en L2/L3): fecha, versión del estándar, dimensiones/nivel, refuerzos, perfiles adoptados y exenciones si hay (`C-5`/`DR-05`).
10. **Validar** con `WF-VALIDATE` y [validation/checklist.md](../validation/checklist.md) antes de cerrar el primer cambio; en L2+ definir la puerta de calidad `L2-01` y, si hay opción gratuita/sencilla, configurar CI (recomendada, no obligatoria).

## 5. Salidas

- Repositorio mínimo con README, `.gitignore`, licencia/decisión, configuración de ejemplo si aplica y comandos de calidad.
- Registro de nivel/estado inicial (README en L1; `docs/state.md` en L2/L3).
- `AGENTS.md` solo si se usan agentes.
- Primer informe de validación con [validation/checklist.md](../validation/checklist.md).

## 6. Validaciones

- Checklist de CORE y requisitos del nivel efectivo ([validation/checklist.md](../validation/checklist.md)).
- Los comandos documentados existen y se ejecutan (`CORE-02`, `CORE-05`, `CORE-06`).
- No hay secretos ni artefactos generados versionados (`CORE-01`, `CORE-03`).
- No hay directorios vacíos «para el futuro».

## 7. Riesgos y mitigación

- **Sobredocumentar:** aplicar solo el mínimo del nivel; no copiar plantillas que no se usan.
- **Clasificar mal el nivel:** justificar dimensiones altas/medias y, en duda, subir (`C-1`).
- **Adoptar perfiles innecesarios:** declarar solo los que aplican; perfiles opt-in.
- **Permisos de agente por defecto:** configurar la herramienta; `AGENTS.md` no es barrera de seguridad (`CORE-10`).

## 8. Aprobaciones humanas

- Nivel, refuerzos, licencia y exenciones.
- Creación del repo y primer commit/merge según autorización del propietario.
- Confirmaciones exigidas por `CORE-09` si el primer cambio incluye acciones irreversibles.

## 9. Control de cambios y evidencia

- El registro de estado y el README se actualizan cuando cambian comandos, límites o nivel (`CORE-02`, `L2-09`).
- Evidencia esperada: README, registro de estado, salida de comandos y checklist/informe de validación.

**Trazabilidad:** `CORE-01`…`CORE-10`; `C-1`, `C-5`, `D-3`, `D-5`, `B-4`; necesidades `N-02`, `N-03`, `N-11`, `N-13`, `N-18`. No crea obligaciones ni reglas nuevas.
