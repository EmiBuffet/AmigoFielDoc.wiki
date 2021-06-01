Usamos JWT (JSON Web Token) con Spring Security

La idea de JWT es que en cada request se envié un Token para autenticar y autorizar al usuario.  
El Token se obtiene con la API de Login.  


**API para registrar un usuario**  
Método: POST
URL: user/   
Body:
```json
{
    "username": "juan02",
    "avatar": "juan.jpg",
    "fullname": "Juan Ferrero",
    "email": "juan@juan.com",
    "password": "contra31",
    "password2": "contra31"
}
``` 
Si se registra bien devuelve 200 OK, con los mismos datos (se registra con el rol USER por defecto)  

Ejemplo de error en el backend, por ejemplo si se ingresa mal la contraseña:  
```json
{
    "timestamp": "2021-06-01T23:09:31.543+00:00",
    "status": 400,
    "error": "Bad Request",
    "path": "/user/"
}
```
**API para login de un usuario**  
Método: POST  
URL: auth/login  
Body:
```json
{
    "username": "juan02",
    "password": "contra31"
}
```
Si no encuentra el usuario devuelve un error así:
```json
{
    "estado": "UNAUTHORIZED",
    "fecha": "01/06/2021 23:16:36",
    "mensaje": "Bad credentials"
}
```
Si las credenciales son validas devuelve los datos, roles y el Token. Ejemplo:
```json
{
    "username": "juan02",
    "avatar": "juan.jpg",
    "fullName": "Juan Ferrero",
    "email": "juan@juan.com",
    "roles": [
        "USER"
    ],
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIzNiIsImlhdCI6MTYyMjU4OTQzMCwiZXhwIjoxNjIyNjc1ODMwLCJmdWxsbmFtZSI6Ikp1YW4gRmVycmVybyIsInJvbGVzIjoiVVNFUiJ9.D_D4TK3AdxUfXE9ngVPVqMXLnIO1_Sqy_ajWn08XIkWUiVzfTb-CBlnDLH8QJQzW_ylRFNW5plHuclvz9-33HQ"
}
```

El Token expira cada 10 minutos (se puede modificar)  

**API para obtener datos del usuario logeado**  
Método: GET  
URL: user/me  
Esta Api, como cualquier otra del backend se consume enviándole la request con el header Authorization que tendría el valor "_Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUz8_"   
No se le envía nada en el body.   
Si el token tiene algún problema (esta vacío, tiene mal la firma, esta expirado, etc.)
```json
{
    "estado": "UNAUTHORIZED",
    "fecha": "01/06/2021 23:18:29",
    "mensaje": "Full authentication is required to access this resource"
}
```
Sino, retorna los datos del usuario
```json
{
    "username": "juan02",
    "avatar": "juan.jpg",
    "fullName": "Juan Ferrero",
    "email": "juan@juan.com",
    "roles": [
        "USER"
    ]
}
```
