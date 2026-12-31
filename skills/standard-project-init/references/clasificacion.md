# Clasificación L1/L2/L3 para proyectos nuevos

Referencia operativa de `standard-project-init`. No reproduce el modelo de madurez: la fuente normativa única es `core/maturity-model.md` de la copia localizada de `standard-project`, en la versión declarada por su `VERSION`. Tampoco sustituye `core/constitucion.md`, `core/nucleo-comun.md` ni `dominios/README.md`.

## Procedimiento

1. Localizar la copia del estándar y verificar `VERSION` antes de clasificar.
2. Leer en `core/maturity-model.md` las secciones de niveles, dimensiones, determinación del nivel base, componente desplegable, contexto `Cliente`, refuerzos por área y reglas especiales aplicables.
3. Identificar el componente desplegable como unidad que se despliega, entrega, opera o mantiene por separado. Si no puede separarse razonablemente de otros, clasificar el conjunto. Software, sitio, curso, dispositivo, automatización o script pueden ser componentes.
4. Aplicar el contexto `Cliente` como modulador de dimensiones existentes cuando afecte a terceros, materiales, plazos o confidencialidad; no es dominio ni dimensión nueva.
5. Puntuar cada dimensión definida por la fuente como bajo, medio o alto, con una frase de justificación para cada puntuación media o alta. Las dimensiones orientan la evaluación; no es obligatorio rellenar una tabla si algunas no aportan al nivel.
6. Aplicar literalmente la regla de determinación y las reglas especiales de la fuente. No sustituirlas por una regla resumida de esta skill.
7. Registrar nivel base, respuesta o disparador que lo determina, refuerzos por área y perfiles opt-in realmente usados. Diferenciar la clasificación recomendada de la creación de un registro, que en L1 no es obligatoria salvo el registro de exenciones cuando existan.
8. Si la fuente no puede leerse o su versión no puede verificarse, detenerse y declarar la clasificación como pendiente; no clasificar de memoria.
9. Si el proyecto ya tenía una clasificación, comprobar si sigue vigente: uso, datos, exposición o agentes pueden haber cambiado.

## Formato de salida

```markdown
### Clasificación

- **Versión del estándar aplicada:** …
- **Componente clasificado:** …

| Dimensión | Nivel | Justificación |
|---|---|---|
| … | bajo/medio/alto | … |

- **Nivel base:** L1/L2/L3
- **Respuesta que lo determina:** …
- **Refuerzos por área:** …
- **Perfiles opt-in:** …
- **Cómo podría bajar el riesgo:** … / no procede sin cambiar el alcance
```

La tabla o lista debe cubrir las dimensiones que la fuente aplicada defina y que resulten relevantes, con sus nombres exactos. No usar una tabla de ocho filas como formulario mecánico.

## Errores a evitar

- Clasificar por tamaño, líneas de código, presupuesto o «es solo un proyecto personal».
- Poner todo en L3 por miedo sin identificar el disparador o dimensión que lo determina según la fuente.
- Bajar el nivel porque todavía no se ha ejecutado la parte arriesgada, si el primer corte ya la incluye.
- Adoptar perfiles por tecnología imaginada, por dominio o por una mención histórica.
- Ocultar una dimensión alta con una exención antes de que el propietario la apruebe.
- Presentar la clasificación como certificación. Es una autodeclaración con evidencia y supuestos.
