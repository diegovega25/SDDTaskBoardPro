# Feature: Tasks

## 1. Objetivo
Permitir al usuario gestionar una lista simple de tareas en memoria desde la pagina principal.

## 2. Alcance
Incluye alta de tareas, listado, filtros por texto y estado, cambio de estado completada o pendiente, borrado y estadisticas.
No incluye persistencia, edicion inline, reordenamiento ni sincronizacion con backend.

## 3. Entradas
- taskText: texto de la tarea en el formulario.
- searchText: texto para filtrar tareas.
- statusFilter: all, pending o completed.
- click en Agregar.
- click en Completar.
- click en Eliminar.

## 4. Salidas
- agrega una tarea al inicio de la lista.
- recalcula estadisticas.
- muestra la lista filtrada.
- actualiza el estado completed de una tarea.
- elimina una tarea existente.

## 5. Reglas de negocio
- Una tarea vacia tras trim no se agrega.
- La tarea creada usa un id basado en Date.now().
- La tarea creada inicia con completed en false.
- Las tareas nuevas se insertan al principio.
- El filtro de texto compara title en minusculas.
- El filtro de estado usa TASK_STATUS.ALL, TASK_STATUS.PENDING y TASK_STATUS.COMPLETED.
- Si el filtro es all, se muestran todas las tareas que coinciden con el texto.
- Si el filtro es completed, se muestran solo tareas completadas.
- Si el filtro es pending, se muestran solo tareas no completadas.

## 6. Estados
- lista vacia.
- lista con tareas.
- lista filtrada con resultados.
- lista filtrada sin resultados.

## 7. Errores
- No hay mensajes de error visuales en la implementacion actual.
- Si la tarea esta vacia, la accion de alta se ignora.

## 8. UI esperada
- titulo del tablero.
- formulario con label e input para tarea.
- boton Agregar.
- buscador por texto.
- selector de estado.
- bloque de estadisticas con total, completadas y pendientes.
- lista de tareas o mensaje vacio.
- botones Completar y Eliminar por tarea.

## 9. Accesibilidad
- El input principal tiene label asociado mediante id generado con useId.
- Los botones tienen texto visible.
- La UI usa elementos nativos de lista, botones e inputs.

## 10. Restricciones tecnicas
- React con JavaScript.
- Estado principal con useReducer y estado auxiliar con useState.
- Estadisticas derivadas mediante useTaskStats.
- Imports con alias @.
- No existe persistencia.

## 11. Dependencias
- reducer/task.reducer.js
- reducer/task-action-types.js
- constants/task.constants.js
- constants/task-ui.constants.js
- hooks/useTaskStats.js
- shared/constants/html-tags.constants.js

## 12. Contratos externos
- Ninguno a nivel de API.
- La feature se renderiza en la ruta / a traves de HomePage.

## 13. Casos de aceptacion
- Caso 1: agregar una tarea valida.
- Caso 2: intentar agregar una tarea vacia.
- Caso 3: filtrar por texto.
- Caso 4: filtrar por estado completed o pending.
- Caso 5: completar una tarea.
- Caso 6: eliminar una tarea.

## 14. Casos fuera de alcance
- Editar titulo de tarea.
- Persistir tareas.
- Sincronizar tareas con backend.
- Ordenar manualmente la lista.

## 15. Notas de implementacion
- HomePage envuelve TaskBoard con ThemeProvider y define el document.title.