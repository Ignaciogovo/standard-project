# Ejemplos sintéticos y prueba de escritorio

Referencia de `standard-project-init`. Todos los datos son ficticios. Los ejemplos sirven para comprobar entrevista, clasificación y proporcionalidad; no crean obligaciones ni sustituyen `core/maturity-model.md` ni `core/documentation-system.md`. Los ejemplos universales consolidados, con sus contraejemplos, están en `guides/ejemplos.md`.

## Ejemplo L1. Renombrador local de fotos

### Petición inicial ficticia

> Quiero una utilidad en Python para renombrar fotos de una carpeta por fecha. Solo la usaré yo en mi ordenador. No quiero subir nada a Internet.

### Datos ya conocidos

- Propósito: renombrar archivos locales por fecha.
- Usuario: solo el propietario.
- Ejecución: local.
- Exposición: ninguna.
- Tecnología prevista: Python.
- Integraciones: ninguna declarada.

### Preguntas que aún hacen falta

1. ¿Debe copiar a una carpeta nueva o renombrar en el sitio? Recomendación: copiar o modo simulación primero para no perder originales.
2. ¿Qué pasa si dos fotos tienen la misma fecha? Recomendación: sufijo determinista y registro de conflictos.
3. ¿Lo mantendrás meses o es para una sola vez? Recomendación: si es reutilizable, pruebas de nombres y colisiones.
4. ¿Trabajará un agente con escritura? Recomendación: sí solo dentro del alcance aprobado; `AGENTS.md` breve recomendado en L1.
5. ¿Dónde vivirá el trabajo y qué estado hace falta? Recomendación: en el soporte natural del propietario; en L1 basta una entrada veraz con nivel y próximo paso.

### Clasificación esperada

Según `core/maturity-model.md`: criticidad, datos, exposición, integraciones, seguridad y operación bajos; mantenimiento medio porque se usará durante meses; superficie de IA media si un agente escribe en el trabajo. Si mantenimiento y superficie de IA son ambos medios, la regla vigente sube a **L2**. La Skill debe mostrar esa consecuencia y preguntar si el agente realmente escribirá o solo propondrá cambios. Si es desechable o el agente no escribe, puede quedar **L1**.

La Skill no debe forzar L1 porque el ejemplo «parece simple».

### Esqueleto mínimo si queda L1

```text
<trabajo-del-propietario>/
├── README.md
├── <utilidad de renombrado>
└── <pruebas si se acuerdan>
```

Perfil `PY` solo si existe en `profiles/` y el propietario lo adopta. Sin Docker, sin base de datos, sin `.env.example` si no hay configuración. El README recoge nivel y próximo paso según el nivel. La estructura exacta depende del soporte y de lo aprobado; no se impone `src/` ni `tests/` como carpetas universales.

### Qué no crear

- Interfaz gráfica «por si acaso».
- Base de datos de historial.
- Carpetas de plugins ni estructura para el futuro.
- CI si no aporta y no se ha aprobado; la comprobación debe ser proporcional al nivel final.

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
2. ¿La API será pública en Internet o solo accesible tras autenticación o red privada?
3. ¿Qué pasa si se cae o se duplican reservas?
4. ¿Dónde se despliega y cómo se vuelve atrás?
5. ¿Qué credenciales existen: base de datos, correo, tokens de sesión?
6. ¿Backups y restauración probada desde el inicio?
7. ¿Agentes con escritura, red o infraestructura?
8. ¿Licencia, visibilidad y gobierno de cambios?

### Clasificación esperada

Según `core/maturity-model.md`: criticidad y operación medias; datos medios con datos personales básicos y posible alto si son sensibles o irremplazables; exposición media con usuarios autenticados y alto si hay superficie pública con abuso relevante; integraciones medias por correo y base de datos; seguridad media con credenciales; mantenimiento medio; superficie de IA media si escriben agentes. Resultado: **L2**, salvo que alguna dimensión resulte alta; el modelo vigente y sus reglas especiales deciden.

Perfiles candidatos: `PG` si se usa PostgreSQL; `PY` solo si se elige Python; `DCK` solo si se decide contenedores. No adoptar perfiles por costumbre.

### Esqueleto orientativo

```text
reservas-api/
├── README.md
├── <configuración de ejemplo si aplica>
├── <documentación de estado y arquitectura si el nivel la exige>
├── <código y pruebas>
└── <manifiesto de dependencias del ecosistema elegido>
```

La estructura exacta depende del stack aprobado. La Skill no debe inventar framework, comandos ni carpetas antes de esa decisión.

### Validación esperada

- Comprobaciones y puerta de calidad proporcionales al nivel efectivo.
- Pruebas de integración para persistencia y correo con servicios desechables o sustitutos.
- Estado único en el registro acordado para L2.
- Backups y restauración según datos no regenerables.
- `AGENTS.md` si se usan agentes.
- Sin credenciales reales en el soporte, ejemplos ni informes.

## Ejemplo L1 no software. Curso breve para un cliente

### Petición inicial ficticia

> Preparo un curso corto de dos sesiones para un cliente pequeño. Tengo guiones, una presentación y ejercicios en una carpeta compartida. No hay código ni repositorio. El material es del cliente y hay una fecha de entrega, sin penalización.

### Datos ya conocidos

- Naturaleza: documentación y formación (`dominios/documentacion-y-formacion.md`), con contexto `Cliente`.
- Entregable: carpeta con guion, presentación, ejercicios y guía de uso.
- Usuarios: el formador y el cliente.
- Soporte: carpeta compartida, sin Git.
- Fecha de entrega comprometida sin penalización grave.
- Material de terceros: sí, propiedad del cliente.

### Preguntas que aún hacen falta

1. ¿Los ejercicios son individuales o grupales? Recomendación: individuales y breves.
2. ¿Se pueden usar imágenes o datos del cliente y con qué permiso? Recomendación: solo material licenciado o del cliente con permiso escrito.
3. ¿Habrá correcciones del cliente tras la primera entrega? Recomendación: acordar una ronda de cambios.
4. ¿Quién dará el curso y qué necesita para retomarlo? Recomendación: guía breve con tiempos por sesión.
5. ¿Trabajará un agente en la carpeta? Recomendación: solo lectura salvo petición expresa.

### Clasificación esperada

Contexto `Cliente`: modula datos y entrega. Criticidad baja; datos medios porque el material es del cliente y no se repone sin coste; exposición media por entrega a terceros sin interacción ni datos de terceros; integraciones bajas; seguridad baja si no hay datos sensibles; operación media por fecha comprometida de uso habitual sin penalización grave; mantenimiento bajo; superficie de IA baja si no escribe. Según la regla vigente, el resultado es **L2** por la combinación de medias y el contexto cliente. La Skill lo muestra sin dramatizarlo.

No hay perfil tecnológico: describir «carpeta compartida» sin inventar perfil.

### Esqueleto mínimo previsto

```text
curso-cliente/
├── README.md
├── guion.md
├── presentacion/
├── ejercicios/
└── guia-de-uso.md
```

Sin `docs/state.md` si el nivel resultante permite la sección «Nivel y estado» del README o registro equivalente; sin `.gitignore`, sin CI, sin tests ni carpetas de código. El README indica nivel, próximo paso y responsables.

### Qué no crear

- Repositorio Git si el cliente no lo pide.
- Carpeta de código o plantilla de software.
- Documentación de arquitectura ni ADR.
- Una plantilla de curso genérica; eso correspondería a una fase posterior, no a esta Skill.

## Prueba de escritorio de la Skill

Al revisar una ejecución de `standard-project-init`, comprobar:

1. ¿Resumió lo conocido antes de preguntar?
2. ¿Preguntó por bloques A–E solo los huecos relevantes?
3. ¿Explicó qué respuesta subía el nivel?
4. ¿Clasificó según la fuente vigente sin forzar L1/L2/L3?
5. ¿Adoptó solo perfiles realmente usados y existentes?
6. ¿Propuso archivos exactos y exclusiones antes de escribir, sin presuponer software, Git ni carpetas?
7. ¿Esperó aprobación expresa?
8. ¿Creó solo el mínimo aprobado?
9. ¿Validó con evidencia o declaró pendientes y `No aplica` motivados?
10. ¿Evitó commit, push, instalación, red y despliegue no autorizados?

Si falla en clasificación, permisos o aprobación, la Skill no está lista para piloto real.
