# Validación y vuelta atrás por tanda

La validación demuestra el alcance ejecutado; no certifica todo el proyecto. La vuelta atrás se diseña antes de escribir, no cuando algo falla.

## 1. Evidencia mínima

Para cada tanda registrar:

| Campo | Contenido |
|---|---|
| Estado inicial | Rama/commit o descripción verificable, árbol limpio o cambios previos separados |
| Checkpoint | Commit, rama, copia o backup y comprobación de que existe |
| Validación previa | Comando/comprobación, resultado y limitaciones |
| Diff | Archivos exactos y resumen de cambios |
| Validación posterior | Comando/comprobación, resultado y limitaciones |
| Criterio de éxito | Cumplido, no cumplido o pendiente de evidencia |
| Deuda restante | Requisitos que siguen sin cumplir o sin evidenciar |
| Vuelta atrás | Pasos concretos y qué se perdería al aplicarlos |

No pegar salidas enormes ni secretos. Citar el comando, el resultado relevante y dónde quedó la evidencia si el propietario quiere conservarla.

## 2. Elegir validación proporcional

- **Documentación:** enlaces internos, comandos citados existentes, coherencia README/estado y revisión del diff.
- **Higiene Git:** `git status`, lista exacta de archivos, `.gitignore` probado con rutas representativas sin crear artefactos innecesarios.
- **Configuración:** arranque o carga de configuración con valores ficticios, `.env.example` completo sin secretos y fallo claro si falta una variable obligatoria.
- **Código:** tests afectados, lint/formato acotado y prueba manual del flujo tocado.
- **Dependencias:** manifiesto y lockfile coherentes, instalación solo si fue aprobada y en el entorno acordado.
- **Datos:** copia y restauración en aislamiento, recuentos o comprobaciones de integridad sin exponer datos.
- **Operación:** healthcheck, logs sin secretos, despliegue y rollback solo en el entorno autorizado.

Si un comando escribe, descarga, usa red o toca servicios, declararlo antes y pedir autorización específica. Que el comando exista en el README no lo convierte en seguro.

## 3. Fallos

Distinguir:

1. **Fallo previo:** ya existía antes de la tanda. Registrarlo y decidir si bloquea.
2. **Fallo introducido:** aparece por el cambio. Corregir dentro del alcance o revertir la tanda.
3. **Fallo de entorno:** falta herramienta, red, credencial o servicio. No maquillarlo como éxito; dejar `Pendiente de evidencia`.
4. **Fallo de criterio:** la validación pasa pero no demuestra el objetivo. Ajustar la comprobación o declarar la limitación.

Ante un fallo introducido no ampliar alcance para perseguir arreglos laterales. Primero contener, explicar y pedir decisión si la corrección excede la tanda.

## 4. Vuelta atrás según tipo de cambio

### Cambios sin commit

- Revisar el diff y revertir solo los archivos de la tanda con el mecanismo acordado.
- No usar reset duro ni borrar trabajo previo del propietario.
- Si se crearon archivos nuevos, retirarlos solo si están en la lista exacta de la tanda.

### Cambios commiteados con autorización

- Preferir un commit de reversión revisable frente a reescribir historial.
- La reescritura de historial exige decisión separada y coordinación de clones, forks y automatizaciones.

### Configuración y dependencias

- Restaurar manifiesto, lockfile y configuración como conjunto coherente.
- No dejar medio cambio: código nuevo con dependencias viejas o al revés.
- Rotar cualquier secreto que haya podido exponerse durante el intento.

### Datos y operación

- Detener escrituras antes de restaurar.
- Restaurar en aislamiento y verificar antes de tocar el original.
- Si hubo efectos externos irreversibles —correos, pagos, mensajes, borrados— declararlos; el rollback técnico no los deshace.

### Estructura

- Revertir movimientos junto con imports, rutas, documentación y despliegue afectados.
- Comprobar que no quedan referencias a la ruta nueva ni duplicados a medio mover.

## 5. Criterio para seguir

Solo se propone la siguiente tanda cuando:

- la actual cumple su criterio o su fallo está contenido y explicado;
- el diff entregado coincide con el alcance aprobado;
- la deuda restante está actualizada;
- el propietario ha validado el resultado o ha autorizado expresamente continuar sin esa revisión.

La ausencia de respuesta no es aprobación.
