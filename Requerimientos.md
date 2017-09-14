# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
 {
   "code": 200,
   "data": 
   {
     "href": "https://api.imagestion.cl/v1/requirement/1.json",
     "id": 1,
     "createDate": 1475625600,
     "monthReq":9,
     "yearReq": 2016,
     "applicantId": 9,
     "applicantName": "Pablo Caballero",
     "reqDetail": 
     {
        "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json"
     }
   }
 }
```


* **href,** url del requerimiento (String).         
* **id,** identificador único del requerimiento (Integer).
* **createDate,** fecha del requerimiento, se envía en formato GMT (Integer).
* **monthReq,** mes creación del requerimiento (Integer).
* **yearReq,** año creación del requerimiento (Integer).
* **aplicantId,** identificador del usuario que solicita el requerimiento (Integer).
* **applicantName,** nombre del usuario que solicita el requerimiento (String).
* **reqDetail,** nodo que contiene el detalle del requerimiento.

# GET Lista de Requerimientos

`GET /v1/requeriments.json`

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* solId, Permite filtrar por id del usuario solicitante requerimiento.
* date, Permite filtrar por fecha requerimiento.
* status, Permite filtrar por estado(en palabras) del requerimiento.
* contableId, Permite filtrar por el codigo contable del centro de costo.
* numero, directamente el numero del id del requerimiento.
* range, rango de meses y año.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/requirements.json?ccostId=2
* GET /v1/requirements.json?solId=9
* GET /v1/requirements.json?date=1475625600
* GET /v1/requirements.json?status=No Aprobados S/Precio
* GET /v1/requirements.json?contableId=321
* GET /v1/requirements/1.json
* GET /v1/requirements.json?createmonthrange[1,10,2016]
* GET /v1/requirements.json?ccostId=2&expand=[reqDetail]


####Respuesta

```json
{
  "code": 200, 
  "data": 
  {
    "href": "https://api.imagestion.cl/v1/requirements.json",
    "count": 2,
    "limit": 25,
    "offset": 0,      
    "requirements":[
    {
      "href": "https://api.imagestion.cl/v1/requirement/1.json",
      "id": 1,
      "createDate": 1475625600,
      "monthReq": 10,
      "yearReq": 2016,
      "applicantId": 9,
      "applicantName": "Pablo Caballero" ,  
      "reqDetail": [         
      {
        "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json",                  
        "reqId": 1,         
        "stateId": 2,
        "stateType": "Aprobados C/Orden",
        "productId": 2,
        "productName": "cemento melon",
        "productCode": "asb5656",
        "quantity": 1,
        "dateReq": 1437436800,
        "ccostId": 2,
        "ccostName": "centro de costo 1",
        "codCta": 10,
        "ctaName": "Gastos Generales",
        "uniId": 1,
        "uniName": "Unidad",
        "cotizaId": "https://api.imagestion.cl/v1/quotation/2.json",
        "concId": 1,
        "concName": "centro de costo 1",
        "pyId": 3,
        "pyName": "Proyecto 2",
        "aprId": 3,
        "dateCot": 1437436800,
        "dateApr": 1437436800,
        "orderId": "https://api.imagestion.cl/v1/order/5.json"
      },
      {
        "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json",                  
        "reqId": 1,         
        "stateId": 2,
        "stateType": "Aprobados C/Orden",
        "productId": 2,
        "productName": "cemento melon",
        "productCode": "asb56",
        "quantity": 1,
        "dateReq": 1437436800,
        "ccostId": 2,
        "ccostName": "centro de costo 1",
        "codCta": 10,
        "ctaName": "Gastos Generales",
        "uniId": 1,
        "uniName": "Unidad",                 
        "cotizaId": "https://api.imagestion.cl/v1/quotation/2.json",
        "concId": 1,
        "concName": "centro de costo 1",
        "pyId": 3,
        "pyName": "Proyecto 2",
        "aprId": 3,
        "dateCot": 1437436800,
        "dateApr": 1437436800,
        "orderId": "https://api.imagestion.cl/v1/order/5.json"
     }],
   }]
  }
}
```

* **href,** url del requerimiento (String). 
* **count,** cantidad de detalles del servicio (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **id,** identificador único del requerimiento (Integer).
* **createDate,** fecha del requerimiento, se envía en formato GMT (Integer).
* **monthReq,** mes creación del requerimiento (Integer).
* **yearReq,** año creación del requerimiento (Integer).
* **aplicantId,** identificador del usuario que solicita el requerimiento (Integer).
* **applicantName,** nombre del usuario que solicita el requerimiento (String).
* **reqDetail,** nodo que contiene el detalle del requerimiento.
* **href,** url del detalle del requerimiento (String).
* **reqId,** identificador del requerimiento (Integer).
* **stateId,** identificador del estado del requerimiento (Integer).
* **stateType,** leyenda del estado del requerimiento (String).
* **productId,** identificador del requerimiento(producto) (Integer).
* **productName,** nombre del producto (String).
* **productCode,** codigo interno del producto (String).
* **quantity,** cantidad del requerimiento (Integer).
* **dateReq,** fecha del requerimiento, se envía en formato GMT (Integer).
* **ccostId,** identificador del centro de costo (Integer).
* **csostName,** nombre del centro de costo (String).
* **idCta,** identificador de la cuenta contable (Integer).
* **nameCta,** nombre de la cuenta contable (String).
* **uniId,** unidad de medida (String).
* **uniName,** nombre de la unidad de medida (String).
* **cotizaId,** url con la cotización (String).
* **concId,** identificador del concepto imputacion (Integer).
* **concName,** nombre del concepto imputación (String).
* **pyId,** identificador del proyecto (Integer).
* **pyName,** nombre del proyecto (String).
* **aprId,** identificador del aprobador del requerimiento (Integer).
* **dateCot,** fecha de la cotización del requerimiento, se envía en formato GMT (Integer).
* **dateApr,** fecha aprobación del requerimiento, se envía en formato GMT (Integer).
* **orderId,** url con la orden de compra (String).


# GET Único Requerimiento

 `GET /v1/requirement/1.json`   retornara un requerimiento específico.

####Parametros

* el numero, identificador del requerimiento.

####Ejemplos

* GET /v1/requirement/1.json

####Respuesta

```json
{
  "code": 200,    
  "data": {
         "href": "https://api.imagestion.cl/v1/requirement/1.json",
     "id": 1,  
     "createDate": 1475625600,
     "monthReq":9,
     "yearReq": 2016,
     "applicantId": 9,
         "applicantName": "Pablo Caballero" ,        
     "reqDetail": {
        "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json"
     }  
  }  
}
```

# GET Requerimiento de un Centro de Costo

* GET /v1/requirements.json?ccostId=2&expand=[reqDetail]   retornara requerimientos del centro de costo especificado por su identificador.

####Parametros

* ccostId, identificador del centro de costo.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/requirements.json?ccostId=2&expand=[reqDetail] 

####Respuesta

```json
{
  "code": 200, 
  "data": {
    "href": "https://api.imagestion.cl/v1/requirements.json",
    "count": 2,
    "limit": 25,
    "offset": 0,      
    "requirements": [
    {
      "href": "https://api.imagestion.cl/v1/requirement/1.json",
      "id": 1,
      "createDate": 1475625600,
      "monthReq": 10,
      "yearReq": 2016,
      "applicantId": 9,
      "applicantName": "Pablo Caballero" ,  
      "reqDetail": [         
      {
         "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json",                  
         "reqId": 1,         
         "stateId": 2,
         "stateType": "Aprobados C/Orden",
         "productId": 2,
         "productName": "cemento melon",
         "productCode": "nhg677",
         "quantity": 1,
         "dateReq": 1475625600,
         "ccostId": 2,
         "ccostName": "centro de costo 1",
         "codCta": 10,
         "ctaName": "Gastos Generales",
         "uniId": 1,
         "uniName": "Unidad",
         "cotizaId": "https://api.imagestion.cl/v1/quotation/2.json",
         "concId": 1,
         "concName": "centro de costo 1",
         "pyId": 3,
         "pyName": "Proyecto 2",
         "aprId": 3,
         "dateCot": 1475625600,
         "dateApr": 1475625600,
         "orderId": "https://api.imagestion.cl/v1/order/5.json"
    },
    {
         "href": "https://api.imagestion.cl/v1/requirement/1/req_detail.json",                  
         "reqId": 1,         
         "stateId": 2,
         "stateType": "Aprobados C/Orden",
         "productId": 2,
         "productName": "cemento melon",
         "productCode": "56677i",
         "quantity": 1,
         "dateReq": 1475625600,
         "ccostId": 2,
         "ccostName": "centro de costo 1",
         "codCta": 10,
         "ctaName": "Gastos Generales",
         "uniId": 1,
         "uniName": "Unidad",
         "cotizaId": "https://api.imagestion.cl/v1/quotation/2.json",
         "concId": 1,
         "concName": "centro de costo 1",
         "pyId": 3,
         "pyName": "Proyecto 2",
         "aprId": 3,
         "dateCot": 1475625600,
         "dateApr": 1475625600,
         "orderId": "https://api.imagestion.cl/v1/order/5.json"
     }
  ]}
]}
```