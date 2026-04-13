# Reglas de negocio del producto

## Navegacion
- La aplicacion tiene dos rutas visibles: Home y Notes.
- El acceso a rutas se realiza desde la navbar principal.

## Tasks
- El usuario puede agregar tareas solo si el texto no esta vacio tras aplicar trim.
- Las tareas nuevas se agregan al inicio de la lista.
- El usuario puede marcar una tarea como completada o pendiente.
- El usuario puede eliminar tareas.
- El usuario puede filtrar por texto y por estado.
- Las estadisticas muestran total, completadas y pendientes.

## Notes
- El usuario puede agregar notas solo si el texto no esta vacio tras aplicar trim.
- Las notas nuevas se agregan al inicio de la lista.
- Si no hay notas, se muestra un estado vacio.

## Theme
- En Home existe un toggle que alterna entre light y dark.
- El estado del tema es local a la sesion en memoria.
- El tema actual se expresa como className sobre el contenedor principal de Home.

## Restricciones actuales del producto
- No hay backend.
- No hay persistencia local.
- No hay autenticacion.
- No hay edicion de tareas o notas.