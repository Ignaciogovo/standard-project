# Clasificación L1/L2/L3 para proyectos nuevos

Referencia operativa de `standard-project-init`. No reproduce el modelo de madurez: la fuente normativa única es `core/maturity-model.md` de la copia localizada de `standard-project`, en la versión declarada por su `VERSION`.

## Procedimiento

1. Localizar la copia del estándar y verificar `VERSION` antes de clasificar.
2. Leer en `core/maturity-model.md` las secciones de niveles, dimensiones, determinación del nivel base, componente desplegable, refuerzos por área y reglas especiales aplicables.
3. Identificar el componente desplegable. Si no puede separarse razonablemente de otros, clasificar el conjunto.
4. Puntuar cada dimensión definida por la fuente como bajo, medio o alto, con una frase de justificación para cada puntuación media o alta.
5. Aplicar literalmente la regla de determinación y las reglas especiales de la fuente. No sustituirlas por una regla resumida de esta skill.
6. Registrar nivel base, respuesta que lo determina, refuerzos por área y perfiles opt-in realmente usados.
7. Si la fuente no puede leerse o su versión no puede verificarse, detenerse y declarar la clasificación como pendiente; no clasificar de memoria.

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

La tabla debe incluir todas las dimensiones que defina la fuente aplicada, con sus nombres exactos.

## Errores a evitar

- Clasificar por líneas de código o por «es solo un proyecto personal».
- Poner todo en L3 por miedo sin identificar la dimensión que lo determina según la fuente.
- Bajar el nivel porque todavía no se ha implementado la parte arriesgada, si el primer corte ya la incluye.
- Adoptar perfiles por tecnología imaginada y no por uso real.
- Ocultar una dimensión alta con una exención antes de que el propietario la apruebe.
- Presentar la clasificación como certificación. Es una autodeclaración con evidencia y supuestos.
