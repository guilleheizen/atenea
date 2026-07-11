# Fase 05 — Plan técnico

## Objetivo

Convertir las specs en un plan ejecutable por una IA: fases ordenadas por dependencias, cada una con su spec técnica y sus tareas atómicas con verificación. Este es el único lugar donde se decide el CÓMO.

## Cómo conducir la fase

### Paso 1 — Decisiones técnicas transversales

Antes de partir en fases, resuelve con el usuario las decisiones que afectan a todo: stack y lenguajes, estructura del repositorio del producto, herramientas de prueba, formato de distribución. Respeta la constitución; registra cada decisión con su razón en `05-plan/decisiones-tecnicas.md`. Si el usuario no tiene opinión, propón la opción más simple que cumpla las specs y márcala como reversible o no.

### Paso 2 — Partir en fases

1. Parte el trabajo en fases donde **cada fase termina con algo verificable funcionando** — nunca una fase "modelos de datos" que no se pueda ejercitar.
2. La fase 1 es el esqueleto que camina definido en las apuestas.
3. Ordena por dependencias reales. Anota qué fases podrían ejecutarse en paralelo.
4. Registra todo en `05-plan/manifest.json` (usa `plantillas/manifest.json`): id, nombre, objetivo, dependencias, criterios de aceptación de la fase, estado.

### Paso 3 — Spec técnica y tareas por fase

Para cada fase crea `05-plan/fase-N/`:

- **`spec.md`** — el cómo de esta fase: componentes a crear/modificar, decisiones técnicas locales, qué specs de producto (fase 04) implementa y en qué parte. Referencia las specs por ruta, no las copies.
- **`tasks.json`** (usa `plantillas/tasks.json`) — tareas atómicas. Reglas de granularidad:
  - Una tarea = una sesión corta de trabajo de una IA (aprox. 30-90 min humanos). Si necesitas párrafos para describirla, pártela.
  - Cada tarea tiene: `id`, `titulo`, `descripcion` (autocontenida), `dependencias` (ids), `verificacion` (comando a correr o comprobación observable — obligatorio, nunca vacío), `estado`.
  - Las tareas de prueba no van al final de la fase: cada tarea de construcción incluye su verificación, y la fase cierra con una tarea de verificación de punta a punta.
  - Ordena las tareas para respetar dependencias.

Trabaja fase por fase y muestra el resultado al usuario en resumen (no le pidas leer cada task). Detalle completo solo si lo pide.

## Reglas

- Toda tarea debe ser trazable: ¿qué spec de producto y qué artículo de la constitución le aplican? Si una tarea no responde a ninguna spec, sobra.
- La verificación de una tarea la debe poder ejecutar la IA ejecutora sin ayuda (comando, script, o inspección de archivo con criterio explícito).
- No planifiques más allá de lo apostado: las piezas de la nevera no tienen fases.

## Artefactos de salida

- `05-plan/decisiones-tecnicas.md`
- `05-plan/manifest.json`
- `05-plan/fase-N/spec.md` + `05-plan/fase-N/tasks.json` por cada fase.

## Criterios de cierre

- [ ] `manifest.json` es JSON válido y toda fase tiene objetivo, dependencias y criterios de aceptación.
- [ ] La fase 1 produce un esqueleto que camina.
- [ ] Ninguna tarea tiene `verificacion` vacía.
- [ ] Las dependencias entre tareas y entre fases no tienen ciclos.
- [ ] El usuario aprobó el plan (a nivel de fases y muestreo de tareas).

Al cerrar: actualiza state.json y avanza a `06-entrega`.
