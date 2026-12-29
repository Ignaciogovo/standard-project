# Plan y ejecución de migración por tandas

Esta referencia se carga solo cuando el propietario pide pasar de la auditoría a la adaptación. La auditoría sigue siendo el primer paso obligatorio: sin informe, contexto y alcance aprobados no se escribe en el proyecto.

## 1. Principio

Normalizar no es dejar el proyecto bonito ni idéntico a una plantilla. Es reducir riesgo y fricción de retomada en unidades pequeñas, revisables y reversibles. Cada tanda debe poder aprobarse, rechazarse, posponerse o revertirse sin arrastrar las demás.

Una tanda bien diseñada tiene:

- un objetivo observable;
- una lista cerrada de archivos o patrones acotados;
- exclusiones explícitas;
- un checkpoint previo;
- validación antes y después cuando sea posible;
- criterio de éxito;
- vuelta atrás practicable;
- deuda restante visible.

Si una tanda necesita tocar seguridad, estructura, funcionalidad y despliegue a la vez, está mal cortada salvo emergencia documentada.

## 2. Puerta de entrada

Antes de proponer ejecución, confirmar:

1. informe de auditoría y versión del estándar usados;
2. componente y nivel efectivo;
3. objetivo de adopción: retomabilidad mínima, CORE, nivel completo o solo una brecha concreta;
4. cambios prohibidos y partes que no deben romperse;
5. estrategia Git del proyecto y estado inicial;
6. checkpoint disponible: commit limpio, rama acordada, copia verificada o backup según el riesgo;
7. comandos reales de validación y su coste/efectos;
8. secretos, datos o producción implicados, sin pedir valores.

Si el árbol está sucio, no mezclar trabajo previo con la tanda. Pedir decisión: separar, guardar o limitar la tanda a archivos que no colisionen. Nunca usar `git add .`, `git add -A`, reset destructivo ni limpieza automática para “hacer sitio”.

## 3. Orden de tandas

### Tanda 0. Seguridad y pérdida de datos

Secretos expuestos, trabajo único fuera de Git, backups/restauración, permisos peligrosos y datos no regenerables.

Reglas especiales:

- rotar o invalidar secretos antes de limpiar historial;
- no copiar valores a informes, commits, issues ni prompts;
- la reescritura de historial es una decisión separada, con coordinación de clones y forks;
- probar restauración en aislamiento, nunca sobre el único original;
- producción y datos reales requieren autorización específica y ventana acordada.

### Tanda 1. Retomabilidad e higiene CORE

README veraz, comandos reales, estado único y próximo paso, `.gitignore`, licencia o decisión pendiente, `AGENTS.md` si hay agentes y enlaces rotos que impidan retomar.

No sustituir documentación válida por plantilla. Corregir lo falso, completar lo que falta y enlazar la fuente única.

### Tanda 2. CORE técnico

Configuración separada y `.env.example`, dependencias declaradas, lint/formato ejecutable, tests de lógica no trivial y validación en límites de confianza.

Introducir lint o formato no autoriza reformatear todo el repositorio. Primero comando y alcance; el reformateo masivo, si se decide, es tanda propia.

### Tanda 3. Nivel efectivo

Puerta de calidad reproducible, integración y contratos, arquitectura/ADR proporcionales, operación, logs, healthchecks, rollback, seguridad y privacidad según L2/L3 y perfiles adoptados.

No añadir infraestructura para aparentar nivel. Cada pieza debe responder a un riesgo clasificado.

### Tanda 4. Orden estructural opcional

Mover, renombrar o dividir solo si reduce fricción real y se comprueba compatibilidad de imports, rutas, despliegue, documentación y automatizaciones.

Nunca mezclar reorganización grande con cambio funcional. Si el beneficio es solo estético, registrarlo como deuda opcional o descartarlo.

## 4. Plantilla de tanda

```markdown
### Tanda <n>. <objetivo observable>

- **Riesgo que reduce:** <brecha e impacto>
- **Requisitos relacionados:** <CORE/L2/L3/perfil, citados por ID>
- **Alcance exacto:** <archivos o patrones acotados>
- **Cambios previstos:** <lista breve>
- **Excluido expresamente:** <lo que no se tocará>
- **Checkpoint previo:** <commit/rama/copia/backup y cómo se verifica>
- **Validación previa:** <comando o comprobación y resultado esperado>
- **Validación posterior:** <comando o comprobación y resultado esperado>
- **Criterio de éxito:** <condición observable>
- **Vuelta atrás:** <pasos concretos sin acciones destructivas no aprobadas>
- **Permisos necesarios:** <escritura, red, instalación, Git, despliegue>
- **Deuda restante:** <lo que seguirá sin cumplir o pendiente de evidencia>
- **Decisión necesaria:** aprobar / corregir / posponer / descartar
```

La aprobación debe referirse a esta tanda y alcance. Aprobar el informe, el plan general o una tanda anterior no aprueba la siguiente.

## 5. Ejecución de una tanda aprobada

1. Reconfirmar estado inicial y checkpoint. Si el proyecto cambió desde la auditoría, revalidar la parte afectada.
2. Ejecutar la validación previa acordada o declarar por qué no puede ejecutarse.
3. Aplicar solo los cambios del alcance exacto. Si aparece una necesidad nueva, detenerse y proponer ampliación o tanda separada.
4. Revisar el diff completo antes de validar. Buscar secretos, artefactos generados, reformateos accidentales y archivos ajenos.
5. Ejecutar la validación posterior. Un fallo no autoriza arreglar “de paso” fuera de alcance.
6. Actualizar estado, deuda y exenciones solo si la tanda lo incluía o si es necesario para no declarar algo falso; en ese caso, mostrar el cambio como parte del diff.
7. Entregar resumen, archivos tocados, evidencia, riesgos residuales, deuda restante y siguiente tanda propuesta.
8. Detenerse. Commit, push, merge, despliegue y siguiente tanda requieren autorización separada.

## 6. Cuando no hay red de seguridad

Si no existen tests y la tanda toca comportamiento:

- primero caracterizar el comportamiento actual con una prueba mínima alrededor de lo que se va a tocar;
- o reducir la tanda a documentación/higiene reversible;
- o registrar `Pendiente de evidencia` y pedir decisión si el riesgo no compensa.

No crear una suite enorme como peaje de una corrección pequeña. La red debe ser proporcional al cambio.

## 7. Paradas obligatorias

Detenerse y pedir decisión si:

- el alcance crece o aparecen archivos no previstos;
- la validación previa ya falla por causa desconocida;
- hay secretos reales, datos personales o producción implicados sin autorización específica;
- la vuelta atrás deja de ser practicable;
- el cambio exige instalar dependencias, acceder a red o cambiar infraestructura no aprobados;
- el nivel, un perfil o una exención tendrían que cambiar;
- el proyecto parece muerto y archivar/registrar estado sería más honesto que migrar.

## 8. Cierre de la adopción

Al terminar el alcance acordado, ejecutar `WF-VALIDATE` en proporción al nivel y entregar:

- tandas hechas, pospuestas y descartadas;
- estado final por requisito con evidencia;
- deuda y exenciones vigentes;
- riesgos residuales;
- próximo paso único;
- confirmación de qué operaciones Git o despliegues no se hicieron.

No declarar “proyecto normalizado” si quedan requisitos sin cumplir. Declarar exactamente el alcance alcanzado.
