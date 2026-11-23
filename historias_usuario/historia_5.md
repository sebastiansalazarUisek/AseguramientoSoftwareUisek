# HU-05: Realizar pedido

**Como** usuario de LePetitDep,  
**quiero** confirmar los productos de mi carrito y completar el proceso de pedido,  
**para** solicitar café y productos de panadería para recoger en el local.

## Criterios de aceptación

### Escenario 1: Confirmación exitosa del pedido
**Dado** que tengo al menos un producto en el carrito  
**Cuando** reviso el resumen y confirmo el pedido  
**Y** selecciono el método de pago simulado disponible  
**Entonces** el sistema debe registrar el pedido  
**Y** mostrar una confirmación con el número de orden.

### Escenario 2: Visualización del resumen antes de confirmar
**Dado** que tengo productos agregados al carrito  
**Cuando** accedo al proceso de confirmación  
**Entonces** el sistema debe mostrar los productos, cantidades y precios  
**Y** el total del pedido antes de finalizarlo.

### Escenario 3: Intento de realizar un pedido con el carrito vacío
**Dado** que mi carrito no contiene productos  
**Cuando** intento confirmar un pedido  
**Entonces** el sistema debe impedir la operación  
**Y** informar que debo agregar al menos un producto.

### Escenario 4: Selección del método de pago simulado
**Dado** que tengo productos en el carrito y estoy confirmando el pedido  
**Cuando** selecciono el método de pago simulado  
**Y** completo la confirmación  
**Entonces** el sistema debe procesar la simulación  
**Y** mostrar el resultado de la operación junto con el número de orden si fue exitosa.
