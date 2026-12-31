<!--
Plantilla de README — MVP-05 (v0.1)
Plantilla de apoyo: no crea obligaciones nuevas. Los mínimos obligatorios proceden de CORE-02, CORE-08 y del nivel aplicable del estándar.

Cómo usarla:
1. Copia este archivo como README.md en la raíz del proyecto y adapta el contenido al idioma del proyecto; los nombres convencionales (README.md, AGENTS.md, CHANGELOG.md) permanecen en inglés.
2. Sustituye los marcadores <...> por información real y verificable. No dejes valores ficticios.
3. Respeta las marcas de cada bloque:
   - [Obligatorio] mínimo exigido por una regla aplicable.
   - [Recomendado] práctica sugerida que no obliga.
   - [Opcional] elimínalo si no aplica.
4. Elimina este comentario y las notas de uso al copiar la plantilla.
5. No copies guías extensas ni el registro de estado de L2/L3: enlaza a docs/ (fuente única).
6. Si existe un archivo LICENSE válido, no dupliques la licencia en el README.
Aplica a L1, L2 y L3. El mínimo obligatorio (CORE-02/CORE-08) es que la entrada sea veraz y localizable: propósito, requisitos, ejecución/uso, configuración y tests **solo cuando existan**; la decisión de licencia debe quedar documentada en un `LICENSE` válido o en el README. No presupone Git, Docker, tests ni CI: elimina o marca «no aplica» los bloques que no correspondan al proyecto. El resto se adapta al nivel y al proyecto.-->

# <Nombre del proyecto>

## Propósito [Obligatorio — CORE-02]

<Qué resuelve el proyecto en una o dos frases.>

## Requisitos [Condicional: si hay dependencias — CORE-02]

- <Lenguaje y versión, dependencias del sistema, materiales o servicios necesarios.>
- <Si no hay dependencias externas, indícalo.>

## Ejecución / uso [Condicional: si el proyecto se usa o ejecuta — CORE-02]

```text
<Comando exacto para arrancar el proyecto>
```

<Solo los comandos que existan y sean ejecutables. No incluyas comandos que no funcionen.>

## Configuración [Condicional: si hay configuración — CORE-02, CORE-03]

<Si requiere configuración: describe las variables, archivos o ajustes necesarios y enlaza a `.env.example` o al ejemplo equivalente sin valores reales.>

<Si no requiere configuración: escribe «No requiere configuración».>

## Tests [Condicional: solo si hay código o pruebas — CORE-02, CORE-06]

```text
<Comando exacto para ejecutar las pruebas, solo si existe>
```

<Si no hay tests: escribe «No hay tests» o «No aplica: no hay código» y explica el motivo.>

## Licencia / decisión [Obligatorio decidir y documentar — CORE-08]

<!-- Si existe un archivo LICENSE válido, puedes omitir este bloque o sustituirlo por un enlace a LICENSE; no dupliques la licencia. -->
<Si no existe archivo de licencia: escribe la licencia o la decisión explícita, por ejemplo «Uso interno / sin licencia».>

## Nivel y estado (solo L1) [Recomendado; el registro de exenciones es obligatorio si existen exenciones — C-3, C-5/DR-05]

<!-- En L2/L3 no copies esta sección: el registro único vive en docs/state.md o en un registro equivalente único y localizable, y aquí solo se enlaza. -->

- Fecha: <YYYY-MM-DD>
- Versión del estándar aplicada: <vX.Y.Z>
- Clasificación de las ocho dimensiones y nivel: <recomendado; incluye el nivel base y justificación breve de dimensiones medias/altas>
- Dominios orientativos y contexto Cliente (si existe): <opcional>
- Tecnologías activadas (perfiles adoptados): <lista o «ninguno»>
- Exenciones: <«ninguna» o registro con ID, regla, motivo, alcance, alternativa/mitigación, fecha y revisión, aprobador y campos adicionales que correspondan>
- Próximo paso: <qué sigue>

## Documentación adicional [Recomendado]

<!-- Incluye solo enlaces a documentos que existan. En L2/L3 enlaza el registro único de estado y no copies su tabla. -->

- Estado y nivel (L2/L3): <enlace a `docs/state.md` o al registro equivalente único y localizable>
- Arquitectura: <enlace si existe>
- Decisiones (ADR): <enlace si existe>
- Operación: <enlace si existe>
- Agentes: <enlace a `AGENTS.md` si existe>
- Otra documentación: <enlaces a `docs/` u otros documentos relevantes>
