# Ejemplos universales y contraejemplos

**Estado:** guía orientativa de la Fase 7 (R01 T02, 2026-12-31); **no crea obligaciones ni IDs nuevos**. Los datos son ficticios. Los niveles son ilustrativos según [core/maturity-model.md](../core/maturity-model.md) vigente; la fuente decide en cada proyecto real. Los dominios son orientativos ([dominios/README.md](../dominios/README.md)) y los perfiles son opt-in ([profiles/](../profiles/)).

**Para qué sirve:** mostrar aplicaciones distintas del estándar sin imponer documentación, herramientas, tecnologías ni procesos. Cada ejemplo indica qué se necesita, qué evidencia lo demuestra y qué se deja fuera a propósito. Los recorridos operativos están en las skills y en [guides/mapa-taller-y-esqueleto.md](mapa-taller-y-esqueleto.md).

---

## 1. Software — API personal con usuarios autenticados

1. **Naturaleza:** servicio de software (API HTTP) con base de datos.
2. **Contexto y objetivo:** gestión personal de reservas con autenticación, correo y datos personales básicos; varios frentes de uso.
3. **Dominio aplicable:** software (orientativo).
4. **Nivel y justificación:** L2; sin dimensión alta; datos personales básicos, exposición media y mantenimiento medio.
5. **Documentación necesaria:** README (entrada); registro único de estado y siguiente paso; `AGENTS.md` si hay agentes; ADR breve para decisiones significativas; guía de configuración si aplica; CHANGELOG si hay releases. Sin índice documental ni runbooks (serían L3).
6. **Tecnologías activadas:** `PY` + `PG`, y `DCK` solo si se usan contenedores.
7. **Evidencia:** tests deterministas y comando de verificación; `docker compose config` si hay `DCK`; copia y restauración de la base probada; `.env.example` sin secretos; checklist con estados y evidencia.
8. **Qué se deja fuera:** CI obligatoria (recomendada, no obligatoria); estado duplicado; índice documental L3; un ADR por cada cambio; runbooks sin operación real; Docker si no se usa.
9. **Siguiente paso:** registrar nivel y estado en el registro único; decidir si CI aporta; revisar L3 si crece la exposición o los datos.

## 2. Documentación y formación con Cliente — curso breve

1. **Naturaleza:** documentación y formación (curso y materiales) entregable a un cliente.
2. **Contexto y objetivo:** curso breve de dos sesiones en carpeta compartida, sin Git ni código; material del cliente y fecha de entrega.
3. **Dominio aplicable:** documentación y formación; contexto transversal `Cliente`.
4. **Nivel y justificación:** L2 por combinación de dimensiones medias y contexto `Cliente` (modula D1/D2/D3/D6; no es dimensión nueva).
5. **Documentación necesaria:** entrada localizable (guía de uso); guion; materiales y ejercicios; registro único de estado y siguiente paso (en la entrada o en un registro acordado, sin imponer `docs/state.md`); exenciones si las hay. Sin ADR ni CHANGELOG.
6. **Tecnologías activadas:** ninguna; sin perfil.
7. **Evidencia:** revisión con fecha; fuentes citadas; ejercicios comprobados; aceptación del cliente registrada; plazos y confidencialidad reflejados en el registro.
8. **Qué se deja fuera:** Git, CI, Docker, tests, `docs/state.md` si no se acuerda, ADR, carpetas vacías y archivo antes de cerrar el encargo.
9. **Siguiente paso:** copia fechada como checkpoint antes de tocar; entrega y cierre.

## 3. Hardware con infraestructura — nodo Raspberry Pi con sensor

1. **Naturaleza:** dispositivo físico más automatización y servicio.
2. **Contexto y objetivo:** sensor en Raspberry Pi que mide y envía datos a un servidor propio; uso personal; retomar tras meses.
3. **Dominios aplicables:** hardware y dispositivos + infraestructura y automatización.
4. **Nivel y justificación:** L2; mantenimiento medio, operación sin SLA y sin datos personales; sin dimensión alta. Las modificaciones físicas (soldadura, taladro, corte) son irreversibles → aprobación humana explícita registrada.
5. **Documentación necesaria:** entrada breve (qué es, cómo se enciende, qué hacer si falla); registro único de estado y siguiente paso; procedimiento corto de montaje y recuperación (copia de imagen/configuración); aprobación registrada de modificaciones físicas. Sin `AGENTS.md` si no hay agentes.
6. **Tecnologías activadas:** ninguna ficha de perfil (ni Docker ni CI); si hay script, `CORE-05`/`CORE-06` solo por el código.
7. **Evidencia:** prueba funcional; registro de montaje (pasos, fotos); copia de imagen/configuración restaurada; comprobación del servicio y permisos; registro de ejecución.
8. **Qué se deja fuera:** Docker, CI, tests unitarios al firmware, runbooks anticipados, inventario exhaustivo y carpeta de perfiles.
9. **Siguiente paso:** prueba de recuperación y registro de estado.

## 4. Web con Cliente — web de cliente en CMS

1. **Naturaleza:** sitio web publicado para un cliente en un CMS o constructor.
2. **Contexto y objetivo:** web informativa con formularios y analítica; entrega a un cliente; dominio y hosting.
3. **Dominio aplicable:** web; contexto `Cliente`.
4. **Nivel y justificación:** L2; exposición media (D3 medio: formulario básico de contacto sin cuentas, pagos, datos sensibles ni contenido de usuarios) con suelo L2 por G-4, plazo y aceptación del cliente; sin dimensión alta.
5. **Documentación necesaria:** entrada con publicación, dominio, TLS y responsables; registro único de estado y siguiente paso; procedimiento de copia y restauración; aceptación del cliente. Sin ADR ni `AGENTS.md` si no hay agentes.
6. **Tecnologías activadas:** ninguna (ni `DCK` ni `PY`); el CMS no es perfil.
7. **Evidencia:** comprobación de enlaces; publicación, dominio y TLS verificados; copia restaurada; aceptación del cliente.
8. **Qué se deja fuera:** Git y CI si no aportan; tests unitarios; `docker compose`; un ADR por cada página; carpeta de cliente duplicada.
9. **Siguiente paso:** documentar accesos y responsable; copia inicial.

---

## 5. Contraejemplos: decisiones incorrectas

- **Exceso de documentación:** curso L1 con `docs/state.md`, un ADR por cada tema y CI configurada. La documentación se rige por [core/documentation-system.md](../core/documentation-system.md), no por un catálogo de software.
- **Tecnologías impuestas:** web en CMS a la que se exige `docker compose` y tests unitarios «por ser web». Los perfiles son opt-in y solo obligan si se usan.
- **Carpetas vacías:** `docs/` creado sin contenido, runbooks sin operación real o una carpeta de archivo antes de tener material que archivar.
- **Checklist con filas sin disparador:** marcar filas `DCK-*` como `Cumple` sin evidencia y `CORE-05` como `No aplica` sin motivo verificable. Sin disparador no hay fila; sin evidencia no hay `Cumple`.
- **Estados como escondite:** `Exento` sin aprobación cubriendo un `No cumple`; `Pendiente de evidencia` presentado como cumplimiento; `No aplica` usado por falta de acceso. Los estados se definen en [validation/checklist.md](../validation/checklist.md) §1.
- **Duplicar el estándar en el proyecto:** copiar las reglas CORE o la matriz de autonomía; se citan por ID o se remiten a [guides/contrato-de-agentes.md](contrato-de-agentes.md).
- **Suponer Git o CI:** exigir commits, ramas o pruebas a un curso o a un cambio de DNS manual; cada comprobación se activa por su disparador real.

---

**Límites:** esta guía ilustra, no prescribe. No sustituye las fuentes normativas, las fichas de dominio ni el checklist; no crea obligaciones, IDs ni plantillas. Su alcance está en [decisions/0013-checklist-plantillas-ejemplos-y-workflows.md](../decisions/0013-checklist-plantillas-ejemplos-y-workflows.md).
