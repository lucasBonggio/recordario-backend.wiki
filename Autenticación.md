
# 🔑 Autenticación

El sistema utiliza JWT (JSON Web Token) para autenticacion stateless.
 
### Flujo:
1. El usuario envía credenciales al endpoint _**/usuarios/login**_.
2. El sistema valida las credenciales.
3. Se genera un JWT firmado.
4. El cliente envía el token en cada request:
````
Authorization: Bearer <token>
````
5. Un filtro JWT  intercepta la petición y valida el token.

## ⏳ Expiración del Token
> * Tiempo de validez: 4 horas (configurable).
> * Firma HMAC SHA-256.