# Casos de prueba - HU-01: Registro de usuario

## TC-001: Registro exitoso de usuario

- **ID del caso de prueba:** TC-001
- **Título breve:** Registro exitoso de usuario
- **Objetivo:** Validar que un visitante pueda crear una cuenta ingresando un correo electrónico válido y una contraseña.
- **Precondiciones:**
  - El usuario se encuentra en la pantalla de registro de LePetitDep.
  - El correo electrónico utilizado no está asociado a una cuenta existente.
- **Datos de prueba:**
  - Correo electrónico: `usuario.qa@example.com`
  - Contraseña: `CafeSeguro123`
- **Pasos:**
  1. Abrir la pantalla de registro.
  2. Ingresar `usuario.qa@example.com` en el campo de correo electrónico.
  3. Ingresar `CafeSeguro123` en el campo de contraseña.
  4. Enviar el formulario de registro.
- **Resultado esperado:**
  - El sistema crea la cuenta del usuario.
  - El sistema muestra una confirmación de registro exitoso.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Registrar captura de la confirmación y, si corresponde, evidencia de la cuenta creada.

## TC-002: Rechazo de registro con correo electrónico inválido

- **ID del caso de prueba:** TC-002
- **Título breve:** Registro rechazado por correo inválido
- **Objetivo:** Validar que el sistema impida crear una cuenta cuando el correo electrónico no tenga un formato válido.
- **Precondiciones:**
  - El usuario se encuentra en la pantalla de registro de LePetitDep.
- **Datos de prueba:**
  - Correo electrónico: `usuario.qa-sin-formato`
  - Contraseña: `CafeSeguro123`
- **Pasos:**
  1. Abrir la pantalla de registro.
  2. Ingresar `usuario.qa-sin-formato` en el campo de correo electrónico.
  3. Ingresar `CafeSeguro123` en el campo de contraseña.
  4. Enviar el formulario de registro.
- **Resultado esperado:**
  - El sistema rechaza el registro.
  - El sistema muestra un mensaje indicando que el correo electrónico no es válido.
  - No se crea una cuenta con esos datos.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Registrar captura del mensaje de validación.
