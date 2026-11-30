# Casos de prueba - HU-02: Inicio de sesión

## TC-003: Inicio de sesión exitoso

- **ID del caso de prueba:** TC-003
- **Título breve:** Acceso con credenciales correctas
- **Objetivo:** Validar que un usuario registrado pueda iniciar sesión con su correo electrónico y contraseña correctos.
- **Precondiciones:**
  - Existe una cuenta registrada en LePetitDep.
  - El usuario se encuentra en la pantalla de inicio de sesión.
- **Datos de prueba:**
  - Correo electrónico: `usuario.qa@example.com`
  - Contraseña: `CafeSeguro123`
- **Pasos:**
  1. Abrir la pantalla de inicio de sesión.
  2. Ingresar el correo electrónico registrado.
  3. Ingresar la contraseña correcta.
  4. Enviar el formulario.
- **Resultado esperado:**
  - El sistema valida las credenciales.
  - El sistema permite el acceso a la aplicación y muestra el área correspondiente a la cuenta.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Registrar captura de la pantalla posterior al inicio de sesión.

## TC-004: Inicio de sesión rechazado por contraseña incorrecta

- **ID del caso de prueba:** TC-004
- **Título breve:** Acceso denegado por contraseña incorrecta
- **Objetivo:** Validar que el sistema deniegue el acceso cuando el correo exista, pero la contraseña ingresada sea incorrecta.
- **Precondiciones:**
  - Existe una cuenta registrada con el correo de prueba.
  - El usuario se encuentra en la pantalla de inicio de sesión.
- **Datos de prueba:**
  - Correo electrónico: `usuario.qa@example.com`
  - Contraseña: `ClaveIncorrecta456`
- **Pasos:**
  1. Abrir la pantalla de inicio de sesión.
  2. Ingresar `usuario.qa@example.com`.
  3. Ingresar `ClaveIncorrecta456`.
  4. Enviar el formulario.
- **Resultado esperado:**
  - El sistema deniega el acceso.
  - El sistema muestra un mensaje indicando que las credenciales no son válidas.
  - El usuario permanece sin iniciar sesión.
- **Resultado obtenido:** Pendiente de ejecución.
- **Estado:** Pendiente
- **Notas/Evidencias:** Registrar captura del mensaje de error, sin exponer contraseñas en la evidencia.
