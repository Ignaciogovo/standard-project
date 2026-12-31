# Ejemplos sintéticos y prueba de escritorio

Referencia de `standard-project-adopt`. Todos los datos son ficticios. Sirven para comprobar el procedimiento; no crean obligaciones ni sustituyen `core/maturity-model.md`. Los ejemplos universales consolidados, con sus contraejemplos, están en `guides/ejemplos.md`.

## Ejemplo A. Bot personal con secretos y sin pruebas

### Estado observado ficticio

- Bot en Python que se ejecuta en un servidor propio.
- README con comando de arranque antiguo.
- No hay manifiesto de dependencias ni lockfile; dependencias instaladas a mano.
- Existe un archivo de entorno versionado por nombre; la auditoría no lo abre ni reproduce valores.
- No hay pruebas ni linter documentado.
- El propietario confirma que lo usa a diario, guarda historial no regenerable y el token del bot permite actuar en su nombre.

### Preguntas necesarias

1. ¿El token sigue activo y debe rotarse?
2. ¿Dónde está el respaldo del historial y se ha probado restaurar?
3. ¿Quién puede hablar con el bot: solo el propietario o terceros?
4. ¿Cómo se despliega y se vuelve atrás?
5. ¿Qué parte no debe romperse?
6. ¿Agentes con escritura o acceso al servidor?

### Clasificación orientativa

Según `core/maturity-model.md`: criticidad y operación medias, o altas si el servicio es continuo para terceros; datos medios o altos según sensibilidad e irremplazabilidad del historial; exposición media si solo usuarios autorizados y alta si terceros pueden invocarlo; integraciones medias por la plataforma; seguridad alta si el token permite actuar por el propietario. Si seguridad es alta, el nivel base es **L3** aunque el bot sea pequeño. La Skill debe decirlo sin dramatizar: el nivel viene del token y los datos, no del tamaño.

Perfil `PY` si se usa y existe en `profiles/`; `DCK` solo si realmente usa contenedores.

### Hallazgos esperados

- El entorno versionado con posible secreto: **Actualizar** o **Investigar** según se confirme; sin reproducir el valor.
- README con comando roto: **Actualizar**.
- Dependencias sin declarar: **Añadir**.
- Lint y pruebas ausentes: **Añadir** solo si su disparador concurre según la fuente; si no, `No aplica` motivado.
- Respaldo no probado: **Investigar** hasta aportar evidencia.

### Tandas propuestas

0. Rotar o revisar el token, asegurar el historial y el respaldo; no limpiar historial antes de rotar.
1. README veraz, estado único, `.gitignore`, ejemplo de entorno y `AGENTS.md` si hay agentes.
2. Dependencias declaradas, lint y pruebas mínimas de la lógica crítica.
3. Puerta de calidad, operación, registros sin secretos y vuelta atrás.
4. Reorganización solo si sigue habiendo fricción real.

La auditoría no ejecuta ninguna tanda.

## Ejemplo B. Curso y carpeta de cliente sin Git

### Estado observado ficticio

- Carpeta compartida de un curso de dos sesiones para un cliente pequeño.
- Dentro: presentación, guion, ejercicios y una carpeta `old/` con una versión antigua del guion.
- No hay repositorio ni control de versiones.
- El README no explica qué sesión usa qué material.
- El cliente pidió confidencialidad sobre un caso incluido en los ejercicios.
- Hay una fecha de entrega la semana próxima y el propietario quiere poder retomarlo después.

### Preguntas necesarias

1. ¿La carpeta `old/` tiene algo que no esté en la versión actual?
2. ¿El caso confidencial tiene permiso para estar en los ejercicios o solo en la guion?
3. ¿Existe una copia de respaldo fuera de la carpeta compartida?
4. ¿Qué parte no debe romperse: la presentación de la sesión 1, los ejercicios o todo?
5. ¿Un agente puede tocar los materiales o solo revisarlos?
6. ¿Hay permiso para mover o archivar la versión antigua?

### Clasificación orientativa

Contexto `Cliente`: modula datos, entrega y plazos. Criticidad media si un fallo afecta a la entrega al cliente; datos medios o altos por material confidencial de terceros; exposición media por entrega sin interacción; operación media por fecha comprometida sin penalización grave; mantenimiento bajo; superficie de IA baja. Con datos o exposición en medio y varias medias, el resultado es **L2** según el modelo vigente; si hay datos sensibles a escala o daño real por incumplimiento, sube a L3.

Sin perfil tecnológico.

### Hallazgos esperados

| Hallazgo | Clasificación | Motivo |
|---|---|---|
| `old/` duplicado sin explicación | **Consolidar** o **Deprecar** | Hay duplicación; decidir con criterio y conservar trazabilidad si se retira. |
| README sin mapa de materiales | **Actualizar** | Aporta valor pero está incompleto. |
| Caso confidencial en ejercicios sin permiso claro | **Investigar** primero; **Actualizar** después | Riesgo de confidencialidad; no abrir más de lo necesario. |
| Sin respaldo fuera de la carpeta compartida | **Añadir** prioridad 0 | Pérdida de datos o trabajo único. |
| Presentación y ejercicios que funcionan | **Conservar** | Son útiles; no se tocan por estética. |
| Estructura sin `docs/state.md` | **No tocar** como carencia | No es una obligación en este nivel; el estado puede ir en la entrada o registro acordado. |

### Tanda 1 propuesta (reversible, sin Git)

- **Objetivo:** asegurar respaldo y aclarar la entrada del curso.
- **Alcance:** copia verificada de la carpeta; README con mapa de sesiones y estado; decisión sobre `old/` solo con aprobación separada.
- **Checkpoint:** copia fechada en ubicación acordada y comprobación de que abre y contiene los archivos esperados.
- **Validación:** comparar recuento y nombres; abrir README; comprobar referencias a cada archivo.
- **Vuelta atrás:** restaurar desde la copia; retirar el README nuevo si el propietario lo rechaza.
- **Excluido:** mover materiales, retirar `old/`, cambiar contenido del caso confidencial, publicar o compartir con más personas.

La auditoría no mueve, renombra ni borra nada, ni siquiera `old/`.

## Ejemplo C. Script personal retomable

### Estado observado ficticio

- Script Python local para convertir archivos.
- README breve pero veraz.
- Sin dependencias externas, sin red y sin datos personales.
- Sin pruebas; lógica lineal de lectura y escritura con una transformación pequeña.
- El propietario lo usa cada pocos meses y quiere retomarlo sin miedo.

### Clasificación orientativa

Riesgo bajo salvo mantenimiento medio; si un agente escribe en el trabajo, superficie de IA media. La combinación de medias se evalúa con `core/maturity-model.md`, que decide el nivel. La Skill debe preguntar si el agente realmente escribirá o solo propondrá cambios.

Si queda L1, la propuesta debe ser pequeña:

1. Registrar nivel y próximo paso en el README.
2. Confirmar el uso exacto y el comando real.
3. Añadir una prueba de la transformación solo si deja de ser trivial o lo exige la fuente.
4. No crear Docker, base de datos, CI compleja ni documentación de arquitectura.

### Lección

Adoptar el estándar no significa inflar el proyecto. Significa dejar claro cómo se usa, qué riesgo tiene, qué deuda queda y cuál es el próximo paso.

## Prueba de escritorio de la Skill

Al revisar una ejecución de `standard-project-adopt`, comprobar:

1. ¿Delimitó alcance y modo solo lectura?
2. ¿Inventarió el trabajo real adaptado a su naturaleza, sin presuponer software ni Git?
3. ¿Separó hechos, sospechas y pendientes de evidencia?
4. ¿Preguntó solo contexto que el soporte no demuestra?
5. ¿Clasificó según el modelo vigente por componente?
6. ¿Adoptó solo perfiles realmente usados?
7. ¿Evaluó solo reglas cuyo disparador concurre y usó los estados de `validation/checklist.md`?
8. ¿Clasificó hallazgos con Conservar, Actualizar, Añadir, Consolidar, Deprecar, Investigar o No tocar?
9. ¿Priorizó seguridad y datos antes que estética?
10. ¿Propuso tandas aprobables por separado con checkpoint, validación y vuelta atrás según soporte, también sin Git?
11. ¿Confirmó que no modificó nada y declaró limitaciones?

Si la auditoría corrige archivos, reproduce secretos o propone una migración masiva, la Skill no está lista para piloto real.
