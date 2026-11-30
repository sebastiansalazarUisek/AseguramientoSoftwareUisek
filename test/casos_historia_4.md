# Casos de prueba - HU-04: Agregar productos al carrito

## TC-007: Agregar un producto con cantidad válida al carrito

- **ID del caso de prueba:** TC-007
- **Título breve:** Agregar producto al carrito
- **Objetivo:** Validar que un usuario pueda agregar al carrito un producto disponible con una cantidad válida.
- **Precondiciones:**
  - El usuario se encuentra visualizando el menú.
  - Existe al menos un producto disponible.
- **Datos de prueba:**
  - Producto: Café americano (producto de prueba disponible).
  - Cantidad: `2`
- **Pasos:**
  1. Ingresar a la sección del menú.
  2. Seleccionar el producto Café americano.
  3. Ingresar la cantidad `2`.
  4. Seleccionar la opción para agregar al carrito.
  5. Abrir o consultar el carrito.
- **Resultado esperado:**
  - El producto aparece en el carrito.
  - El carrito muestra la cantidad seleccionada (`2`).
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del carrito con el producto y la cantidad.

## TC-008: Rechazo de cantidad no válida al agregar un producto

- **ID del caso de prueba:** TC-008
- **Título breve:** Impedir agregar producto con cantidad cero
- **Objetivo:** Validar que el sistema impida agregar un producto al carrito cuando la cantidad ingresada sea cero.
- **Precondiciones:**
  - El usuario se encuentra visualizando el menú.
  - Existe al menos un producto disponible.
- **Datos de prueba:**
  - Producto: Café americano (producto de prueba disponible).
  - Cantidad: `0`
- **Pasos:**
  1. Ingresar a la sección del menú.
  2. Seleccionar el producto Café americano.
  3. Ingresar la cantidad `0`.
  4. Seleccionar la opción para agregar al carrito.
  5. Consultar el carrito y el mensaje mostrado por el sistema.
- **Resultado esperado:**
  - El sistema impide agregar el producto con cantidad cero.
  - El sistema solicita ingresar una cantidad válida.
  - El producto no se agrega al carrito con esa cantidad.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del mensaje de validación y del carrito sin el producto agregado por esta operación.
