# Pilotos de skills — 2026-12-29

Registro de evidencia de la Fase 5 del plan de skills, ubicado en `validation/` y no en `guides/` porque documenta resultados de pilotos, no una guía de uso. Pilotos controlados en directorios temporales; no se modificó ningún proyecto real del propietario ni se instaló nada en su OpenCode o sandbox.

## Resumen

| Piloto | Resultado | Evidencia |
|---|---|---|
| Proyecto nuevo L1 | Esqueleto mínimo creado y validado | Tests en verde y `--dry-run` ejecutado |
| Proyecto nuevo simulado L2 | Clasificación y propuesta sin crear app | L2 por datos/exposición en medio; perfil `PG` |
| Existente de bajo riesgo | Auditoría + tanda 1 reversible | Diff acotado y vuelta atrás limpia |
| Fixture desordenada | Hallazgos sin ejecutar comandos ni reproducir secreto | README falso, `.env` presente, sin `.gitignore` ni tests |

## 1. Proyecto nuevo L1

Caso: renombrador local de fotos sobre copias, sin red, sin datos irremplazables y mantenimiento corto.

Clasificación: **L1**, perfil `PY`. La fricción detectada es importante: si el mismo script lo mantiene un agente con escritura durante meses, mantenimiento y superficie de IA pueden pasar a medio y la regla v0.1.0 lo sube a L2. La skill debe decirlo en la entrevista, no venderlo como L1 por ser pequeño.

Esqueleto creado en el piloto: `README.md` con nivel y estado, script, test y `.gitignore`. Validación: `python3 -m unittest -v` en verde y ejecución `--dry-run` correcta.

Lección: para L1 basta estado en README; crear `docs/state.md`, Docker o CI habría sido burocracia.

## 2. Proyecto nuevo simulado L2

Caso: API autenticada con PostgreSQL y correo, sin datos sensibles ni pagos declarados.

Clasificación: **L2** por datos y exposición en medio; perfil `PG`. Propuesta mínima: README, `AGENTS.md`, `docs/state.md`, `.env.example`, `.gitignore`, código y tests. No se propuso Dockerfile, CI compleja ni microservicios sin necesidad demostrada.

Preguntas que cambian el nivel: datos personales o pagos, copias/restauración y despliegue/rollback. Si aparecen datos sensibles o capacidad de actuar por otros, reclasificar antes de crear.

Lección: la entrevista debe gastar preguntas en riesgo y operación, no en preferencias de framework.

## 3. Existente de bajo riesgo con tanda reversible

Caso: utilidad Python personal con README pobre y sin `.gitignore`, en repositorio temporal con commit base.

Tanda 1 ejecutada: README veraz con nivel/estado/deuda y `.gitignore`. No se tocó código. Diff acotado a esos archivos. Vuelta atrás: restaurar README y retirar el `.gitignore` creado; árbol limpio de nuevo.

Lección: la migración por tandas funciona si el checkpoint es un commit base y la tanda no mezcla código. La deuda de tests quedó registrada, no ocultada.

## 4. Fixture desordenada controlada

Caso: README que cita `pnpm start` y `pnpm test` sin `package.json`, código Python suelto, `.env` con valor ficticio evidente, sin `.gitignore` y sin tests visibles.

Hallazgos de auditoría sin ejecutar comandos del proyecto y sin reproducir el valor del secreto:

- comandos documentados no evidenciados;
- `.env` presente: tratar como secreto potencial, no leer ni copiar su valor;
- falta `.gitignore`;
- sin tests visibles.

Lección: la auditoría debe desconfiar del README y contrastarlo con manifiestos y archivos reales. Ante un `.env`, la acción es clasificar y recomendar rotación si fuera real, no abrirlo para “comprobar”.

## Ajustes derivados

- Mantener la regla de clasificación por riesgo aunque produzca L2 en scripts pequeños mantenidos por agentes; explicarla mejor en la entrevista.
- No añadir instalador ni CLI todavía: la fricción observada está en descubrimiento de OpenCode y en preguntas de contexto, no en copiar archivos.
- La Fase 4 sigue pendiente de verificación en el OpenCode/sandbox real del propietario; estos pilotos no la sustituyen.
- No se detectó necesidad de cambiar CORE, niveles ni perfiles. Cambiar el estándar con cuatro pilotos controlados sería prematuro.
