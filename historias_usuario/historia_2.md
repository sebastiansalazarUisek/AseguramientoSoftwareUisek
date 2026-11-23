# HU-02: Inicio de sesión

**Como** usuario registrado de LePetitDep,  
**quiero** iniciar sesión con mi correo electrónico y contraseña,  
**para** acceder a mi cuenta y utilizar las funcionalidades disponibles.

## Criterios de aceptación

### Escenario 1: Inicio de sesión exitoso
**Dado** que tengo una cuenta registrada  
**Y** me encuentro en la pantalla de inicio de sesión  
**Cuando** ingreso mi correo y contraseña correctos  
**Y** envío el formulario  
**Entonces** el sistema debe validar mis credenciales  
**Y** permitir mi acceso a la aplicación.

### Escenario 2: Inicio de sesión con contraseña incorrecta
**Dado** que tengo una cuenta registrada  
**Cuando** ingreso mi correo correcto y una contraseña incorrecta  
**Y** envío el formulario  
**Entonces** el sistema debe denegar el acceso  
**Y** mostrar un mensaje indicando que las credenciales no son válidas.

### Escenario 3: Inicio de sesión con campos vacíos
**Dado** que me encuentro en la pantalla de inicio de sesión  
**Cuando** intento ingresar sin completar el correo o la contraseña  
**Entonces** el sistema debe impedir el envío  
**Y** señalar los campos obligatorios.
