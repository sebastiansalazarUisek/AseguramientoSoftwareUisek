# HU-03: Exploración del menú

**Como** usuario de LePetitDep,  
**quiero** explorar el menú de cafés y productos de panadería,  
**para** conocer las opciones disponibles, sus precios y descripciones antes de elegir.

## Criterios de aceptación

### Escenario 1: Visualización del menú
**Dado** que ingreso a la sección del menú  
**Cuando** el sistema carga los productos disponibles  
**Entonces** debe mostrar el listado de cafés y productos de panadería.

### Escenario 2: Consulta de información de un producto
**Dado** que estoy visualizando el menú  
**Cuando** consulto un producto  
**Entonces** el sistema debe mostrar su nombre, precio y descripción.

### Escenario 3: Menú sin productos disponibles
**Dado** que ingreso a la sección del menú  
**Y** no existen productos disponibles para mostrar  
**Cuando** el sistema carga la sección  
**Entonces** debe informar que no hay productos disponibles.
