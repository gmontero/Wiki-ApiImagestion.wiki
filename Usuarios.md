# Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "http://api.imagestion.cl/v1/user/29556.json",
    "id": "29556",
    "nameUsr": "Carlos",
    "firstNameUsr": "v",
    "profileUsr": "Super Usuario",
    "emailUsr": "carlos.v@vv.cl",
    "statusUsr": "Activo"
  }
}
```

* **href,** url del usuario (String).
* **id,** identificador único del usuario (Integer).
* **nameUsr,** nombre del usuario (String).
* **firstNameUsr,** apellido del usuario (String).
* **profileUsr,** perfil del usuario (String).
* **emailUsr,** email del usuario (String).
* **statusUsr,** estado del usuario (String).


# GET Lista de Usuarios

`GET /v1/users.json`

####Parametros

* numero, directamente el numero del id del usuario. 
* rutUser, id o rut del usuario.
* emailUser, correo electrónico del usuario.

####Ejemplos

GET /v1/users.json 

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "http://api.imagestion.cl/v1/users.json",
    "count": 10,
    "limit": 25,
    "offset": 0,
    "users": [
      {
        "href": "http://api.imagestion.cl/v1/user/10995.json",
        "id": "10995",
        "nameUsr": "Carlos",
        "firstNameUsr": "Pinto",
        "profileUsr": "Super Usuario",
        "emailUsr": "cpinto@vv.cl",
        "statusUsr": "Inactivo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/1146.json",
        "id": "1146",
        "nameUsr": "Felipe",
        "firstNameUsr": "Guerrero",
        "profileUsr": "Super Usuario",
        "emailUsr": "felipe.guerrero@vv.cl",
        "statusUsr": "Activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/20992.json",
        "id": "20992",
        "nameUsr": "Daniel2",
        "firstNameUsr": "Tav2",
        "profileUsr": "Super Usuario",
        "emailUsr": "danieltav@vv.com",
        "statusUsr": "Inactivo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/21058.json",
        "id": "21058",
        "nameUsr": "usuario",
        "firstNameUsr": "imagestion",
        "profileUsr": "Super Usuario",
        "emailUsr": "pruebacreacion@vv.cl",
        "statusUsr": "Inactivo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/29086.json",
        "id": "29086",
        "nameUsr": "boris",
        "firstNameUsr": "vvo",
        "profileUsr": "Control Gestion",
        "emailUsr": "boris.vvo@vv.cl",
        "statusUsr": "Activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/29556.json",
        "id": "29556",
        "nameUsr": "Carlos",
        "firstNameUsr": "Herrera",
        "profileUsr": "Super Usuario",
        "emailUsr": "carlos.va@vv.cl",
        "statusUsr": "Activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/48.json",
        "id": "48",
        "nameUsr": "Soporte",
        "firstNameUsr": "Imx",
        "lastNameUsr": "-",
        "profileUsr": "Super Usuario",
        "emailUsr": "vv@vv.cl",
        "statusUsr": "activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/7.json",
        "id": "7",
        "nameUsr": "Demoo",
        "firstNameUsr": "vv",
        "profileUsr": "Super Usuario",
        "emailUsr": "vvv@vv.clll",
        "statusUsr": "Activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/9.json",
        "id": "9",
        "nameUsr": "Daniel",
        "firstNameUsr": "vv",
        "profileUsr": "Super Usuario",
        "emailUsr": "dvv@vv.cl",
        "statusUsr": "Activo"
      },
      {
        "href": "http://api.imagestion.cl/v1/user/wwwwecsd1.json",
        "id": "wwwwecsd1",
        "nameUsr": "API",
        "firstNameUsr": "vv",
        "profileUsr": "Super Usuario",
        "emailUsr": "ddd@ddd.cl",
        "statusUsr": "Activo"
      }
    ]
  }
}
```

* **href,** url del requerimiento (String).
* **count,** cantidad de detalles del servicio (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **href,** url del usuario (String).
* **id,** identificador único del usuario (Integer).
* **nameUsr,** nombre del usuario (String).
* **firstNameUsr,** apellido del usuario (String).
* **profileUsr,** perfil del usuario (String).
* **emailUsr,** email del usuario (String).
* **statusUsr,** estado del usuario (String).

# GET Único usuario

`GET /v1/user/29556.json` retornara un usuario específico.

####Parametros

el numero, identificador del usuario.

####Ejemplos

* GET /v1/user/29556.json
* GET /v1/users.json?emailUser=carlos.hin@hin.cl


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "http://api.imagestion.cl/v1/user/29556.json",
    "id": "29556",
    "nameUsr": "Carlos",
    "firstNameUsr": "v",
    "profileUsr": "Super Usuario",
    "emailUsr": "carlos.v@vv.cl",
    "statusUsr": "Activo"
  }
}
```