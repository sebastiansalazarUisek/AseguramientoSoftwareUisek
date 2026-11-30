# Casos de prueba - HU-05: Realizar pedido

## TC-009: Confirmación exitosa de pedido con pago simulado

- **ID del caso de prueba:** TC-009
- **Título breve:** Confirmar pedido con productos en el carrito
- **Objetivo:** Validar que el sistema registre un pedido cuando el usuario confirma un carrito con al menos un producto y completa el método de pago simulado disponible.
- **Precondiciones:**
  - El usuario tiene al menos un producto en el carrito.
  - El producto agregado está disponible para el pedido.
  - El proceso de confirmación está habilitado.
- **Datos de prueba:**
  - Producto: Café americano (producto de prueba disponible).
  - Cantidad: `1`
  - Método de pago: método de pago simulado disponible en la aplicación.
- **Pasos:**
  1. Abrir el carrito que contiene al menos un producto.
  2. Acceder al proceso de confirmación.
  3. Revisar el resumen del pedido.
  4. Seleccionar el método de pago simulado disponible.
  5. Completar la confirmación del pedido.
- **Resultado esperado:**
  - El sistema procesa la simulación del pago.
  - El sistema registra el pedido.
  - El sistema muestra una confirmación con el número de orden.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de la confirmación y del número de orden generado.

## TC-010: Impedir la confirmación de un pedido con el carrito vacío

- **ID del caso de prueba:** TC-010
- **Título breve:** Rechazar pedido con carrito vacío
- **Objetivo:** Validar que el sistema impida confirmar un pedido cuando el carrito no contiene productos.
- **Precondiciones:**
  - El usuario tiene acceso al proceso de pedido.
  - El carrito no contiene productos.
- **Datos de prueba:**
  - Carrito: vacío.
- **Pasos:**
  1. Ingresar a LePetitDep.
  2. Verificar que el carrito no contenga productos.
  3. Acceder al proceso de confirmación o intentar confirmar el pedido.
  4. Observar la respuesta del sistema.
- **Resultado esperado:**
  - El sistema impide la operación.
  - El sistema informa que se debe agregar al menos un producto al carrito.
  - No se registra un pedido.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del mensaje y del carrito vacío.
