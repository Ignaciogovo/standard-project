# Dominio Hardware y dispositivos físicos (experimental)

**Estado:** ficha experimental; sin perfil completo ni obligaciones propias.
**Relación:** ver [dominios/README.md](README.md). El firmware con código propio comparte frente con [Software](software.md); los servicios operados en el dispositivo pueden compartir frente con [Infraestructura y automatización](infraestructura-y-automatizacion.md).

| Aspecto | Qué importa en este dominio |
|---|---|
| **Validación** | Funcionamiento real del dispositivo, alimentación y seguridad física, conexiones, firmware reproducible, montaje e inspección y prueba de recuperación. Evidencia: prueba funcional, registro de montaje y copia de imagen/configuración. |
| **Dependencias y materiales** | Componentes, placas, sensores, alimentación, carcasa, cables, herramientas, datasheets, firmware, configuración y repuestos reales. |
| **Información sensible** | Ubicación del dispositivo, identificadores de serie, credenciales de red, acceso físico, propiedad de terceros y fotos. No publicar credenciales ni ubicación; proteger accesos y etiquetar. |
| **Operación y mantenimiento** | Alimentación, temperatura, ventilación, actualizaciones, repuestos y supervisión si es un servicio. Un prototipo puntual puede no requerir operación continua. |
| **Recuperación o rollback** | Reflashear firmware, restaurar imagen/configuración respaldada, sustituir componentes o desmontar. Las modificaciones físicas (soldadura, taladro, corte) son irreversibles: registrar pasos, fotos y aprobación; no hay rollback físico. |
| **Entregable** | Dispositivo funcional o prototipo identificable, con firmware/configuración, esquema y notas de montaje cuando existan. |

- **Ejemplo correcto:** nodo Raspberry Pi con prueba funcional, imagen respaldada y notas de montaje.
- **Contraejemplo:** exigir Docker y CI a un sensor soldado, o afirmar que se puede revertir un taladro en la carcasa.
- **Frontera:** lo físico irreversible y los materiales justifican dominio propio; la infraestructura lógica sin dispositivo va en su dominio. No impone Raspberry Pi, Docker, CI ni estructura de carpetas.
