# HU-04: Agregar productos al carrito

**Como** usuario de LePetitDep,  
**quiero** seleccionar productos del menú y agregarlos al carrito indicando sus cantidades,  
**para** preparar mi pedido antes de confirmarlo.

## Criterios de aceptación

### Escenario 1: Agregar un producto al carrito
**Dado** que estoy visualizando el menú  
**Y** existe un producto disponible  
**Cuando** selecciono el producto y una cantidad válida  
**Y** elijo agregarlo al carrito  
**Entonces** el producto debe aparecer en el carrito  
**Y** debe mostrarse la cantidad seleccionada.

### Escenario 2: Agregar varios productos
**Dado** que tengo productos en el menú disponibles  
**Cuando** agrego dos o más productos al carrito  
**Entonces** el carrito debe mostrar todos los productos seleccionados  
**Y** sus respectivas cantidades y precios.

### Escenario 3: Modificar la cantidad de un producto
**Dado** que tengo un producto agregado al carrito  
**Cuando** modifico su cantidad a un valor válido  
**Entonces** el carrito debe actualizar la cantidad  
**Y** recalcular el subtotal correspondiente.

### Escenario 4: Intentar agregar una cantidad no válida
**Dado** que estoy seleccionando un producto  
**Cuando** ingreso una cantidad vacía, igual a cero o negativa  
**Entonces** el sistema debe impedir que esa cantidad se agregue al carrito  
**Y** debe solicitar una cantidad válida.
