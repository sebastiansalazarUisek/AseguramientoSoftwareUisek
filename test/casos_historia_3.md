# Casos de prueba - HU-03: Exploración del menú

## TC-005: Visualización del menú de productos

- **ID del caso de prueba:** TC-005
- **Título breve:** Visualización del menú con productos disponibles
- **Objetivo:** Validar que la sección del menú muestre el listado de cafés y productos de panadería disponibles.
- **Precondiciones:**
  - Existen productos disponibles registrados para mostrarse en el menú.
  - El usuario puede ingresar a la sección del menú.
- **Datos de prueba:**
  - Catálogo de prueba con al menos un café y un producto de panadería disponibles.
- **Pasos:**
  1. Ingresar a LePetitDep.
  2. Abrir la sección del menú.
  3. Esperar a que el sistema cargue los productos.
  4. Revisar el listado presentado.
- **Resultado esperado:**
  - El sistema muestra el listado de cafés y productos de panadería disponibles.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del menú cargado.

## TC-006: Mensaje cuando no existen productos disponibles

- **ID del caso de prueba:** TC-006
- **Título breve:** Menú sin productos disponibles
- **Objetivo:** Validar que el sistema informe al usuario cuando no existan productos disponibles para mostrar.
- **Precondiciones:**
  - El catálogo de prueba no contiene productos disponibles.
  - El usuario puede ingresar a la sección del menú.
- **Datos de prueba:**
  - Catálogo sin productos disponibles.
- **Pasos:**
  1. Configurar o disponer de un catálogo sin productos disponibles en el ambiente de prueba.
  2. Ingresar a LePetitDep.
  3. Abrir la sección del menú.
  4. Esperar a que el sistema cargue la sección.
- **Resultado esperado:**
  - El sistema informa que no hay productos disponibles.
  - No presenta productos como si estuvieran disponibles.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del mensaje de menú vacío. La configuración del catálogo debe realizarse en el ambiente de pruebas.
