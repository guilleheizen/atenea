# Fase 03 — Constitución

## Objetivo

Escribir los principios no negociables del proyecto: las reglas que la IA ejecutora debe cumplir en TODA decisión, sin importar la fase o la tarea. Es el documento anti-drift por excelencia (concepto tomado de la "constitution" de GitHub Spec Kit).

## Cómo conducir la fase

1. Lee el PR/FAQ (secciones de riesgos y no-hace) y los no-gos de los pitches: muchas reglas ya están implícitas ahí.
2. Redacta un borrador con `plantillas/constitucion.md` cubriendo las categorías de abajo.
3. Revisa con el usuario artículo por artículo. Cada artículo debe pasar la prueba: **"¿estaría dispuesto a rechazar trabajo terminado por violar esto?"** Si la respuesta es no, no es constitucional: bájalo a preferencia o elimínalo.
4. Mantenla corta: 7-15 artículos. Una constitución de 40 reglas no la respeta nadie, ni una IA.

## Categorías a cubrir

- **Producto**: qué nunca debe dejar de ser cierto (ej. "funciona sin conexión", "un usuario nuevo llega a valor en menos de 5 minutos").
- **Técnica**: stack obligado o vetado, plataformas soportadas, dependencias permitidas (ej. "solo dependencias con licencia MIT/Apache", "nada de servicios pagos en el núcleo").
- **Calidad**: qué significa "terminado" (ej. "toda pieza tiene al menos una prueba automatizada que la ejercita de punta a punta", "ningún warning del linter en main").
- **Seguridad y datos**: secretos, datos de usuario, permisos (ej. "ningún secreto en el repositorio", "no se envían datos del usuario a terceros").
- **Proceso para la IA ejecutora**: reglas de conducta (ej. "si una tarea contradice la spec, detenerse y reportar en vez de improvisar", "cada tarea termina con su verificación ejecutada, no asumida").

## Formato de cada artículo

Numerado, imperativo, verificable:

> **A3. Toda pieza nueva incluye una prueba de punta a punta.** Una tarea no se marca completada si su verificación no se ejecutó con éxito.

Anti-patrones: aspiraciones vagas ("el código debe ser limpio"), reglas duplicadas con las specs, reglas de implementación fina (eso va en el plan técnico).

## Artefacto de salida

`03-constitucion/constitucion.md` (usa `plantillas/constitucion.md`).

## Criterios de cierre

- [ ] Entre 7 y 15 artículos, todos numerados y verificables.
- [ ] Las 5 categorías están cubiertas (o su ausencia está justificada por escrito).
- [ ] Cada artículo pasó la prueba de "rechazaría trabajo por esto".
- [ ] El usuario aprobó el documento.

Al cerrar: actualiza state.json y avanza a `04-especificaciones`.
