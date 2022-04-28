# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "id": 8,
    "proveeRut": "76161388-K",
    "proveeName": "COMERCIAL INTEGRAL SEGURIDAS S.A",
    "proveeAddress": "MANUEL ANTONIO MATTA 712 Local C",
    "proveePhone1": "62475952",
    "proveeFax": " ",
    "proveeContact": "VICTOR MUNOZ",
    "proveeCity": "SANTIAGO",
    "proveeStatus": "Activo",
    "proveeEmail": "VMUNOZ@SEGURINTEL.CL",
    "proveeCritic": "No",
    "proveeNote": " ",
    "proveeTpay": "https://api.imagestion.cl/v1/typepay/0.json"
  }
}
```
* **id,** identificador único del proveedor (Integer).
* **proveeRut,** rol unico tributario del proveedor(String).
* **proveeName,** nombre del proveedor(String).
* **proveeAddress,** dirección del proveedor (String).
* **proveePhone1,** fono contacto del proveedor (String).
* **proveeFax,** fax contacto del proveedor (String).
* **proveeContact,** nombre del contacto del proveedor (String).
* **proveeCity,** ciudad del proveedor (String).
* **proveeStatus,** estado del proveedor (String).
* **proveeEmail,** correo electrónico del proveedor (String).
* **proveeCritic,** estado critico del proveedor (String).
* **proveeNote,** nota aparte del proveedor (String).
* **proveeTpay,** tipo pago del proveedor (Integer).

# GET Lista de Proveedores

```json GET /v1/providers.json ```

####Parametros

* provRut, Permite filtrar por el rol único tributario del proveedor.
* provName, Permite filtrar por el nombre del proveedor.
* provCity, Permite filtrar por la ciudad del proveedor.
* numero, directamente el numero del id del proveedor.

####Ejemplos

* GET /v1/providers.json?provRut=77777777-7
* GET /v1/providers.json?provName=sodimac
* GET /v1/providers.json?provCity=Santiago
* GET /v1/provider/1.json

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/providers.json",
    "count": 5,
    "limit": 25,
    "offset": 0,
    "providers": [
      {
        "id": 2,
        "proveeRut": "14186197-2",
        "proveeName": "RAFAEL RETAMAL ESPINOZA",
        "proveeAddress": "LOS CRESPONES #1168",
        "proveePhone1": "25045543",
        "proveeFax": "21321.02",
        "proveeContact": "RAFAEL RETAMAL",
        "proveeCity": "SANTIAGO",
        "proveeActivity": "SERVICIOS INTEGRALES DE SEGURIDAD",
        "proveeStatus": "Activo",
        "proveeEmail": "rafaelretamal2@hotmail.com",
        "proveeCritic": "No",
        "proveeNote": "PAGO VALE VISTA",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/0.json"
      },
      {
        "id": 5,
        "proveeRut": "8025822-4",
        "proveeName": "TODOLOCKERS SPA",
        "proveeAddress": "AV.PUNTA ARENAS 7955",
        "proveePhone1": "26667779",
        "proveeFax": " ",
        "proveeContact": "JAVIER GODOY",
        "proveeCity": "SANTIAGO",
        "proveeActivity": "DISENO Y FABRICACION DE ESTRUCTURAS META",
        "proveeStatus": "Activo",
        "proveeEmail": "javier.godoy@todolockers.cl",
        "proveeCritic": "No",
        "proveeNote": " ",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/0.json"
      },
      {
        "id": 6,
        "proveeRut": "21243951-7",
        "proveeName": "Proveedor de Prueba 2",
        "proveeAddress": "Santiago Centro",
        "proveePhone1": "02255555555",
        "proveeFax": "022987654321",
        "proveeContact": "Contacto 2",
        "proveeCity": "Santiago",
        "proveeActivity": "Sin Tornillo",
        "proveeStatus": "Activo",
        "proveeEmail": "proveedor2@proveedoresdechile.cl",
        "proveeCritic": "Si",
        "proveeNote": "Proveedor de prueba 2 critico",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/10.json"
      },
      {
        "id": 7,
        "proveeRut": "8025822-4",
        "proveeName": "JUAN ANTONIO AGUILA JARA E.I.R.L",
        "proveeAddress": "PLUTARCO 1372",
        "proveePhone1": "74998636",
        "proveeFax": " ",
        "proveeContact": "JUAN AGUILA",
        "proveeCity": "SANTIAGO",
        "proveeActivity": "ELECTRICIDAD",
        "proveeStatus": "Activo",
        "proveeEmail": "juan@aguilaelectricidad.cl",
        "proveeCritic": "No",
        "proveeNote": " ",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/0.json"
      },
      {
        "id": 8,
        "proveeRut": "76161388-K",
        "proveeName": "COMERCIAL INTEGRAL SEGURIDAS S.A",
        "proveeAddress": "MANUEL ANTONIO MATTA 712 Local C",
        "proveePhone1": "62475952",
        "proveeFax": " ",
        "proveeContact": "VICTOR MUNOZ",
        "proveeCity": "SANTIAGO",
        "proveeStatus": "Activo",
        "proveeEmail": "VMUNOZ@SEGURINTEL.CL",
        "proveeCritic": "No",
        "proveeNote": " ",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/0.json"
      }
    ]
  }
}
```

# POST un Proveedor

```json POST /v1/provider.json ```

Se debe enviar un Json con la siguiente estructura.

```json
{	
	"provCode" : "15329172-1",
	"provName" : "sodimac",
	"provActivity" : "ferreteria",
	"provAddress" : "avda.circunvalacion 125",
	"provCity" : "puerto montt",
	"provPhone" : "5665365658",
	"provContact" : "juan perez",
	"provEmail" : "jp@sodi.cl"
}

```

* **provCode,** rol unico tributario del proveedor(String).
* **provName,** nombre del proveedor (String).
* **provActivity,** giro del proveedor (String).
* **provAddress,** dirección del proveedor (String).
* **provCity,** ciudad del proveedor (String).
* **provPhone,** fono contacto del proveedor (String).
* **provContact,** nombre del contacto del proveedor (String).
* **provEmail,** email del proveedor (String).

####Respuesta

```json
{
 "200":"Registrado Exitosamente"
}
```

# PUT de un Proveedor

```json PUT  /v1/provider/Id.json ```

Modifica Proveedor

Se debe enviar un Json con la siguiente estructura.

```json
{
  "provId" : "48",
  "provCode" : "13030645-4",
  "provName" : "acierto ST",
  "provActivity" : "Comunicaciones y Publicidad",
  "provAddress" : "avda.circunvalacion 125",
  "provCity" : "puerto varas",
  "provPhone" : "5665365658",
  "provContact" : "juan perez",
  "provEmail" : "jp@acierto.cl"
}
```

* **provid,** identificador único del proveedor (Integer).
* **provCode,** rol unico tributario del proveedor(String).
* **provName,** nombre del proveedor(String).
* **provActivity,** giro del proveedor(String).
* **provAddress,** dirección del proveedor (String).
* **proveeCity,** ciudad del proveedor (String).
* **provPhone,** fono contacto del proveedor (String).
* **proveeContact,** nombre del contacto del proveedor (String).
* **proveeEmail,** correo electrónico del proveedor (String).

####Respuesta

```json
{
 "200":"Registrado Exitosamente"
}
```