# ADR-0010 — Dominios, tecnologías y encaje provisional de CORE-05/CORE-06

- **Fecha:** 2026-12-30
- **Estado:** aceptada solo para la taxonomía experimental de dominios, la separación dominio/tecnología/contexto y el encaje provisional de `CORE-05`/`CORE-06` con plazo en la Fase 8 de pilotos o el cierre 0.2.0 de la Fase 9. No valida empíricamente dominios ni crea obligaciones nuevas.
- **Referencias:** `dominios/README.md`; `core/README.md`; `core/core-rules.md`; `profiles/`; `guides/mapa-taller-y-esqueleto.md`; `decisions/traceability.md`.

## Contexto

La Fase 1 fijó las zonas con nombre y dejó Dominios reservada; la Fase 2 aportó un mapa orientativo del taller. Los perfiles existentes (`PY`, `DCK`, `PG`, `SQL`) son tecnológicos y opt-in, no dominios. `CORE-05` y `CORE-06` están redactados en términos de código, linter, tests y regresión, pero no hay proyectos reales ni pilotos de dominio que permitan justificar perfiles completos ni trasladar obligaciones sin cambiar su alcance. Hace falta una taxonomía mínima que separe dominio, tecnología y contexto sin crear burocracia ni IDs nuevos.

## Decisión

1. **Taxonomía experimental:** admitir cinco dominios experimentales (Software; Web; Documentación y formación; Hardware y dispositivos físicos; Infraestructura y automatización) con ficha breve en `dominios/`, sin perfil completo, sin obligaciones propias y sin plantilla de dominio por ahora. `Cliente` es contexto transversal; `Datos/IA` es especialización dentro de Software cuando exista código, pipeline o modelo; `Contenido` genérico queda descartado como dominio.
2. **Separación dominio/tecnología/contexto:** el dominio describe la naturaleza del trabajo; la tecnología es opt-in y vive en `profiles/`; el contexto transversal afecta sin ser dominio. Un dominio no activa tecnologías ni se crean perfiles dominio+tecnología.
3. **Estados de madurez de dominio:** Experimental, Probado, Estable y Deprecado se definen en `dominios/README.md` sin confundirlos con los niveles L1/L2/L3 del proyecto. Todos los dominios admitidos permanecen Experimentales; sin proyecto real o piloto no hay perfil completo.
4. **CORE-05 y CORE-06 provisionales:** permanecen en `core/core-rules.md` con texto, identificador, alcance, evidencia y referencias intactos. Se añade solo una nota de encaje; la ficha Software los enlaza sin copiarlos. Su traslado o deprecación con correspondencia en un futuro perfil del dominio Software se decidirá a más tardar en la Fase 8 de pilotos o en el cierre 0.2.0 de la Fase 9, con ADR y evidencia. No se crean IDs nuevos ahora.
5. **Perfiles tecnológicos intactos:** `profiles/python.md`, `profiles/docker.md`, `profiles/postgresql.md` y `profiles/sql-server.md` no se reescriben y siguen siendo opt-in.
6. **Referencias mínimas:** solo se actualizan `core/README.md` (zona Dominios y enlace), `README.md` (fila en el mapa y mención), `guides/mapa-taller-y-esqueleto.md` (referencia breve), `decisions/README.md`, `decisions/traceability.md` y `CHANGELOG.md`, sin copiar fichas ni modelo.

## Fuera de esta decisión

- No valida empíricamente ningún dominio, no declara ninguno Probado o Estable y no adelanta pilotos.
- No crea reglas, obligaciones de checklist, perfiles de dominio, plantillas de dominio ni identificadores nuevos.
- No modifica el texto, identificador ni alcance de `CORE-01`…`CORE-10`, `L2-*`, `L3-*`, `PY-*`, `DCK-*`, `PG-*` ni `SQL-*`.
- No diseña el modelo de riesgo universal (Fase 4), ni Skills, checklist completo, contrato multiagente, adaptadores de agentes, plantillas generales, instaladores o automatizaciones.
- No autoriza migración física de proyectos, ni cambios en `VERSION`, tags, publicación, commit o push.

## Consecuencias

- Positivas: existe una distinción explícita entre dominio, tecnología y contexto; los dominios se documentan sin perfiles prematuros; `CORE-05`/`CORE-06` tienen encaje y plazo trazables sin cambio silencioso; los perfiles tecnológicos conservan su independencia opt-in.
- Negativas / deuda: los cinco dominios son fichas experimentales sin evidencia real; `CORE-05`/`CORE-06` siguen provisionales en el núcleo universal y su traslado futuro afectará a varios documentos; la falta de proyectos o pilotos mantiene pendiente la validación empírica.
- Seguimiento: revisar dominios y encaje de `CORE-05`/`CORE-06` a más tardar en la Fase 8 de pilotos o en el cierre 0.2.0 de la Fase 9; cualquier regla nueva o cambio de alcance seguirá el proceso K-1 y SemVer.
