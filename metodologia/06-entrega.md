# Fase 06 — Entrega

## Objetivo

Verificar que el plan está completo y coherente, y producir `EJECUTAR.md`: el punto de entrada para la IA que construirá el producto en sesiones futuras, posiblemente sin ningún contexto de esta conversación.

## Cómo conducir la fase

### Paso 1 — Revisión de completitud (crítico de completitud)

Ejecuta esta auditoría sobre todos los artefactos del plan y reporta los hallazgos al usuario:

- **Trazabilidad hacia arriba**: toma 5 tareas al azar de distintas fases → ¿cada una se conecta con una spec y la spec con un pitch? Lo que no traza, sobra o falta definición.
- **Trazabilidad hacia abajo**: toma cada capacidad núcleo del inventario → ¿tiene pitch, spec y tareas? Lo que no llega a tareas, no se va a construir.
- **Huecos clásicos**: ¿hay tareas de configuración inicial del repo/entorno? ¿de manejo de errores? ¿la distribución/instalación del producto tiene fase? ¿los pendientes de state.json quedaron resueltos o explícitamente aceptados?
- **Coherencia**: ¿alguna spec contradice la constitución? ¿algún no-go reaparece como tarea?
- **JSON válido**: valida `manifest.json`, todos los `tasks.json` y `state.json`.

Corrige lo encontrado (con aprobación del usuario si cambia decisiones) antes de seguir.

### Paso 2 — Generar EJECUTAR.md

Crea `planes/<slug>/EJECUTAR.md` desde `plantillas/EJECUTAR.md`, completando lo específico del producto. Este documento debe permitir que una IA sin contexto: entienda qué construir, en qué orden, con qué reglas, y cómo registrar su progreso.

### Paso 3 — Cierre

1. Presenta al usuario el resumen final: mapa de artefactos, número de fases y tareas, apetito total estimado.
2. Marca `06-entrega` como completada y `fase_actual: "terminado"` en state.json.
3. Indica el siguiente paso: abrir una sesión de Claude Code en el repositorio del producto (o donde se vaya a construir) y darle la instrucción: *"Lee `<ruta-al-plan>/EJECUTAR.md` y comienza"*.

## Criterios de cierre

- [ ] La auditoría de completitud se ejecutó y sus hallazgos se resolvieron o aceptaron por escrito.
- [ ] Todos los JSON del plan validan.
- [ ] `EJECUTAR.md` existe y es autocontenido.
- [ ] El usuario dio la aprobación final del plan.
