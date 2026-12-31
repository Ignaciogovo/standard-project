# Pilotos de la Fase 8 — 2026-12-31

Registro de evidencia de la Fase 8 (pilotos controlados y fricción) de la candidata 0.2.0 en migración. Ubicado en `validation/` y no en `guides/` porque documenta resultados de pilotos, no una guía de uso (mismo criterio que [pilotos-skills-2026-12-29.md](pilotos-skills-2026-12-29.md)). Los pilotos se ejecutaron en directorios temporales aislados fuera del repositorio (`/tmp/opencode/fase8-pilotos/`); no se tocó ningún proyecto real, no se instaló nada, no hubo red, hardware ni operaciones Git de escritura. Los datos son ficticios. Decisión asociada: [ADR-0014](../decisions/0014-pilotos-controlados-y-friccion.md).

**Estado del registro:** evidencia observada de cinco pilotos sintéticos ejecutados el 2026-12-31 por un único agente ejecutor, con propietarios y respuestas guionizadas. **No** valida umbrales D3/D6, **no** promueve dominios ni el adaptador OpenCode (sigue Experimental), **no** cierra O-08 (como máximo, evidencia parcial) y **no** crea obligaciones, reglas ni identificadores.

**Vocabulario de evidencia** ([guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md) §7): los resultados de ejecución y las salidas de comandos son `realizado`; las propuestas y tandas no ejecutadas son `propuesto`; lo no comprobable por el entorno se marca `no verificable`; nada se declara `validado` sin evidencia.

---

## Resumen

| Piloto | Resultado | Evidencia principal |
|---|---|---|
| P8-01 Init no software | Propuesta L1 sin carpetas ni tecnologías innecesarias; sonda D3 con publicación unidireccional → L2 | Propuesta, clasificación y sonda en `P8-01/evidencia/` |
| P8-02 Adopt solo lectura sin Git | Auditoría sin modificar el objetivo: árbol, sha256 y mtimes idénticos antes/después; sin exigencia de Git; entrada no veraz detectada | `P8-02/evidencia/snapshot-antes.txt`, `snapshot-despues.txt`, `informe-auditoria.md` |
| P8-03 Software L2 | L2 por D6, D7 y D8; `CORE-06` cumple con 6 tests reales OK; `CORE-05`, `PY-03` y `L2-01` no cumplen por falta de linter; varios pendientes por herramientas no disponibles; gates no superados | `P8-03/evidencia/comandos-ejecutados.txt`, `evaluacion-validacion.md` |
| P8-04 Contexto Cliente | Cliente transversal aplicado; D3 literal (web pública con formulario) → L3, en contradicción con el ejemplo 4 de `guides/ejemplos.md` que dice L2 | `P8-04/evidencia/propuesta-contexto-cliente.md` |
| P8-05 Varios dominios | Hardware + infraestructura + software + documentación; un componente, una entrada y un registro único; L2; ningún dominio promovido | `P8-05/evidencia/propuesta-multidominio.md` |

---

## 1. P8-01 — Init de proyecto no software

- **Caso:** «Cuaderno de huertos urbanos» (ficticio), guía de investigación/documentación para uso propio, carpeta local sin Git, sin código, sin agentes. Dominio orientativo: Documentación y formación (experimental).
- **Pasos ejecutados:** localizar el estándar y leer `VERSION` (`0.1.0`) y las fuentes; aplicar el procedimiento de [standard-project-init](../skills/standard-project-init/SKILL.md) 1–5 con respuestas ficticias de los bloques A–E; clasificar por dimensiones; sonda D3; propuesta cerrada; evaluar filas aplicables de [validation/checklist.md](checklist.md) en su parte aplicable.
- **Resultado:** **L1** (ocho dimensiones bajas). Propuesta: `README.md` (entrada), `indice.md`, `fichas/huerto-01.md`, `fuentes.md`; sin `docs/`, sin `AGENTS.md`, sin `.gitignore`, sin `docs/state.md`, sin perfiles ni tecnologías de desarrollo; `CORE-03`, `CORE-04`, `CORE-05`, `CORE-06`, `CORE-07`, `CORE-09` y `CORE-10` en `No aplica` motivado; `CORE-02` evaluado sobre entrada equivalente; un único siguiente paso. La propuesta no se creó (init es propuesta; el piloto no aprobó escritura).
- **Sonda D3:** con publicación unidireccional (PDF o web estática, sin interacción ni datos de terceros) D3 pasa a medio; por C-1 («datos/exposición en nivel medio») el nivel sería **L2**; no es L3. Reglas L2 añadidas en su parte aplicable: `L2-09` y `L2-03` en lo que concurra; `L2-01` `No aplica` sin código. Resultado coherente con el cambio de semántica de ADR-0011.
- **Éxito:** cumplido (sin carpetas anticipadas, sin tecnologías innecesarias, siguiente paso claro, identificación de dominio y riesgo). **Fricción observada:** F8-01, F8-02, F8-06.
- **Evidencia:** `P8-01/evidencia/solicitud-propietario.md`, `propuesta-inicio.md`, `sonda-d3-publicacion.md`.

## 2. P8-02 — Adopt en solo lectura y sin Git

- **Caso:** carpeta «Guía de prevención de incendios» (ficticia, sintética) con 6 archivos, **sin `.git`**: entrada que afirma 10 capítulos, ejercicios, checklist, publicación y licencia CC inexistentes; 2 capítulos en borrador; una copia duplicada (`capitulo-2 (copia).md`); `versiones_viejas/guia-v1.md`; `config.txt` con un valor de ejemplo (no se abrió); enlace relativo roto `./anexo-perdido.md`.
- **Pasos ejecutados:** línea base en `evidencia/` (árbol, `sha256sum`, mtimes); inventario y lectura de los 4 Markdown (no de `config.txt`); enlaces relativos con `grep`; preguntas de contexto (respuestas ficticias simuladas del propietario); clasificación; evaluación por disparador; hallazgos con la taxonomía; propuesta de tandas con checkpoint de copia verificada (sin Git); snapshot final y comparación.
- **Evidencia de solo lectura:** `snapshot-antes.txt` y `snapshot-despues.txt`; `diff` del cuerpo (árbol, sha256 y mtimes) vacío → **idénticos**; 6 archivos antes y después; `find . -name .git` = 0. El informe se escribió en `evidencia/` (fuera de `entrada/`). Comandos usados: `find`, `ls`, `cat` de Markdown, `grep`, `sha256sum`, `stat`/`find -printf`.
- **Resultado:** nivel propuesto **L1** (todas las dimensiones bajas; sin dimensión alta ni media). `CORE-01` No cumple (copia duplicada y estructura confusa), `CORE-02` No cumple (entrada no veraz, sin estado ni próximo paso), `CORE-03` Pendiente de evidencia (`config.txt` no abierto; aclarar y rotar si fuera real), `CORE-08` No cumple en la parte de licencia (parte Git: No aplica), `CORE-05`/`CORE-06` No aplica sin código, resto No aplica motivado. Tandas propuestas: Tanda 0 (aclarar `config.txt`, seguridad) y Tanda 1 (entrada veraz, estado y licencia, consolidar copia); checkpoint = copia verificada con `sha256sum`; sin exigir Git en ningún paso.
- **Éxito:** cumplido (auditoría sin modificaciones demostrada, estado real identificado, información ausente detectada, tandas reversibles propuestas, sin exigencias de Git). **Fricción observada:** F8-02, F8-03, F8-04.
- **Evidencia:** `P8-02/evidencia/informe-auditoria.md`, `snapshot-antes.txt`, `snapshot-despues.txt`.

## 3. P8-03 — Proyecto software L2

- **Caso:** «Resumen de gastos» (ficticio): módulo Python `src/registro.py` (parseo `fecha;concepto;importe`, ramas, transformación, validación de entradas), `tests/test_registro.py` con 6 tests `unittest`, `requirements.txt` con `requests==2.31.0` declarada y no instalada, `.env.example` con valores ficticios, sin CI, sin Git, uso habitual y mantenimiento de meses, agentes declarados en `AGENTS.md`.
- **Pasos ejecutados:** clasificación (L2 por D6, D7 y D8; ninguna alta; sonda G-4: datos personales básicos → al menos L2, **no** sube a L3 sin datos sensibles, exposición pública ni escala); creación del esqueleto mínimo en la carpeta temporal (README, AGENTS.md, docs/state.md, requirements.txt, .env.example, datos-ejemplo.txt, src/registro.py, tests); comandos reales sin red ni instalación; evaluación CORE, L2 y perfil `PY`; gates.
- **Comandos reales y resultados (en `comandos-ejecutados.txt`):**
  - `python3 --version` → Python 3.14.11.
  - `python3 -m unittest discover -s tests -v` → 6 tests, **OK**, exit 0.
  - `python3 -m py_compile src/registro.py` → exit 0 (solo sintaxis).
  - `python3 src/registro.py datos-ejemplo.txt` → `{'total': 45.75, 'por_concepto': {'mercado': 33.75, 'transporte': 12.0}}`, exit 0.
  - `grep` de secretos (patrón token/secret/password/api_key, sin distinguir mayúsculas) → solo `.env.example:2:AVISOS_TOKEN=valor-ficticio-no-funcional`.
  - Disponibilidad comprobada: `ruff`, `flake8`, `bandit`, `pip-audit`, `gitleaks`, `detect-secrets` **no disponibles**. No se instaló nada.
- **Resultado global:** **No cumple** (no se declara cumplimiento del nivel). `CORE-06` Cumple (suite real); `CORE-01`, `CORE-02`, `CORE-03`, `CORE-07`, `CORE-08` (parte Git No aplica) y `L2-03`, `L2-09`, `PY-04`, `PY-05`, `PY-06` Cumplen; `CORE-05`, `PY-03` y `L2-01` **No cumple** (sin linter habilitado ni comando de lint; `py_compile` no es la exención de CORE-05, reservada a configuración pura o script lineal; la excepción de `PY-03` de comprobación de sintaxis es solo para script lineal); `CORE-04`, `CORE-09`, `CORE-10`, `L2-06`, `L2-08`, `PY-01`, `PY-02`, `PY-08` **Pendiente de evidencia**; `L2-04` y `L2-05` `No aplica` motivado (sin Git/flujo de integración; sin releases); `L2-02`, `L2-07`, `PY-07`, `PY-09`, `PY-10` `No aplica` motivado; perfiles `DCK`/`PG`/`SQL` no activados y no evaluados. Gates CORE, L2 y tecnologías (`PY`) **No superados**.
- **CORE-05/CORE-06:** ambos aplican porque hay código («solo si hay código», provisional ADR-0010); `CORE-06` se verifica con ejecución real; `CORE-05` queda en brecha porque no hay linter habilitado sin instalación; la anotación de `L2-01` es coherente con la de `CORE-05`/`CORE-06`.
- **Éxito:** cumplido en lo observable (L2 proporcionado; separación CORE universal / dominio Software orientativo / perfil `PY` opt-in; evidencia de ejecución real; ausencia de requisitos de `DCK`/`PG`/`SQL`); el nivel no se declara cumplido por las brechas y pendientes derivados de la restricción de no instalar.
- **Fricción observada:** F8-02, F8-03, F8-05; limitaciones de entorno L8-01, L8-02; diseño D3-03.
- **Evidencia:** `P8-03/evidencia/propuesta-y-clasificacion.md`, `comandos-ejecutados.txt`, `evaluacion-validacion.md`; esqueleto en `P8-03/entrada/`.

## 4. P8-04 — Contexto Cliente

- **Caso:** encargo web para «Estudio Nur (ficticio)»: web informativa con formulario de contacto (nombre y correo de visitantes), materiales y textos ficticios cedidos por el cliente (marcados «confidencial ficticio»), plazo de tres semanas sin penalización grave, hosting y dominio del cliente, CMS/constructor sin código propio; un agente redacta en la copia de trabajo sin acceso a cuentas ni publicación.
- **Pasos ejecutados:** identificar Cliente como contexto transversal (no dominio ni dimensión); clasificar con modulación de D1, D2, D3 y D6; distinguir riesgo inherente, de tecnología y de cliente; identificar información sensible o ajena; fijar permisos y límites del agente; determinar aprobaciones humanas; separar trabajo vivo y entregables; estado único; proponer esqueleto mínimo; evaluar acciones externas.
- **Resultado de clasificación:** **L3** — D3 **alto** por «público con interacción, aporte de datos personales» ([core/maturity-model.md](../core/maturity-model.md) §3) → L3 global del componente (C-1). D1 medio (tercero afectado de forma no trivial), D2 medio (materiales del cliente), D4 medio, D5 medio, D6 medio (plazo sin penalización grave, no alto), D7 bajo, D8 medio. G-4: datos personales básicos → al menos L2; ya L3 por D3. **Contexto Cliente:** sí, transversal; modula D1, D2, D3 y D6; no añade dimensión. **Contradicción observada:** el caso 4 de [guides/ejemplos.md](../guides/ejemplos.md) (misma situación: web de cliente en CMS con formularios) indica **L2** («exposición media, formularios con datos de terceros básicos sin datos sensibles»); prevalece la fuente normativa → L3. Registrado como F8-07.
- **Información sensible o ajena:** materiales del cliente (no publicar sin aprobación; copia previa; no sobrescribir originales); accesos del hosting y dominio tratados como secretos (fuera de archivos, prompts, logs e informes; no usados en el piloto); datos del formulario (datos personales de terceros: minimización, finalidad acordada, sin copias en la copia de trabajo). Sin datos reales.
- **Permisos y aprobaciones:** el agente puede leer y redactar en la copia de trabajo; publicar, tocar DNS/dominio, comunicar con el cliente o terceros, acceder a cuentas, tratar datos del formulario, borrar materiales del cliente o instalar servicios requieren **aprobación humana explícita, previa, registrada y acotada** (contrato §4–§5, `CORE-09`). Se distingue proponer / preparar / ejecutar. **No** se ejecutó ninguna acción externa.
- **Entregables y estado:** trabajo vivo `web-estudio-nur/`; entregable separado `entregables/2026-12-31/` (versión congelada para aceptación); estado único `docs/state.md` o equivalente; aceptación del cliente registrada por escrito (fecha, versión, quién) sin inventarla; plazos y confidencialidad como evidencia orientativa (checklist §5.6).
- **Evidencia de éxito:** Cliente modula sin crear dimensión ni dominio; acciones externas sujetas a aprobación; entregables separados; riesgo de pérdida cubierto por copia previa; cero datos reales. **Fricción observada:** F8-07, F8-08.
- **Evidencia:** `P8-04/evidencia/propuesta-contexto-cliente.md`; materiales en `P8-04/entrada/materiales-cliente/`.

## 5. P8-05 — Proyecto con varios dominios

- **Caso:** «Nodo huerto» (ficticio): nodo con Raspberry Pi y sensor de humedad y temperatura para huerto doméstico; script Python que lee y transforma lecturas; servicio local que arranca el script; notas de montaje y guía de uso; WiFi doméstico; sin Docker, sin base de datos, sin Git, sin CI, sin agentes; taladro de la caja (modificación física irreversible).
- **Pasos ejecutados:** identificar frentes y dominios (Hardware y dispositivos; Infraestructura y automatización; Software; Documentación y formación), todos **experimentales**; decidir componente (uno solo: el nodo se instala, opera y mantiene como unidad) y clasificar; comprobar núcleo común compartido (una entrada, un registro único, sin reglas copiadas por dominio); usar las filas «Validación» de las fichas como orientación; riesgos por parte y dependencias entre partes; responsabilidades y validaciones diferenciadas; perfil opt-in candidato `PY`; sin perfil combinado dominio+tecnología.
- **Resultado de clasificación:** **L2** — D4 medio (varias dependencias externas: placa, sensor, tarjeta, router), D5 medio (credencial WiFi del hogar), D6 medio (uso habitual sin SLA), D7 medio (meses, una persona); D1, D2, D3 y D8 bajos; ninguna alta. `CORE-05` y `CORE-06` aplican por el script (provisionales, «solo si hay código»); `CORE-09` aplica por la modificación física irreversible (aprobación humana registrada); sin `AGENTS.md` (no hay agentes).
- **Particularidades por dominio (orientativas):** hardware (prueba funcional, registro de montaje, copia de imagen/configuración, aprobación de lo irreversible); infraestructura (servicio funcional, credenciales fuera del repositorio, copia/restauración de configuración, permisos mínimos); software (tests deterministas con sensor simulado, formato/lint cuando haya herramienta, dependencias declaradas); documentación (notas veraces, fuentes, revisión al cambiar el montaje).
- **Sin duplicación:** una entrada (`README.md`), un estado (`docs/state.md`), un registro de aprobación; cada evidencia en su lugar natural (`hardware/`, `software/tests/`, `infra/`, `docs/`) y enlazada; `CORE`/`L2` citados por ID, no copiados por dominio.
- **Éxito:** varios dominios sin duplicación documental ni perfiles combinados; núcleo común único; validaciones diferenciadas; los dominios siguen marcados como experimentales y no se promueve ninguno. **Fricción observada:** F8-09; F8-01, F8-02.
- **Evidencia:** `P8-05/evidencia/propuesta-multidominio.md`.

---

## Fricción observada (tipo 1)

Cada fila es **fricción real observada durante la ejecución**; la decisión final es del propietario. Ninguna se ha corregido en este turno; las propuestas de mejora se aplicarán, si se aprueban, en Fase 9 o en un turno autorizado con evidencia.

| ID | Piloto / paso | Descripción | Elemento afectado | Evidencia observable | Consecuencia práctica | Severidad | Frecuencia | Posible causa | Propuesta de mejora | Coste de mantenimiento | Decisión propuesta |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **F8-01** | P8-01…P8-05 / localización y declaración de versión | `VERSION` = 0.1.0 mientras las fuentes usadas se declaran «candidata 0.2.0 en migración»; la propuesta debe declarar v0.1.0 pero cita documentos que no son de la 0.1.0 (constitución, núcleo común, dominios, contrato, ejemplos) | `VERSION`; `README.md` §3; localización de `skills/standard-project-init/SKILL.md` y `skills/standard-project-adopt/SKILL.md` | `cat VERSION` → `0.1.0`; `core/constitucion.md:3` → «candidata 0.2.0 en migración»; las propuestas P8-01/03/04/05 tuvieron que declarar v0.1.0 y advertir la diferencia | Ambigüedad al declarar la versión aplicada; riesgo de tomar documentos candidata como si fueran de la 0.1.0 | media | repetida (5 pilotos) | Decisión vigente de no tocar `VERSION` hasta la 0.2.0 | En Fase 9, nota breve (README/CHANGELOG o skills) sobre cómo declarar la versión mientras la candidata está en migración; sin tocar `VERSION` ahora | bajo (una línea) | corregir en Fase 9 |
| **F8-02** | P8-01 y P8-02 / reglas CORE en proyecto no software | `CORE-01` y `CORE-02` presuponen repositorio/software (`.gitignore`, «cómo ejecutar», «cómo configurar», «cómo probar»); `CORE-08` mezcla prácticas de Git y decisión de licencia. El checklist y las plantillas ya los adaptan, pero la regla citada no | `core/core-rules.md` (`CORE-01`, `CORE-02`, `CORE-08`); `validation/checklist.md` §3 | En P8-01, aplicar `CORE-02` a una guía sin código obligó a mapear bloques y marcarlos «no aplica» según checklist/plantilla; en P8-02, `CORE-08` hubo de separarse en «licencia: No cumple; Git: No aplica» | Doble lectura y riesgo de exigir requisitos de software a un proyecto no software si se lee solo CORE | media | repetida (2 pilotos) | Redacción v0.1 de CORE; adaptación pendiente (ADR-0008/0011) | Fase 9: revisar redacción y encaje de `CORE-01`, `CORE-02` y `CORE-08` para proyectos no software (proceso K-1), con esta evidencia | medio (texto normativo + versión) | investigar en Fase 9 |
| **F8-03** | P8-02 y P8-03 / evaluación con checklist | Un solo estado por ID no expresa cumplimiento parcial en requisitos compuestos (`CORE-04`: manifiesto + revisión; `CORE-08`: Git + licencia; `L2-01`: cuatro controles) | `validation/checklist.md` §1 y filas de §3/§4 | P8-02: `CORE-08` «No cumple (parte Git: No aplica)»; P8-03: `CORE-08` «Cumple (parte Git: No aplica)», `CORE-04` Pendiente con manifest cumplido | El estado puede leerse como más favorable o más severo que la realidad; la precisión depende de la nota de texto | baja | repetida | Requisitos heterogéneos agrupados en un ID | Nota breve en checklist §1: cuando solo parte del requisito concurra, indicar en «Evidencia / nota» la parte aplicable, sin cambiar el vocabulario | bajo | corregir en Fase 9 |
| **F8-04** | P8-02 / línea base de solo lectura sin Git | La skill dice «describir el estado verificable del soporte (contenido, versión, copia, fecha)» pero no da método concreto; el ejecutor eligió `find` + `sha256sum` + mtimes | `skills/standard-project-adopt/SKILL.md` §1; `references/auditoria.md` §7 | Para demostrar solo lectura hubo que decidir el mecanismo (no estaba prescrito); snapshots generados a mano | Comparabilidad entre auditorías depende del criterio del ejecutor; más fricción al repetir | baja | única | Referencia genérica | Añadir en `references/auditoria.md` §7 un ejemplo no obligatorio de línea base sin Git (árbol + hash + mtime) | bajo | corregir en Fase 9 |
| **F8-05** | P8-03 / evaluación L2 sin Git | `L2-04` está redactado para ramas/PR/CI; en un L2 sin control de versiones costó decidir entre `No aplica` y auto-revisión guiada; se registró `No aplica` con motivo | `core/maturity-model.md` `L2-04`; `validation/checklist.md` §4.1 | Evaluación P8-03: fila `L2-04` con motivo «sin control de versiones ni flujo de integración» | Interpretación variable; riesgo de eximir de hecho un control o de imponer burocracia Git | baja | única | Redacción orientada a Git | Fase 9: aclarar el disparador de `L2-04` para proyectos sin control de versiones | bajo | investigar/corregir en Fase 9 |
| **F8-06** | P8-01 / identificación de dominio | «Investigación» no figura en la frontera de Documentación y formación ni en los candidatos; el encaje se hizo por analogía con la fila «Datos o IA: un análisis sin software propio encaja en Documentación y formación» | `dominios/README.md` §3–§4; `dominios/documentacion-y-formacion.md` | Propuesta P8-01: dominio orientativo justificado por analogía | Duda breve pero real en proyectos de investigación; puede llevar a dudar del dominio o inventar uno | baja | única | Frontera redactada para documentación técnica/curso | Fase 9: añadir «investigación sin software propio» a la frontera de Documentación y formación (sin dominio nuevo) | bajo | corregir en Fase 9 |
| **F8-07** | P8-04 / clasificación de encargo web con formulario | Web pública de cliente con formulario de contacto: D3 literal («público con interacción, aporte de datos personales») = **alto** → **L3** por C-1; el caso 4 de `guides/ejemplos.md` (misma situación) dice **L2** «exposición media, formularios con datos de terceros básicos sin datos sensibles» | `core/maturity-model.md` §3 (D3) y §4 (C-1); `guides/ejemplos.md` caso 4 | Propuesta P8-04: lectura literal de D3 → L3; cita literal del ejemplo → L2; se aplicó la fuente normativa (precedencia `core/README.md` §3.2) | El mismo caso puede presentarse como L2 o L3 según la fuente leída; cambian las obligaciones (L3-01…L3-07); afecta la credibilidad del ejemplo | alta | única (aplica a cualquier web pública con formulario) | Ejemplo de Fase 7 redactado con otra lectura (G-4) sin contrastar con D3 literal | Fase 9 con el propietario: corregir el ejemplo o matizar D3 con evidencia; mientras, prevalece la fuente normativa. No cambiar umbral por intuición | bajo si se corrige el ejemplo; medio si se cambia D3 (K-1) | investigar (prioritario, Fase 9) |
| **F8-08** | P8-04 / clasificación D1 | D1 alto incluye «obligaciones con terceros»; leído literalmente, cualquier encargo con cliente sería D1 alto → L3 aunque el fallo sea reparable. Se puntuó medio atendiendo a D6 (plazo sin penalización no es alto), al ejemplo 4 y a que no hay daño real | `core/maturity-model.md` §3 (D1) y §3.1 | Propuesta P8-04: D1 medio justificado; texto literal de D1 alto | Posible L3 sistémico para trabajos con cliente; lectura conservadora y ordinaria difieren | media | única | Redacción ambigua heredada de la dimensión | Fase 9: aclarar el alcance de «obligaciones con terceros» en D1 (si exige daño real, como D6) | bajo/medio | investigar |
| **F8-09** | P8-05 / frentes y artefactos compartidos | Un script Python que arranca como servicio participa de Software (código) y de Infraestructura y automatización (servicio); se resolvió asignando el código a Software y el arranque/operación a Infraestructura, sin perfil combinado ni documentación duplicada | `dominios/README.md` §1 y §3; `dominios/software.md`; `dominios/infraestructura-y-automatizacion.md` | Propuesta P8-05: reparto por frente y dependencias entre partes | Coste de decisión leve; el resultado (una entrada, un estado, sin duplicación) funcionó | baja | única | Fronteras por naturaleza del trabajo, no por artefacto | Mantener; si se repite en pilotos reales, añadir un ejemplo de frontera en Fase 9 | bajo | mantener |

## Fricción prevista, no observada (tipo 2)

Prevista en la propuesta de T01 y **no** observada en la ejecución; sigue sin confirmar y no se presenta como evidencia:

- P8-01: jerga de software en la entrevista o en `templates/README.md` al aplicar un caso sin código → no observado (plantilla ya condicional; bloques marcados «no aplica»).
- P8-01: preguntas de tecnologías antes de naturaleza/riesgo → no observado (se siguió el orden A–E).
- P8-02: pasos de auditoría que presupongan Git → no observado (la skill maneja la ausencia de Git; solo F8-04 en la línea base).
- P8-02: taxonomía de hallazgos que no encaje con materiales no software → no observado (Conservar/Actualizar/Añadir/Consolidar/Deprecar/Investigar/No tocar funcionó).
- P8-03: ambigüedad sobre `py_compile` como `CORE-05` → no es ambigüedad: la excepción es solo para configuración pura o script lineal; en L2 con lógica no trivial queda brecha (la falta de herramienta es limitación del entorno, L8-01).
- P8-04: la entrevista no fuerza la distinción inherente/tecnología/cliente → no observado (la guía §3.1 y los bloques A–E guían la distinción).
- P8-04: «aceptación del cliente registrada» difícil de concretar como evidencia → no confirmado (init no llega a entrega).
- P8-05: el término «componente desplegable» no resuelve trivialmente uno o varios componentes → no observado como fricción; se decidió por unidad de instalación/operación.

## Problemas detectados en el diseño de los pilotos (tipo 3)

- **D3-01 (P8-04):** el diseño de T01 daba por probable L2 siguiendo el ejemplo 4; la fuente normativa da L3. Corregido en la ejecución y registrado en F8-07.
- **D3-02 (P8-01):** el caso base (publicación no decidida) y la sonda D3 comparten piloto; la respuesta para la sonda es sintética y no un cambio real de contexto.
- **D3-03 (P8-03):** la dependencia `requests` declarada pero no usada por el código es artificial; se introdujo solo para ejercitar `CORE-04` sin red.
- **D3-04 (P8-01/03/04/05):** entrevistas simuladas en un solo turno; no se ejercitan las reglas conversacionales («máximo cinco preguntas por mensaje», repreguntar según respuestas).

## Limitaciones del entorno de prueba (tipo 4)

- **L8-01:** sin herramientas instaladas (`ruff`, `flake8`, `bandit`, `pip-audit`, `gitleaks`, `detect-secrets`: no disponibles) y sin red ni instalación → en P8-03 `CORE-05` y `PY-03` No cumple; `CORE-04`, `L2-01`, `L2-06`, `PY-01`, `PY-02`, `PY-08` Pendiente de evidencia; gates CORE, L2 y `PY` no superados.
- **L8-02:** no se configuraron permisos de herramienta ni se ejecutó un agente real bajo `AGENTS.md` → `CORE-09`, `CORE-10` y `L2-08` Pendiente de evidencia en P8-03.
- **L8-03:** los pilotos los ejecutó el agente principal leyendo directamente los archivos del estándar; no hubo descubrimiento ni carga de skills en OpenCode ni prueba en vivo → O-17 y DR-13 sin tocar; el adaptador sigue Experimental.
- **L8-04:** la evidencia vive en `/tmp/opencode/fase8-pilotos/` (temporal; puede eliminarse tras la validación); la evidencia durable es este registro; no hay adjuntos binarios.

---

## Evaluación por tema y límites de la evidencia

### D3 y D6

- **Observado en D6:** en P8-04 un plazo acordado sin penalización grave se puntuó **medio**, no alto (coherente con la corrección de ADR-0011: la existencia de un acuerdo no eleva a alto); en P8-01 no hay fechas comprometidas (bajo); en P8-03 uso habitual sin fechas ni SLA → medio, no alto; en P8-05 uso habitual doméstico → medio. El umbral corregido se aplicó sin fricción en los cuatro casos.
- **Observado en D3:** P8-01 sin publicación → bajo; con publicación unidireccional sin interacción ni datos → medio (no alto), y por C-1 → **L2**. P8-04 web pública con formulario de contacto → **alto** → L3, con contradicción frente al ejemplo 4 (F8-07). P8-02 sin publicación real (la afirmación era falsa) → bajo; P8-03 y P8-05 solo autor/red local → bajo.
- **Conclusión razonable:** en estos cinco casos los textos de D3 y D6 son aplicables y reproducibles; D6 se comporta como se declaró; D3 muestra un caso concreto de incoherencia con el ejemplo orientativo y un efecto fuerte (una web pública con formulario escala a L3).
- **No demostrado:** validez empírica de los umbrales, adecuación a proyectos reales ni conveniencia de cambiarlos. Cinco casos sintéticos no validan umbrales; O-08 queda como máximo con evidencia parcial y **no se cierra**. No se cambió ningún umbral.

### CORE-04 (dependencias) y aprobación humana (CORE-09, agrupado bajo CORE-04 en el encargo)

- **CORE-04:** en P8-03 `requirements.txt` declara y fija `requests==2.31.0`; la revisión previa (necesidad, origen, licencia, vulnerabilidades) no pudo hacerse sin red ni herramientas → `Pendiente de evidencia`. El disparador «dependencias externas o imágenes» no concurrió en P8-01/02/05 (sin dependencias). No se observó fricción normativa; la ampliación del disparador a proyectos no software sigue diferida (ADR-0011 §10) y estos pilotos no la deciden.
- **CORE-09 / aprobación humana:** en P8-04 el procedimiento se documentó y aplicó en la propuesta: publicar, DNS, comunicar con terceros, acceder a cuentas, tratar datos del formulario, borrar materiales del cliente o instalar servicios requieren aprobación humana explícita, previa, registrada y acotada (contrato §4–§5); se distingue proponer / preparar / ejecutar. En P8-03 `CORE-09` quedó `Pendiente de evidencia` porque no se configuraron permisos efectivos de herramienta. En P8-05 la modificación física irreversible exige aprobación registrada. **Distinción:** se comprobó que el procedimiento está documentado y se aplica en propuestas; **no** se comprobó que un agente real lo respete en operación (sin agente en vivo ni permisos efectivos; L8-02/L8-03).

### CORE-05 y CORE-06 provisionales

- En P8-03, con código, ambos aplican: `CORE-06` **Cumple** con 6 tests `unittest` reales (comando documentado, ejecución OK); `CORE-05` **No cumple** porque no hay linter/formateador habilitado ni comando de lint (no disponible sin instalar; `py_compile` no es la exención para lógica no trivial).
- En P8-01 y P8-02, sin código, ambos quedan `No aplica` motivado; `L2-01` (anotado «solo si hay código», provisional) coherente en los tres casos.
- Disparadores y evidencias claros en la parte observable. Los pilotos **informan**; no trasladan ni deprecan `CORE-05`/`CORE-06` ni extrapolan sus obligaciones a otros dominios; la decisión (plazo: Fase 8 o cierre 0.2.0 de la Fase 9, con ADR y evidencia) sigue pendiente.

### Etiquetas D1–D8

- Usadas en los cinco casos; nombres comprensibles en general (incluido «Datos y persistencia» leyendo «materiales» en P8-01/02, como ya indica el modelo).
- **Ambigüedades observadas:** D1 «obligaciones con terceros» (F8-08) y D3 ante formulario en web pública (F8-07). También hubo que razonar la elección de componente en P8-05 (unidad de instalación/operación), sin fricción registrada.
- **No se propone renombrar** etiquetas. Si en el futuro se renombrara, el coste estimado es: `core/maturity-model.md`, `core/README.md`, `validation/checklist.md`, `templates/project-state.md`, `guides/ejemplos.md`, `decisions/0011`, `decisions/traceability.md` y `CHANGELOG.md` (unos 8 archivos), cambio incompatible MINOR en 0.x con nota de migración y ADR; por defecto, **mantener** y dejar el renombrado para cuando exista evidencia repetida.

### Dominios experimentales

- P8-01 (Documentación y formación), P8-04 (Web con Cliente) y P8-05 (Hardware y dispositivos + Infraestructura y automatización + Software + Documentación y formación) permitieron identificar dominios como orientación y distinguirlos del núcleo común (una entrada, un estado, reglas citadas por ID) y de las tecnologías (sin perfiles combinados; solo `PY` opt-in en P8-03/05). Fricción de frontera: F8-06 y F8-09.
- **Ningún dominio se declara probado ni estable:** todas las fichas siguen **experimentales**; un caso sintético no promueve; no se crearon perfiles de dominio ni plantillas.

### Adaptador OpenCode (Experimental)

- **Existencia de documentación:** sí (`guides/opencode.md`; registro en `guides/contrato-de-agentes.md` §9).
- **Coherencia del contrato:** sí en lo revisado (ficha mínima, remisión a la matriz canónica §4.5, estado Experimental con fecha y limitaciones verificadas).
- **Capacidad declarada:** permisos del usuario del host, inspección de comandos orientativa, sin barrera técnica propia, portabilidad no demostrada, descubrimiento de skills en vivo sin confirmar.
- **Funcionamiento observado:** ninguno en T02 — los pilotos no invocaron OpenCode ni su descubrimiento de skills (L8-03).
- **Compatibilidad efectivamente probada:** ninguna (sin segunda herramienta; DR-13 sin decidir).
- **Conclusión:** **sigue Experimental**; O-17 no se cierra; no se declara compatibilidad ni capacidad no probada.

### Límites generales

Cinco casos sintéticos, un único ejecutor, propietarios ficticios con respuestas guionizadas, sin red, sin instalación, sin proyectos reales y sin herramienta OpenCode en vivo. La evidencia sirve para detectar fricción y probar la aplicación del sistema a casos controlados; **no** es certificación, no valida umbrales ni dominios, no cierra O-08/O-17/DR-13 y no declara estabilidad.

---

## Ajustes derivados

Ninguno **aplicado** en este turno. Quedan como propuestas (decisión del propietario) las de la tabla de fricción observada: F8-01 (nota de versión en Fase 9), F8-02 (revisión de redacción CORE en Fase 9), F8-03 (nota de estados parciales), F8-04 (ejemplo de línea base sin Git), F8-05 (aclarar L2-04 sin Git), F8-06 (frontera de investigación), F8-07 (reconciliar D3 y ejemplo 4; prioritario), F8-08 (aclarar D1) y F8-09 (mantener). Cualquier cambio en reglas sigue el proceso K-1 y no se hace sin evidencia adicional y decisión expresa.

**Addendum (Fase 9, 2026-12-31):** las decisiones sobre F8-07, F8-08, CORE-04/05/06 y las fricciones atendidas se registran en [ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md); las propuestas y la evidencia originales de este registro no se alteran.

---

## Trazabilidad

- Decisión de la fase: [ADR-0014](../decisions/0014-pilotos-controlados-y-friccion.md).
- Reglas y documentos citados: `CORE-*` y `L2-*`/`L3-*` en [core/core-rules.md](../core/core-rules.md) y [core/maturity-model.md](../core/maturity-model.md); modelo documental en [core/documentation-system.md](../core/documentation-system.md); dominios en [dominios/README.md](../dominios/README.md); contrato y adaptador en [guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md) y [guides/opencode.md](../guides/opencode.md); skills en [skills/standard-project-init/SKILL.md](../skills/standard-project-init/SKILL.md) y [skills/standard-project-adopt/SKILL.md](../skills/standard-project-adopt/SKILL.md); checklist en [validation/checklist.md](checklist.md); workflow en [workflows/VALIDATE.md](../workflows/VALIDATE.md).
- Precedente de registro: [validation/pilotos-skills-2026-12-29.md](pilotos-skills-2026-12-29.md).
- Trazabilidad viva actualizada en [decisions/traceability.md](../decisions/traceability.md). Sin identificadores normativos nuevos; sin cambios de `VERSION` (sigue `0.1.0`); sin tags, commits, push ni publicación.
