# Fase 01 — PR/FAQ (Working Backwards)

## Objetivo

Definir el producto desde el final: escribir el comunicado de prensa del día del lanzamiento como si el producto ya existiera, más un FAQ que responda las preguntas difíciles. Es el documento de visión contra el que se valida todo lo demás.

## Cómo conducir la fase

1. Lee `00-descubrimiento/notas.md`.
2. **Redacta tú un primer borrador completo** del PR usando `plantillas/prfaq.md` — no entrevistes desde cero; el material ya está en las notas. Un borrador concreto que el usuario corrija produce mejores respuestas que preguntas abstractas.
3. Preséntale el PR y pídele que marque: qué le suena falso, qué falta, qué sobra.
4. Itera hasta que el usuario diga "así lo quiero" (normalmente 2-3 rondas).
5. Después construye el FAQ: propón las preguntas, responde las que puedas desde las notas, y entrevista al usuario SOLO para las que no.

## Reglas del PR (menos de 1 página)

- Estructura: titular → subtítulo → párrafo del problema → párrafo de la solución → cita del creador → cita de un usuario ficticio → cómo empezar.
- Lenguaje de cliente, cero jerga técnica interna. Si aparece "arquitectura", "backend" o un nombre de framework en el PR, está mal.
- El titular debe pasar esta prueba: ¿un usuario del target lo leería y diría "eso lo quiero"?
- Anti-patrones: superlativos vacíos ("revolucionario", "el mejor"), listas de features en vez de beneficios, describir el cómo en vez del qué.

## Reglas del FAQ (máximo 5 páginas)

Debe incluir al menos estas preguntas, más las específicas del producto:

**Del cliente (externas):**
- ¿Quién es exactamente el usuario y qué hace hoy sin esto?
- ¿Qué hace el producto, en una lista de capacidades concretas?
- ¿Qué NO hace? (límites explícitos)
- ¿Cuánto cuesta / cómo se distribuye / cómo se instala?
- ¿Por qué usaría esto en vez de <alternativa principal>?

**Internas (las difíciles — aquí está el valor del ejercicio):**
- ¿Qué es lo más difícil de construir y por qué creemos que podemos?
- ¿Cuáles son las 3 razones más probables por las que esto fracasaría?
- ¿Qué tendría que ser verdad para que valga la pena? ¿Cómo sabremos si lo es?
- ¿Qué decisiones estamos posponiendo a propósito?

No dejes respuestas complacientes en las preguntas internas. Si una respuesta es "confiamos en que saldrá bien", devuélvela al usuario hasta tener una respuesta honesta o registrarla como riesgo asumido.

## Artefacto de salida

`01-prfaq/prfaq.md` (usa `plantillas/prfaq.md`).

## Criterios de cierre

- [ ] El PR cabe en una página y no contiene jerga técnica.
- [ ] El FAQ responde todas las preguntas obligatorias.
- [ ] Las 3 razones de fracaso están escritas y son específicas.
- [ ] El usuario aprobó el documento completo.

Al cerrar: actualiza state.json y avanza a `02-shaping`.
