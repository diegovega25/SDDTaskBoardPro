# Feature: Notes

## 1. Objetivo
Permitir capturar notas rapidas en memoria desde la ruta /notes.

## 2. Alcance
Incluye alta de notas, listado simple y estado vacio.
No incluye edicion, borrado, busqueda, categorias ni persistencia.

## 3. Entradas
- noteText: texto de la nota.
- click en Add note.

## 4. Salidas
- agrega una nota al inicio de la lista.
- muestra el listado de notas actuales.
- muestra un estado vacio cuando no hay notas.

## 5. Reglas de negocio
- Una nota vacia tras trim no se agrega.
- La nota creada usa un id basado en Date.now().
- Las notas nuevas se insertan al inicio.
- El listado muestra solo el texto de cada nota.

## 6. Estados
- sin notas.
- con notas.

## 7. Errores
- No hay mensajes de error visuales en la implementacion actual.
- Si la nota esta vacia, la accion de alta se ignora.

## 8. UI esperada
- titulo de pagina Notes.
- titulo del tablero Quick Notes.
- input de texto.
- boton Add note.
- mensaje vacio o lista de notas.

## 9. Accesibilidad
- La feature usa elementos nativos de input, boton y lista.
- El input actual depende de placeholder como guia visible.

## 10. Restricciones tecnicas
- React con JavaScript.
- Estado local con useState.
- Sin persistencia.
- Sin hooks o servicios adicionales en la implementacion actual.

## 11. Dependencias
- constants/notes-ui.constants.js
- shared/constants/html-tags.constants.js

## 12. Contratos externos
- Ninguno a nivel de API.
- La feature se renderiza en la ruta /notes.

## 13. Casos de aceptacion
- Caso 1: agregar una nota valida.
- Caso 2: intentar agregar una nota vacia.
- Caso 3: mostrar estado vacio cuando no hay notas.

## 14. Casos fuera de alcance
- Editar una nota.
- Eliminar una nota.
- Persistir notas.
- Buscar o filtrar notas.

## 15. Notas de implementacion
- NotesPage envuelve NotesBoard y agrega el titulo de seccion.