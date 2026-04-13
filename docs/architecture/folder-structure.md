# Estructura de carpetas

## Estructura vigente relevante

```text
src/
  app/
    routes/
  features/
    tasks/
      components/
      constants/
      hooks/
      reducer/
      pages/
      spec/
    notes/
      components/
      constants/
      pages/
      spec/
    theme/
      components/
      context/
      hooks/
      spec/
  shared/
    components/
    constants/
    hooks/
```

## Reglas
- Cada feature debe documentarse dentro de su propia carpeta spec.
- Las reglas transversales viven en specs/global.
- Las reglas de arquitectura y uso de IA viven en docs.
- No crear carpetas tecnicas nuevas sin justificarlo en arquitectura.