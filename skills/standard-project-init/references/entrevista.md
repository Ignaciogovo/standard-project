# Entrevista de inicio

Referencia de `standard-project-init`. No crea obligaciones nuevas: sirve para obtener los datos que exige `WF-INIT` y clasificar con el modelo de madurez.

## Cómo usarla

1. Extraer primero lo que el propietario ya haya dicho.
2. Preguntar solo huecos que cambien nivel, perfiles, estructura, comandos o permisos.
3. Agrupar en bloques cortos. Como referencia, máximo cinco preguntas por mensaje.
4. Dar recomendación por defecto cuando exista una opción prudente.
5. Explicar la consecuencia de las respuestas que suban el nivel o añadan un perfil.
6. Registrar hechos, supuestos y deuda por separado.

Frase de apertura recomendada:

> De momento entiendo esto: … Me faltan estos datos para clasificar el riesgo y proponerte el esqueleto mínimo. Si alguna respuesta es «decide tú», aplico la recomendación y lo dejo registrado como supuesto.

## Bloque A. Propósito y alcance

Preguntas:

1. ¿Qué problema resuelve y para quién?
2. ¿Cuál es el primer corte útil, no la visión completa?
3. ¿Es experimento desechable, herramienta personal, producto para otros o infraestructura?
4. ¿Cuánto esperas mantenerlo: días, meses o años?
5. ¿Lo usarás solo tú o más personas/equipos?

Qué decide:

- alcance del esqueleto;
- dimensión de mantenimiento;
- si conviene L1 mínimo o preparar continuidad documental;
- qué queda expresamente fuera del primer corte.

Recomendación por defecto: primer corte pequeño, utilizable y reversible. No crear estructura para la visión completa.

## Bloque B. Ejecución, exposición y fallo

Preguntas:

1. ¿Dónde se ejecuta: local, servidor propio, nube, navegador, móvil, cron, bot o API?
2. ¿Quién puede acceder: solo tú, usuarios autenticados, red privada o Internet público?
3. ¿Qué pasa si falla: molestia, pérdida de datos, dinero, seguridad o servicio caído?
4. ¿Necesita disponibilidad continua o puede fallar y reintentarse?

Qué decide:

- criticidad, exposición y operación;
- necesidad de logs, healthchecks, rollback o runbook según nivel;
- si el proyecto deja de ser una utilidad personal y pasa a servicio.

Señales de subida de nivel:

- acceso público o de terceros;
- fallo con impacto en dinero, salud, seguridad o negocio;
- operación continua o compromiso de disponibilidad.

## Bloque C. Datos, secretos e integraciones

Preguntas:

1. ¿Qué datos guarda y cuáles no se pueden regenerar?
2. ¿Hay datos personales, financieros, credenciales o capacidad de actuar por otros?
3. ¿Qué servicios externos usa y cuáles son críticos?
4. ¿Necesita copias de seguridad y restauración probada?

Qué decide:

- datos/persistencia, integraciones e impacto de seguridad;
- perfil de base de datos;
- backups, restauración, privacidad y controles de seguridad;
- si hacen falta `.env.example`, gestión de secretos y límites de confianza reforzados.

Reglas de conversación:

- No pedir valores de secretos. Preguntar solo tipos de credenciales y dónde se gestionarán.
- Si hay datos personales, decir que el estándar exige al menos controles L2 en seguridad/datos y puede exigir L3 según sensibilidad, exposición o escala.
- Si hay datos no regenerables, tratar backups/restauración como parte del diseño, no como mejora futura.

## Bloque D. Tecnología y operación

Preguntas:

1. ¿Stack previsto o restricciones reales?
2. ¿Persistencia: ninguna, archivos, SQLite, PostgreSQL/MariaDB/MySQL, SQL Server u otra?
3. ¿Docker sí o no, y por qué?
4. ¿Cómo se despliega o se entrega?
5. ¿Qué comandos deben existir desde el día uno: arrancar, lint/formato, tests y verificación?

Qué decide:

- perfiles opt-in;
- estructura y manifiesto de dependencias;
- comandos documentados;
- puerta de calidad y operación mínima.

Recomendación por defecto: tecnología aburrida y mantenible para el propietario, dependencias mínimas y comandos únicos y memorables. Si el propietario no tiene preferencia, proponer como máximo dos opciones con coste de mantenimiento, no un catálogo.

## Bloque E. Agentes y gobierno

Preguntas:

1. ¿Trabajarán agentes con escritura en el repositorio?
2. ¿Podrán acceder a red, infraestructura o datos sensibles?
3. ¿Repositorio público o privado? ¿Licencia o uso interno?
4. ¿Estrategia de ramas: solo principal, ramas cortas o `master/develop/feature`?
5. ¿Qué acciones quedan siempre reservadas al propietario?

Qué decide:

- superficie de IA;
- necesidad de `AGENTS.md` y permisos efectivos;
- licencia/decisión;
- flujo de cambios y aprobaciones.

Recomendación por defecto: agentes sin secretos ni producción; escritura dentro del alcance aprobado; red, instalación, borrado, push, merge y despliegue con confirmación humana.

## Cierre de la entrevista

Antes de clasificar, resumir:

- propósito y primer corte;
- usuarios y exposición;
- datos e integraciones;
- stack y operación;
- agentes y gobierno;
- supuestos adoptados por «decide tú»;
- dudas que siguen abiertas y si bloquean la propuesta.

Si una duda no bloquea el esqueleto mínimo, registrarla como decisión pendiente o deuda. Si cambia nivel, seguridad, datos o coste, preguntarla antes de proponer.
