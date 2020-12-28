# Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:

```json
{
    "code": 200,
    "data": {
        "href": "http://api.imagestion.cl/v1/egress/45/req_detail.json",
        "id": 45,
        "datePartDeparture": 1515110400,
        "userEmission": "API Bsale",
        "noteEgress": "Egreso por Venta Bsale: guia despacho Nº 2",
        "wineryDescription": "Bodega Central",
        "reqDetail": [
            {
                "href": "http://api.imagestion.cl/v1/egress/45/req_detail.json",
                "id": 45,
                "nameProduct": "Coca Cola 1lt",
                "quantity": "1.0",
                "measuredUnit": "Unidad",
                "centerDescription": "7956 LICEO HOLANDA",
                "wineryDescription": "Bodega Central",
                "projectDescription": "Sin Proyecto",
                "accountDescription": "Maquinarias y equipos",
                "noteItem": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "note": "-",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "internalCode": "1467670425",
                "exitPrice": 12500,
                "total": 12500
            }
        ]
    }
}
```

* **href,** url de la orden de compra(String).         
* **id,** identificador único del egreso (Integer).
* **datePartDeparture,** fecha del parte de salida, se envía en formato GMT (Integer).
* **userEmission,**  nombre del usuario que generó el egreso (String).
* **noteEgress,** nota al pie del egreso (String).
* **wineryDescription,** nombre de la bodega (String).
* **nameProduct,** nombre del producto (String).
* **quantity,** cantidad consumida (Integer).
* **measuredUnit,** nombre de la unidad de medida (String).
* **centerDescription,** nombre del centro de costo (String).
* **wineryDescription,** nombre de la bodega (String).
* **projectDescription,** nombre del proyecto (String).
* **accountDescription,** nombre de la cuenta contable (String).
* **noteItem,** texto de la nota del item consumido (String).
* **expirationDate,** fecha vencimiento GMT (Integer).
* **batchCode,** código de lote del producto (Integer).
* **serialCode,** numero de serie del producto (Integer).
* **internalCode,** codigo interno del producto (String).
* **exitPrice,** precio de salida del producto (Integer).
* **total,** total de salida (Integer).

# GET Lista Consumos

```json GET /v1/egress.json ```

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* idCellar, Permite filtrar por id de la bodega.
* startDate, Permite filtrar por rango inicio fecha de egreso.
* endDate, Permite filtrar por rango fin fecha de egreso.
* productName, Permite filtrar por el nombre del producto.
* proyId, Permite filtrar por el id del proyecto.
* internalCode, Permite filtrar por el código interno del producto.


####Ejemplos

* GET /v1/egress.json?ccostId=2
* GET /v1/egress.json?idCellar=9
* GET /v1/egress.json?startDate=2017-01-01&endDate=2019-03-31
* GET /v1/egress.json?productName=coca cola
* GET /v1/egress/1.json
* GET /v1/egress/5.json?expand=[reqDetail]


####Respuesta

```json
{
    "code": 200,
    "data": {
        "href": "https://api.imagestion.cl/v1/egress.json",
        "count": 12,
        "limit": 25,
        "offset": 0,
        "egress": [
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/8.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "12.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-13",
                "company": "SODIMAC",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Consumo Bsale / Marcelo Soto",
                "departureIdparty": "33",
                "typeConsumption": "Consumo",
                "existenceValue": "250.0",
                "receiver": "Marcelo Soto",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Consumo Bsale / Marcelo Soto",
                "receptionId": "21",
                "idpartEntry": "-",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "1.0",
                "centerDescription": "LOCAL-MALL DEL CENTRO-RANCAGUA",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-19",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: guia despacho Nº 1",
                "departureIdparty": "42",
                "typeConsumption": "Consumo",
                "existenceValue": "150.0",
                "receiver": "Nutrix Imports",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Marcelo Soto",
                "receptionId": "-",
                "idpartEntry": "61",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "10.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Mercaderia",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "960.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "receptionId": "-",
                "idpartEntry": "1",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "7.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "1000.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "-",
                "idpartEntry": "2",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "6.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Mercaderia",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "-",
                "idpartEntry": "4",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "15.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "300.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "-",
                "idpartEntry": "16",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "50.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "-",
                "idpartEntry": "21",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "10.0",
                "centerDescription": "Centro Costo General",
                "accountDescription": "Mercaderia",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "-",
                "idpartEntry": "24",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "100.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "10504.2",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "53.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "10.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-26",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Comprobante de Venta Nº 2",
                "departureIdparty": "44",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "1.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2018-01-05",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: guia despacho Nº 2",
                "departureIdparty": "45",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "Gustavo Montero",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            }
        ]
    }
}
```

* **href,** url del egreso (String). 
* **count,** cantidad de egresos listados (Integer).
* **limit,** límite de los egresos desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **idPourchase,** vínculo a identificador único de la orden de compra (Integer).
* **nameProduct,** nombre del producto (String).
* **measuredUnit,** nombre de la unidad de medida (String)
* **quantity,** cantidad egresada (Integer).
* **centerDescription,** nombre del centro de costo (String)
* **accountDescription,** nombre de la cuenta contable (String)
* **projectDescription,** nombre del proyecto (String)
* **consumptionDate,** fecha del egreso GMT (Integer)
* **company,** nombre del proveedor (String)
* **responsableConsumption,** nombre del usuario emisor del consumo (String)
* **descriptionWinery,** nombre de la bodega (String)
* **note,** nota del egreso (String).
* **departureIdparty,** id del parte de salida (Integer)
* **typeConsumption,** tipo de egreso (Integer)
* **existenceValue,** valor de egreso (Integer).
* **receiver,** nombre del usuario receptor del egreso (String).
* **expirationDate,** fecha de vencimiento GMT (Integer).
* **batchCode,** código de lote (Integer).
* **serialCode,** numero de serie del producto(Integer).
* **noteDetail,** nota egreso del producto (String).
* **receptionId,** número de recepción (Integer).
* **idpartEntry,** número del parte de entrada (Integer).
* **internalCode,** código interno del producto (String).


# GET Único egreso

```json GET /v1/egress/1.json ```   retornará un consumo específico.

####Parametros

el numero, identificador del consumo.

####Ejemplos

```json GET /v1/egress/1.json ```

####Respuesta

```json
{
    "code": 200,
    "data": {
        "href": "https://api.imagestion.cl/v1/egress/45/req_detail.json",
        "id": 45,
        "datePartDeparture": 1515110400,
        "userEmission": "API Bsale",
        "noteEgress": "Egreso por Venta Bsale: guia despacho Nº 2",
        "wineryDescription": "Bodega Central",
        "reqDetail": {
            "href": "https://api.imagestion.cl/v1/egress/45/req_detail.json"
        }
    }
}
```

# GET Egresos para un Centro de Costo

```json GET /v1/egress.json?ccostId=1&expand=[reqDetail] ```  retornara egresos  del centro de costo 

especificado por su identificador.

####Parametros

* ccostId, identificador del centro de costo.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/egress.json?ccostId=2&expand=[reqDetail] ```

####Respuesta

```json
{
    "code": 200,
    "data": {
        "href": "https://api.imagestion.cl/v1/egress.json",
        "count": 8,
        "limit": 25,
        "offset": 0,
        "egress": [
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/8.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "12.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-13",
                "company": "SODIMAC",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Consumo Bsale / Marcelo Soto",
                "departureIdparty": "33",
                "typeConsumption": "Consumo",
                "existenceValue": "250.0",
                "receiver": "Marcelo Soto",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Consumo Bsale / Marcelo Soto",
                "receptionId": "21",
                "idpartEntry": "-",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "5.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-19",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "PUERTO VARAS",
                "note": "Consumo Bsale / Marcelo Soto",
                "departureIdparty": "37",
                "typeConsumption": "Consumo",
                "existenceValue": "250.0",
                "receiver": "Marcelo Soto",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Consumo Bsale / Marcelo Soto",
                "receptionId": "-",
                "idpartEntry": "56",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "6.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Insumos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-19",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "PUERTO VARAS",
                "note": "Consumo Bsale / Marcelo Soto",
                "departureIdparty": "37",
                "typeConsumption": "Consumo",
                "existenceValue": "250.0",
                "receiver": "Marcelo Soto",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Consumo Bsale / Marcelo Soto",
                "receptionId": "-",
                "idpartEntry": "58",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
                "measuredUnit": "Unidad",
                "quantity": "2.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Mercaderia",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-19",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "PUERTO VARAS",
                "note": "Egreso por Venta Bsale: Factura Nº 1",
                "departureIdparty": "38",
                "typeConsumption": "Consumo",
                "existenceValue": "250.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Marcelo Soto",
                "receptionId": "-",
                "idpartEntry": "59",
                "internalCode": "123"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "100.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "10504.2",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "53.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-22",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Factura Nº 2",
                "departureIdparty": "43",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  S?enz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "10.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2017-12-26",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: Comprobante de Venta Nº 2",
                "departureIdparty": "44",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            },
            {
                "idPourchase": "https://api.imagestion.cl/v1/order/.json",
                "nameProduct": "Coca Cola 1lt",
                "measuredUnit": "Unidad",
                "quantity": "1.0",
                "centerDescription": "7956 LICEO HOLANDA",
                "accountDescription": "Maquinarias y equipos",
                "projectDescription": "Sin Proyecto",
                "consumptionDate": "2018-01-05",
                "company": "-",
                "responsableConsumption": "A.Bsale",
                "descriptionWinery": "Bodega Central",
                "note": "Egreso por Venta Bsale: guia despacho Nº 2",
                "departureIdparty": "45",
                "typeConsumption": "Consumo",
                "existenceValue": "12500.0",
                "receiver": "Gustavo Montero",
                "expirationDate": "-",
                "batchCode": "-",
                "serialCode": "-",
                "noteDetail": "Egreso por Venta Bsale / Rodrigo  Sáenz",
                "receptionId": "6",
                "idpartEntry": "-",
                "internalCode": "1467670425"
            }
        ]
    }
}
```

# POST  un Consumo

```json
POST /v1/egress.json
```

Se debe enviar un Json con la siguiente estructura.

```json
{
        "departureDate":"1476403200",
	"idEmployee": "48",
	"idCellar": "1",
	"idUserDeparture": "48",
	"noteDeparture": "GENERAL",
	"userReceptDeparture": "Juan Perez Villanueva",
	"detDeparture": [{
			"quantityConsumption": 6,
			"productId": 20,
			"unitId": 59,
			"ccostId": 4,
			"ctaId": 2,
			"concId": 1,
			"pyId": 1,
			"prize": 99,
			"noteConsumption": "prueba uno"
		},
		{
			"quantityConsumption": 3,
			"productId": 21,
			"unitId": 21,
			"ccostId": 4,
			"ctaId": 2,
			"concId": 1,
			"pyId": 1,
			"prize": 39,
			"noteConsumption": "prueba DOS"
		}
		
	]
}
```

* **departureDate,** fecha del consumo, se envía en formato GMT (Integer).         
* **idEmployee,** identificador del empleado (Integer).
* **idCellar,** identificador de la bodega (Integer).
* **idUserDeparture,** identificador del usuario consumo (Integer).
* **noteDeparture,** nota general del consumo (String).
* **userReceptDeparture,** nombre del usuario que recibe los materiales a consumir (String).  
* **quantityConsumption,** cantidad a consumir (double).
* **productId,** identificador del producto (Integer).
* **unitId,** identificador de la unidad de medida (Integer).
* **ccostId,** identificador del centro de costo (Integer).
* **ctaId,** identificador de la cuenta contable(Integer).
* **concId,** identificador del concepto de imputación (Integer).
* **pyId,** identificador del proyecto (Integer).
* **prize,** precio del consumo (double).
* **noteConsumption,** nota detalle de producto del consumo (String).


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/egress/37.json",
    "id": 54,
    "datePartDeparture": 1476403200,
    "userEmission": "Soporte Imx",
    "noteEgress": "GENERAL",
    "wineryDescription": "Bodega Central",
    "reqDetail": {
         "href": "https://api.imagestion.cl/v1/egress/54/req_detail.json"
    }
}
```