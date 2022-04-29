# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/costcenter/8.json",
    "id": 8,
    "ccName": "MESA DE CENTRO",
    "ccArea": "Area General",
    "ccStatus": "Activo",
    "ccCodAccountant": "552288"
  }
}
```
* **href,** url del centro de costo (String).
* **id,** identificador único del centro de costo (Integer).
* **ccName,** nombre del centro de costo (String).
* **ccArea,** nombre del area general del centro de costo(String).
* **ccStatus,** estado del centro de costo (String).
* **ccCodAccountant,** código contable del centro de costo (String).

# GET Lista de Centros de Costo

`GET /v1/clients/costcenter.json`

####Parametros

* numero, directamente el numero del id del centro de costo.
* ccName, nombre del centro de costo.
* ccAccountant, código contable del centro de costo.

####Ejemplos

* GET /v1/costcenter/8.json
* GET /v1/costcenter.json?ccName=CAMIÓN
* GET /v1/costcenter.json?ccAccountant=2152155

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/costcenter.json",
    "count": 14,
    "limit": 25,
    "offset": 0,
    "costcenters": [
      {
        "href": "https://api.imagestion.cl/v1/costcenter/1.json",
        "id": 1,
        "ccName": "Centro Costo General",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "1234"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/2.json",
        "id": 2,
        "ccName": "centro de costo 1",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "321"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/3.json",
        "id": 3,
        "ccName": "Centro de Costo 2",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "-"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/4.json",
        "id": 4,
        "ccName": "7956 LICEO HOLANDA",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "2152155"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/5.json",
        "id": 5,
        "ccName": "12345",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "9"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/6.json",
        "id": 6,
        "ccName": "-!\"#%&&%(&/(&/)((=()",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "123123123dsfsdf"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/7.json",
        "id": 7,
        "ccName": "CENTRO DEL UNIVERSO",
        "ccArea": "Area General",
        "ccStatus": "Activo",
        "ccCodAccountant": "8"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/8.json",
        "id": 8,
        "ccName": "MESA DE CENTRO",
        "ccArea": "Area General",
        "ccStatus": "Activo",
        "ccCodAccountant": "552288"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/10.json",
        "id": 10,
        "ccName": "LOCAL-MALL DEL CENT",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0544"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/11.json",
        "id": 11,
        "ccName": "MULT-GRANDES TIE",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0100"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/12.json",
        "id": 12,
        "ccName": "MULT-CO",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0105"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/13.json",
        "id": 13,
        "ccName": "CAMIÓN",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0058"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/14.json",
        "id": 14,
        "ccName": "ÑUÑOA",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0545"
      },
      {
        "href": "https://api.imagestion.cl/v1/costcenter/15.json",
        "id": 15,
        "ccName": "CAMIÓN DAÑADO",
        "ccArea": "Area General",
        "ccStatus": "activo",
        "ccCodAccountant": "0510"
      }
    ]
  }
}
```

* **href,** url del Centro de Costo (String).
* **count,** cantidad de detalles de los centros de costo listados  (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **href,** url del centro de costo (String).
* **id,** identificador único del centro de costo (Integer).
* **ccName,** nombre del centro de costo (String).
* **ccArea,** nombre del area general del centro de costo(String).
* **ccStatus,** estado del centro de costo (String).
* **ccCodAccountant,** código contable del centro de costo (String).

# GET Único Centro de Costo

`GET /v1/costcenter/8.json` retornara un centro de costo específico.

####Parametros

el numero, identificador del centro de costo.

####Ejemplos

GET /v1/costcenter/1.json

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/costcenter/8.json",
    "id": 8,
    "ccName": "MESA DE CENTRO",
    "ccArea": "Area General",
    "ccStatus": "Activo",
    "ccCodAccountant": "552288"
  }
}
```

# POST un Centro Costo

```json POST /v1/costcenter.json ```

Se debe enviar un Json con la siguiente estructura.

```json
{	
	"centerDescription" : "Rollizo",
	"centerDetalle" : "centro cultivo reloncavi",
	"centerArea" : 1,
	"centerStatus" : "Activo",
	"centerAccountingCode" : "12121211"
}

```

* **centerDescription,** nombre o descripción del Centro de Costo(String).
* **centerDetalle,** nombre del detalle del Centro de Costo (String).
* **centerArea,** Identificador del Área General asociado al Centro de Costo(Integer).
* **centerStatus,** estado del Centro de Costo (String).
* **centerAccountingCode,** código contable del Centro de Costo (String).

####Respuesta

```json
{
 "200":"Centro de Costo Registrado Exitosamente"
}
```

# PUT de un Centro de Costo

```json PUT  /v1/costcenter/id.json ```

Modifica Centro de Costo

Se debe enviar un Json con la siguiente estructura.

```json
{
  "centerId" : "48",
  "centerDescription" : "Rollizo",
  "centerDetalle" : "centro cultivo reloncavi",
  "centerArea" : 1,
  "centerStatus" : "Activo",
  "centerAccountingCode" : "12121211"
}
```
* **centerId,** identificador del Centro de Costo(Integer).
* **centerDescription,** nombre o descripción del Centro de Costo(String).
* **centerDetalle,** nombre del detalle del Centro de Costo (String).
* **centerArea,** Identificador del Área General asociado al Centro de Costo(Integer).
* **centerStatus,** estado del Centro de Costo (String).
* **centerAccountingCode,** código contable del Centro de Costo (String).

####Respuesta

```json
{
 "200":"Centro de Costo Modificado Exitosamente"
}
```