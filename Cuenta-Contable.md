# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/account/8.json",
    "ctaId": 8,
    "ctaDescription": "Mercadería",
    "ctaCodAccountant": "552288",
    "ctaStatus": "Activo",
    "ctaMotherAccount": "Cuenta General",
    "ctaType", "1"
  }
}
```
* **href,** url de la cuenta contable (String).
* **ctaId,** identificador único de la cuenta contable (Integer).
* **ctaDescription,** nombre de la cuenta contable (String).
* **ctaCodAccountant,** código contable de la cuenta contable(String).
* **ctaStatus,** estado de la cuenta contable (String).
* **ctaMotherAccount,** identificador de la cuenta madre(Integer).
* **ctaType,** tipo cuenta contable (String).

# GET Lista de Cuentas Contables

`GET /v1/account.json`

####Parametros

* id, directamente el numero del id de la cuenta contable.
* nombre, nombre de la cuenta contable.
* ccontable, código contable de la cuenta contable.

####Ejemplos

* GET /v1/account/8.json
* GET /v1/account.json?ctaName=Marcaderia
* GET /v1/account.json?ctaAccountant=2152155

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/account.json",
    "count": 14,
    "limit": 25,
    "offset": 0,
    "costcenters": [
      {
        "href": "https://api.imagestion.cl/v1/account/8.json",
        "ctaId": 8,
        "ctaDescription": "Mercadería",
        "ctaCodAccountant": "552288",
        "ctaStatus": "Activo",
        "ctaMotherAccount": "Cuenta General",
        "ctaType", "1"
      },
      {
        "href": "https://api.imagestion.cl/v1/account/9.json",
        "ctaId": 9,
        "ctaDescription": "Existencia",
        "ctaCodAccountant": "555828",
        "ctaStatus": "Activo",
        "ctaMotherAccount": "Cuenta General",
        "ctaType", "1"
      },
      {
        "href": "https://api.imagestion.cl/v1/account/10.json",
        "ctaId": 10,
        "ctaDescription": "Ropa Trabajo",
        "ctaCodAccountant": "665258",
        "ctaStatus": "Activo",
        "ctaMotherAccount": "Tangibles No Perecibles",
        "ctaType", "0"      
      },
      {
        "href": "https://api.imagestion.cl/v1/account/11.json",
        "ctaId": 11,
        "ctaDescription": "Gastos Oficina",
        "ctaCodAccountant": "666258",
        "ctaStatus": "Activo",
        "ctaMotherAccount": "Materiales Oficina",
        "ctaType", "0"            
      },
      {
        "href": "https://api.imagestion.cl/v1/account/12.json",
        "ctaId": 12,
        "ctaDescription": "Gastos Faena",
        "ctaCodAccountant": "667858",
        "ctaStatus": "Activo",
        "ctaMotherAccount": "Gastos Producción",
        "ctaType", "0"            
      }      
    ]
  }
}
```

* **href,** url de la cuenta (String).
* **count,** cantidad de detalles de las Cuentas (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **href,** url de la cuenta contable (String).
* **ctaId,** identificador único de la cuenta contable (Integer).
* **ctaDescription,** nombre de la cuenta contable (String).
* **ctaCodAccountant,** código contable de la cuenta contable(String).
* **ctaStatus,** estado de la cuenta contable (String).
* **ctaMotherAccount,** identificador de la cuenta madre(Integer).
* **ctaType,** tipo cuenta contable (String).

# GET Única Cuenta Contable

`GET /v1/account/8.json` retornara una cuenta contable específica.

####Parametros

el numero, identificador de la cuenta contable.

####Ejemplos

GET /v1/account/1.json

####Respuesta

```json
{
  "code": 200,
  "data": {
     "href": "https://api.imagestion.cl/v1/account/8.json",
     "ctaId": 8,
     "ctaDescription": "Mercadería",
     "ctaCodAccountant": "552288",
     "ctaStatus": "Activo",
     "ctaMotherAccount": "Cuenta General",
     "ctaType", "1"
  }
}
```

# POST una Cuenta Contable

```json POST /v1/account.json ```

Se debe enviar un Json con la siguiente estructura.

```json
{	
	{
           "ctaDescription":"prueba",
           "ctaName":"pruebas",
           "ctaAccountingCode":"123",
           "ctaTypeAccount":"Inversion",
           "ctaStatus":"Activo",
           "ctaIdMotherAccount":"1",      
           "ctaType":"1"
        }
}

```

* **ctaId,** identificador único de la cuenta contable (Integer).
* **ctaDescription,** nombre de la cuenta contable (String).
* **ctaCodAccountant,** código contable de la cuenta contable(String).
* **ctaStatus,** estado de la cuenta contable (String).
* **ctaMotherAccount,** identificador de la cuenta madre(Integer).
* **ctaType,** tipo cuenta contable (String).

####Respuesta

```json
{
 "200":"Cuenta Contable Registrado Exitosamente"
}
```

# PUT de una Cuenta Contable

```json PUT  /v1/account/id.json ```

Modifica Cuenta Contable

Se debe enviar un Json con la siguiente estructura.

```json
{
    "ctaId":31,   
    "ctaDescription":"prueba3",
    "ctaName":"pruebas",
    "ctaAccountingCode":"123",
    "ctaTypeAccount":"Inversion",
    "ctaStatus":"Activo",
    "ctaIdMotherAccount":"1",      
    "ctaType":"1"
}
```
* **ctaId,** identificador único de la cuenta contable (Integer).
* **ctaDescription,** nombre de la cuenta contable (String).
* **ctaCodAccountant,** código contable de la cuenta contable(String).
* **ctaStatus,** estado de la cuenta contable (String).
* **ctaMotherAccount,** identificador de la cuenta madre(Integer).
* **ctaType,** tipo cuenta contable (String).

####Respuesta

```json
{
 "200":"Cuenta Contable Modificada Exitosamente"
}
```