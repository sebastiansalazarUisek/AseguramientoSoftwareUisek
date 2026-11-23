# HU-01: Registro de usuario

**Como** visitante de LePetitDep,  
**quiero** crear una cuenta con mi correo electrónico y una contraseña,  
**para** acceder a las funcionalidades de la aplicación y realizar pedidos.

## Criterios de aceptación

### Escenario 1: Registro exitoso
**Dado** que me encuentro en la pantalla de registro  
**Cuando** ingreso un correo electrónico válido y una contraseña  
**Y** envío el formulario  
**Entonces** el sistema debe crear mi cuenta  
**Y** debe mostrar una confirmación de registro exitoso.

### Escenario 2: Registro con campos obligatorios vacíos
**Dado** que me encuentro en la pantalla de registro  
**Cuando** intento enviar el formulario sin completar el correo electrónico o la contraseña  
**Entonces** el sistema debe impedir el registro  
**Y** debe indicar qué campos son obligatorios.

### Escenario 3: Registro con correo electrónico inválido
**Dado** que me encuentro en la pantalla de registro  
**Cuando** ingreso un correo electrónico con formato inválido  
**Y** envío el formulario  
**Entonces** el sistema debe rechazar el registro  
**Y** debe mostrar un mensaje indicando que el correo no es válido.

### Escenario 4: Registro con correo ya registrado
**Dado** que existe una cuenta asociada al correo ingresado  
**Cuando** intento registrarme nuevamente con ese correo  
**Entonces** el sistema debe impedir la creación de una cuenta duplicada  
**Y** debe informar que el correo ya se encuentra registrado.
