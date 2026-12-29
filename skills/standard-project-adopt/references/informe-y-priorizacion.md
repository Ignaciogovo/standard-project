# Informe y priorización de normalización

Referencia de `standard-project-adopt`. Esta Skill propone; no ejecuta la normalización.

## 1. Formato del informe

~~~markdown
# Auditoría de adopción: <proyecto>

- **Fecha:** …
- **Alcance:** …
- **Versión del estándar:** standard-project vX.Y.Z
- **Resultado breve:** …
- **Modo:** solo lectura; no se modificó el proyecto

## Inventario

- Componentes desplegables: …
- Estructura y documentación: …
- Comandos observados: …
- Dependencias y perfiles candidatos: …
- Estado Git observable: …

## Hechos, supuestos y pendientes

- Hechos: …
- Supuestos: …
- Sospechas: …
- Pendientes de evidencia: …

## Clasificación por componente

| Componente | Dimensiones relevantes | Nivel propuesto | Justificación |
|---|---|---|---|
| … | … | L1/L2/L3 | … |

## Evaluación

| Requisito | Estado | Evidencia | Impacto |
|---|---|---|---|
| CORE-01 | Cumple/No cumple/Exento/No aplica/Pendiente de evidencia | … | … |
| … | … | … | … |

## Brechas priorizadas

### Prioridad 0. Seguridad y pérdida de datos
- …

### Prioridad 1. Retomabilidad e higiene CORE
- …

### Prioridad 2. CORE técnico
- …

### Prioridad 3. Nivel efectivo
- …

### Prioridad 4. Orden estructural opcional
- …

## Deuda y exenciones candidatas

- Deuda que no conviene tocar todavía: …
- Exenciones candidatas, pendientes de aprobación: …

## Propuesta de tandas

### Tanda 1. <objetivo>
- Riesgo que reduce: …
- Alcance: …
- Exclusiones: …
- Checkpoint previo: …
- Validación: …
- Criterio de éxito: …
- Vuelta atrás: …
- Deuda restante: …

## Decisiones para el propietario

- …

## Limitaciones

- …

## Confirmación de solo lectura

Comandos ejecutados: …
No se modificaron archivos, ramas, historial ni servicios externos.
~~~

## 2. Priorización

### Prioridad 0. Seguridad y pérdida de datos

- Secretos expuestos: recomendar rotar primero; limpieza de historial después y con autorización separada.
- Trabajo relevante fuera de Git.
- Datos no regenerables sin backup o restauración probada.
- Permisos de agentes o producción peligrosos.

No ejecutar estas correcciones durante la auditoría.

### Prioridad 1. Retomabilidad e higiene CORE

- README veraz y comandos reales.
- Estado único con nivel, deuda y próximo paso.
- `.gitignore` e higiene del árbol.
- Licencia/decisión.
- `AGENTS.md` si se usan agentes.

Objetivo: que el propietario pueda volver meses después y saber cómo arrancar, probar y seguir.

### Prioridad 2. CORE técnico

- Configuración separada y `.env.example` si aplica.
- Dependencias declaradas/fijadas.
- Lint/formato ejecutable sin reformateo masivo.
- Tests de lógica no trivial y regresiones.
- Validación en límites de confianza y mínimo privilegio.

Si no hay tests, proponer primero una red mínima alrededor de lo que se tocará.

### Prioridad 3. Nivel efectivo

- Puerta de calidad reproducible.
- Integración/contratos.
- Arquitectura y ADR proporcionales.
- Seguridad, operación, logs, healthchecks y rollback.
- Documentación mínima y continuidad.

### Prioridad 4. Orden estructural opcional

- Mover o renombrar solo si reduce fricción real.
- Comprobar imports, rutas, despliegue, documentación y compatibilidad.
- No mezclar reorganización grande con cambios funcionales.

## 3. Diseño de tandas

Cada tanda debe poder aprobarse, rechazarse o posponerse por separado.

Incluir siempre:

- objetivo y riesgo que reduce;
- archivos o patrones acotados;
- cambios excluidos;
- checkpoint previo;
- comandos de validación y si escriben;
- criterio de éxito observable;
- vuelta atrás;
- deuda que quedará;
- decisión necesaria del propietario.

Evitar tandas como «normalizar todo», «actualizar dependencias y reorganizar» o «poner el proyecto bonito».

## 4. Deuda y exenciones

- La deuda se registra con impacto, responsable y próximo paso. No equivale a cumplimiento.
- Una exención candidata no es una exención vigente hasta que el propietario la aprueba y se registra con los campos del modelo de madurez.
- `No aplica` no es exención y exige que la condición realmente no concurra.
- Si una exención se repite en varios proyectos, puede ser señal para revisar el estándar, no para multiplicar excepciones silenciosas.

## 5. Cuándo recomendar no migrar

Recomendar archivar, congelar o solo registrar estado cuando:

- el proyecto está muerto y no se prevé uso;
- el coste de normalizar supera el valor de retomarlo;
- depende de tecnología o datos que ya no existen;
- la parte valiosa puede extraerse a un proyecto nuevo con menos riesgo;
- el propietario solo necesita saber qué era y por qué se abandonó.

La recomendación debe decir qué se conservaría, qué riesgo queda y qué decisión necesita el propietario.
