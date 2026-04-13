# Reglas para IA

## Obligatorio antes de programar
1. Leer la spec de la feature involucrada.
2. Leer las reglas globales relacionadas en specs/global.
3. Revisar la arquitectura del proyecto en docs/architecture/architecture.md.
4. No inventar requisitos faltantes.
5. Si falta información, marcarla como decision pendiente antes de cambiar codigo.

## Orden obligatorio de cambio
1. Actualizar spec si cambia el comportamiento.
2. Actualizar acceptance criteria si cambia el flujo visible.
3. Agregar entrada al change-log de la feature.
4. Ajustar implementacion.
5. Comparar codigo contra spec.
6. Ajustar pruebas si existen o si se agregan en el cambio.

## Reglas de implementacion
- Mantener arquitectura feature-based.
- Usar el alias @ para imports desde src cuando aplique.
- No introducir magic strings si ya existe una capa de constants.
- Mantener la UI separada de reducers, hooks y constantes.
- No hacer imports profundos entre features.
- Shared solo debe contener piezas realmente reutilizables.
- Mantener cambios pequenos y alineados con la spec.

## Reglas de revision
- Verificar si el cambio rompe una ruta o un contrato compartido.
- Verificar si el cambio altera textos de UI centralizados en constants.
- Verificar estados vacios, filtros y comportamiento de botones.
- Verificar consistencia entre la spec y la implementacion real.
- Si la spec no cubre un caso, dejarlo explicito como pendiente.

## Archivos que deben leerse primero segun el tipo de cambio
- Cambio en tasks: src/features/tasks/spec/tasks.spec.md, src/features/tasks/spec/tasks.acceptance.md y src/features/tasks/spec/tasks.change-log.md.
- Cambio en notes: src/features/notes/spec/notes.spec.md, src/features/notes/spec/notes.acceptance.md y src/features/notes/spec/notes.change-log.md.
- Cambio en theme: src/features/theme/spec/theme.spec.md, src/features/theme/spec/theme.acceptance.md y src/features/theme/spec/theme.change-log.md.
- Cambio transversal: specs/global/*.md y docs/architecture/*.md.