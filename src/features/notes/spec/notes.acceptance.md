# Acceptance Criteria: Notes

## Escenario 1: alta exitosa
**Dado** que el usuario escribe una nota no vacia
**Cuando** presiona Add note
**Entonces** la nota se agrega al inicio de la lista
**Y** el campo de texto vuelve a vaciarse

## Escenario 2: alta invalida
**Dado** que el campo de nota esta vacio o solo contiene espacios
**Cuando** el usuario intenta agregar la nota
**Entonces** no se agrega ningun item nuevo
**Y** no se muestra error visual adicional

## Escenario 3: estado vacio
**Dado** que todavia no existen notas
**Cuando** se renderiza el tablero
**Entonces** se muestra el mensaje There are no notes yet

## Escenario 4: listado con contenido
**Dado** que existen notas cargadas en memoria
**Cuando** se renderiza el tablero
**Entonces** se muestra una lista con el texto de cada nota