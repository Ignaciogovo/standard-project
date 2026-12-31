# Entrevista de inicio

Referencia de `standard-project-init`. No crea obligaciones nuevas ni identificadores: sirve para obtener los datos que necesita el procedimiento de inicio de `standard-project-init` y clasificar con `core/maturity-model.md`. El orden de bloques es A–E; se pregunta solo lo que falte y pueda cambiar la propuesta.

## Cómo usarla

1. Extraer primero lo que el propietario ya haya dicho.
2. Preguntar solo huecos que cambien nivel, perfiles, entregable, estructura o permisos.
3. Agrupar en bloques cortos. Como referencia, máximo cinco preguntas por mensaje.
4. Dar recomendación por defecto cuando exista una opción prudente.
5. Explicar la consecuencia de las respuestas que suban el nivel o activen un perfil.
6. Registrar hechos, supuestos y deuda por separado.
7. No preguntar por técnicas, herramientas ni comandos antes de entender naturaleza, riesgo y entregable.

Frase de apertura recomendada:

> De momento entiendo esto: … Me faltan estos datos para clasificar el riesgo y proponerte el mínimo necesario. Si alguna respuesta es «decide tú», aplico la recomendación y lo dejo registrado como supuesto.

## Bloque A. Naturaleza del proyecto y contexto

Preguntas:

1. ¿Qué problema resuelve, qué resultado esperas y para quién?
2. ¿Qué tipo de trabajo es: software, web, documentación o formación, hardware o dispositivo físico, infraestructura o automatización, o una combinación? Ver `dominios/README.md` como orientación, no como casilla obligatoria.
3. ¿Hay contexto `Cliente` (materiales, plazos, confidencialidad, aceptación de terceros)?
4. ¿Cuál es el primer corte útil, no la visión completa?
5. ¿Lo usarás solo tú o más personas/equipos y durante cuánto tiempo?

Qué decide:

- alcance del esqueleto mínimo;
- dominio o dominios orientativos y posibles combinaciones;
- dimensión de mantenimiento y contexto `Cliente`;
- qué queda expresamente fuera del primer corte.

Recomendación por defecto: primer corte pequeño, útil y reversible. No crear estructura para la visión completa ni obligar a elegir un dominio único.

## Bloque B. Riesgo

Preguntas:

1. ¿Qué pasa si falla o se pierde: molestia, pérdida de datos o materiales, dinero, seguridad, salud o servicio a terceros?
2. ¿Qué información o materiales se manejan y cuáles no se pueden reponer o son sensibles o de terceros?
3. ¿Quién puede acceder o recibir el resultado: solo tú, círculo de confianza, acceso restringido o público? ¿Hay interacción o datos de terceros?
4. ¿De qué servicios, plataformas, proveedores o piezas externas depende y cuáles son críticos?
5. ¿Hay uso habitual, operación propia, fechas comprometidas, obligaciones de disponibilidad o capacidad de actuar por otros (credenciales, permisos, hardware que actúa)?

Qué decide:

- dimensiones que realmente cambian el nivel según `core/maturity-model.md`;
- nivel base por componente y posibles refuerzos;
- datos no regenerables, controles de seguridad y operación;
- si el proyecto deja de ser una utilidad personal y pasa a algo con terceros o impacto real.

Señales de subida de nivel: daño a dinero, salud, seguridad física, obligaciones o trabajo ajeno; datos irremplazables o sensibles; publicación con interacción o datos de terceros; credenciales o capacidad de actuar por otros; operación continua o compromiso cuyo incumplimiento daña de verdad; años con varias personas; agentes con acciones externas. Las etiquetas y umbrales vigentes se consultan en la fuente, no se resumen aquí.

Reglas de conversación:

- No pedir valores de secretos. Preguntar solo tipos de credenciales y dónde se gestionarán.
- Si hay datos personales o no regenerables, explicar la consecuencia práctica según la fuente vigente.
- No dramatizar el nivel: viene del riesgo real, no del tamaño ni de la tecnología.

## Bloque C. Agentes y permisos

Preguntas:

1. ¿Trabajarán agentes en el proyecto? ¿Con lectura, propuesta o escritura?
2. ¿Podrán ejecutar comandos, usar red, instalar, tocar infraestructura o datos sensibles?
3. ¿Qué acciones quedan siempre reservadas al propietario?
4. ¿Dónde se registrarán los permisos y el límite de cada agente?

Qué decide:

- superficie de IA;
- necesidad de `AGENTS.md`, instrucciones o adaptador;
- aplicación de `guides/contrato-de-agentes.md` y su matriz canónica de autonomía, sin copiarla;
- puertas de aprobación humana.

Recomendación por defecto: agentes sin secretos ni producción; escritura dentro del alcance aprobado; red, instalación, borrado, publicación, despliegue, push y merge con aprobación humana explícita.

## Bloque D. Tecnologías

Preguntas:

1. ¿Qué tecnologías, herramientas o materiales se van a usar realmente?
2. ¿Hay alguna restricción real de plataforma, formato, licencia o entorno?
3. ¿Hay alguna tecnología que el propietario no quiera usar o quiera evitar?
4. ¿Cómo se entregará o se comprobará el resultado?

Qué decide:

- perfiles opt-in que existen en `profiles/` y pueden activarse, solo si se usan de verdad;
- herramientas que no deben suponerse ni preguntarse por costumbre;
- orientación de entrega y comprobación.

No preguntar por Docker, Python, SQL, PostgreSQL, Git ni CI si no hay motivo de uso real. Si una tecnología no tiene perfil, describirla sin inventar uno. Recomendación por defecto: la opción más aburrida y mantenible para el propietario, con dependencias mínimas; si no hay preferencia, proponer como máximo dos opciones con su coste.

## Bloque E. Entregable

Preguntas:

1. ¿Qué quieres tener al final de este primer corte?
2. ¿Dónde vivirá el trabajo real: repositorio, carpeta, soporte documental, dispositivo, tablero u otro?
3. ¿Qué debe contener el mínimo para que te resulte útil y retomable?
4. ¿Qué comprobación o condición haría válido el entregable?
5. ¿Qué no se debe crear ni tocar en esta fase?

Qué decide:

- soporte natural y estructura mínima, sin imponer `README.md`, `docs/`, carpetas ni tipo de entregable universal;
- archivos exactos de la propuesta cerrada;
- validación prevista y exclusiones;
- ubicación del estado único según `core/documentation-system.md`.

Recomendación por defecto: un entregable mínimo útil, con lo necesario para entenderlo y retomarlo, y sin estructura especulativa.

## Cierre de la entrevista

Antes de clasificar, resumir:

- naturaleza, dominio orientativo y contexto `Cliente`;
- primer corte, usuarios y entregable;
- riesgo observado y disparadores;
- agentes y permisos;
- tecnologías realmente usadas y perfiles candidatos;
- supuestos adoptados por «decide tú»;
- dudas que siguen abiertas y si bloquean la propuesta.

Si una duda no bloquea el esqueleto mínimo, registrarla como decisión pendiente o deuda. Si cambia nivel, seguridad, datos o coste, preguntarla antes de proponer.
