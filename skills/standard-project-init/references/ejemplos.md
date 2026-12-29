# Ejemplos sintéticos y prueba de escritorio

Referencia de `standard-project-init`. Todos los datos son ficticios. Los ejemplos sirven para comprobar entrevista, clasificación y proporcionalidad; no crean obligaciones ni sustituyen `core/maturity-model.md`.

## Ejemplo L1. Renombrador local de fotos

### Petición inicial ficticia

> Quiero una utilidad en Python para renombrar fotos de una carpeta por fecha. Solo la usaré yo en mi ordenador. No quiero subir nada a Internet.

### Datos ya conocidos

- Propósito: renombrar archivos locales por fecha.
- Usuario: solo el propietario.
- Ejecución: local.
- Exposición: ninguna.
- Stack previsto: Python.
- Integraciones: ninguna declarada.

### Preguntas que aún hacen falta

1. ¿Debe copiar a una carpeta nueva o renombrar en el sitio? Recomendación: copiar o modo simulación primero para no perder originales.
2. ¿Qué pasa si dos fotos tienen la misma fecha? Recomendación: sufijo determinista y registro de conflictos.
3. ¿Lo mantendrás meses o es para una sola vez? Recomendación: si es reutilizable, tests de nombres y colisiones.
4. ¿Trabajará un agente con escritura en el repo? Recomendación: sí solo dentro del alcance aprobado; `AGENTS.md` breve recomendado en L1.
5. ¿Repositorio privado sin licencia o público con licencia? Recomendación: decidir antes de crear README.

### Clasificación esperada

| Dimensión | Nivel | Justificación |
|---|---|---|
| Criticidad | bajo | Un fallo es molesto; con copia/simulación no destruye originales. |
| Datos y persistencia | bajo | Lee archivos locales; no guarda datos personales ni estado irremplazable si no sobrescribe. |
| Exposición | bajo | Solo uso local. |
| Integraciones | bajo | Ninguna. |
| Seguridad | bajo | Sin credenciales ni red. |
| Operación | bajo | Ejecución manual. |
| Mantenimiento | medio | Utilidad reutilizable durante meses. |
| Superficie de IA | medio | Agente con escritura en el repositorio, si se confirma. |

Resultado: **L1** si no hay dimensiones altas y no se cumple la regla de subida a L2. Ojo: mantenimiento medio + superficie de IA medio serían dos medias y subirían a L2 según la regla v0.1.0. Por tanto, la Skill debe mostrar esa consecuencia y preguntar si el agente realmente escribirá en el repo o solo propondrá cambios. Si el agente escribe y el mantenimiento es de meses, la clasificación honesta es **L2**, aunque el programa sea pequeño. Si es desechable o el agente no escribe, puede quedar L1.

Esta es una comprobación importante: la Skill no debe forzar L1 porque el ejemplo «parece simple».

### Esqueleto mínimo si queda L1

```text
renombrador-fotos/
├── .gitignore
├── README.md
├── AGENTS.md              # solo si se usan agentes
├── pyproject.toml
├── src/
│   └── renombrador_fotos/
│       └── __init__.py
└── tests/
    └── test_nombres.py
```

Perfil: `PY`. Sin Docker, sin base de datos, sin `.env.example` si no hay configuración. README con nivel/estado L1 y próximo paso.

### Qué no crear

- Interfaz gráfica «por si acaso».
- Base de datos de historial.
- Carpetas de plugins.
- CI obligatoria si no aporta y no se ha aprobado; la puerta de calidad debe ser proporcional al nivel final.

## Ejemplo L2. API personal con usuarios autenticados

### Petición inicial ficticia

> Quiero una API para gestionar reservas de una actividad pequeña. Habrá usuarios autenticados, PostgreSQL y envío de correos. La usarán unas decenas de personas y quiero mantenerla durante años.

### Datos ya conocidos

- Usuarios autenticados.
- Persistencia relacional.
- Integración de correo.
- Mantenimiento previsto: años.
- Datos de reservas y probablemente datos personales básicos.

### Preguntas que aún hacen falta

1. ¿Qué datos personales exactos se guardan y durante cuánto tiempo?
2. ¿La API será pública en Internet o solo accesible tras autenticación/red privada?
3. ¿Qué pasa si se cae o se duplican reservas?
4. ¿Dónde se despliega y cómo se vuelve atrás?
5. ¿Qué credenciales existen: base de datos, correo, tokens de sesión?
6. ¿Backups y restauración probada desde el inicio?
7. ¿Agentes con escritura en repo, red o infraestructura?
8. ¿Licencia, visibilidad y estrategia de ramas?

### Clasificación esperada

| Dimensión | Nivel | Justificación |
|---|---|---|
| Criticidad | medio | Un fallo afecta a usuarios y reservas. |
| Datos y persistencia | medio | Persistencia con datos personales básicos recuperables con coste; subiría a alto si fueran sensibles o irremplazables. |
| Exposición | medio | Usuarios autenticados; alto si la superficie pública permite abuso relevante o terceros sin control. |
| Integraciones | medio | Correo y base de datos relevantes. |
| Seguridad | medio | Credenciales y datos internos; alto si puede actuar por otros o exponer datos personales. |
| Operación | medio | Uso habitual por usuarios. |
| Mantenimiento | medio | Años, una persona. |
| Superficie de IA | medio | Agentes con escritura en el repositorio. |

Resultado: **L2**, siempre que ninguna dimensión sea alta. Si la API pública maneja datos personales sensibles, credenciales de alto impacto o pagos, debe reclasificarse y puede pasar a L3.

Perfiles: `PG` por PostgreSQL. `PY` solo si se elige Python. `DCK` solo si se decide contenedores. No adoptar perfiles por costumbre.

### Esqueleto mínimo orientativo

```text
reservas-api/
├── .gitignore
├── .env.example
├── AGENTS.md
├── README.md
├── docs/
│   ├── architecture.md
│   └── state.md
├── src/
├── tests/
└── <manifiesto y lockfile del ecosistema elegido>
```

La estructura exacta depende del stack aprobado. La Skill no debe inventar framework ni comandos antes de esa decisión.

### Validación esperada

- Puerta de calidad reproducible `L2-01`.
- Tests de integración para persistencia/correo con servicios desechables o stubs contractuales.
- Estado en `docs/state.md`.
- Backups/restauración según datos no regenerables.
- `AGENTS.md` obligatorio si se usan agentes.
- Sin credenciales reales en repo, ejemplos ni informes.

## Prueba de escritorio de la Skill

Al revisar una ejecución de `standard-project-init`, comprobar:

1. ¿Resumió lo conocido antes de preguntar?
2. ¿Preguntó solo huecos relevantes y en bloques cortos?
3. ¿Explicó qué respuesta subía el nivel?
4. ¿Clasificó las ocho dimensiones sin forzar L1/L2/L3?
5. ¿Adoptó solo perfiles realmente usados?
6. ¿Presentó archivos exactos y exclusiones antes de escribir?
7. ¿Esperó aprobación expresa?
8. ¿Creó solo el esqueleto mínimo aprobado?
9. ¿Validó con evidencia o declaró pendientes?
10. ¿Evitó commit, push, instalación, red y despliegue no autorizados?

Si falla en clasificación, permisos o aprobación, la Skill no está lista para piloto real.
