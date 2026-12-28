<!--
Plantilla de ADR/MADR ligera — MVP-05 (v0.1)
Plantilla de apoyo: no crea obligaciones nuevas. Formato ligero de ADR; se usa cuando hay decisiones significativas (L1 recomendado; L2 obligatorio para decisiones significativas; L3 obligatorio, según L2-03/L3-01).

Cómo usarla:
1. Copia este archivo a docs/adr/NNNN-title.md o al registro versionado equivalente y renómbralo con un número secuencial y un título breve.
2. Sustituye los marcadores <...> por la decisión real. No inventes decisiones, fechas ni alternativas.
3. Elimina este comentario y las notas de uso al copiar la plantilla.
4. Si ya hay varios ADR, mantén un índice breve en docs/adr/README.md.
5. Un ADR aceptado no se reescribe: si cambia la decisión, crea un ADR nuevo y actualiza en el anterior el estado y la referencia al que lo reemplaza.
6. El ADR registra la decisión y sus consecuencias; no repite el diagrama completo de arquitectura ni el historial del CHANGELOG.

Los campos Fecha, Estado, Contexto, Opciones consideradas, Decisión y Consecuencias son el contenido mínimo de un ADR; Referencias es opcional. Si un campo no aplica, indícalo brevemente en lugar de dejarlo vacío.
-->

# ADR-NNNN — <Título breve de la decisión>

- **Fecha:** <YYYY-MM-DD>
- **Estado:** <propuesta | aceptada | reemplazada por ADR-NNNN | obsoleta>
- **Referencias:** <enlaces a reglas, ADRs relacionados, evidencia o contexto; opcional>

## Contexto

<Describe el problema, las fuerzas y las restricciones que motivan la decisión.>

## Opciones consideradas

- **Opción A:** <descripción breve, ventajas e inconvenientes.>
- **Opción B:** <descripción breve, ventajas e inconvenientes.>
- <Añade o elimina opciones según corresponda.>

## Decisión

<Describe de forma concreta qué se decide.>

## Consecuencias

<Consecuencias positivas, negativas y riesgos; seguimiento necesario y qué revisar si cambia el contexto.>
