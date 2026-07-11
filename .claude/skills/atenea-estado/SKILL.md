---
name: atenea-estado
description: Muestra el progreso de un plan de producto Atenea (o de todos los planes). Usar cuando el usuario pregunte cómo va un plan, qué falta, en qué fase está, o invoque /atenea-estado.
---

# Atenea — estado de los planes

Argumento recibido: `$ARGUMENTS` (nombre del producto; puede venir vacío).

## Si hay argumento

1. Lee `planes/<slug>/state.json`.
2. Reporta en formato compacto:
   - Producto, fecha de creación y última actualización.
   - Tabla de las 7 fases con su estado (pendiente / en_progreso / completada) y artefactos generados.
   - Fase actual y qué falta para cerrarla (según los criterios de `metodologia/<fase_actual>.md`).
   - Pendientes abiertos y últimas 3 decisiones registradas.
3. Cierra indicando el comando para continuar: `/atenea <nombre>`.

## Si no hay argumento

1. Lista todos los subdirectorios de `planes/` que contengan `state.json`.
2. Para cada uno muestra una línea: nombre, fase actual, fases completadas (ej. `3/7`), última actualización.
3. Si no hay ningún plan, dilo y sugiere `/atenea <nombre>` para crear el primero.

No modifiques ningún archivo en esta skill: es solo lectura.
