# Salida, aprobación y validación

Referencia de `standard-project-init`. La fuente normativa sigue siendo `standard-project`: `workflows/INIT.md`, `workflows/VALIDATE.md`, `core/` y `validation/checklist.md`.

## 1. Propuesta previa a escribir

Usar este formato o uno equivalente que conserve todos los campos:

~~~markdown
# Propuesta de inicio: <nombre>

- **Versión del estándar consultada:** standard-project vX.Y.Z
- **Propietario responsable:** …
- **Ruta destino propuesta:** …
- **Primer corte útil:** …

## Hechos, supuestos y decisiones abiertas

- Hechos: …
- Supuestos: …
- Decisiones abiertas: …

## Clasificación

<tabla de ocho dimensiones>

- Nivel base y refuerzos: …
- Respuesta que determina el nivel: …
- Perfiles opt-in: …

## Esqueleto mínimo propuesto

```text
<árbol exacto>
```

## Archivos exactos

| Archivo | Contenido | Plantilla o fuente |
|---|---|---|
| … | … | … |

## Comandos previstos

- Arranque: …
- Lint/formato: …
- Tests: …
- Verificación completa: …

## Configuración, estado y gobierno

- Configuración: …
- Registro de estado: …
- AGENTS.md: sí/no y motivo
- Licencia/decisión: …
- Estrategia de ramas: …
- Acciones reservadas al propietario: …

## Qué no se hará en esta fase

- …

## Validación y permisos

- Comandos que se pediría ejecutar: …
- Red/instalación/recursos externos: …
- Git: sin commit/push/merge salvo autorización separada

## Riesgos, deuda y exenciones candidatas

- …

## Decisión necesaria

Aprobar esta propuesta, corregirla o reducir el alcance.
~~~

La propuesta no debe prometer comandos que todavía no existan. Si un comando depende de instalar dependencias o generar el proyecto con una herramienta externa, decirlo y pedir autorización específica.

## 2. Puerta de aprobación

Antes de escribir, el propietario debe aprobar como mínimo:

- ruta destino;
- nivel y perfiles;
- archivos exactos;
- comandos que se ejecutarán;
- instalación de dependencias o acceso a red, si aplica;
- licencia/decisión y estrategia de ramas;
- exclusiones de la fase.

Si el propietario corrige una parte, actualizar la propuesta y volver a pedir aprobación sobre el alcance cambiado. No interpretar un «vale» a la clasificación como permiso para crear archivos.

## 3. Creación

- Crear solo lo aprobado.
- Adaptar plantillas con datos reales y eliminar comentarios de uso/marcadores.
- No copiar reglas CORE ni de perfiles dentro del proyecto.
- No crear carpetas vacías para el futuro.
- No sobrescribir archivos existentes fuera de lo aprobado.
- No incluir secretos reales ni datos personales innecesarios.
- Si surge una decisión nueva de arquitectura, coste, seguridad o licencia, detenerse y preguntar.

## 4. Validación

Seguir `WF-VALIDATE` y el checklist en proporción al nivel.

Comprobaciones mínimas:

1. Árbol creado coincide con la propuesta aprobada.
2. README contiene propósito, requisitos, ejecución, configuración, tests y licencia/decisión.
3. Registro de estado declara versión del estándar, nivel, dimensiones, perfiles, exenciones/deuda y próximo paso.
4. `.gitignore` cubre artefactos generados y secretos locales.
5. `.env.example`, si existe, no contiene valores reales.
6. Dependencias están declaradas/fijadas o se declara que no hay dependencias externas.
7. Comandos documentados existen; los que se ejecuten tienen autorización y resultado registrado.
8. `AGENTS.md`, si aplica, coincide con comandos, límites y nivel.
9. No se crearon recursos externos, commits ni despliegues no autorizados.

Estados por requisito:

- `Cumple`: evidencia suficiente.
- `No cumple`: brecha confirmada.
- `Exento`: exención registrada y aprobada.
- `No aplica`: condición de aplicación ausente, con motivo.
- `Pendiente de evidencia`: no comprobado todavía.

Un plan aprobado o deuda registrada no convierte un `No cumple` en `Cumple`.

## 5. Informe de entrega

```markdown
# Inicio creado: <nombre>

- Versión del estándar: …
- Nivel y perfiles: …
- Ruta: …

## Archivos creados

- …

## Validación

| Requisito | Estado | Evidencia |
|---|---|---|
| CORE-01 | … | … |
| … | … | … |

## Comandos ejecutados

- `<comando>` — resultado

## Brechas, deuda y riesgos residuales

- …

## No realizado

- Sin commit/push/merge/despliegue salvo que se indique autorización y evidencia.

## Próximo paso recomendado

…
```

## 6. Parada y escalado

Detenerse y pedir intervención humana si:

- la ruta destino contiene trabajo no previsto;
- falta el estándar localizado o su versión no puede verificarse;
- aparece un secreto real;
- la clasificación sube por datos, exposición o seguridad no contemplados;
- hay que instalar dependencias, acceder a red o crear recursos externos sin aprobación;
- la licencia o el uso de datos personales requiere decisión legal;
- un comando de validación puede escribir, borrar o tocar producción;
- lo creado no coincide con lo aprobado.
