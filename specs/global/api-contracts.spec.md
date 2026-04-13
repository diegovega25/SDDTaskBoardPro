# API Contracts Spec

## 1. Objetivo
Registrar contratos externos relevantes para la aplicacion actual.

## 2. Estado actual
- La aplicacion no consume APIs HTTP.
- La aplicacion no persiste datos en localStorage, sessionStorage ni backend.
- Todo el estado de tasks, notes y theme vive en memoria del cliente.

## 3. Contratos externos vigentes
- Rutas del navegador:
  - / para Home.
  - /notes para Notes.
- document.title en Home se establece en TaskBoard Hooks Lab.

## 4. Contratos pendientes
- Persistencia de tareas.
- Persistencia de notas.
- Persistencia del tema.
- Integraciones con backend.