# Validación y vuelta atrás por tanda

La validación demuestra el alcance ejecutado; no certifica todo el proyecto. La vuelta atrás se diseña antes de escribir, no cuando algo falla. No crea obligaciones nuevas.

## 1. Evidencia mínima

Para cada tanda registrar:

| Campo | Contenido |
|---|---|
| Estado inicial | Commit/rama si hay Git, o descripción verificable del soporte y estado |
| Checkpoint | Commit, rama, copia, versión, instantánea o backup y comprobación de que existe |
| Validación previa | Comprobación, resultado y limitaciones |
| Cambios | Elementos exactos y resumen de lo modificado |
| Validación posterior | Comprobación, resultado y limitaciones |
| Criterio de éxito | Cumplido, no cumplido o pendiente de evidencia |
| Deuda restante | Requisitos que siguen sin cumplir o sin evidenciar |
| Vuelta atrás | Pasos concretos y qué se perdería al aplicarlos |

No pegar salidas enormes ni secretos. Citar la comprobación, el resultado relevante y dónde quedó la evidencia si el propietario quiere conservarla.

## 2. Elegir validación proporcional al soporte

- **Documentación y materiales:** enlaces o referencias internas, apertura de lo citado, coherencia entre entrada, estado y contenido, y revisión de cambios. En formación, revisar que guion, ejercicios y tiempos encajan.
- **Higiene de archivos:** listar elementos exactos, comprobar nombres o duplicados y que no hay residuos no previstos. Si hay Git, `git status` y `.gitignore` probado sin crear artefactos innecesarios.
- **Configuración:** carga con valores ficticios, ejemplo completo sin secretos y fallo claro si falta un valor obligatorio.
- **Código, si existe:** pruebas afectadas, lint o formato acotado y comprobación manual del flujo tocado.
- **Dependencias, si existen:** manifiesto y lockfile coherentes, instalación solo si fue aprobada y en el entorno acordado.
- **Dispositivos o hardware:** comprobación en banco o entorno seguro, inventario de piezas, configuración documentada y procedimiento de recuperación. No probar sobre el dispositivo en uso sin autorización.
- **Datos:** copia y restauración en aislamiento, recuentos o comprobaciones de integridad sin exponer datos.
- **Operación:** comprobación de salud, registros sin secretos, publicación o despliegue y vuelta atrás solo en el entorno autorizado.
- **Entregable a cliente o terceros:** revisión contra lo acordado, permisos de material, confidencialidad y aceptación registrada.

Si una comprobación escribe, descarga, usa red o toca servicios, declararlo antes y pedir autorización específica. Que la comprobación esté documentada no la convierte en segura.

## 3. Fallos

Distinguir:

1. **Fallo previo:** ya existía antes de la tanda. Registrarlo y decidir si bloquea.
2. **Fallo introducido:** aparece por el cambio. Corregir dentro del alcance o revertir la tanda.
3. **Fallo de entorno:** falta herramienta, acceso, credencial o servicio. No maquillarlo como éxito; dejar `Pendiente de evidencia`.
4. **Fallo de criterio:** la validación pasa pero no demuestra el objetivo. Ajustar la comprobación o declarar la limitación.

Ante un fallo introducido no ampliar alcance para perseguir arreglos laterales. Primero contener, explicar y pedir decisión si la corrección excede la tanda.

## 4. Vuelta atrás según tipo de soporte

### Cambios sin control de versiones o sin commit

- Restaurar los elementos de la tanda desde el checkpoint acordado: copia verificada, versión anterior, archivo original o backup.
- Si hay Git y cambios sin commit, revisar y revertir solo los archivos de la tanda con el mecanismo acordado; no usar reset duro ni borrar trabajo previo del propietario.
- Retirar elementos nuevos solo si están en la lista exacta de la tanda.

### Cambios registrados en Git con autorización

- Preferir una reversión revisable frente a reescribir historial.
- La reescritura de historial exige decisión separada y coordinación de clones, forks y automatizaciones.

### Documentos, materiales y carpetas compartidas

- Restaurar las versiones anteriores desde la copia o versión acordada.
- Comprobar que no quedan duplicados a medio consolidar ni enlaces rotos hacia versiones retiradas.
- Si el material se compartió con terceros, declarar que la retirada local no deshace la copia ya entregada.

### Configuración y dependencias

- Restaurar manifiesto, lockfile y configuración como conjunto coherente.
- No dejar medio cambio: contenido nuevo con dependencias viejas o al revés.
- Rotar o revisar cualquier secreto que haya podido exponerse durante el intento.

### Dispositivos y hardware

- Volver a la configuración o firmware documentados en el checkpoint.
- Deshacer cableado o montaje solo con el procedimiento acordado y sin riesgo físico; si no es seguro, detenerse y pedir intervención.
- Registrar qué no se puede revertir y qué comprobación quedó pendiente.

### Datos y operación

- Detener escrituras antes de restaurar.
- Restaurar en aislamiento y verificar antes de tocar el original.
- Si hubo efectos externos irreversibles —correos, pagos, mensajes, borrados, publicaciones— declararlos; la vuelta atrás técnica no los deshace.

### Estructura

- Revertir movimientos o renombrados junto con referencias, enlaces, documentación y automatizaciones afectadas.
- Comprobar que no quedan referencias a la ruta nueva ni duplicados a medio mover.

## 5. Criterio para seguir

Solo se propone la siguiente tanda cuando:

- la actual cumple su criterio o su fallo está contenido y explicado;
- los cambios entregados coinciden con el alcance aprobado;
- la deuda restante está actualizada;
- el propietario ha validado el resultado o ha autorizado expresamente continuar sin esa revisión.

La ausencia de respuesta no es aprobación.
