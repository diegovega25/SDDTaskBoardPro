# Convenciones de nombres

## Componentes y hooks
- Componentes React en PascalCase con extension .jsx.
- Hooks en formato useNombre.js.
- Providers y contexts en PascalCase.

## Constantes y reducers
- Archivos de constantes con sufijo .constants.js.
- Tipos de accion en archivos separados cuando la feature usa reducer.
- Los nombres de constantes se escriben en MAYUSCULAS con guion bajo.

## Specs
- Cada feature usa tres archivos base:
  - feature.spec.md
  - feature.acceptance.md
  - feature.change-log.md
- Las reglas globales usan el sufijo .spec.md dentro de specs/global.

## Imports
- Preferir imports con alias @ desde src.
- Evitar rutas relativas largas entre niveles profundos.