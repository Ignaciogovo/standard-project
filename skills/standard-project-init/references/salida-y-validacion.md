# Salida, aprobación y validación

Referencia de `standard-project-init`. La fuente normativa sigue siendo `standard-project`: `core/`, `core/documentation-system.md`, `workflows/VALIDATE.md` y `validation/checklist.md` en su parte aplicable. El vocabulario de estados de validación es el de `validation/checklist.md`; no se redefine aquí.

## 1. Propuesta previa a escribir

Usar este formato o uno equivalente que conserve todos los campos:

~~~markdown
# Propuesta de inicio: <nombre>

- **Versión del estándar consultada:** standard-project vX.Y.Z
- **Propietario responsable:** …
- **Naturaleza y dominio orientativo:** …
- **Contexto `Cliente`:** … / no aplica
- **Soporte y ubicación propuesta:** …
- **Primer corte útil:** …

## Hechos, supuestos y decisiones abiertas

- Hechos: …
- Supuestos: …
- Decisiones abiertas: …

## Clasificación

- **Componente clasificado:** …
- **Nivel base y refuerzos:** …
- **Disparador o respuesta que determina el nivel:** …
- **Reglas aplicables:** … (solo las que su disparador active)
- **Perfiles opt-in:** … / ninguno

## Esqueleto mínimo propuesto

<Soporte, estructura y lugares exactos, sin imponer un tipo de proyecto>

## Archivos exactos

| Archivo o elemento | Contenido | Plantilla o fuente |
|---|---|---|
| … | … | … |

## Gobierno, estado y comprobación

- Registro de estado: … (según `core/documentation-system.md` y el nivel)
- Agentes y permisos: … (según `guides/contrato-de-agentes.md`)
- Licencia o decisión de uso: …
- Cómo se comprueba el entregable: …
- Acciones reservadas al propietario: …

## Qué no se hará en esta fase

- …

## Validación y permisos

- Comprobaciones previstas: …
- Comandos que se pediría ejecutar: … / ninguno
- Red, instalación o recursos externos: …
- Operaciones Git o de publicación: ninguna sin autorización separada

## Riesgos, deuda y exenciones candidatas

- …

## Decisión necesaria

Aprobar esta propuesta, corregirla o reducir el alcance.
~~~

La propuesta no debe prometer comandos, herramientas ni carpetas que todavía no existan. Si algo depende de instalar dependencias, generar con una herramienta externa o acceder a red, decirlo y pedir autorización específica.

## 2. Puerta de aprobación

Antes de escribir, el propietario debe aprobar como mínimo:

- soporte y ubicación destino;
- naturaleza, nivel, reglas aplicables y perfiles;
- archivos o elementos exactos;
- comandos que se ejecutarán y permisos necesarios;
- instalación de dependencias o acceso a red, si aplica;
- licencia o decisión de uso y gobierno de agentes;
- exclusiones de la fase.

Si el propietario corrige una parte, actualizar la propuesta y volver a pedir aprobación sobre el alcance cambiado. No interpretar un «vale» a la clasificación o a la entrevista como permiso para crear archivos.

## 3. Creación

- Crear solo lo aprobado, en el soporte autorizado.
- Adaptar plantillas con datos reales y eliminar comentarios de uso y marcadores.
- No copiar reglas CORE ni de perfiles dentro del proyecto; referenciar la versión del estándar.
- No crear carpetas vacías para el futuro ni estructura especulativa.
- No sobrescribir trabajo existente fuera de lo aprobado.
- No incluir secretos reales ni datos personales innecesarios.
- Si surge una decisión nueva de arquitectura, coste, seguridad o licencia, detenerse y preguntar.

## 4. Validación

Seguir `WF-VALIDATE` y `validation/checklist.md` en su parte aplicable, en proporción al nivel. Comprobaciones mínimas, adaptadas al soporte:

1. Lo creado coincide exactamente con la propuesta aprobada.
2. El estado único o registro equivalente permite retomar el proyecto y declara versión del estándar, nivel, reglas aplicables, perfiles, deuda y próximo paso en la medida que exija el nivel.
3. La documentación o entrada del proyecto es veraz y está acorde con lo que existe.
4. Las decisiones y reglas aplicables al nivel efectivo tienen evidencia o estado motivado; las que no aplican quedan como `No aplica`.
5. No hay secretos, datos personales innecesarios ni elementos no previstos.
6. Los comandos o comprobaciones documentados existen o están declarados como pendientes; los ejecutados tienen autorización y resultado registrado.
7. `AGENTS.md` o instrucciones de agentes, si aplican, coinciden con los permisos y límites reales.
8. No se crearon recursos externos, commits, despliegues ni publicaciones no autorizados.

Registrar cada requisito con los estados de `validation/checklist.md` y evidencia o motivo. Un plan aprobado o una deuda registrada no convierte un `No cumple` en `Cumple`.

## 5. Informe de entrega

```markdown
# Inicio creado: <nombre>

- Versión del estándar: …
- Nivel y perfiles: …
- Soporte: …

## Elementos creados

- …

## Validación

| Requisito | Estado | Evidencia o motivo |
|---|---|---|
| … | … | … |

## Comprobaciones ejecutadas

- `<comando o comprobación>` — resultado

## Brechas, deuda y riesgos residuales

- …

## No realizado

- …

## Próximo paso recomendado

…
```

## 6. Parada y escalado

Detenerse y pedir intervención humana si:

- el soporte destino contiene trabajo no previsto;
- falta el estándar localizado o su versión no puede verificarse;
- aparece un secreto real o un dato personal fuera de alcance;
- la clasificación sube por datos, exposición o seguridad no contemplados;
- hay que instalar dependencias, acceder a red o crear recursos externos sin aprobación;
- la licencia o el uso de datos personales requiere decisión legal;
- una comprobación puede escribir, borrar o tocar producción;
- lo creado no coincide con lo aprobado.
