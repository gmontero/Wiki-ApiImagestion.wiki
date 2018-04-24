# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/receptions.json",
    "count": 12,
    "limit": 50,
    "offset": 0,
    "receptions": [
      {
        "recid": 4,
        "recDate": 1494288000,
        "recRecCode": "48",
        "nameRec": "Soporte Imx",
        "recPlace": "Proveedor",
        "orderNumber": 8,
        "docType": "Factura",
        "docNumber": "345354",
        "recDetail": {
          "href": "https://api.imagestion.cl/v1/reception/4/rec_detail.json"
        }
      }
    ]
  }
}
```

* **href,** url de la recepción(String).         
* **recid,** identificador único de la recepción (Integer).
* **recDate,** fecha de recepción se envía en formato GMT (Integer).
* **recRecCode,** identificador único del usuario que realizó la recepción (Integer).
* **nameRec,** nombre del usuario que realizó la recepción (String).
* **recPlace,** lugar donde se realizó la recepción (String).
* **orderNumber,** numero de la orden de compra asociada a la recepción (String).
* **docType,** tipo documento de recepción (String).
* **docNumber,** numero documento de recepción (String).
* **recDetail,** nodo que contiene el detalle de la recepción.

# GET Lista Recepción

```json GET /v1/receptions.json ```

####Parametros

* range, Permite filtrar por rango de meses y año.
* orderId, Permite filtrar por id o numero de orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/receptions.json?range[1,10,2016]
* GET /v1/receptions.json?orderId=14582
* GET /v1/receptions.json?range[1,10,2016]&expand=[recDetail]


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/receptions.json",
    "count": 12,
    "limit": 50,
    "offset": 0,
    "receptions": [      
      {
        "recid": 18,
        "recDate": 1513123200,
        "recRecCode": "10",
        "nameRec": "Marcelo Soto",
        "recPlace": "Bodega Central",
        "orderNumber": 7,
        "docType": "Factura",
        "docNumber": "67",
        "recDetail": [
          {
            "href": "https://api.imagestion.cl/v1/reception/18/rec_detail.json",
            "recId": 18,
            "detailRecId": 26,
            "prodId": 11,
            "prodName": "producto 20",
            "uniId": 1,
            "uniName": "Unidad",
            "orderId": 7,
            "quantity": "58.0",
            "price": "1000",
            "quantityRec": "58.0",
            "statusOrder": "Recepcionada",
            "orderDetailId": 53
          }
        ]
      },
      {
        "recid": 21,
        "recDate": 1513123200,
        "recRecCode": "10",
        "nameRec": "Marcelo Soto",
        "recPlace": "Proveedor",
        "orderNumber": 8,
        "docType": "Factura",
        "docNumber": "123",
        "recDetail": [
          {
            "href": "https://api.imagestion.cl/v1/reception/21/rec_detail.json",
            "recId": 21,
            "detailRecId": 29,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "uniId": 1,
            "uniName": "Unidad",
            "orderId": 8,
            "quantity": "35.0",
            "price": "1000",
            "quantityRec": "35.0",
            "statusOrder": "Recepcionada",
            "orderDetailId": 54
          }
        ]
      },
      {
        "recid": 22,
        "recDate": 1513209600,
        "recRecCode": "10",
        "nameRec": "Marcelo Soto",
        "recPlace": "Proveedor",
        "orderNumber": 13,
        "docType": "Guia",
        "docNumber": "5525",
        "recDetail": [
          {
            "href": "https://api.imagestion.cl/v1/reception/22/rec_detail.json",
            "recId": 22,
            "detailRecId": 30,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "uniId": 1,
            "uniName": "Unidad",
            "orderId": 13,
            "quantity": "50.0",
            "price": "1000",
            "quantityRec": "19.0",
            "statusOrder": "Recepcionada",
            "orderDetailId": 60
          }
        ]
      },
      {
        "recid": 23,
        "recDate": 1513641600,
        "recRecCode": "10",
        "nameRec": "Marcelo Soto",
        "recPlace": "Proveedor",
        "orderNumber": 13,
        "docType": "Factura",
        "docNumber": "56",
        "recDetail": [
          {
            "href": "https://api.imagestion.cl/v1/reception/23/rec_detail.json",
            "recId": 23,
            "detailRecId": 31,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "uniId": 1,
            "uniName": "Unidad",
            "orderId": 13,
            "quantity": "50.0",
            "price": "1000",
            "quantityRec": "31.0",
            "statusOrder": "Recepcionada",
            "orderDetailId": 60
          }
        ]
      }
    ]
  }
}
```

* **href,** url de la recepción (String). 
* **count,** cantidad de detalles de la recepción (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **recid,** identificador único de la recepción (Integer).
* **recDate,** fecha de la recepción se envia en formato GMT (Integer).
* **recRecCode,** identificador del usuario que realizó la recepción (Integer)
* **nameRec,** nombre del usuario que realizó la recepción se envia en formato GMT (Integer).
* **recPlace,** lugar de recepción (String)
* **orderNumber,** numero de la orden de compra asociada a la recepción (Integer)
* **docType,** tipo documento de recepción (String)
* **docNumber,** numero documento de recepción (Integer)
* **recId,** identificador único de la recepción (Integer).
* **detailRecId,** identificador único del detalle de recepción (Integer).
* **prodId,** identificador único del producto (Integer).
* **prodName,** nombre del producto (String).
* **uniId,** identificador único de la unidad de medida del producto (Integer).
* **uniName,** nombre de la unidad de medida del producto (String)
* **orderId,** numero de la orden de compra (Integer).
* **quantity,** cantidad(producto) de la orden de compra (Integer).
* **price,** valor del precio del producto de la orden de compra (Integer).
* **quantityRec,** cantidad(producto) recepcionado de la orden de compra (Integer).
* **statusOrder,** estado de la orden de compra (String).
* **orderDetailId,** identificador único del detalle de la orden de compra (Integer).


# GET Detalle Única Recepción

```json GET /v1/reception/1/rec_detail.json ```   retornará una recepción específica.

####Parametros

el numero, identificador de la recepción.

####Ejemplos

```json GET /v1/reception/1/rec_detail.json ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/reception/18/rec_detail.json",
    "recId": 18,
    "detailRecId": 26,
    "prodId": 11,
    "prodName": "producto 20",
    "uniId": 1,
    "uniName": "Unidad",
    "orderId": 7,
    "quantity": "58.0",
    "price": "1000",
    "quantityRec": "58.0",
    "statusOrder": "Recepcionada",
    "orderDetailId": 53
  }
}
```
