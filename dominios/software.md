# Dominio Software (experimental)

**Estado:** ficha experimental; sin perfil completo ni obligaciones propias.
**Relación:** ver [dominios/README.md](README.md). Tecnologías aplicables solo si se adoptan: [`profiles/`](../profiles/).

| Aspecto | Qué importa en este dominio |
|---|---|
| **Validación** | Que el código hace lo esperado y no rompe lo existente: pruebas deterministas de lógica no trivial y regresión, formato/lint, construcción reproducible y dependencias declaradas. Evidencia: comandos y salidas verificables. |
| **Dependencias y materiales** | Código fuente, manifiesto/lock si hay dependencias, runtime/SDK, pruebas, configuración de ejemplo y servicios externos. |
| **Información sensible** | Secretos, tokens, claves, cadenas de conexión, datos personales, endpoints internos y cadena de suministro. Evitar secretos en repo, historial, logs y contexto de agentes. |
| **Operación y mantenimiento** | Si se despliega como servicio: logs sin secretos, salud, copias y actualizaciones. Si es local: mantenimiento de dependencias y deuda técnica. |
| **Recuperación o rollback** | Reversión de versión o cambio, build anterior y restauración de datos persistentes. Sin despliegue ni datos no regenerables basta la trazabilidad de versiones; una migración irreversible exige copia previa. |
| **Entregable** | Código fuente y, si aplica, ejecutable, librería o servicio comprobable con su comando o evidencia. |

**Obligaciones relacionadas (provisionales):** [`CORE-05`](../core/core-rules.md) (formato y linter) y [`CORE-06`](../core/core-rules.md) (tests para lógica no trivial y regresión) permanecen en CORE con texto, ID y alcance intactos; esta ficha solo los enlaza hasta que se decida su traslado (ver [ADR-0010](../decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md)).

- **Ejemplo correcto:** un script Python con README, comando de lint y tests para su lógica no trivial.
- **Contraejemplo:** exigir `pytest` y `ruff` a un curso en Markdown, o Docker y CI a un script lineal que copia un archivo sin necesidad.
- **Frontera:** una app web con código propio tiene frente Software; Datos/IA es especialización cuando hay código, pipeline o modelo. No impone Git, Docker, tests, CI ni estructura de carpetas.
