# Preguntas de contexto para adoptar un proyecto existente

Referencia de `standard-project-adopt`. Preguntar solo lo que el repositorio no demuestra y que cambie clasificación, prioridad o alcance.

## Cómo preguntar

- Resumir primero lo observado: «El repo muestra X; me falta saber Y para clasificar y priorizar».
- Bloques cortos, como referencia máximo cinco preguntas por mensaje.
- Dar recomendación por defecto cuando exista.
- Aceptar «no lo sé» y convertirlo en supuesto o pendiente de evidencia.
- No pedir valores de secretos ni datos personales innecesarios.
- Explicar si una respuesta sube el nivel o convierte una brecha en prioridad 0.

## Bloque A. Uso real

1. ¿Quién lo usa hoy y con qué frecuencia?
2. ¿Está en producción, es personal, está en pausa o está muerto?
3. ¿Qué pasa si falla o deja de funcionar durante una semana?
4. ¿Lo mantendrás meses/años o solo quieres dejarlo retomable?

Decide criticidad, operación, mantenimiento y si conviene migrar, archivar o solo registrar estado.

## Bloque B. Datos y seguridad

1. ¿Qué datos guarda y cuáles no se pueden regenerar?
2. ¿Hay datos personales, financieros o credenciales que permitan actuar por otros?
3. ¿Dónde viven los secretos y hay alguno que deba rotarse?
4. ¿Existen backups y se ha probado restaurar?

Decide datos/persistencia, seguridad, backups y prioridad 0. No pedir valores de secretos.

## Bloque C. Exposición e integraciones

1. ¿Quién puede acceder: solo tú, usuarios autenticados, red privada o Internet público?
2. ¿Qué servicios externos usa y cuáles son críticos?
3. ¿Cómo se despliega y cómo se vuelve atrás?
4. ¿Hay operación continua, alertas o compromiso de disponibilidad?

Decide exposición, integraciones, operación y requisitos L2/L3.

## Bloque D. Fricción y límites de migración

1. ¿Qué te cuesta más al retomarlo: arrancarlo, entenderlo, probarlo, desplegarlo o saber qué sigue?
2. ¿Qué parte no debe romperse bajo ningún concepto?
3. ¿Quieres normalización mínima, cumplimiento del nivel propuesto o solo retomabilidad?
4. ¿Hay partes muertas que deban archivarse en vez de migrarse?
5. ¿Qué cambios están prohibidos en esta ronda?

Decide orden de tandas, exclusiones y deuda aceptable.

## Bloque E. Agentes y gobierno

1. ¿Trabajan agentes con escritura en el repositorio?
2. ¿Pueden acceder a red, infraestructura o datos sensibles?
3. ¿La estrategia de ramas y licencia actuales deben mantenerse?
4. ¿Qué acciones quedan reservadas a ti?

Decide superficie de IA, `AGENTS.md`, permisos y puertas de aprobación.

## Cierre

Antes del informe, resumir:

- contexto confirmado por el propietario;
- supuestos adoptados;
- preguntas sin resolver;
- cómo afecta cada respuesta relevante a nivel y prioridad.

Si una respuesta contradice el repositorio, registrar ambas evidencias y marcar la contradicción. No resolverla por suposición.
