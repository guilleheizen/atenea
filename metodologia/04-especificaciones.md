# Fase 04 — Especificaciones

## Objetivo

Escribir la spec de cada pieza apostada: el QUÉ y el POR QUÉ en detalle suficiente para que una IA la implemente sin adivinar, pero sin decidir el CÓMO (eso es la fase 05). La spec es la fuente de verdad: ante cualquier duda durante la ejecución, gana la spec.

## Cómo conducir la fase

1. Trabaja pitch por pitch, en el orden de `02-shaping/apuestas.md` (primero las piezas del ciclo 1).
2. Para cada pitch, redacta un borrador de spec con `plantillas/spec.md`, expandiendo el pitch con lo que sabes del PR/FAQ y descubrimiento.
3. Entrevista al usuario SOLO sobre los huecos: comportamientos ambiguos, casos borde, prioridades entre criterios.
4. Presenta cada spec completa para aprobación antes de pasar a la siguiente.

## Qué contiene una spec (ver plantilla)

- **Resumen**: qué es la pieza y a qué pitch responde.
- **Historias de usuario**: "Como <usuario>, quiero <acción> para <beneficio>". Cada historia con sus **criterios de aceptación** en formato verificable (Dado / Cuando / Entonces, o checklist observable).
- **Comportamientos clave**: flujo principal paso a paso + qué pasa en los caminos tristes (errores, datos inválidos, interrupciones).
- **Casos borde**: los rabbit holes del pitch convertidos en decisiones concretas ("si X, entonces Y"), no en advertencias.
- **Fuera de alcance**: los no-gos del pitch, más lo que surja.
- **Dependencias**: de otras piezas, de servicios externos, de decisiones pendientes.

## Reglas

- **Verificable o no existe.** Cada criterio de aceptación debe poder comprobarse observando el producto ("el archivo generado es JSON válido con los campos a, b, c"), no opinando ("es intuitivo").
- **Sin tecnología, salvo restricción real.** "Se guarda el progreso" sí; "se guarda en SQLite" solo si la constitución o una restricción lo obliga.
- **Autocontenida.** La IA ejecutora leerá esta spec sin acceso a la conversación. Nada de "como acordamos" o referencias a charlas.
- **Los casos borde se deciden aquí**, no se delegan a la IA ejecutora. Si el usuario no sabe qué hacer en un caso, propón un default sensato y regístralo como decisión.

## Artefactos de salida

- `04-especificaciones/spec-<slug-pieza>.md` — una por pitch apostado.

Las piezas de la "nevera" NO se especifican.

## Criterios de cierre

- [ ] Toda pieza apostada tiene spec aprobada.
- [ ] Cada historia tiene al menos un criterio de aceptación verificable.
- [ ] Cada rabbit hole del pitch quedó resuelto como decisión en la spec (o registrado como pendiente explícito con default).
- [ ] Ninguna spec referencia la conversación ni depende de contexto externo.
- [ ] El usuario aprobó todas las specs.

Al cerrar: actualiza state.json y avanza a `05-plan-tecnico`.
