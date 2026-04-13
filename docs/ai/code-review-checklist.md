# Checklist de revision SDD

## Consistencia funcional
- [ ] El cambio implementa exactamente lo que dice la spec.
- [ ] No aparecen comportamientos nuevos sin documentar.
- [ ] Acceptance cubre los flujos principales y el caso vacio.

## Arquitectura
- [ ] El cambio respeta la organizacion por feature.
- [ ] No se agregaron dependencias innecesarias entre features.
- [ ] Shared no absorbio logica que pertenece a una sola feature.

## Calidad de implementacion
- [ ] Los nombres son claros y consistentes.
- [ ] No se agregaron strings duplicados evitables.
- [ ] Los hooks y reducers mantienen responsabilidades acotadas.
- [ ] Los cambios no introducen deuda tecnica innecesaria.

## Riesgos
- [ ] Se revisaron rutas y navegacion.
- [ ] Se revisaron estados vacios, filtros y toggles.
- [ ] Se evaluo si hace falta ajustar pruebas o agregar nuevas.