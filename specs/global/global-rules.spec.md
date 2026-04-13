# Global Rules Spec

## 1. Objetivo
Definir reglas transversales para mantener el proyecto alineado con Spec-Driven Development.

## 2. Alcance
Incluye arquitectura, protocolo de cambios, rutas compartidas y reglas de dependencia entre features.
No incluye detalles internos de una feature particular.

## 3. Reglas globales
- Ningun cambio funcional se considera completo si no se leyo y valido la spec correspondiente.
- Si cambia el comportamiento, la spec debe actualizarse antes que el codigo.
- Cada feature debe mantener su propia carpeta spec.
- Shared solo puede contener elementos reutilizables por dos o mas features.
- Una feature no debe importar archivos internos de otra feature salvo por una API publica si algun dia se define.
- Las rutas compartidas deben centralizarse en shared/constants/routes.constants.js.
- Los textos reutilizables deben permanecer centralizados en archivos de constants cuando la feature ya use ese patron.

## 4. Dependencias compartidas actuales
- react-router-dom para navegacion.
- ThemeContext para el estado de tema en Home.
- useDocumentTitle para el titulo del documento en Home.

## 5. Protocolo obligatorio de cambios
1. Leer spec, acceptance y change-log.
2. Clasificar si el cambio es funcional, visual, tecnico o refactor.
3. Actualizar spec primero si cambia comportamiento.
4. Cambiar implementacion.
5. Auditar consistencia entre spec y codigo.
6. Ajustar pruebas si aplica.