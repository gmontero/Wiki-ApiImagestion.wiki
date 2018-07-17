# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/order/1.json",
     "id": 1,  
     "dateCreate": 1475625600,
     "city": "Santiago",
     "dateDelivery": 1467590400,
     "payForm": "Contado",
     "applicantId": 9,
     "applicantName": "Juan Andres Macaya" ,
     "note": "prueba",
     "typeTax": "IVA",
     "status": 6,
     "statusName": "Recepcionada",
     "priority": "normal",
     "monthSpending": 7,
     "yearSpending": 2016,
     "money": "Peso",
     "exangeRate": "1.0",
     "typeOrder": "Directa",
     "specialTax": "0.0",
     "provID": "https://api.imagestion.cl/v1/provider/1.json",
     "payMonth": 7,
     "dateApr": 1467590400,
     "keyOc": "b90aab893b",
     "userGenOrder": "Juan Andres Macaya",
     "ocDetail": {
        "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json"
     }  
  }  
}
```

* **href,** url de la orden de compra(String).         
* **id,** identificador único de la orden de compra (Integer).
* **city,** ciudad donde se emite la orden de compra (String).
* **dateDelivery,**  fecha de la orden de compra, se envía en formato GMT (Integer).
* **applicantId,** identificador del usuario que solicita la orden de compra (Integer).
* **applicantName,** nombre del usuario que solicita la orden de compra (String).
* **note,** nota al pie de la orden de compra (String).
* **status,** estado de la orden de compra (String).
* **statusName,** texto en palabras del estado de la orden de compra (String).
* **priority,** nivel de prioridad para aprobación de la orden de compra (String).
* **monthSpending,** mes del gasto (Integer).
* **yearSpending,** año del gasto (Integer).
* **money,** moneda de la orden de compra (String).
* **exangeRate,** valor de la moneda de la orden de compra (Integer).
* **typeOrder,** tipo de orden de compra (String).
* **specialTax,** valor impuesto especial (Integer).
* **provID,** url con los datos del proveedor (String).
* **payMonth,** mes del pago de la orden de compra (Integer).
* **dateApr,** fecha de aprobación de la la orden de compra se envía en formato GMT (Integer).
* **keyOc,** codigo único de la orden de compra (String).
* **userGenOrder,** nombre del usuario que generó la orden de compra (String).
* **ocDetail,** nodo que contiene el detalle de la orden de compra.

# GET Lista Orden de Compra

```json GET /v1/orders.json ```

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* solId, Permite filtrar por id del usuario solicitante servicio.
* datePurchase, Permite filtrar por fecha orden de compra.
* state, Permite filtrar por estado(en palabras) del servicio.
* numero, numero del id del requerimiento.
* range, rango de mes y año gasto.
* proveeRut, rut proveedor.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/orders.json?ccostId=2
* GET /v1/orders.json?solId=9
* GET /v1/orders.json?datePurchase=1467590400
* GET /v1/orders.json?state=Recepcionada
* GET /v1/order/1.json
* GET /v1/orders.json?range[1,10,2016]
* GET /v1/orders.json?proveeRut=15329172-1
* GET /v1/orders.json?ccostId=2&expand=[ocDetail]
* GET /v1/order/5.json?expand=[ocProveeId]
* GET /v1/order/5.json?expand=[ocProdId]
* GET /v1/order/5.json?expand=[ocCycle]
* GET /v1/orders.json?contableId=1234

####Respuesta

```json
{
  "code": 200, 
  "data": {
    "href": "https://api.imagestion.cl/v1/orders.json",
    "count": 2,
    "limit": 50,
    "offset": 0,      
    "orders": [
    {
      "href": "https://api.imagestion.cl/v1/order/1.json",
      "id": 1,
      "dateCreate": 1467590400, 
      "city": "Santiago", 
      "dateDelivery": 1467590400, 
      "payForm": "Contado", 
      "applicantId": 9,
      "applicantName": "Juan Andres Macaya" ,
      "note": "prueba", 
      "typeTax": "IVA", 
      "status": 6,
      "statusName": "Recepcionada", 
      "priority": "Normal", 
      "monthSpending": 7,
      "yearSpending": 2016,
      "money": "Peso", 
      "exangeRate": "1,0", 
      "typeOrder": "Directa", 
      "specialTax": "0.0", 
      "provID": "https://api.imagestion.cl/v1/provider/1.json",
      "payMonth": 7,
      "dateApr": 1467590400, 
      "keyOc": "b90aab893b", 
      "userGenOrder": "C.Pinto", 
      "ocDetail": [         
      {
         "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json",
         "Id": 1,         
         "orderId": 1,   
         "prodId":  3,           
         "prodName": "Coca Cola 1lt",
         "prodCode": "85452545htyd",
         "quantity": "10.0",
         "for_assign": "10.0",
         "for_billing": "10.0",
         "uniName": "Unidad",
         "price": "650.0",
         "total": "6500.0",
         "discount": "0.0",
         "totwithDesc": "6500.0",
         "especif": "-",
         "pyName": "Sin Proyecto",
         "ctaName": "Insumos",
         "concName": "Sin Concepto",
         "ccostName": "Centro Costo General",
         "typeProd": "Producto"
    },
    {
         "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json",
         "Id": 1,         
         "orderId": 1,   
         "prodId":  3,           
         "prodName": "Coca Cola 1lt",
         "prodCode": "85452545htyd",
         "quantity": "10.0",
         "uniName": "Unidad",
         "price": "650.0",
         "total": "6500.0",
         "discount": "0.0",
         "totwithDesc": "6500.0",
         "especif": "-",
         "pyName": "Sin Proyecto",
         "ctaName": "Insumos",
         "concName": "Sin Concepto",
         "ccostName": "Centro Costo General",
         "typeProd": "Producto"
     }
  ]
}
```

* **href,** url de la orden de compra (String). 
* **count,** cantidad de detalles del servicio (Integer).
* **limit,** límite de servicios desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **id,** identificador único de la orden de compra (Integer).
* **dateCreate,** fecha de la orden de compra se envia en formato GMT (Integer).
* **city,** ciudad emision de la orden de compra (String)
* **dateDelivery,** fecha de la orden de compra se envia en formato GMT (Integer).
* **payForm,** forma de pago de la orden de compra (String)
* **applicantId,** usuario que solicita la orden de compra (Integer)
* **applicantName,** nombre usuario que solicita  la orden de compra (String)
* **note,** nota final de la orden de compra (String)
* **typeTax,** tipo impuesto de la orden de compra (String)
* **status,** estado de la orden de compra (String)
* **estadoNombre,** texto en palabras del estado de la orden de compra (String)
* **priority,** prioridad emisión de la orden de compra (String).
* **monthSpending,** mes del pago la orden de compra (Integer)
* **yearSpending,** año del pago la orden de compra (Integer)
* **money,** moneda de la orden de compra (String).
* **exangeRate,** valor de la moneda de la orden de compra (Integer).
* **typeOrder,** tipo orden de compra (String).
* **specialTax,** impuesto especial de la orden de compra (String).
* **provID,** url con los datos del proveedor(String).
* **payMonth,** mes del pago (String).
* **dateApr,** fecha aprobación de la orden de compra se envia en formato GMT
* **keyOc,** llave de la orden de compra (String).
* **userGenOrder,** usuario que generó la orden de compra
* **id,** identificador del detalle de la orden de compra (Integer).
* **orderId,** identificador de la orden de compra (Integer).
* **prodId,** identificador del producto del detalle de la orden de compra  (Integer).
* **prodName,** nombre del producto del detalle de la orden de compra (String).
* **prodCode,** SKU del producto del detalle de la orden de compra (String).
* **quantity,** cantidad del producto del detalle de la orden de compra (Integer).
* **for_assign,** cantidad de la oc por recepcionar en bodega(Integer).
* **for_billing,** cantidad de la oc por facturar para pago(Integer).
* **uniName,** texto en palabras de la unidad de medida del producto del detalle de la orden de compra (String).
* **price,** precio del producto del detalle de la orden de compra (String).
* **total,** monto resultante entre la cantidad por el precio del detalle de la orden de compra (String).
* **discount,** monto del descuento del producto del detalle de la orden de compra  (String).
* **totwithDesc,** monto del total con descuento incluido del producto del detalle de la orden de compra (String).
* **especif,** detalle de la especificación del producto del detalle de la orden de compra (String).
* **pyName,** nombre del proyecto del detalle de la orden de compra (String).
* **ctaName,** nombre de la cuenta contable del detalle de la orden de compra (String).
* **concName,** nombre del concepto de imputación del detalle de la orden de compra (String).
* **ccostName,** nombre del centro de costo del detalle de la orden de compra (String).
* **typeProd,** tipo del producto del detalle de la orden de compra (String).


# GET Única Orden de Compra

```json GET /v1/order/1.json ```   retornará una orden de compra específica.

####Parametros

el numero, identificador del servicio.

####Ejemplos

```json GET /v1/order/1.json ```

####Respuesta

```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/order/1.json",
     "id": 1,  
     "dateCreate": 1475625600,
     "city": "Santiago",
     "dateDelivery": 1467590400,
     "payForm": "Contado",
     "applicantId": 9,
     "applicantName": "Juan Andres Macaya" ,
     "note": "prueba",
     "typeTax": "IVA",
     "status": 6,
     "statusName": "Recepcionada",
     "priority": "normal",
     "monthSpending": 7,
     "yearSpending": 2016,
     "money": "Peso",
     "exangeRate": "1.0",
     "typeOrder": "Directa",
     "specialTax": "0.0",
     "provID": "https://api.imagestion.cl/v1/provider/1.json",
     "payMonth": 7,
     "dateApr": 1467590400,
     "keyOc": "b90aab893b",
     "userGenOrder": "Juan Andres Macaya",
     "ocDetail": {
        "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json"
     }  
  }  
}
```

# GET Órdenes de compra para un Centro de Costo

```json GET /v1/orders.json?ccostId=1&expand=[ocDetail] ```  retornara órdenes de compra  del centro de costo 

especificado por su identificador.

####Parametros

* ccostId, identificador del centro de costo.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/orders.json?ccostId=2&expand=[ocDetail] ```

####Respuesta

```json
{
  "code": 200, 
  "data": {
    "href": "https://api.imagestion.cl/v1/orders.json",
    "count": 2,
    "limit": 50,
    "offset": 0,      
    "orders": [
    {
      "href": "https://api.imagestion.cl/v1/order/1.json",
      "id": 1,
      "dateCreate": 1467590400, 
      "city": "Santiago", 
      "dateDelivery": 1467590400, 
      "payForm": "Contado", 
      "applicantId": 9,
      "applicantName": "Juan Andres Macaya" ,
      "note": "prueba", 
      "typeTax": "IVA", 
      "status": 6,
      "statusName": "Recepcionada", 
      "priority": "Normal", 
      "monthSpending": 7,
      "yearSpending": 2016,
      "money": "Peso", 
      "exangeRate": "1,0", 
      "typeOrder": "Directa", 
      "specialTax": "0.0", 
      "provID": "https://api.imagestion.cl/v1/provider/1.json",
      "payMonth": 7,
      "dateApr": 1467590400, 
      "keyOc": "b90aab893b", 
      "userGenOrder": "C.Pinto", 
      "ocDetail": [         
      {
         "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json",
         "Id": 1,         
         "orderId": 1,   
         "prodId":  3,           
         "prodName": "Coca Cola 1lt",
         "prodCode": "85452545htyd",
         "quantity": "10.0",
         "for_assign": "10.0",
         "for_billing": "10.0",
         "uniName": "Unidad",
         "price": "650.0",
         "total": "6500.0",
         "discount": "0.0",
         "totwithDesc": "6500.0",
         "especif": "-",
         "pyName": "Sin Proyecto",
         "ctaName": "Insumos",
         "concName": "Sin Concepto",
         "ccostName": "Centro Costo General",
         "typeProd": "Producto"
    },
    {
         "href": "https://api.imagestion.cl/v1/order/1/oc_detail.json",
         "Id": 1,         
         "orderId": 1,   
         "prodId":  3,           
         "prodName": "Coca Cola 1lt",
         "prodCode": "85452545htyd",
         "quantity": "10.0",
         "for_assign": "10.0",
         "for_billing": "10.0",
         "uniName": "Unidad",
         "price": "650.0",
         "total": "6500.0",
         "discount": "0.0",
         "totwithDesc": "6500.0",
         "especif": "-",
         "pyName": "Sin Proyecto",
         "ctaName": "Insumos",
         "concName": "Sin Concepto",
         "ccostName": "Centro Costo General",
         "typeProd": "Producto"
    }
  ]
}
```

# GET Orden de compra expansible por Proveedor
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5.json?expand=[ocProveeId] ```  retornara la orden de compra con datos provedor

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/order/5.json?expand=[ocProveeId] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/5.json",
    "id": 5,
    "dateCreate": 1474416000,
    "city": "Santiago",
    "dateDelivery": 1474416000,
    "payForm": "Contado",
    "applicantId": "48",
    "applicantName": "Soporte Imx",
    "typeTax": "IVA",
    "status": 6,
    "statusName": "Recepcionada",
    "priority": "normal",
    "monthSpending": 9,
    "yearSpending": 2016,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Requerimiento",
    "specialTax": "0.0",
    "provId": "https://api.imagestion.cl/v1/provider/4.json",
    "payMonth": 9,
    "dateApr": 1474468781,
    "printOc": "https://api.imagestion.cl/v1/printOc/5.json",
    "keyOc": "cbb9b6f576",
    "userGenOrder": "C.Pinto",
    "ocDetail": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail.json"
    },
    "ocProvee": [
      {
        "proveeRut": "76008959-1",
        "proveeName": "PUERTO COLUMBO LTDA",
        "proveeAddress": " fgbfgh",
        "proveePhone1": " fghghf",
        "proveeFax": "5454",
        "proveeContact": "ttrtr",
        "proveeCity": " trytry",
        "proveeActivity": " trytryry",
        "proveeStatus": "Activo",
        "proveeRzsoc": "tryry",
        "proveeEmail": "a@a.cl",
        "proveeCritic": "No",
        "proveeNote": " tytrytr",
        "proveeTpay": "https://api.imagestion.cl/v1/typepay/1.json"
      }
    ],
    "ocProdId": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_prod.json"
    },
    "ocCycle": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_cycle.json"
    }
  }
}
```


# GET Orden de compra expansible por Ciclo Aprobación
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5.json?expand=[ocCycle] ```  retornara la orden de compra con datos del ciclo aprobación.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/order/5.json?expand=[ocCycle] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/5.json",
    "id": 5,
    "dateCreate": 1474416000,
    "city": "Santiago",
    "dateDelivery": 1474416000,
    "payForm": "Contado",
    "applicantId": "48",
    "applicantName": "Soporte Imx",
    "typeTax": "IVA",
    "status": 6,
    "statusName": "Recepcionada",
    "priority": "normal",
    "monthSpending": 9,
    "yearSpending": 2016,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Requerimiento",
    "specialTax": "0.0",
    "provId": "https://api.imagestion.cl/v1/provider/4.json",
    "payMonth": 9,
    "dateApr": 1474468781,
    "printOc": "https://api.imagestion.cl/v1/printOc/5.json",
    "keyOc": "cbb9b6f576",
    "userGenOrder": "C.Pinto",
    "ocDetail": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail.json"
    },
    "ocProvee": {
      "href": "https://api.imagestion.cl/v1/provider/4.json"
    },
    "ocProdId": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_prod.json"
    },
    "ocCycle": [
      {
        "nameUserProposed": "Soporte",
        "firstUserProposed": "Imx",
        "proposedLevel": 1,
        "nameUserApproved": "Soporte",
        "firstUserApproved": "Imx",
        "approvedLevel": 1,
        "dateApproved": "2016-09-21T14:39:41.000Z"
      }
    ]
  }
}
```

# GET Orden de compra expansible por Producto
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5.json?expand=[ocProdId] ```  retornara la orden de compra con datos de productos.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/order/5.json?expand=[ocProdId] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/5.json",
    "id": 5,
    "dateCreate": 1474416000,
    "city": "Santiago",
    "dateDelivery": 1474416000,
    "payForm": "Contado",
    "applicantId": "48",
    "applicantName": "Soporte Imx",
    "typeTax": "IVA",
    "status": 6,
    "statusName": "Recepcionada",
    "priority": "normal",
    "monthSpending": 9,
    "yearSpending": 2016,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Requerimiento",
    "specialTax": "0.0",
    "provId": "https://api.imagestion.cl/v1/provider/4.json",
    "payMonth": 9,
    "dateApr": 1474468781,
    "printOc": "https://api.imagestion.cl/v1/printOc/5.json",
    "keyOc": "cbb9b6f576",
    "userGenOrder": "C.Pinto",
    "ocDetail": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail.json"
    },
    "ocProvee": {
      "href": "https://api.imagestion.cl/v1/provider/4.json"
    },
    "ocProdId": [
      {
        "id": 1,
        "nameProd": "Producto de Prueba",
        "typeProd": "Producto",
        "nameFam": "Familia General",
        "nameCat": "Categoria General",
        "codProd": "123",
        "statusProd": "activo"
      }
    ],
    "ocCycle": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_cycle.json"
    }
  }
}
```

# GET Orden de compra expansible por Detalle
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5.json?expand=[ocDetail] ```  retornara la orden de compra con datos del detalle de la orden.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/order/5.json?expand=[ocDetail] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/5.json",
    "id": 5,
    "dateCreate": 1474416000,
    "city": "Santiago",
    "dateDelivery": 1474416000,
    "payForm": "Contado",
    "applicantId": "48",
    "applicantName": "Soporte Imx",
    "typeTax": "IVA",
    "status": 6,
    "statusName": "Recepcionada",
    "priority": "normal",
    "monthSpending": 9,
    "yearSpending": 2016,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Requerimiento",
    "specialTax": "0.0",
    "provId": "https://api.imagestion.cl/v1/provider/4.json",
    "payMonth": 9,
    "dateApr": 1474468781,
    "printOc": "https://api.imagestion.cl/v1/printOc/5.json",
    "keyOc": "cbb9b6f576",
    "userGenOrder": "C.Pinto",
    "ocDetail": [
      {
        "href": "https://api.imagestion.cl/v1/order/5/oc_detail.json",
        "id": 5,
        "orderId": 5,
        "prodtId": 1,
        "prodName": "Producto de Prueba",
        "prodCode": "85452545htyd",
        "quantity": "10.0",
        "for_assign": "10.0",
        "for_billing": "10.0",
        "uniName": "Unidad",
        "price": "990.0",
        "total": "9900.0",
        "discount": "0.0",
        "totwithDesc": "9900.0",
        "especif": "-",
        "pyName": "Sin Proyecto",
        "ctaName": "Mercaderia",
        "concName": "Sin Concepto",
        "ccostName": "Centro Costo General",
        "typeProd": "Producto",
        "reqId": "https://api.imagestion.cl/v1/requirement/15/req_detail.json",
        "detFactId": 1
      }
    ],
    "ocProvee": {
      "href": "https://api.imagestion.cl/v1/provider/4.json"
    },
    "ocProdId": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_prod.json"
    },
    "ocCycle": {
      "href": "https://api.imagestion.cl/v1/order/5/oc_detail_cycle.json"
    }
  }
}
```

# GET Orden de compra solo ver productos
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5/oc_detail_prod.json ```  retornara productos de la orden de compra.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.

####Ejemplos

```json GET /v1/order/5/oc_detail_prod.json ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 1,
    "nameProd": "Producto de Prueba",
    "typeProd": "Producto",
    "nameFam": "Familia General",
    "nameCat": "Categoria General",
    "codProd": "123",
    "statusProd": "activo"
  }
}
```
* **id,** identificador del producto(Integer).         
* **nameProd,** nombre del producto (String).
* **proposedLevel,** nivel de aprobación del usuario propuesto para aprobar (String).
* **nameFam,**  nombre de la familia de producto (String).
* **nameCat,** nombre de la categoria de producto (String).
* **codProd,** codigo interno del producto (String).
* **statusProd,**  estado del producto (String).


# GET Orden de compra solo ver el Ciclo Aprobación Orden 
# (sólo para órdenes aprobadas o recepcionadas)

```json GET /v1/order/5/oc_detail_cycle.json ```  retornara el ciclo de aprobación de la orden de compra.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.

####Ejemplos

```json GET /v1/order/5/oc_detail_cycle.json ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "nameUserProposed": "Soporte",
    "firstUserProposed": "Imx",
    "proposedLevel": 1,
    "nameUserApproved": "Soporte",
    "firstUserApproved": "Imx",
    "approvedLevel": 1,
    "dateApproved": "1474416000"
  }
}
```


* **nameUserProposed,** nombre usuario propuesto para aprobar(String).         
* **firstUserProposed,** apellido del usuario propuesto para aprobar (String).
* **proposedLevel,** nivel de aprobación del usuario propuesto para aprobar (String).
* **nameUserApproved,**  nombre del usuario que aprobó (String).
* **firstUserApproved,** apellido del usuario que aprobó (String).
* **approvedLevel,** nivel del usuario que aprobó (String).
* **dateApproved,**  fecha y hora de aprobación de la la orden de compra se envía en formato GMT (Integer).



# GET Orden de compra expansible por Detalle
# (para órdenes NO aprobadas ni recepcionadas)

```json GET /v1/order/5.json?expand=[ocDetail] ```  retornara la orden de compra con datos del detalle de la orden.

especificado por su identificador.

####Parametros

* numero, identificador de la orden de compra.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/order/5.json?expand=[ocDetail] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/2.json",
    "id": 2,
    "dateCreate": 1471392000,
    "city": "Santiago",
    "dateDelivery": 1471392000,
    "payForm": "Contado",
    "applicantId": "9",
    "applicantName": "Juan Pablo Makerly",
    "note": "reposicion reposicion",
    "typeTax": "IVA",
    "status": 0,
    "statusName": "No Aprobada",
    "priority": "normal",
    "monthSpending": 8,
    "yearSpending": 2016,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Directa",
    "specialTax": "0.0",
    "provId": "https://api.imagestion.cl/v1/provider/1.json",
    "payMonth": 8,
    "keyOc": "45d092d283",
    "userGenOrder": "C.Pinto",
    "ocDetail": [
      {
        "href": "https://api.imagestion.cl/v1/order/2/oc_detail.json",
        "id": 2,
        "orderId": 2,
        "prodtId": 1,
        "prodName": "Producto de Prueba",
        "prodCode": "85452545htyd",
        "quantity": "1.0",
        "for_assign": "10.0",
        "for_billing": "10.0",
        "uniName": "Unidad",
        "price": "100000.0",
        "total": "100000.0",
        "discount": "0.0",
        "totwithDesc": "100000.0",
        "especif": "reposición",
        "pyName": "Sin Proyecto",
        "ctaName": "Mercaderia",
        "concName": "Sin Concepto",
        "ccostName": "Centro Costo General",
        "typeProd": "Producto"
      }
    ]
  }
}
```

# POST  una Orden de Compra

```json
POST /v1/order.json
```

Se debe enviar un Json con la siguiente estructura.

```json
{
	"datePurchase": "1476403200",
	"city": "pto.varas",
	"typePay": "Contado",
	"dateDelivery": "1476403200",
	"applicantId": "10995",
	"note": "",
	"tax": "1",
	"status": "0",
	"priority": "normal",
	"monthSpent": "8",
	"yearSpent": "2017",
	"billNUmber": "0",
	"approvalDate": "",
	"approvalUser": "",
	"money": "Peso",
	"rejectionDate": "",
	"rejectionNote": "",
	"exchangeRate": "1",
	"specialTax": "0",
	"discount": "0",
	"consult": "",
	"payMonth": "8",
	"payYear": "2017",
	"validity": "alta",
	"generateOrder": "10995",
	"provisionerId": "1",
	"provisioner": {
		"provCode": "22222222-2",
		"provName": "sodimac",
		"provActivity": "ferreteria",
		"provAddress": "avda.circunvalacion 125",
		"provCity": "puerto montt",
		"provPhone": "5665365658",
		"provContact": "juan perez",
		"provEmail": "jp@sodi.cl"
	},

	"detOrder": [{
			"specification": "medida entre 4 a 6 pulgadas con soporte de goma",
			"productId": 1,
			"price": 100,
			"quantity": 15,
                        "for_assign": "10.0",
                        "for_billing": "10.0",
			"accountId": 1,
			"centerCostId": 3,
			"unityId": 0,
			"conceptId": 1,
			"proyectId": 1,
			"discount": 0
		},
		{
			"specification": "para pernos de 4 pulgadas con golilla y membrana de retencion",
			"productId": 5,
			"price": 1000,
			"quantity": 150,
                        "for_assign": "10.0",
                        "for_billing": "10.0",
			"accountId": 2,
			"centerCostId": 4,
			"unityId": 0,
			"conceptId": 1,
			"proyectId": 2,
			"discount": 0
		},
		{
			"specification": "pintura latex al agua ojala con aislante antihongos incluido",
			"productId": 9,
			"price": 500,
			"quantity": 1,
                        "for_assign": "1.0",
                        "for_billing": "1.0",
			"accountId": 3,
			"centerCostId": 5,
			"unityId": 0,
			"conceptId": 1,
			"proyectId": 3,
			"discount": 0
		}
	]
}
```

* **datePurchase,** fecha de la orden de compra, se envía en formato GMT (Integer).         
* **city,** nombre de la ciudad emisión (String).
* **typePay,** nombre de la forma de pago (String).
* **dateDelivery,** fecha entrega de la orden de compra, se envía en formato GMT (Integer).
* **applicantId,** identificador del usuario que solicita la orden de compra (Integer).
* **note,** nota al pie de la orden de compra (String).  
* **tax,** identificador del tipo impuesto que lleva la orden de compra (Integer).
* **status,** codigo del estado de la orden de compra(0=no aprobada, 1=aprobada, etc.) (Integer).
* **priority,** prioridad de la orden de compra(normal/urgencia) (String).
* **monthSpent,** mes del gasto de la orden de compra (Integer).
* **yearSpent,** año del gasto de la orden de compra(Integer).
* **billNUmber,** numero de la factura(0 para nada) (Integer).
* **approvalDate,** fecha aprobación de la orden de compra, se envía en formato GMT (Integer).
* **approvalUser,** identificador del usuario que aprueba la orden de compra (Integer).
* **money,** nombre de la moneda de la orden de compra(Peso/Dólar/UF,etc) (String).
* **rejectionDate,** fecha de rechazo de la orden de compra, se envía en formato GMT (Integer).
* **rejectionNote,** nota de rechazo de la orden de compra (String).
* **exchangeRate,** valor del tipo cambio de la orden de compra(1 para peso, valor de la uf o dolar) (Integer).
* **specialTax,** valor del impuesto especial de la orden de compra (0 para nada) (Integer).
* **discount,** valor del descuento global de la orden de compra (0 para nada) (Integer).
* **consult,** observación cuando la orden de compra se encuentra en estado en consulta (String).
* **payMonth,** mes del pago de la orden de compra (Integer).
* **payYear,** año del pago de la orden de compra (Integer).
* **validity,** nombre vigencia de la orden de compra(alta/baja/media) (String).
* **generateOrder,** identificador del usuario que genera la orden de compra (Integer).
* **provisionerId,** identificador del proveedor de la orden de compra (Integer).
* **provCode,** rut del proveedor(solo con guion) (String).
* **provName,** nombre del proveedor (String).
* **provActivity,** giro del proveedor (String).
* **provAddress,** dirección del proveedor (String).
* **provCity,** ciudad del proveedor (String).
* **provPhone,** fono contacto proveedor (String).
* **provContact,** nombre del contacto proveedor (String).
* **provEmail,** email del contacto proveedor (String).
* **specification,** especificación del detalle de la orden de compra (String).
* **productId,** identificador del producto del detalle de la orden de compra (Integer).
* **price,** valor del precio del producto del detalle de la orden de compra (String).
* **quantity,** valor de la cantidad del producto del detalle de la orden de compra (Integer).
* **for_assign,** valor de la cantidad por recepcionar en bodega del producto del detalle de la orden de compra (Integer).
* **for_billing,** valor de la cantidad por facturar del producto del detalle de la orden de compra (Integer).
* **accountId,** identificador de la cuenta contable del detalle de la orden de compra (String).
* **centerCostId,** identificador del centro de costo del detalle de la orden de compra (String).
* **unityId,** identificador de la unidad de medida del detalle de la orden de compra (String).
* **conceptId,** identificador del concepto imputación del detalle de la orden de compra (String).
* **proyectId,** identificador del proyecto del detalle de la orden de compra (String).
* **discount,** valor del descuento del producto del detalle de la orden de compra(0=nada) (String).


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/order/37.json",
    "id": 37,
    "dateCreate": 1476403200,
    "city": "pto.varas",
    "dateDelivery": 1476403200,
    "payForm": "Contado",
    "applicantId": "10995",
    "applicantName": "Carlos Pinto",
    "note": "",
    "typeTax": "IVA",
    "status": 0,
    "statusName": "No Aprobada",
    "priority": "normal",
    "monthSpending": 8,
    "yearSpending": 2017,
    "money": "Peso",
    "exangeRate": "1.0",
    "typeOrder": "Directa",
    "noteRchz": "",
    "specialTax": "0.0",
    "provId": 52,
    "provHref": "https://api.imagestion.cl/v1/provider/52.json",
    "payMonth": 8,
    "userGenOrder": "C.Pinto",
    "printOc": {},
    "ocDetail": {
      "href": "https://api.imagestion.cl/v1/order/37/oc_detail.json"
    }
  }
}
```