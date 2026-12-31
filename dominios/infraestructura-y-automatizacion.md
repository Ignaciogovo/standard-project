# Dominio Infraestructura y automatización (experimental)

**Estado:** ficha experimental; sin perfil completo ni obligaciones propias.
**Relación:** ver [dominios/README.md](README.md). Una automatización con código propio comparte frente con [Software](software.md); un dispositivo físico va en [Hardware y dispositivos físicos](hardware-y-dispositivos.md).

| Aspecto | Qué importa en este dominio |
|---|---|
| **Validación** | Servicio o automatización funcional, red y configuración correctas, accesos mínimos y secretos protegidos, copia y restauración de configuración o datos y resultado de la automatización. Evidencia: comprobación del servicio, permisos, copia/restauración y registro de ejecución. |
| **Dependencias y materiales** | Hosts o VPS, dominios/DNS, cuentas, credenciales, configuraciones o IaC, tareas programadas, dependencias y documentación de proveedores. |
| **Información sensible** | Credenciales, claves API/SSH, topología de red, logs, datos de clientes y accesos de administración. Mínimo privilegio, rotación y secretos fuera de repositorios y logs. |
| **Operación y mantenimiento** | Monitorización o salud, actualizaciones, renovaciones, capacidad y respuesta a incidentes si el servicio es continuo. Una automatización puntual puede limitarse a registro y aviso de fallo. |
| **Recuperación o rollback** | Reversión de configuración versionada, snapshots o copias, restauración de DNS/servicio y re-ejecución desde estado conocido. Si no hay rollback posible: copia previa, plan de contingencia y aprobación humana. |
| **Entregable** | Servicio operativo, automatización ejecutable o configuración identificable con responsable, accesos y evidencia de recuperación. |

- **Ejemplo correcto:** servicio personal con configuración versionada, copias probadas y mínimo privilegio.
- **Contraejemplo:** imponer Docker/DCK a un cambio manual de DNS o exigir tests unitarios a una configuración declarativa sin lógica.
- **Frontera:** la operación y recuperación lógicas justifican dominio propio; el dispositivo físico y el código propio tienen sus frentes. No impone Docker, IaC, CI ni estructura de carpetas.
