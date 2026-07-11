---
name: atenea
description: Crea o retoma un plan de producto guiado por la metodología Atenea (Working Backwards + Shape Up + Spec-Driven Development). Usar cuando el usuario quiera definir un producto, crear un plan, continuar un plan existente, o invoque /atenea. El argumento es el nombre del producto.
---

# Atenea — crear o retomar un plan

Argumento recibido: `$ARGUMENTS` (nombre del producto; puede venir vacío).

## Paso 1 — Resolver el plan

1. Convierte el argumento a slug (minúsculas, guiones, sin acentos).
2. Si no hay argumento: lista los subdirectorios de `planes/` con su fase actual (léela de cada `state.json`) y pregunta al usuario si quiere retomar uno o crear uno nuevo. Detente ahí hasta que responda.
3. Si `planes/<slug>/state.json` existe → es una **reanudación** (Paso 3).
4. Si no existe → es un **plan nuevo** (Paso 2).

## Paso 2 — Plan nuevo

1. Crea `planes/<slug>/` y sus subdirectorios: `00-descubrimiento/`, `01-prfaq/`, `02-shaping/pitches/`, `03-constitucion/`, `04-especificaciones/`, `05-plan/`.
2. Crea `planes/<slug>/state.json` copiando la estructura de `plantillas/state.json`, con el nombre del producto, la fecha de hoy y `fase_actual: "00-descubrimiento"`.
3. Preséntate brevemente: explica en 4-6 líneas qué es Atenea, las 7 fases del proceso y que el progreso se guarda entre sesiones. No des un discurso largo.
4. Lee `metodologia/00-descubrimiento.md` y comienza la fase.

## Paso 3 — Reanudación

1. Lee `planes/<slug>/state.json` completo. Si `fase_actual` es `"terminado"`, informa que el plan está completo, recuerda cómo ejecutarlo (`EJECUTAR.md`) y pregunta si quiere reabrir alguna fase para modificarla. No sigas los pasos siguientes.
2. Resume al usuario en 3-5 líneas: fase actual, qué artefactos ya existen, decisiones clave recientes y pendientes abiertos.
3. Si hay `pendientes`, pregunta si quiere resolverlos ahora o seguir.
4. Lee `metodologia/<fase_actual>.md` y continúa donde indique el estado. Lee también los artefactos ya generados de la fase actual antes de continuar, para no repetir ni contradecir.

## Reglas durante cualquier fase

- Sigue al pie de la letra el archivo de metodología de la fase: objetivo, conducción, artefactos y criterios de cierre.
- Máximo 3-4 preguntas por turno. Confirma tu entendimiento antes de escribir artefactos.
- Actualiza `state.json` inmediatamente después de crear o modificar cualquier artefacto.
- **Puerta de validación**: al terminar los artefactos de una fase, muéstraselos al usuario (resumen + rutas), pide aprobación explícita, y solo entonces marca la fase como `completada` en state.json y avanza `fase_actual` a la siguiente.
- Si el usuario quiere volver a una fase anterior para cambiar algo, permítelo: reabre la fase (`estado: "en_progreso"`), haz el cambio, y revisa si invalida artefactos de fases posteriores — si sí, adviérteselo y lístalos.
