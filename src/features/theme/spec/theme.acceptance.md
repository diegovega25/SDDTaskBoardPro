# Acceptance Criteria: Theme

## Escenario 1: estado inicial
**Dado** que el usuario entra a Home
**Cuando** se renderiza la pagina
**Entonces** el tema inicial es light
**Y** el boton muestra Tema actual: light

## Escenario 2: cambio a dark
**Dado** que el tema actual es light
**Cuando** el usuario presiona el boton de toggle
**Entonces** el tema cambia a dark
**Y** el boton muestra Tema actual: dark

## Escenario 3: retorno a light
**Dado** que el tema actual es dark
**Cuando** el usuario presiona nuevamente el boton de toggle
**Entonces** el tema cambia a light

## Escenario 4: uso fuera del provider
**Dado** que un componente usa useTheme sin ThemeProvider
**Cuando** se ejecuta el hook
**Entonces** se lanza un error explicito