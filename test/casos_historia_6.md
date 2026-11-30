# Casos de prueba - HU-06: Historial de pedidos

## TC-011: Consulta del historial con pedidos registrados

- **ID del caso de prueba:** TC-011
- **Título breve:** Visualizar historial de pedidos
- **Objetivo:** Validar que un usuario autenticado pueda consultar las órdenes que ha realizado anteriormente.
- **Precondiciones:**
  - Existe una cuenta registrada en LePetitDep.
  - El usuario inició sesión.
  - La cuenta tiene al menos un pedido registrado previamente.
- **Datos de prueba:**
  - Usuario: `usuario.qa@example.com`
  - Cuenta con al menos un pedido registrado.
- **Pasos:**
  1. Iniciar sesión con la cuenta de prueba.
  2. Ingresar a la sección de historial de pedidos.
  3. Revisar las órdenes mostradas.
  4. Verificar que se presente la información disponible de cada pedido.
- **Resultado esperado:**
  - El sistema muestra las órdenes anteriores asociadas a la cuenta autenticada.
  - Se presenta la información disponible de cada pedido.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura del historial. Ocultar datos personales que no sean necesarios para la evidencia.

## TC-012: Solicitud de inicio de sesión al acceder al historial sin autenticación

- **ID del caso de prueba:** TC-012
- **Título breve:** Bloquear acceso al historial sin iniciar sesión
- **Objetivo:** Validar que el sistema solicite iniciar sesión cuando un visitante intenta acceder al historial de pedidos sin estar autenticado.
- **Precondiciones:**
  - Existe una cuenta registrada en LePetitDep.
  - No hay una sesión iniciada en el navegador.
- **Datos de prueba:**
  - Estado de sesión: usuario no autenticado.
  - Sección solicitada: historial de pedidos.
- **Pasos:**
  1. Cerrar la sesión activa, si existe.
  2. Intentar ingresar a la sección de historial de pedidos.
  3. Observar la respuesta del sistema.
- **Resultado esperado:**
  - El sistema no permite consultar el historial.
  - El sistema solicita que el usuario inicie sesión antes de consultar la información.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Adjuntar captura de la solicitud de inicio de sesión o de la redirección presentada.
