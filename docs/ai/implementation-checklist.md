# Checklist de implementacion SDD

## Antes de programar
- [ ] Lei la spec de la feature.
- [ ] Lei acceptance y change-log de la feature.
- [ ] Revise reglas globales relacionadas.
- [ ] Entendi el alcance y el fuera de alcance.
- [ ] Identifique dependencias compartidas.

## Si el cambio es funcional
- [ ] Actualice primero la spec.
- [ ] Actualice acceptance criteria.
- [ ] Agregue una entrada al change-log.

## Durante la implementacion
- [ ] Mantengo separadas UI, estado, constantes y logica.
- [ ] Reutilizo shared solo cuando es transversal.
- [ ] Evito imports entre internos de features diferentes.
- [ ] Mantengo textos tecnicos y de UI en constants cuando ya existe ese patron.

## Antes de cerrar
- [ ] El codigo cumple la spec actual.
- [ ] Los casos vacios siguen cubiertos.
- [ ] No rompo rutas ni contratos existentes.
- [ ] La implementacion y la documentacion quedaron sincronizadas.