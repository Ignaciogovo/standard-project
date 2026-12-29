# Ejemplos sintéticos y prueba de escritorio

Referencia de `standard-project-adopt`. Todos los datos son ficticios.

## Ejemplo A. Bot personal con secretos y sin tests

### Estado observado ficticio

- Bot en Python que se ejecuta en un servidor propio.
- README con comando de arranque antiguo.
- No hay `pyproject.toml` ni lockfile; dependencias instaladas a mano.
- Existe `.env` versionado por nombre; la auditoría no lo abre ni reproduce valores.
- No hay tests ni linter documentado.
- El propietario confirma que lo usa a diario, guarda historial no regenerable y el token del bot permite actuar en su nombre.

### Preguntas necesarias

1. ¿El token sigue activo y debe rotarse?
2. ¿Dónde está el backup del historial y se ha probado restaurar?
3. ¿Quién puede hablar con el bot: solo el propietario o terceros?
4. ¿Cómo se despliega y se vuelve atrás?
5. ¿Qué parte no debe romperse?
6. ¿Agentes con escritura en el repo o acceso al servidor?

### Clasificación orientativa

- Criticidad: medio, porque se usa a diario.
- Datos: medio o alto según sensibilidad e irremplazabilidad del historial.
- Exposición: medio si solo usuarios autorizados; alto si terceros pueden invocarlo.
- Integraciones: medio por la plataforma del bot.
- Seguridad: alto si el token permite actuar por el propietario.
- Operación: medio por uso habitual.
- Mantenimiento: medio si se mantendrá meses/años.
- Superficie de IA: medio si un agente escribe en el repo.

Si seguridad es alta, el nivel base es **L3** aunque sea un bot personal pequeño. La Skill debe decirlo sin dramatizar: el nivel viene del token y los datos, no del tamaño.

Perfil: `PY`. `DCK` solo si realmente usa contenedores.

### Hallazgos esperados

- `CORE-03`: `No cumple` si se confirma secreto real versionado; evidencia sin valor.
- `CORE-02`: `No cumple` o `Pendiente de evidencia` según se demuestre que el comando está roto.
- `CORE-04`: `No cumple` si hay dependencias sin manifiesto/lock.
- `CORE-05`: `No cumple` si no hay lint/formato ejecutable ni exención.
- `CORE-06`: `No cumple` si hay lógica no trivial sin tests.
- Backups/restauración: `Pendiente de evidencia` hasta aportar prueba.

### Tandas propuestas

0. Rotar token, asegurar historial y backup; no limpiar historial antes de rotar.
1. README veraz, estado único, `.gitignore`, `.env.example` y `AGENTS.md` si hay agentes.
2. Manifiesto/lock, lint y tests mínimos de lógica crítica.
3. Puerta de calidad, operación, logs sin secretos y rollback.
4. Reorganización solo si sigue habiendo fricción real.

La auditoría no ejecuta ninguna tanda.

## Ejemplo B. Script personal retomable

### Estado observado ficticio

- Script Python local para convertir archivos.
- README breve pero veraz.
- Sin dependencias externas, sin red y sin datos personales.
- Sin tests; lógica lineal de lectura y escritura con una transformación pequeña.
- El propietario lo usa cada pocos meses y quiere retomarlo sin miedo.

### Clasificación orientativa

Dimensiones bajas salvo mantenimiento medio. Si un agente escribe en el repo, superficie de IA media; dos medias subirían a L2 según la regla v0.1.0. La Skill debe preguntar si el agente realmente escribirá o solo propondrá cambios.

Si queda L1 y perfil `PY`, la propuesta debe ser pequeña:

1. Registrar nivel/estado y próximo paso en README.
2. Confirmar comando exacto y `.gitignore`.
3. Añadir test de la transformación si deja de ser trivial.
4. No crear Docker, base de datos, CI compleja ni documentación de arquitectura.

### Lección

Adoptar el estándar no significa inflar un script. Significa dejar claro cómo se ejecuta, qué riesgo tiene, qué deuda queda y cuál es el próximo paso.

## Prueba de escritorio de la Skill

Al revisar una ejecución de `standard-project-adopt`, comprobar:

1. ¿Delimitó alcance y modo solo lectura?
2. ¿Inventarió componentes desplegables?
3. ¿Separó hechos, sospechas y pendientes de evidencia?
4. ¿Preguntó solo contexto que el repo no demuestra?
5. ¿Clasificó ocho dimensiones por componente?
6. ¿Adoptó solo perfiles realmente usados?
7. ¿Usó estados válidos sin convertir falta de evidencia en cumplimiento o incumplimiento?
8. ¿Priorizó seguridad/datos antes que estética?
9. ¿Propuso tandas aprobables por separado con checkpoint, validación y vuelta atrás?
10. ¿Confirmó que no modificó nada y declaró limitaciones?

Si la auditoría corrige archivos, reproduce secretos o propone una migración masiva, la Skill no está lista para piloto real.
