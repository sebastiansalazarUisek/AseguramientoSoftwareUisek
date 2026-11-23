# HU-06: Historial de pedidos

**Como** usuario registrado de LePetitDep,  
**quiero** consultar mis pedidos anteriores,  
**para** revisar las órdenes que he realizado.

## Criterios de aceptación

### Escenario 1: Consultar historial con pedidos registrados
**Dado** que inicié sesión en mi cuenta  
**Y** he realizado pedidos anteriormente  
**Cuando** ingreso a la sección de historial de pedidos  
**Entonces** el sistema debe mostrar mis órdenes anteriores  
**Y** presentar la información disponible de cada pedido.

### Escenario 2: Consultar el detalle de un pedido anterior
**Dado** que estoy visualizando mi historial de pedidos  
**Y** existe al menos un pedido registrado  
**Cuando** selecciono una orden  
**Entonces** el sistema debe mostrar el detalle disponible de esa orden.

### Escenario 3: Consultar historial sin pedidos
**Dado** que inicié sesión en mi cuenta  
**Y** todavía no he realizado pedidos  
**Cuando** ingreso a la sección de historial  
**Entonces** el sistema debe informar que aún no tengo pedidos registrados.

### Escenario 4: Acceso al historial sin iniciar sesión
**Dado** que no he iniciado sesión  
**Cuando** intento acceder al historial de pedidos  
**Entonces** el sistema debe solicitar que inicie sesión antes de consultar la información.
