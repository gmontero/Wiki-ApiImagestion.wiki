# Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:

 ```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/service/1.json",
     "id": 1,  
     "createDate": 1475625600,
     "monthServ":10,
     "yearServ": 2016,
     "applicantId": 9,
     "applicantName": "Juan Pablo Macaya",
     "logerId": 9,
     "logerName": "Juan Pablo Macaya",
     "tagService": "articulos de ingeniieria",
     "servDetail": {
        "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json"
     }  
  }  
}
```


* **href,** url del servicio (String).         
* **id,** identificador único del servicio (Integer).
* **createDate,** fecha del servicio, se envía en formato GMT (Integer).
* **monthServ,** mes creación del servicio (Integer).
* **yearServ,** año creación del servicio (Integer).
* **aplicantId,** identificador del usuario que solicita el servicio (Integer).
* **applicantName,** nombre del usuario que solicita el servicio (String).
* **logerId,** nombre del usuario que creó el servicio (Integer).
* **logerName,** nombre del usuario que creó el servicio (String).
* **tagService,** nombre de la plantilla de servicio (String).
* **servDetail,** nodo que contiene el detalle del servicio.

# GET Lista de Servicios

``` GET /v1/services.json ```

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* solId, Permite filtrar por id del usuario solicitante servicio.
* date, Permite filtrar por fecha servicio.
* status, Permite filtrar por estado(en palabras) del servicio.
* ccontableId, Permite filtrar por el codigo contable del centro de costo.
* number, numero del id del requerimiento.
* createmonthrange, rango de meses y año.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/services.json?ccostId=2
* GET /v1/services.json?solId=9
* GET /v1/services.json?date=1475625600
* GET /v1/services.json?status=No Aprobados S/Precio
* GET /v1/services.json?contableId=321
* GET /v1/service/1.json
* GET /v1/service.json?createmonthrange[1,10,2016]
* GET /v1/services.json?ccostId=2&expand=[servDetail]


####Respuesta

```json
{
  "code": 200, 
  "data": {
    "href": "https://api.imagestion.cl/v1/services.json",
    "count": 2,
    "limit": 25,
    "offset": 0,      
    "services": [
    {
      "href": "https://api.imagestion.cl/v1/services/1.json",
      "id": 1,
      "createDate": 1475625600,
      "monthServ": 10,
      "yearServ": 2016,
      "tagService": "artuclos de ingeniieria", 
      "servDetail": [         
      {
         "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json",
         "servId": 1,         
         "dateServ": 1437436800,
         "monthServ": 10,
         "monthNameServ": "Octubre",
         "yearServ": 2016,
         "applicantId": 9,
                 "applicantName": "Juan Andres Macaya" ,
                  "logUserId": "9",
                  "logUserName": "Juan Andres Macaya",
                  "productId": 2,
                  "productName": "Servicio de Prueba",
                  "productCode": "S6577",
                  "especif": "area de administracion y centro costo produccion",
                  "idCta": 10,
                  "nameCta": "Gastos Generales",
                  "ccostId": 2,
                  "ccostName": "centro de costo 1",
                  "stateId": 0,
                  "stateType": "No Aprobados S/Precio",
                  "order": 0,
                  "provId": 4,
                  "provName": "PUERTO COLUMBO LTDA",
                  "precServ": "10000.0",
                  "aprobUserId": "-",
                  "metringId": 1,
                  "metringName": "Unidad",
                  "detOc": 0,
                  "exangeRate": "1.0",
                  "money": "Peso",
                  "dateValidity": 1437436800,
                  "file": "",
                  "concId": 1,
                  "concName": "Sin Concepto",
                  "pyId": 3,
                  "pyName": "Proyecto 2",
                  "tagServ": "articlos de ingeniieria"
    },
        {
                 "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json",
         "servId": 1,         
         "dateServ": 1437436800,
         "monthServ": 10,
         "monthNameServ": "Octubre",
         "yearServ": 2016,
         "applicantId": 9,
                 "applicantName": "Juan Andres Macaya" ,
                  "logUserId": "9",
                  "logUserName": "D.Tapia Arias",
                  "productId": 2,
                  "productName": "Servicio de Prueba",
                  "productCode": "56667yh",
                  "especif": "area de administracion y centro costo produccion",
                  "idCta": 10,
                  "nameCta": "Gastos Generales",
                  "ccostId": 2,
                  "ccostName": "centro de costo 1",
                  "stateId": 0,
                  "stateType": "No Aprobados S/Precio",
                  "order": 0,
                  "provId": 4,
                  "provName": "PUERTO COLUMBO LTDA",
                  "precServ": "10000.0",
                  "aprobUserId": "-",
                  "metringId": 1,
                  "metringName": "Unidad",
                  "detOc": 0,
                  "exangeRate": "1.0",
                  "money": "Peso",
                  "dateValidity": 1437436800,
                  "file": "",
                  "concId": 1,
                  "concName": "Sin Concepto",
                  "pyId": 3,
                  "pyName": "Proyecto 2",
                  "tagServ": "articlos de ingeniieria"
        }
  ]
}
```

* **href,** url del servicio (String). 
* **count,** cantidad de detalles del servicio (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **id,** identificador único del servicio (Integer).
* **createDate,** fecha del servicio, se envía en formato GMT (Integer).
* **monthServ,** mes creación del servicio (Integer).
* **yearServ,** año creación del servicio (Integer).
* **aplicantId,** identificador del usuario que solicita el servicio (Integer).
* **applicantName,** nombre del usuario que solicita el servicio (String).
* **logerId,** nombre del usuario que creó el servicio (Integer).
* **logerName,** nombre del usuario que creó el servicio (String).
* **tagService,** nombre de la plantilla de servicio (String).
* **servDetail,** nodo que contiene el detalle del servicio.
* **servId,** identificador del servicio (Integer).
* **dateServ,** fecha del servicio, se envía en formato GMT (Integer).
* **monthServ,** mes del servicio (Integer).
* **monthNameServ,** mes del servicio en palabras (String).
* **yearServ,** año del servicio (Integer).
* **aplicantId,** identificador del usuario que solicita el servicio (Integer).
* **applicantName,** nombre del usuario que solicita el servicio (String).
* **logUserId,** identificador del usuario que creó el servicio (Integer).
* **logUserName,** nombre del usuario que creó el servicio (String).
* **productId,** identificador del servicio(producto) (Integer).
* **productName,** nombre del servicio(producto) (String).
* **productCode,** codigo interno del producto (String).
* **especif,** especificación del servicio (String).
* **idCta,** identificador de la cuenta contable (Integer).
* **nameCta,** nombre de la cuenta contable (String).
* **ccostId,** identificador del centro de costo (Integer).
* **csostName,** nombre del centro de costo (String).
* **stateId,** identificador del estado del servicio (Integer).
* **stateType,** leyenda del estado del servicio (String).
* **order,** identificador de la orden de compra (Integer).
* **provId,** identificador del proveedor (Integer).
* **provName,** nombre del proveedor (String).
* **precServ,** precio del servicio (Integer).
* **aprobUserId,** nombre del usuario que aprobó el servicio (String).
* **metringId,** cantidad del servicio (Integer).
* **metringName,** nombre de la unidad de medidad el servicio (String).
* **detOc,** identificador del detalle de la orden de compra (Integer).
* **exangeRate,** tipo cambio de la moneda (String).
* **money,** moneda (String).
* **dateValidity,** fecha validez del servicio, se envía en formato GMT (Integer).
* **file,** archivo adjunto al servicio (String).
* **concId,** identificador del concepto imputacion (Integer).
* **concName,** nombre del concepto imputación (String).
* **pyId,** identificador del proyecto (Integer).
* **pyName,** nombre del proyecto (String).
* **tagServ,** nombre de la plantilla de servicio (String).


# GET Único Servicio

```json GET /v1/service/1.json ```  retornará un servicio específico.

####Parametros

* el numero, identificador del servicio.

####Ejemplos

* GET /v1/service/1.json

####Respuesta

```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/service/1.json",
     "id": 1,  
     "createDate": 1475625600,
     "monthServ":10,
     "yearServ": 2016,
     "applicantId": 9,
     "applicantName": "Juan Andres Macaya" ,
     "logerId": 9,
     "logerName": "Juan Andres Macaya" ,
     "tagService": "articulos de ingeniieria" ,
     "servDetail": {
        "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json"
     }  
  }  
}
```

# GET Servicios de un Centro de Costo

```json GET /v1/services.json?ccostId=2&expand=[servDetail] ```  retornará servicios del centro de costo especificado por su identificador.

####Parametros

* ccostId, identificador del centro de costo.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/services.json?ccostId=2&expand=[servDetail] ```

####Respuesta

```json
{
  "code": 200, 
  "data": {
    "href": "https://api.imagestion.cl/v1/services.json",
    "count": 2,
    "limit": 25,
    "offset": 0,      
    "services": [
    {
     "href": "https://api.imagestion.cl/v1/services/1.json",
      "id": 1,
      "createDate": 1475625600,
      "monthServ": 10,
      "yearServ": 2016,
      "tagService": "artuclos de ingeniieria", 
      "servDetail": [         
      {
         "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json",
         "servId": 1,         
         "dateServ": 1475625600,
         "monthServ": 10,
         "monthNameServ": "Octubre",
         "yearServ": 2016,
         "applicantId": 9,
                 "applicantName": "Juan Andres Macaya" ,
                  "logUserId": "9",
                  "logUserName": "Juan Andres Macaya",
                  "productId": 2,
                  "productName": "Servicio de Prueba",
                  "productCode": "S555",
                  "especif": "area de administracion y centro costo produccion",
                  "idCta": 10,
                  "nameCta": "Gastos Generales",
                  "ccostId": 2,
                  "ccostName": "centro de costo 1",
                  "stateId": 0,
                  "stateType": "No Aprobados S/Precio",
                  "order": 0,
                  "provId": 4,
                  "provName": "PUERTO COLUMBO LTDA",
                  "precServ": "10000.0",
                  "aprobUserId": "-",
                  "metringId": 1,
                  "metringName": "Unidad",
                  "detOc": 0,
                  "exangeRate": "1.0",
                  "money": "Peso",
                  "dateValidity": 1475625600,
                  "file": "",
                  "concId": 1,
                  "concName": "Sin Concepto",
                  "pyId": 3,
                  "pyName": "Proyecto 2",
                  "tagServ": "articlos de ingeniieria"
    },
        {
         "href": "https://api.imagestion.cl/v1/service/1/serv_detail.json",
         "servId": 1,         
         "dateServ": 1475625600,
         "monthServ": 10,
         "monthNameServ": "Octubre",
         "yearServ": 2016,
         "applicantId": 9,
                 "applicantName": "Juan Andres Macaya" ,
                  "logUserId": "9",
                  "logUserName": "Juan Andres Macaya",
                  "productId": 2,
                  "productName": "Servicio de Prueba",
                  "productCode": "S4566",
                  "especif": "area de administracion y centro costo produccion",
                  "idCta": 10,
                  "nameCta": "Gastos Generales",
                  "ccostId": 2,
                  "ccostName": "centro de costo 1",
                  "stateId": 0,
                  "stateType": "No Aprobados S/Precio",
                  "order": 0,
                  "provId": 4,
                  "provName": "PUERTO COLUMBO LTDA",
                  "precServ": "10000.0",
                  "aprobUserId": "-",
                  "metringId": 1,
                  "metringName": "Unidad",
                  "detOc": 0,
                  "exangeRate": "1.0",
                  "money": "Peso",
                  "dateValidity": 1475625600,
                  "file": "",
                  "concId": 1,
                  "concName": "Sin Concepto",
                  "pyId": 3,
                  "pyName": "Proyecto 2",
                  "tagServ": "articlos de ingeniieria"
        }
  ]
}
```