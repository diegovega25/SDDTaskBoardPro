# Acceptance Criteria: Tasks

## Escenario 1: alta exitosa
**Dado** que el usuario escribe un titulo no vacio
**Cuando** presiona Agregar
**Entonces** la tarea se agrega al inicio de la lista
**Y** el campo de texto vuelve a vaciarse

## Escenario 2: alta invalida
**Dado** que el campo de tarea esta vacio o solo contiene espacios
**Cuando** el usuario intenta agregar la tarea
**Entonces** no se agrega ningun item nuevo
**Y** no se muestra error visual adicional

## Escenario 3: filtro por texto
**Dado** que existen varias tareas
**Cuando** el usuario escribe texto en el buscador
**Entonces** solo se muestran las tareas cuyo titulo coincide sin distinguir mayusculas

## Escenario 4: filtro por estado
**Dado** que existen tareas completadas y pendientes
**Cuando** el usuario selecciona completed o pending
**Entonces** la lista muestra solo las tareas del estado seleccionado

## Escenario 5: toggle de tarea
**Dado** una tarea existente
**Cuando** el usuario presiona Completar
**Entonces** el estado completed de esa tarea cambia
**Y** las estadisticas se recalculan

## Escenario 6: eliminacion
**Dado** una tarea existente
**Cuando** el usuario presiona Eliminar
**Entonces** la tarea desaparece de la lista
**Y** las estadisticas se recalculan

## Escenario 7: estado vacio
**Dado** que no hay tareas visibles en la lista
**Cuando** se renderiza el listado
**Entonces** se muestra el mensaje No hay tareas registradas