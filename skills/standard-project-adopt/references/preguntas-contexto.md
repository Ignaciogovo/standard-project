# Preguntas de contexto para adoptar un proyecto existente

Referencia de `standard-project-adopt`. Preguntar solo lo que el soporte no demuestra y que cambie clasificación, prioridad o alcance.

## Cómo preguntar

- Resumir primero lo observado: «El trabajo muestra X; me falta saber Y para clasificar y priorizar».
- Bloques cortos, como referencia máximo cinco preguntas por mensaje.
- Dar recomendación por defecto cuando exista.
- Aceptar «no lo sé» y convertirlo en supuesto o pendiente de evidencia.
- No pedir valores de secretos ni datos personales innecesarios.
- Explicar si una respuesta sube el nivel o convierte un hallazgo en prioridad 0.
- No preguntar por ramas, licencia o repositorio si el proyecto no los usa.

## Bloque A. Uso real y contexto

1. ¿Quién lo usa o lo recibe hoy y con qué frecuencia?
2. ¿Está en producción o uso activo, es personal, está en pausa o está muerto?
3. ¿Hay contexto `Cliente` (materiales, plazos, confidencialidad, aceptación de terceros)?
4. ¿Qué pasa si falla o deja de estar disponible durante una semana?
5. ¿Lo mantendrás meses o años, o solo quieres dejarlo retomable?

Decide criticidad, operación, mantenimiento, contexto `Cliente` y si conviene migrar, archivar o solo registrar estado.

## Bloque B. Datos y seguridad

1. ¿Qué datos o materiales guarda y cuáles no se pueden regenerar?
2. ¿Hay datos personales, financieros, materiales de terceros o credenciales que permitan actuar por otros?
3. ¿Dónde viven los secretos y hay alguno que deba rotarse o revisarse?
4. ¿Existen copias de respaldo y se ha probado recuperar o restaurar?
5. ¿Qué permisos tienen las personas y agentes que acceden?

Decide datos y persistencia, seguridad, respaldos y prioridad 0. No pedir valores de secretos.

## Bloque C. Dependencias, exposición y continuidad

1. ¿Quién puede acceder o recibir el resultado: solo tú, usuarios autenticados, red privada, público o un cliente?
2. ¿De qué servicios, plataformas, proveedores, piezas o personas depende y cuáles son críticos?
3. ¿Cómo se entrega, publica o despliega, y cómo se vuelve atrás?
4. ¿Hay operación continua, alertas, fechas comprometidas o acuerdos de disponibilidad?

Decide exposición, integraciones, operación y requisitos del nivel efectivo.

## Bloque D. Fricción y límites de migración

1. ¿Qué te cuesta más al retomarlo: entenderlo, usarlo, comprobarlo, entregarlo o saber qué sigue?
2. ¿Qué parte no debe romperse bajo ningún concepto?
3. ¿Quieres normalización mínima, cumplimiento del nivel propuesto o solo retomabilidad?
4. ¿Hay partes muertas que deban archivarse en vez de migrarse?
5. ¿Qué cambios están prohibidos en esta ronda y cuál es el límite de alcance?

Decide orden de tandas, exclusiones y deuda aceptable.

## Bloque E. Agentes y gobierno

1. ¿Trabajan agentes sobre el proyecto? ¿Con lectura, propuesta, escritura o acciones externas?
2. ¿Pueden acceder a red, infraestructura, datos sensibles o producción?
3. ¿Qué decisiones de uso, licencia o propiedad existen y deben mantenerse?
4. ¿Qué acciones quedan reservadas al propietario?
5. ¿Dónde se registran los permisos y límites de cada agente?

Decide superficie de IA, `AGENTS.md` o instrucciones equivalentes, permisos, puertas de aprobación y aplicación de `guides/contrato-de-agentes.md`.

## Cierre

Antes del informe, resumir:

- contexto confirmado por el propietario;
- supuestos adoptados;
- preguntas sin resolver;
- cómo afecta cada respuesta relevante a nivel y prioridad.

Si una respuesta contradice lo observado, registrar ambas evidencias y marcar la contradicción. No resolverla por suposición.
