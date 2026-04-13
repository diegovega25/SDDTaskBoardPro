# UI Rules Spec

## 1. Objetivo
Definir reglas de UI y comportamiento visible compartidas por la aplicacion actual.

## 2. Reglas
- La navegacion principal debe exponer al menos Home y Notes.
- Cada pagina debe mostrar un encabezado o titulo identificable.
- Cuando una lista este vacia, debe existir un mensaje vacio explicito.
- Los botones accionables deben tener texto visible.
- Los formularios actuales operan en memoria y responden de forma inmediata sin estados de loading.

## 3. Reglas de accesibilidad vigentes
- La navbar debe tener aria-label descriptivo.
- Los botones deben ser operables con el comportamiento nativo del navegador.
- Cuando exista label visible en formularios, debe estar asociada al input correspondiente.

## 4. Decisiones pendientes
- Homogeneizar accesibilidad de campos simples que hoy dependen solo de placeholder.
- Definir estilos visuales esperados para light y dark.