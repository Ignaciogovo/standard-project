# Clasificación L1/L2/L3 para proyectos nuevos

Referencia de `standard-project-init`. La fuente normativa es `core/maturity-model.md` de la copia localizada de `standard-project`. Si esta referencia y la fuente difieren, manda la fuente y debe declararse la diferencia.

## Unidad de clasificación

Clasificar por **componente desplegable**: la unidad que se despliega o mantiene por separado. Si no puede separarse razonablemente, clasificar el conjunto.

Ejemplos:

- Un script local es un componente.
- Una web, su API y su base de datos pueden ser componentes separados si se despliegan o mantienen por separado.
- Un bot y el servicio que lo alimenta pueden clasificarse aparte si su riesgo y operación difieren.

## Las ocho dimensiones

Puntuar cada dimensión como bajo, medio o alto. Justificar con una frase breve las medias y altas.

| Dimensión | Bajo | Medio | Alto |
|---|---|---|---|
| Criticidad / impacto del fallo | Molestia recuperable | Afecta a usuarios o equipo | Afecta a negocio, dinero, salud o seguridad |
| Datos y persistencia | Sin persistencia o regenerables | Persistencia recuperable con coste; datos no sensibles | Datos personales sensibles, financieros o irremplazables |
| Exposición | Local, solo uso propio | Usuarios autenticados o red privada | Público en Internet o terceros |
| Integraciones | Ninguna o una no crítica | Varias o servicios relevantes | Múltiples críticas con contratos |
| Impacto si se compromete la seguridad | Acceso limitado o sin datos relevantes | Acceso a datos internos | Credenciales, datos personales o actuar por otros |
| Requisitos operativos | Sin operación continua | Uso habitual por usuarios | SLA, cumplimiento legal/contractual o 24/7 |
| Mantenimiento previsto | Desechable o corto plazo | Meses o años, 1–2 personas | Años, varios equipos o colaboradores |
| Superficie de IA | Sin agentes | Agentes con escritura en el repositorio | Agentes con acciones externas, infraestructura o datos sensibles |

## Regla de nivel v0.1.0

1. **Cualquier dimensión alta → L3** para todo el componente.
2. Sin altas, **al menos dos dimensiones medias**, o **datos/exposición en medio → L2**.
3. Resto → **L1**.
4. En caso de duda, subir de nivel. Bajarlo requiere justificación registrada.

Cada nivel hereda los anteriores:

- **L1:** `CORE-01`…`CORE-10`.
- **L2:** CORE + `L2-01`…`L2-09`.
- **L3:** CORE + L2 + `L3-01`…`L3-07`.

Los refuerzos por área añaden atención o controles; nunca reducen el nivel base.

## Reglas especiales que no deben olvidarse

- **Datos personales:** al menos controles L2 en seguridad y datos; L3 si son sensibles, hay exposición pública o tratamiento a escala. No sustituye evaluación jurídica.
- **Datos no regenerables:** la dimensión de datos es al menos media y activa backups/restauración probada según el nivel.
- **Secretos o credenciales de alto impacto:** pueden elevar el componente a L3 aunque el código sea pequeño.
- **Agentes con acciones externas o infraestructura:** superficie de IA alta; no se compensa con que el proyecto sea personal.

## Formato de salida

```markdown
### Clasificación

| Dimensión | Nivel | Justificación |
|---|---|---|
| Criticidad | bajo/medio/alto | … |
| Datos y persistencia | bajo/medio/alto | … |
| Exposición | bajo/medio/alto | … |
| Integraciones | bajo/medio/alto | … |
| Seguridad | bajo/medio/alto | … |
| Operación | bajo/medio/alto | … |
| Mantenimiento | bajo/medio/alto | … |
| Superficie de IA | bajo/medio/alto | … |

- **Nivel base:** L1/L2/L3
- **Respuesta que lo determina:** …
- **Refuerzos por área:** …
- **Perfiles opt-in:** …
- **Cómo podría bajar el riesgo:** … / no procede sin cambiar el alcance
```

## Errores a evitar

- Clasificar por líneas de código o por «es solo un proyecto personal».
- Poner todo en L3 por miedo sin identificar la dimensión alta.
- Bajar el nivel porque todavía no se ha implementado la parte arriesgada, si el primer corte ya la incluye.
- Adoptar perfiles por tecnología imaginada y no por uso real.
- Ocultar una dimensión alta con una exención antes de que el propietario la apruebe.
- Presentar la clasificación como certificación. Es una autodeclaración con evidencia y supuestos.
