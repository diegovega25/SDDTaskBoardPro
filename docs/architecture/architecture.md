# Arquitectura del proyecto

## Principios
- El proyecto usa arquitectura feature-based dentro de src/features.
- Cada feature encapsula componentes, constantes y logica propia.
- Shared concentra piezas reutilizables entre multiples features.
- App contiene el enrutado principal.
- Las specs son el contrato vivo del comportamiento.

## Modulos actuales
- tasks: tablero principal de tareas con alta, filtro, toggle, borrado y estadisticas.
- notes: tablero simple de notas en memoria.
- theme: estado de tema claro/oscuro para la pagina Home.
- shared: navbar, rutas, tags HTML y hooks comunes.

## Reglas tecnicas actuales
- Stack: React con JavaScript y Vite.
- Enrutado: react-router-dom.
- Alias de imports: @ apunta a src.
- Estado local: useState, useReducer, useMemo, useCallback y context.
- Persistencia: no existe persistencia ni backend en la version actual.

## Limites entre capas
- components: UI y coordinacion de eventos.
- hooks: logica reusable de UI o calculo derivado.
- reducer: transiciones puras de estado de tareas.
- constants: textos, rutas y valores reutilizables.
- context: contratos de estado compartido para theme.

## Regla de cambio futuro
Si cambia el comportamiento de una feature, primero debe cambiar su spec y luego su implementacion.