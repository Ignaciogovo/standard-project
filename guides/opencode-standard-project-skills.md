# Skills de `standard-project` en OpenCode

Guía operativa para usar `standard-project-init` y `standard-project-adopt` desde cualquier proyecto sin copiarlas a cada repositorio. No crea obligaciones nuevas: el estándar sigue viviendo en `core/`, `profiles/`, `workflows/` y `validation/`.

## 1. Modelo de instalación recomendado

Una sola fuente versionada:

```text
<clon-de-standard-project>/skills/
├── standard-project-init/SKILL.md
└── standard-project-adopt/SKILL.md
```

OpenCode busca skills globales en `~/.config/opencode/skills` según su documentación vigente. La instalación recomendada enlaza cada carpeta de skill desde el clon, para que actualizar el clon actualice las skills sin copias que se desincronicen.

Antes de instalar, comprobar la versión:

```bash
opencode --version
```

Las rutas y permisos de OpenCode pueden cambiar entre versiones. Si la versión instalada documenta otra ubicación, manda su documentación, no esta guía.

## 2. Instalar con enlaces

Sustituir la ruta del clon por la real. No ejecutar a ciegas si ya existen carpetas con esos nombres.

```bash
STANDARD_PROJECT="$HOME/ruta/a/standard-project"
mkdir -p "$HOME/.config/opencode/skills"

test -f "$STANDARD_PROJECT/VERSION"
test -f "$STANDARD_PROJECT/skills/standard-project-init/SKILL.md"
test -f "$STANDARD_PROJECT/skills/standard-project-adopt/SKILL.md"

ln -s "$STANDARD_PROJECT/skills/standard-project-init" \
  "$HOME/.config/opencode/skills/standard-project-init"
ln -s "$STANDARD_PROJECT/skills/standard-project-adopt" \
  "$HOME/.config/opencode/skills/standard-project-adopt"
```

Si `ln` dice que el destino ya existe, detenerse y revisar qué hay: puede ser una copia anterior, otro enlace o una skill distinta con el mismo ID. No sobrescribir sin saberlo.

### Alternativa por configuración

OpenCode también admite declarar fuentes adicionales con el array `skills` en `opencode.json` o `opencode.jsonc`. Declarar la carpeta `skills/` del clon evita enlaces, pero introduce una ruta personal en la configuración global. Es válida si el entorno no admite enlaces simbólicos o si se prefiere configuración explícita.

No usar ambas vías a la vez para los mismos IDs: duplicar fuentes crea dudas de precedencia.

### Alternativa por copia

Copiar las carpetas a `~/.config/opencode/skills/` funciona como último recurso, pero la copia envejece. Si se copia, registrar fecha y versión del estándar y repetir la copia tras cada actualización relevante.

## 3. Verificar descubrimiento

Abrir OpenCode **dentro de un proyecto piloto**, no en la carpeta padre ni en el propio clon del estándar. Es el flujo real de uso.

Comprobaciones mínimas:

1. La skill se anuncia o puede invocarse por ID exacto: `@standard-project-init` y `@standard-project-adopt`.
2. Al cargar `init`, el agente localiza el estándar, lee `VERSION` y empieza por resumir lo conocido antes de preguntar.
3. Al cargar `adopt`, el agente declara modo auditoría en solo lectura y no propone escribir antes del informe.
4. Las referencias se leen solo cuando toca: entrevista/clasificación en `init`; auditoría/preguntas en `adopt`; plan de migración solo tras aprobar una tanda.
5. No aparece otra skill con el mismo ID procedente de `.opencode/skills`, `.agents/skills` o `.claude/skills` del proyecto.

Si una skill no aparece, revisar en este orden: ruta global real de la versión instalada, enlace roto, `SKILL.md` exacto, `description` presente, permisos de skill del agente y duplicados con mayor precedencia.

## 4. Permisos por nivel

Cargar una skill no amplía permisos. La skill declara límites; OpenCode y el entorno deben reforzarlos.

| Nivel | Política práctica |
|---|---|
| L1 | Leer y proponer libre; escribir, ejecutar, red e instalar con confirmación. Auditoría `adopt`: solo lectura reforzada. |
| L2 | Editar y ejecutar en local dentro del alcance aprobado; preguntar antes de red, instalación, borrado, push y merge. |
| L3 | Sandbox o entorno aislado, sin credenciales de producción; aprobación humana para acciones externas, merge y despliegue. |

En todos los niveles: secretos fuera del contexto del agente, `.env` reales no legibles y solo `.env.example` sin valores. Commit, push, merge y despliegue nunca se infieren de cargar una skill ni de aprobar una fase genérica.

## 5. Uso en sandbox

Dentro de un sandbox tipo Docker Sandboxes, la pregunta clave no es solo dónde está OpenCode, sino qué rutas ve el proceso:

- si el clon de `standard-project` está montado dentro del sandbox, enlazar desde esa ruta interna;
- si solo están montados los proyectos, montar también el clon en solo lectura o declarar su carpeta `skills/` como fuente;
- si las skills globales viven en el host pero OpenCode corre dentro, no asumir que se ven: comprobarlo desde dentro abriendo un proyecto piloto;
- no montar credenciales de producción para probar skills.

La prueba válida es desde dentro del sandbox y dentro del proyecto. Que funcione en el host no demuestra que funcione en el sandbox.

## 6. Actualizar y retirar

Actualizar: actualizar el clon de `standard-project` por el procedimiento Git habitual del propietario y revisar `VERSION` y `CHANGELOG.md`. Los enlaces no necesitan tocarse. Si se usó copia, repetir la copia.

Retirar enlaces sin tocar el clon:

```bash
rm "$HOME/.config/opencode/skills/standard-project-init"
rm "$HOME/.config/opencode/skills/standard-project-adopt"
```

Eso elimina solo los enlaces si realmente son enlaces. Si son carpetas copiadas, revisar antes de borrar.

## 7. Resultado de la prueba de integración

Prueba realizada el 2026-12-29 con OpenCode v2.5.1 en un `HOME` temporal, sin tocar configuración global real ni el sandbox del propietario:

- se crearon enlaces y también copias en `~/.config/opencode/skills/` dentro del entorno temporal;
- se probó además declarar la carpeta `skills/` del clon mediante configuración;
- `opencode debug paths` confirmó que el entorno temporal usaba la configuración esperada;
- el listado programático de skills devolvió solo skills internas y, en algunas ejecuciones, lista vacía; no permitió verificar el descubrimiento de las dos skills;
- una invocación con modelo gratuito no produjo respuesta dentro del tiempo de prueba.

Conclusión honesta: **la integración queda preparada y documentada, pero el descubrimiento en vivo sigue pendiente de verificar en el OpenCode/sandbox real del propietario**. No declarar la Fase 4 como probada en su entorno hasta completar la comprobación del apartado 3 desde dentro de un proyecto piloto.
