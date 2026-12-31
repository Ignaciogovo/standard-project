# Dominio Web (experimental)

**Estado:** ficha experimental; sin perfil completo ni obligaciones propias.
**Relación:** ver [dominios/README.md](README.md). Si hay código propio, comparte frente con [Software](software.md); el hosting o DNS puede compartir frente con [Infraestructura y automatización](infraestructura-y-automatizacion.md).

| Aspecto | Qué importa en este dominio |
|---|---|
| **Validación** | Sitio accesible y navegable, enlaces y contenido correctos, accesibilidad y rendimiento cuando importan, publicación/dominio/TLS y posibilidad de restaurar contenido o accesos. Evidencia: comprobaciones de enlaces, publicación y copia. |
| **Dependencias y materiales** | Dominio/DNS, hosting, CMS o constructor, cuentas y accesos, textos, imágenes, formularios, analítica y certificados. Solo los que existan. |
| **Información sensible** | Datos de visitantes o formularios, credenciales de dominio/CMS, materiales del cliente, contenido no publicado y analítica. Minimizar datos, controlar accesos y mantener secretos fuera de documentos. |
| **Operación y mantenimiento** | Publicación, actualización de contenido, plugins/tema/CMS, renovaciones, disponibilidad y copias. Una web estática personal puede bastar con revisión periódica. |
| **Recuperación o rollback** | Restaurar copia de contenido/CMS, recuperar DNS y configuración, volver a una versión publicada anterior y recuperar accesos. En constructores sin versiones, conservar exportación/copia y titularidad de cuentas. |
| **Entregable** | Sitio publicado identificable por URL/acceso, con copia o medio de recuperación cuando corresponda. No es la carpeta del proyecto. |

- **Ejemplo correcto:** una web de cliente en CMS con copias, accesos documentados y comprobación de enlaces y recuperación.
- **Contraejemplo:** exigirle `docker compose` y tests unitarios por ser Web, o convertir la relación con el cliente en un dominio técnico.
- **Frontera:** una web con CMS o constructor no implica desarrollo de software propio; una app web con código propio añade frente Software. No impone CMS, hosting, Git ni CI concretos.
