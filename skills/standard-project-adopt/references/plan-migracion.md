# Plan y ejecución de migración por tandas

Esta referencia se carga solo cuando el propietario pide pasar de la auditoría a la adaptación. La auditoría sigue siendo el primer paso obligatorio: sin informe, contexto y alcance aprobados no se escribe en el proyecto. No crea obligaciones nuevas.

## 1. Principio

Normalizar no es dejar el proyecto bonito ni idéntico a una plantilla. Es reducir riesgo y fricción de retomada en unidades pequeñas, revisables y reversibles. Cada tanda debe poder aprobarse, rechazarse, posponerse o revertirse sin arrastrar las demás.

Una tanda bien diseñada tiene:

- un objetivo observable;
- una lista cerrada de elementos, archivos o acciones acotadas;
- exclusiones explícitas;
- un checkpoint previo adecuado al soporte;
- validación antes y después cuando sea posible;
- criterio de éxito;
- vuelta atrás practicable;
- deuda restante visible.

Si una tanda necesita tocar seguridad, estructura, funcionamiento y entrega a la vez, está mal cortada salvo emergencia documentada.

## 2. Puerta de entrada

Antes de proponer ejecución, confirmar:

1. informe de auditoría y versión del estándar usados;
2. componente y nivel efectivo;
3. objetivo de adopción: retomabilidad mínima, reglas aplicables, nivel completo o solo una brecha concreta;
4. cambios prohibidos y partes que no deben romperse;
5. estrategia de cambios si existe control de versiones, y estado inicial;
6. checkpoint disponible: commit o rama limpios si hay Git, copia verificada, versión, instantánea o respaldo del soporte según el riesgo;
7. comprobaciones reales de validación y su coste o efectos;
8. secretos, datos o producción implicados, sin pedir valores.

Si no hay Git, el checkpoint es una copia verificada o respaldo del soporte con comprobación de que existe y se puede restaurar en el alcance de la tanda. Si el soporte no permite una vuelta atrás fiable, no se propone la tanda o se reduce el alcance.

Si el árbol está sucio, no mezclar trabajo previo con la tanda. Pedir decisión: separar, guardar o limitar la tanda a elementos que no colisionen. Nunca usar `git add .`, `git add -A`, reset destructivo ni limpieza automática para “hacer sitio”.

## 3. Orden de tandas

El orden es orientativo y se adapta al soporte y al riesgo. No se propone una tanda técnica si el proyecto no tiene componente técnico.

### Tanda 0. Seguridad y pérdida de datos

Secretos expuestos, trabajo único sin respaldo, permisos peligrosos y datos o materiales no regenerables.

Reglas especiales:

- rotar o invalidar secretos antes de limpiar historial o copias;
- no copiar valores a informes, commits, issues ni prompts;
- la reescritura de historial es una decisión separada, con coordinación de clones y forks;
- probar restauración en aislamiento, nunca sobre el único original;
- producción y datos reales requieren autorización específica y ventana acordada.

### Tanda 1. Retomabilidad y entrada veraz

Entrada del proyecto veraz, ubicación del trabajo vivo, estado único y próximo paso, organización mínima que permita retomar, decisión de uso o licencia, instrucciones de agentes si existen y referencias rotas que impidan retomar.

No sustituir documentación válida por plantilla. Corregir lo falso, completar lo que falta y enlazar la fuente única.

### Tanda 2. Reglas aplicables al nivel efectivo

Solo las reglas cuyo disparador concurra y que el nivel efectivo exija. Si hay software, pueden ser configuración separada, dependencias declaradas, lint o formato ejecutable, pruebas de lógica no trivial y validación en límites de confianza; si hay documentos, pueden ser permisos de material, versiones o respaldo; si hay dispositivo, pueden ser configuración, recuperación o inventario. El contenido concreto lo fija la fuente correspondiente, no esta lista.

Introducir una herramienta de formato o lint no autoriza reformatear todo el soporte. Primero comando o comprobación y alcance; el reformateo masivo, si se decide, es tanda propia.

### Tanda 3. Mejora proporcional

Puerta de calidad o comprobación reproducible, integración o contratos, decisiones o arquitectura proporcionales, operación, avisos, continuidad, seguridad y privacidad según el nivel efectivo y los perfiles adoptados.

No añadir infraestructura para aparentar nivel. Cada pieza debe responder a un riesgo clasificado o a una fricción real.

### Tanda 4. Orden estructural opcional

Mover, renombrar, dividir o reorganizar solo si reduce fricción real y se comprueba la compatibilidad de referencias, rutas, enlaces, documentación y automatizaciones.

Nunca mezclar reorganización grande con cambio de contenido o funcional. Si el beneficio es solo estético, registrarlo como deuda opcional o descartarlo.

## 4. Plantilla de tanda

```markdown
### Tanda <n>. <objetivo observable>

- **Riesgo que reduce:** <brecha e impacto>
- **Requisitos relacionados:** <CORE/L2/L3/perfil, citados por ID> / no aplica
- **Alcance exacto:** <archivos, elementos o acciones acotadas>
- **Cambios previstos:** <lista breve>
- **Excluido expresamente:** <lo que no se tocará>
- **Checkpoint previo:** <commit/rama/copia/versión/backup y cómo se verifica>
- **Validación previa:** <comprobación y resultado esperado>
- **Validación posterior:** <comprobación y resultado esperado>
- **Criterio de éxito:** <condición observable>
- **Vuelta atrás:** <pasos concretos sin acciones destructivas no aprobadas>
- **Permisos necesarios:** <escritura, red, instalación, Git, publicación, hardware>
- **Deuda restante:** <lo que seguirá sin cumplir o pendiente de evidencia>
- **Decisión necesaria:** aprobar / corregir / posponer / descartar
```

La aprobación debe referirse a esta tanda y alcance. Aprobar el informe, el plan general o una tanda anterior no aprueba la siguiente.

## 5. Ejecución de una tanda aprobada

1. Reconfirmar estado inicial y checkpoint. Si el proyecto cambió desde la auditoría, revalidar la parte afectada.
2. Ejecutar la validación previa acordada o declarar por qué no puede ejecutarse.
3. Aplicar solo los cambios del alcance exacto. Si aparece una necesidad nueva, detenerse y proponer ampliación o tanda separada.
4. Revisar todos los cambios antes de validar. Buscar secretos, artefactos, reformateos accidentales y elementos ajenos.
5. Ejecutar la validación posterior. Un fallo no autoriza arreglar “de paso” fuera de alcance.
6. Actualizar estado, deuda y exenciones solo si la tanda lo incluía o si es necesario para no declarar algo falso; en ese caso, mostrar el cambio como parte de la tanda.
7. Entregar resumen, elementos tocados, evidencia, riesgos residuales, deuda restante y siguiente tanda propuesta.
8. Detenerse. Commit, push, merge, publicación, despliegue y siguiente tanda requieren autorización separada.

## 6. Cuando no hay red de seguridad

Si el soporte no tiene una forma de comprobar el comportamiento antes de cambiarlo:

- primero crear una comprobación mínima alrededor de lo que se va a tocar, si el soporte lo permite: prueba, copia, versión fechada, inventario o comprobación manual reproducible;
- o reducir la tanda a un cambio reversible y acotado;
- o registrar `Pendiente de evidencia` y pedir decisión si el riesgo no compensa.

No crear una suite enorme ni una burocracia de comprobaciones como peaje de una corrección pequeña. La red debe ser proporcional al cambio.

## 7. Paradas obligatorias

Detenerse y pedir decisión si:

- el alcance crece o aparecen elementos no previstos;
- la validación previa ya falla por causa desconocida;
- hay secretos reales, datos personales o producción implicados sin autorización específica;
- la vuelta atrás deja de ser practicable;
- el cambio exige instalar dependencias, acceder a red o cambiar infraestructura no aprobados;
- el nivel, un perfil o una exención tendrían que cambiar;
- el proyecto parece muerto y archivar o registrar estado sería más honesto que migrar.

## 8. Cierre de la adopción

Al terminar el alcance acordado, aplicar `WF-VALIDATE` en proporción al nivel y entregar:

- tandas hechas, pospuestas y descartadas;
- estado final por requisito con evidencia o motivo;
- deuda y exenciones vigentes;
- riesgos residuales;
- próximo paso único;
- confirmación de qué operaciones Git, publicaciones o despliegues no se hicieron.

No declarar “proyecto normalizado” si quedan requisitos sin cumplir. Declarar exactamente el alcance alcanzado.
