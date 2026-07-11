# Atenea 🦉

**Asistente de definición de planes de producto, diseñado para Claude Code.**

Atenea te guía desde una idea vaga hasta un plan de producto completo, ejecutable por una IA, combinando tres metodologías probadas:

| Metodología | Origen | Qué aporta |
|---|---|---|
| **Working Backwards (PR/FAQ)** | Amazon | Definir el producto desde la experiencia del cliente, antes de construir nada |
| **Shape Up** | Basecamp | Acotar el alcance: apetito, pitches, apuestas y protección contra el scope infinito |
| **Spec-Driven Development** | GitHub Spec Kit | Specs como fuente de verdad para que una IA ejecute sin desviarse |

## Qué obtienes

Una carpeta `planes/<tu-producto>/` con todos los artefactos de definición y un plan técnico por fases, listo para que una IA (Claude Code u otra) lo ejecute de 0 a 100:

```
planes/mi-producto/
├── state.json                  # Progreso: fase actual, decisiones, pendientes
├── 00-descubrimiento/notas.md  # La idea, aterrizada
├── 01-prfaq/prfaq.md           # Comunicado de prensa + FAQ (visión)
├── 02-shaping/                 # Pitches y apuestas (alcance)
├── 03-constitucion/            # Principios no negociables
├── 04-especificaciones/        # Specs por componente (el QUÉ)
├── 05-plan/                    # Plan técnico ejecutable (el CÓMO)
│   ├── manifest.json           #   fases, dependencias, estado
│   └── fase-N/                 #   spec.md + tasks.json por fase
└── EJECUTAR.md                 # Instrucciones de arranque para la IA ejecutora
```

## Requisitos

- [Claude Code](https://claude.com/claude-code) instalado.

## Cómo usarlo

```bash
git clone <url-de-este-repo> atenea
cd atenea
claude
```

Dentro de Claude Code:

```
/atenea mi-producto
```

Atenea te entrevistará fase por fase. Puedes cerrar la sesión cuando quieras: el progreso queda en `state.json` y la próxima vez que corras `/atenea mi-producto` continúa exactamente donde quedaste.

Comandos disponibles:

- `/atenea <nombre>` — crea un plan nuevo o retoma uno existente.
- `/atenea-estado [nombre]` — muestra el progreso de un plan (o de todos).

## Las fases

| Fase | Nombre | Pregunta que responde | Metodología |
|---|---|---|---|
| 00 | Descubrimiento | ¿Cuál es la idea, para quién y por qué? | Entrevista |
| 01 | PR/FAQ | ¿Cómo se ve el producto terminado y exitoso? | Working Backwards |
| 02 | Shaping | ¿Qué entra, qué no, y cuánto merece cada pieza? | Shape Up |
| 03 | Constitución | ¿Qué reglas no se negocian nunca? | SDD |
| 04 | Especificaciones | ¿Qué hace exactamente cada pieza? | SDD |
| 05 | Plan técnico | ¿En qué orden y con qué tareas se construye? | SDD |
| 06 | Entrega | ¿Está completo y listo para ejecutarse? | Revisión final |

Cada fase tiene una **puerta de validación**: Atenea no avanza a la siguiente hasta que apruebes los artefactos de la actual.

## Filosofía

1. **La spec es la fuente de verdad.** El problema de construir con IA no es la velocidad, es el *drift*: código plausible que resuelve el problema equivocado. Atenea ataca eso definiendo antes de construir.
2. **El apetito es un techo, no un estimado.** Si algo no cabe en el tiempo que merece, se recorta el alcance, no se estira el calendario.
3. **Esqueleto que camina primero.** La primera fase del plan siempre produce algo mínimo que funciona de punta a punta.
4. **Todo artefacto es un archivo versionable.** Markdown y JSON, nada encerrado en una herramienta.

## Tus planes y git

La carpeta `planes/` está pensada para que la versiones en tu propio fork o clon. Si prefieres mantener tus planes fuera del control de versiones, agrega `planes/*` a tu `.gitignore` local.
