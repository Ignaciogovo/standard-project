# Auditoría en solo lectura

Referencia de `standard-project-adopt`. La fuente normativa es `standard-project`: `workflows/AUDIT.md`, `core/`, `profiles/` y `validation/checklist.md`.

## 1. Preparación

Antes de mirar archivos, registrar:

- ruta o repositorio autorizado;
- componentes incluidos y excluidos;
- versión del estándar que se usará;
- nivel y perfiles declarados, si existen;
- acceso permitido a historial Git;
- comandos de solo lectura permitidos;
- objetivo del propietario: retomabilidad, normalización mínima, nivel completo o preparación de migración.

Si el alcance es ambiguo, preguntar antes de inventariar. No explorar carpetas personales fuera del proyecto.

## 2. Inventario mínimo

### Estructura y componentes

- Árbol principal sin descender innecesariamente a dependencias, cachés o artefactos generados.
- Componentes desplegables: aplicación, API, bot, worker, base de datos, infraestructura, scripts.
- Puntos de entrada y límites entre componentes.
- Carpetas muertas, copias `old/`, artefactos generados o trabajo fuera de Git observable.

### Documentación y estado

- `README*`, `AGENTS.md`, `docs/`, ADR, changelog, licencia y registro de estado.
- Propósito, requisitos, ejecución, configuración, tests y licencia/decisión.
- Contradicciones entre comandos, rutas, versiones, nivel y estado.
- Enlaces relativos rotos relevantes.
- Estado canónico único o duplicado.

### Código, comandos y dependencias

- Manifiestos, lockfiles y versiones declaradas.
- Comandos reales de arranque, lint/formato, tests, build y despliegue.
- Existencia y alcance de tests; lógica no trivial sin red de seguridad.
- Formateador/linter configurado y comando documentado.
- Dependencias sin fijar, abandonadas o instaladas sin manifiesto, solo si hay evidencia.

### Configuración y secretos

- Separación código/configuración.
- `.env.example` o equivalente sin valores reales.
- Presencia de archivos sensibles versionados por nombre y ubicación lógica, sin abrir valores reales.
- Indicios de secretos en documentación, logs o historial solo mediante métodos que no reproduzcan valores.
- Si aparece un posible secreto: registrar ruta, tipo probable y recomendación de rotación. No copiar el valor.

### Datos, integraciones y operación

- Persistencia y datos no regenerables.
- Datos personales o sensibles declarados en documentación o contexto del propietario.
- Integraciones externas y criticidad.
- Backups, restauración, logs, healthchecks, alertas y rollback documentados o evidenciados.
- Entornos y despliegue: local, servidor, nube, contenedores, cron, bot o API.

### Git y gobierno

- Rama actual, estado observable, ramas y tags relevantes.
- Estrategia de ramas documentada o inferible con cautela.
- Commits recientes legibles y trabajo relevante fuera de Git.
- Licencia o decisión explícita.
- Aprobaciones humanas y permisos de agentes declarados.
- `AGENTS.md` coherente con comandos y límites reales.

## 3. Evidencia

Para cada hallazgo relevante registrar:

- **Tipo:** hecho, sospecha o pendiente de evidencia.
- **Evidencia:** ruta y línea/sección, comando de solo lectura y resultado, o respuesta del propietario.
- **Regla relacionada:** `CORE-*`, `L2-*`, `L3-*` o perfil, solo si aplica.
- **Impacto práctico:** qué puede romperse, perderse o costar al retomar.
- **Prioridad:** seguridad/datos, CORE, nivel o mejora.

No inventar líneas, comandos ejecutados ni estados. Si no se pudo comprobar, decirlo.

## 4. Comandos durante la auditoría

Permitidos solo si son de solo lectura y están dentro del alcance, por ejemplo listar archivos, buscar texto o consultar estado Git sin modificarlo.

Deben omitirse o pedir autorización concreta y aislamiento verificable si pueden:

- escribir archivos, cachés o bases de datos;
- descargar dependencias;
- ejecutar tests que modifiquen estado;
- acceder a red o servicios externos;
- tocar producción;
- generar artefactos dentro del proyecto.

La duda se resuelve omitiendo la prueba y marcando `Pendiente de evidencia`.

## 5. Clasificación y perfiles

Clasificar cada componente con las ocho dimensiones del modelo de madurez. No clasificar por tamaño ni por antigüedad.

Perfiles solo si la tecnología se usa realmente:

- `PY`: Python.
- `DCK`: Docker/contenedores.
- `PG`: PostgreSQL o compatibilidad MariaDB/MySQL.
- `SQL`: SQL Server/T-SQL.

Si una tecnología aparece en documentación pero no en código/configuración, marcar sospecha y preguntar. No adoptar el perfil por una mención histórica.

## 6. Evaluación

Usar los estados del checklist:

- `Cumple`
- `No cumple`
- `Exento`
- `No aplica`
- `Pendiente de evidencia`

Reglas:

- `No cumple` exige evidencia de incumplimiento.
- `Cumple` exige evidencia suficiente.
- `Exento` exige exención formal vigente y aplicable.
- `No aplica` exige que la condición no concurra.
- Falta de evidencia es `Pendiente de evidencia`, no una salida cómoda.

## 7. Cierre de la auditoría

- Confirmar comandos ejecutados y que fueron de solo lectura.
- Comparar estado observable inicial/final si puede hacerse sin escribir.
- Declarar archivos o zonas no revisadas.
- No corregir hallazgos durante la auditoría, ni siquiera los triviales.
- Entregar informe y propuesta de tandas para decisión del propietario.
