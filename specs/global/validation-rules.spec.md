# Validation Rules Spec

## 1. Objetivo
Documentar las validaciones y restricciones funcionales compartidas por la version actual del proyecto.

## 2. Reglas actuales
- Tasks no agrega una tarea si el texto, luego de trim, queda vacio.
- Notes no agrega una nota si el texto, luego de trim, queda vacio.
- El filtro de texto de Tasks compara en minusculas.
- El filtro por estado de Tasks soporta all, pending y completed.
- Theme no requiere validaciones de entrada porque solo expone una accion toggle.

## 3. Respuesta ante entrada invalida
- En Tasks, una tarea vacia se ignora sin mostrar error visual.
- En Notes, una nota vacia se ignora sin mostrar error visual.

## 4. Casos no definidos aun
- Longitud maxima de tareas o notas.
- Mensajeria de error visible para entradas invalidas.
- Persistencia o sincronizacion de validaciones con backend.