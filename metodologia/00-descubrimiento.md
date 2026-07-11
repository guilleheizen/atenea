# Fase 00 — Descubrimiento

## Objetivo

Entender la idea cruda del usuario lo suficiente como para poder escribir un PR/FAQ en la siguiente fase. Al cerrar esta fase debes poder responder en 3 frases: **qué** es el producto, **para quién** es, y **por qué** vale la pena hacerlo.

## Cómo conducir la fase

Es una entrevista, no un formulario. Adapta el orden al flujo de la conversación y sáltate lo que el usuario ya haya contado. Cubre estas áreas:

### 1. El problema
- ¿Qué problema resuelve? ¿A quién le duele y qué tan seguido?
- ¿Cómo lo resuelve la gente hoy (competencia, workarounds, "no lo resuelven")?
- ¿Por qué ahora? ¿Qué cambió para que este sea el momento?

### 2. El usuario
- ¿Quién es el usuario concreto? (Pide un ejemplo real: una persona, un equipo, él mismo.)
- ¿El usuario y el cliente (quien paga/decide) son la misma persona?

### 3. La solución imaginada
- ¿Cómo se imagina el producto? Que lo describa en sus palabras, sin filtrar.
- ¿Cuál es LA capacidad central, la única cosa que si no funciona el producto no existe?

### 4. Éxito y restricciones
- ¿Cómo se ve el éxito en 6-12 meses? (Concreto: usuarios, ingresos, uso propio, aprendizaje.)
- Restricciones: tiempo disponible, presupuesto, habilidades del equipo, tecnologías obligadas o vetadas.
- ¿Quién va a construir esto? (¿Solo el usuario con una IA? ¿Un equipo?) — esto define el tono del plan final.

### 5. Instinto de alcance
- Pregunta directa: "Si solo pudieras tener UNA parte funcionando en un mes, ¿cuál sería?"
- ¿Qué explícitamente NO quiere que sea este producto?

## Técnica

- Máximo 3-4 preguntas por turno; agrupa por área.
- Desafía respuestas vagas UNA vez ("todos los desarrolladores" no es un usuario; "que sea fácil de usar" no es una capacidad). Si el usuario sostiene su respuesta, regístrala y sigue.
- Reformula lo entendido cada 2-3 turnos para validar.
- Lo que quede sin respuesta clara va a `pendientes` en state.json, no bloquea la fase.

## Artefacto de salida

`00-descubrimiento/notas.md` con esta estructura:

```markdown
# Descubrimiento — <producto>

## En tres frases
<qué / para quién / por qué>

## El problema
## El usuario
## La solución imaginada
## Capacidad central
## Éxito en 6-12 meses
## Restricciones
## Fuera de alcance (instinto inicial)
## Preguntas abiertas
```

## Criterios de cierre

- [ ] "En tres frases" está escrito y el usuario lo aprobó textualmente.
- [ ] Hay al menos un usuario concreto identificado (no una categoría abstracta).
- [ ] La capacidad central está identificada.
- [ ] Las restricciones de tiempo/equipo están registradas.
- [ ] El usuario aprobó `notas.md`.

Al cerrar: marca la fase `completada` en state.json, avanza `fase_actual` a `01-prfaq` y lee `metodologia/01-prfaq.md`.
