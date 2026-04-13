# Feature: Theme

## 1. Objetivo
Permitir alternar entre light y dark en la pagina Home mediante un contexto local.

## 2. Alcance
Incluye ThemeProvider, hook useTheme y boton ThemeToggle dentro de Home.
No incluye persistencia, estilos globales garantizados fuera de Home ni preferencia por sistema operativo.

## 3. Entradas
- click en el boton de toggle.

## 4. Salidas
- alterna el valor theme entre light y dark.
- actualiza el texto visible del boton.
- aplica el valor de theme como className sobre el contenedor principal de Home.

## 5. Reglas de negocio
- El tema inicial es light.
- Cada click alterna entre light y dark.
- El estado del tema vive en memoria dentro de ThemeProvider.
- useTheme debe usarse dentro de ThemeProvider.

## 6. Estados
- light.
- dark.

## 7. Errores
- Si useTheme se usa fuera de ThemeProvider, lanza el error useTheme debe usarse dentro de ThemeProvider.

## 8. UI esperada
- boton visible con el texto Tema actual: seguido del valor del tema.
- contenedor principal de Home con className light o dark.

## 9. Accesibilidad
- El cambio de tema se acciona mediante un boton nativo.
- El texto del boton comunica el estado actual.

## 10. Restricciones tecnicas
- React con JavaScript.
- Context API para estado compartido del tema.
- Sin persistencia en storage.
- Alcance actual limitado a HomePage.

## 11. Dependencias
- context/ThemeContext.jsx
- context/ThemeProvider.jsx
- hooks/useTheme.js
- components/ThemeToggle.jsx

## 12. Contratos externos
- Ninguno a nivel de API.
- Interactua con el layout de HomePage mediante className del contenedor principal.

## 13. Casos de aceptacion
- Caso 1: render inicial en light.
- Caso 2: click de toggle cambia a dark.
- Caso 3: segundo click vuelve a light.
- Caso 4: uso invalido de useTheme fuera del provider.

## 14. Casos fuera de alcance
- Persistir preferencia del tema.
- Detectar preferencia del sistema.
- Aplicar el tema a la ruta Notes y a toda la app de forma global.

## 15. Notas de implementacion
- HomePage envuelve AppContent con ThemeProvider.