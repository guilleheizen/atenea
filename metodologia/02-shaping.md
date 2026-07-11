# Fase 02 — Shaping y apuestas (Shape Up)

## Objetivo

Convertir la visión del PR/FAQ en piezas de trabajo acotadas (pitches) y decidir cuáles se construyen y en qué orden (apuestas). Esta fase es la protección contra el scope infinito.

## Cómo conducir la fase

### Paso 1 — Inventario de capacidades

1. Extrae del PR/FAQ la lista de capacidades del producto (lo que "hace").
2. Preséntala al usuario y complétenla juntos. Cada capacidad en una línea: verbo + objeto ("generar reporte de gastos", "revisar código automáticamente").
3. Clasifica cada una: **núcleo** (sin esto el producto no existe), **importante** (v1 la necesita), **deseable** (puede esperar).

### Paso 2 — Pitch por pieza

Para cada capacidad núcleo e importante, escribe un pitch con `plantillas/pitch.md`. Los 5 ingredientes de Shape Up:

1. **Problema** — el caso de uso específico que ataca, con un ejemplo concreto.
2. **Apetito** — cuánto tiempo MERECE esta pieza (no cuánto tomaría). Usa unidades honestas para el equipo real: días o semanas. El apetito es un techo: si no cabe, se recorta la solución.
3. **Solución** — esbozo de la solución con la concreción justa: qué elementos tiene, cómo fluye el usuario. Sin detalles de implementación finos.
4. **Rabbit holes** — dónde puede hundirse quien lo construya: casos borde traicioneros, integraciones inciertas, decisiones técnicas sin resolver. Sé específico; este es el ingrediente que más valor aporta a una IA ejecutora.
5. **No-gos** — qué explícitamente NO incluye esta pieza aunque sea tentador.

Redacta tú los borradores desde el PR/FAQ y las notas; entrevista solo para huecos y para validar apetitos.

### Paso 3 — La mesa de apuestas

1. Presenta todos los pitches en una tabla: pieza, apetito, dependencias entre sí.
2. **Regla fija: la primera apuesta es siempre el esqueleto que camina** — la combinación mínima de piezas que produce algo usable de punta a punta, aunque sea feo y limitado. Propónsela al usuario.
3. Ordena el resto en ciclos de apuestas. Cada ciclo agrupa pitches cuyo apetito sumado cabe en 1-2 semanas de trabajo del equipo real (ajusta a las restricciones registradas en descubrimiento).
4. Las capacidades **deseables** van a una lista de "nevera" explícita: existen, no se apuestan.

## Artefactos de salida

- `02-shaping/inventario.md` — capacidades clasificadas + nevera.
- `02-shaping/pitches/<slug-pieza>.md` — un pitch por pieza (plantilla `plantillas/pitch.md`).
- `02-shaping/apuestas.md` — ciclos ordenados: qué piezas, en qué orden, con qué apetito total y por qué ese orden.

## Criterios de cierre

- [ ] Toda capacidad núcleo/importante tiene pitch con los 5 ingredientes completos.
- [ ] Ningún pitch tiene el apetito vacío o "lo que tome".
- [ ] Todo pitch tiene al menos un rabbit hole y un no-go reales (si no los tiene, no se pensó lo suficiente).
- [ ] El ciclo 1 es un esqueleto que camina y el usuario lo confirmó.
- [ ] El usuario aprobó `apuestas.md`.

Al cerrar: actualiza state.json y avanza a `03-constitucion`.
