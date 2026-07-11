# EJECUTAR — <Nombre del producto>

> Instrucciones para la IA que construirá este producto. Este documento es tu punto de entrada; no necesitas ningún contexto previo.

## Qué vas a construir

<Resumen de 5-8 líneas del producto: qué es, para quién, cuál es la capacidad central. Extraído del PR/FAQ.>

Visión completa: `01-prfaq/prfaq.md` (léelo una vez al empezar).

## Reglas

1. Lee `03-constitucion/constitucion.md` ANTES de cualquier trabajo. Sus artículos aplican a toda decisión y ganan sobre cualquier otro documento del plan.
2. La fuente de verdad del comportamiento es la spec de cada pieza (`04-especificaciones/`). Ante ambigüedad: spec > este documento > tu criterio. Si la spec calla, detente y pregunta al usuario.
3. No construyas nada que no esté en una tarea. Si detectas trabajo faltante, propón agregar la tarea; no la ejecutes por iniciativa propia.

## Cómo trabajar

En cada sesión:

1. Lee `05-plan/manifest.json`. Identifica la primera fase no completada cuyas dependencias estén completadas.
2. Lee la `spec.md` de esa fase y su `tasks.json`.
3. Toma la primera tarea `pendiente` cuyas dependencias estén `completada`. Márcala `en_progreso`.
4. Ejecútala. Corre su `verificacion`. Solo si pasa, márcala `completada`. Si falla y no puedes resolverla dentro de la tarea, márcala `bloqueada` con la razón en `notas` y repórtalo.
5. Actualiza el estado en `tasks.json` DESPUÉS de cada tarea, no al final de la sesión.
6. Cuando todas las tareas de la fase estén completadas, verifica los `criterios_aceptacion` de la fase en el manifest, marca la fase `completada` y reporta al usuario un resumen antes de continuar con la siguiente.

## Registro de progreso

- El estado vive en `05-plan/manifest.json` (fases) y en cada `tasks.json` (tareas). Manténlos siempre fieles a la realidad: son la memoria entre sesiones.
- Decisiones tomadas durante la ejecución que no estaban en el plan: regístralas en `05-plan/decisiones-tecnicas.md` con fecha y razón.

## Entorno

<Rutas, repositorio destino, herramientas requeridas, credenciales necesarias (nunca sus valores), comandos de setup. Completar en fase 06.>

## Comienza

Ejecuta el flujo de "Cómo trabajar" ahora, empezando por el paso 1.
