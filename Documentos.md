# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/document/17.json",
    "id": 17,
    "nDocument": "123",
    "dateCreate": 1513209600,
    "dateReception": 1513209600,
    "providerRut": "1-9",
    "providerName": "SODIMAC",
    "valueDiscount": "0.0",
    "specialTax": "0.0",
    "typeTax": "IVA",
    "saleCondition": "30 Días",
    "expirationDate": 1515801600,
    "typeDoc": "Factura Electrónica",
    "valueTax": 950,
    "valueNet": 5000,
    "valueTotal": 5950,
    "valueExempt": 0,
    "recoverableTax": 0,
    "Retention": 0,
    "transferStatus": "0",
    "stateCentralization": 1,
    "pathDocument": "0",
    "accountingMonth": 12,
    "accountingYear": 2017,
    "documentStatus": 0,
    "approvalDate": "2017-12-14",
    "idApprovalUser": "10",
    "approvalName": "Marcelo Soto",
    "documentNote": "",
    "documentNoteRejection": "",
    "datePay": 1513900800,
    "payNote": "",
    "nameTypePay": "Contado",
    "dateCreation": 1513209600,
    "nameUserCreation": "Marcelo Soto",
    "docDetail": {
      "href": "https://api.imagestion.cl/v1/document/17/doc_detail.json"
    }
  }
}
```

* **href,** url del documento(String).         
* **id,** identificador único del documento (Integer).
* **nDocument,** número del documento (Integer).
* **dateCreate,**  fecha del documento, se envía en formato GMT (Integer).
* **dateReception,** fecha de recepción documento, se envía en formato GMT (Integer).
* **providerRut,** rut del proveedor del documento (String).
* **providerName,** nombre del proveedor del documento (String).
* **valueDiscount,** valor del descuento del documento (Integer).
* **specialTax,** valor del impuesto especial del documento (Integer).
* **typeTax,** tipo de impuesto del documento (String).
* **saleCondition,** condición de venta del documento (String).
* **expirationDate,** fecha expiración del documento, se envía en formato GMT (Integer).
* **typeDoc,** tipo de documento (String).
* **valueTax,** valor de impuesto del documento (Integer).
* **valueNet,** valor del neto del documento (Integer).
* **valueTotal,** valor total del documento (Integer).
* **valueExempt,** monto exento del documento (Integer).
* **recoverableTax,** impuesto especial es recuperable (Integer).
* **Retention,** valor retención del documento (Integer).
* **transferStatus,** marca del documento transferido (Integer).
* **stateCentralization,** documento centralizado al sistema contable(Integer).
* **pathDocument,** ruta del documento sistema contable(String).
* **accountingMonth,** mes contable (Integer).
* **accountingYear,** año contable (Integer).
* **documentStatus,** estado del documento (Integer).
* **approvalDate,** fecha aprobación del documento, se envía en formato GMT (Integer).
* **idApprovalUser,** identificador del usuario que aprueba el documento (Integer).
* **approvalName,** nombre del usuario que aprueba el documento (String).
* **documentNote,** nota al pie del documento (String).
* **documentNoteRejection,** nota rechazo del documento (String).
* **datePay,** fecha pago del documento, se envía en formato GMT (Integer).
* **payNote,** nota del pago del documento (String).
* **nameTypePay,** nombre de la forma de pago del documento (String).
* **dateCreation,** fecha en que se creó el documento, se envía en formato GMT (Integer).
* **nameUserCreation,** nombre del usuario que creó el documento (String).
* **docDetail,** nodo que contiene el detalle del documento.

# GET Lista Documentos

```json GET /v1/documents.json ```

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* userId, Permite filtrar por id del usuario que creó el documento.
* datePurchase, Permite filtrar por fecha del documento.
* state, Permite filtrar por estado(en palabras) del documento.
* id, identificador del documento.
* range, rango de mes y año contable.
* proveeRut, rut proveedor.
* expand, permite expandir instancias y colecciones.

####Ejemplos

* GET /v1/documents.json?ccostId=2
* GET /v1/documents.json?userId=9
* GET /v1/documents.json?datePurchase=1467590400
* GET /v1/documents.json?state=Aprobada
* GET /v1/documents/1.json
* GET /v1/documents.json?range[1,10,2016]
* GET /v1/documents.json?proveeRut=15329172-1
* GET /v1/documents.json?ccostId=2&expand=[docDetail]


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/documents.json",
    "count": 3,
    "limit": 50,
    "offset": 0,
    "documents": [
      {
        "href": "http://api.imagestion.cl/v1/document/17.json",
        "id": 17,
        "nDocument": "123",
        "dateCreate": 1513209600,
        "dateReception": 1513209600,
        "providerRut": "1-9",
        "providerName": "SODIMAC",
        "valueDiscount": "0.0",
        "specialTax": "0.0",
        "typeTax": 1,
        "saleCondition": "30 Días",
        "expirationDate": 1515801600,
        "typeDoc": 0,
        "valueTax": 950,
        "valueNet": 5000,
        "valueTotal": 5950,
        "valueExempt": 0,
        "recoverableTax": 0,
        "Retention": 0,
        "transferStatus": "0",
        "stateCentralization": 1,
        "pathDocument": "0",
        "accountingMonth": 12,
        "accountingYear": 2017,
        "documentStatus": 0,
        "approvalDate": "2017-12-14",
        "idApprovalUser": "10",
        "approvalName": "Marcelo Soto",
        "documentNote": "",
        "documentNoteRejection": "",
        "datePay": 1513900800,
        "payNote": "",
        "nameTypePay": "Contado",
        "dateCreation": 1513209600,
        "nameUserCreation": "Marcelo Soto",
        "docDetail": [
          {
            "href": "http://api.imagestion.cl/v1/order/17/doc_detail.json",
            "id": 24,
            "documentId": 17,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "prodCode": "123",
            "uniName": "Unidad",
            "quantity": "20.0",
            "price": "250.0",
            "orderDetailId": 54,
            "subtotalNet": "5000.0",
            "specialTax": "0.0",
            "pyName": "Sin Proyecto",
            "ctaName": "Insumos",
            "concName": "Sin Concepto",
            "ccostName": "7956 LICEO HOLANDA",
            "typeProd": "Producto",
            "money": "Peso",
            "typePay": 1,
            "recoverableTax": 0,
            "unitDiscount": "0.0",
            "detailOc": 54,
            "idOc": 8
          }
        ]
      }
  ]
}
```

* **href,** url del documento(String).         
* **id,** identificador único del documento (Integer).
* **nDocument,** número del documento (Integer).
* **dateCreate,**  fecha del documento, se envía en formato GMT (Integer).
* **dateReception,** fecha de recepción documento, se envía en formato GMT (Integer).
* **providerRut,** rut del proveedor del documento (String).
* **providerName,** nombre del proveedor del documento (String).
* **valueDiscount,** valor del descuento del documento (Integer).
* **specialTax,** valor del impuesto especial del documento (Integer).
* **typeTax,** tipo de impuesto del documento (String).
* **saleCondition,** condición de venta del documento (String).
* **expirationDate,** fecha expiración del documento, se envía en formato GMT (Integer).
* **typeDoc,** tipo de documento (String).
* **valueTax,** valor de impuesto del documento (Integer).
* **valueNet,** valor del neto del documento (Integer).
* **valueTotal,** valor total del documento (Integer).
* **valueExempt,** monto exento del documento (Integer).
* **recoverableTax,** impuesto especial es recuperable (Integer).
* **Retention,** valor retención del documento (Integer).
* **transferStatus,** marca del documento transferido (Integer).
* **stateCentralization,** documento centralizado al sistema contable(Integer).
* **pathDocument,** ruta del documento sistema contable(String).
* **accountingMonth,** mes contable (Integer).
* **accountingYear,** año contable (Integer).
* **documentStatus,** estado del documento (Integer).
* **approvalDate,** fecha aprobación del documento, se envía en formato GMT (Integer).
* **idApprovalUser,** identificador del usuario que aprueba el documento (Integer).
* **approvalName,** nombre del usuario que aprueba el documento (String).
* **documentNote,** nota al pie del documento (String).
* **documentNoteRejection,** nota rechazo del documento (String).
* **datePay,** fecha pago del documento, se envía en formato GMT (Integer).
* **payNote,** nota del pago del documento (String).
* **nameTypePay,** nombre de la forma de pago del documento (String).
* **dateCreation,** fecha en que se creó el documento, se envía en formato GMT (Integer).
* **nameUserCreation,** nombre del usuario que creó el documento (String).
* **docDetail,** nodo que contiene el detalle del documento.
* **href,** url del detalle del documento(String). 
* **id,** identificador único del documento (Integer).
* **documentId,** identificador único del detalle del documento (Integer).
* **prodId,** identificador único del producto (Integer).
* **prodName,** nombre del producto (String).
* **prodCode,** codigo interno del producto (String).
* **uniName,** nombre de la unidad de medida del producto (String).
* **quantity,** cantidad del producto (Integer).
* **price,** precio del producto (Integer).
* **orderDetailId,** identificador del detalle de la orden de compra (Integer).
* **subtotalNet,** monto del subtotal neto del documento (Integer).
* **specialTax,** monto del impuesto especial del documento (Integer).
* **pyName,** nombre del proyecto del documento (String).
* **ctaName,** nombre de la cuenta del documento (String).
* **concName,** nombre del concepto imputación del documento (String).
* **ccostName,** nombre del centro de costo del documento (String).
* **typeProd,** tipo producto del documento (String).
* **money,** moneda (String).
* **typePay,** tipo cambio (Integer).
* **recoverableTax,** marca si impuesto especial recupeable (Integer).
* **unitDiscount,** monto del descuento unitario (Integer).
* **detailOc,** identificador del detalle de la orden de compra (Integer).
* **idOc,** identificador de la orden de compra (Integer).
   


# GET Único Documento

```json GET /v1/document/1.json ```   retornará un documento específico.

####Parametros

el numero, identificador del documento.

####Ejemplos

```json GET /v1/document/1.json ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "http://api.imagestion.cl/v1/document/17.json",
    "id": 17,
    "nDocument": "123",
    "dateCreate": 1513209600,
    "dateReception": 1513209600,
    "providerRut": "1-9",
    "providerName": "SODIMAC",
    "valueDiscount": "0.0",
    "specialTax": "0.0",
    "typeTax": 0,
    "saleCondition": "30 Días",
    "expirationDate": 1515801600,
    "typeDoc": 0,
    "valueTax": 950,
    "valueNet": 5000,
    "valueTotal": 5950,
    "valueExempt": 0,
    "recoverableTax": 0,
    "Retention": 0,
    "transferStatus": "0",
    "stateCentralization": 1,
    "pathDocument": "0",
    "accountingMonth": 12,
    "accountingYear": 2017,
    "documentStatus": 0,
    "approvalDate": "2017-12-14",
    "idApprovalUser": "10",
    "approvalName": "Marcelo Soto",
    "documentNote": "",
    "documentNoteRejection": "",
    "datePay": 1513900800,
    "payNote": "",
    "nameTypePay": "Contado",
    "dateCreation": 1513209600,
    "nameUserCreation": "Marcelo Soto",
    "docDetail": {
      "href": "http://api.imagestion.cl/v1/document/17/doc_detail.json"
    }
  }
}
```

# GET documentos para un Centro de Costo

```json GET /v1/documents.json?ccostId=1&expand=[docDetail] ```  retornara documentos  del centro de costo 

especificado por su identificador.

####Parametros

* ccostId, identificador del centro de costo.
* expand, permite expandir instancias y colecciones.

####Ejemplos

```json GET /v1/documents.json?ccostId=2&expand=[docDetail] ```

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "http://api.imagestion.cl/v1/documents.json",
    "count": 3,
    "limit": 50,
    "offset": 0,
    "orders": [
      {
        "href": "http://api.imagestion.cl/v1/document/17.json",
        "id": 17,
        "nDocument": "123",
        "dateCreate": 1513209600,
        "dateReception": 1513209600,
        "providerRut": "1-9",
        "providerName": "SODIMAC",
        "valueDiscount": "0.0",
        "specialTax": "0.0",
        "typeTax": 1,
        "saleCondition": "30 Días",
        "expirationDate": 1515801600,
        "typeDoc": 0,
        "valueTax": 950,
        "valueNet": 5000,
        "valueTotal": 5950,
        "valueExempt": 0,
        "recoverableTax": 0,
        "Retention": 0,
        "transferStatus": "0",
        "stateCentralization": 1,
        "pathDocument": "0",
        "accountingMonth": 12,
        "accountingYear": 2017,
        "documentStatus": 0,
        "approvalDate": "2017-12-14",
        "idApprovalUser": "10",
        "approvalName": "Marcelo Soto",
        "documentNote": "",
        "documentNoteRejection": "",
        "datePay": 1513900800,
        "payNote": "",
        "nameTypePay": "Contado",
        "dateCreation": 1513209600,
        "nameUserCreation": "Marcelo Soto",
        "docDetail": [
          {
            "href": "http://api.imagestion.cl/v1/order/17/doc_detail.json",
            "id": 24,
            "documentId": 17,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "prodCode": "123",
            "uniName": "Unidad",
            "quantity": "20.0",
            "price": "250.0",
            "orderDetailId": 54,
            "subtotalNet": "5000.0",
            "specialTax": "0.0",
            "pyName": "Sin Proyecto",
            "ctaName": "Insumos",
            "concName": "Sin Concepto",
            "ccostName": "7956 LICEO HOLANDA",
            "typeProd": "Producto",
            "money": "Peso",
            "typePay": 1,
            "recoverableTax": 0,
            "unitDiscount": "0.0",
            "detailOc": 54,
            "idOc": 8
          }
        ]
      },
      {
        "href": "http://api.imagestion.cl/v1/document/20.json",
        "id": 20,
        "nDocument": "2345634",
        "dateCreate": 1515110400,
        "dateReception": 1515110400,
        "providerRut": "11111111-1",
        "providerName": "Empresas GSeguel LTDA",
        "valueDiscount": "0.0",
        "specialTax": "0.0",
        "typeTax": 1,
        "saleCondition": "30 Días",
        "expirationDate": 1517702400,
        "typeDoc": 0,
        "valueTax": 1900,
        "valueNet": 10000,
        "valueTotal": 11900,
        "valueExempt": 0,
        "recoverableTax": 0,
        "Retention": 0,
        "transferStatus": "0",
        "stateCentralization": 1,
        "pathDocument": "0",
        "accountingMonth": 1,
        "accountingYear": 2018,
        "documentStatus": 0,
        "approvalDate": "2018-01-31",
        "idApprovalUser": "7",
        "approvalName": "Demoo Bsale",
        "documentNote": "",
        "documentNoteRejection": "",
        "datePay": 1517356800,
        "payNote": "se pago con cheque a 30 dÃ\u00adas",
        "nameTypePay": "Contado",
        "dateCreation": 1515110400,
        "nameUserCreation": "Demoo Bsale",
        "docDetail": [
          {
            "href": "http://api.imagestion.cl/v1/order/20/doc_detail.json",
            "id": 27,
            "documentId": 20,
            "prodId": 15,
            "prodName": "Clavo 4\"",
            "prodCode": "11140380",
            "uniName": "Unidad",
            "quantity": "10.0",
            "price": "1000.0",
            "orderDetailId": 66,
            "subtotalNet": "10000.0",
            "specialTax": "0.0",
            "pyName": "Sin Proyecto",
            "ctaName": "Mercaderia",
            "concName": "Sin Concepto",
            "ccostName": "centro de costo 1",
            "typeProd": "Producto",
            "money": "Peso",
            "typePay": 1,
            "recoverableTax": 0,
            "unitDiscount": "0.0",
            "detailOc": 66,
            "idOc": 19
          }
        ]
      },
      {
        "href": "http://api.imagestion.cl/v1/document/21.json",
        "id": 21,
        "nDocument": "1515",
        "dateCreate": 1517356800,
        "dateReception": 1517356800,
        "providerRut": "11111111-1",
        "providerName": "Empresas GSeguel LTDA",
        "dispatchGuide": "1516",
        "valueDiscount": "0.0",
        "specialTax": "0.0",
        "typeTax": 1,
        "saleCondition": "Contado",
        "expirationDate": 1517356800,
        "typeDoc": 0,
        "valueTax": 2850,
        "valueNet": 15000,
        "valueTotal": 17850,
        "valueExempt": 0,
        "recoverableTax": 0,
        "Retention": 0,
        "transferStatus": "0",
        "stateCentralization": 1,
        "pathDocument": "0",
        "accountingMonth": 1,
        "accountingYear": 2018,
        "documentStatus": 0,
        "approvalDate": "2018-02-06",
        "idApprovalUser": "7",
        "approvalName": "Demoo Bsale",
        "documentNote": "",
        "documentNoteRejection": "",
        "datePay": 1517875200,
        "payNote": "Se pagÃ³ atrasado",
        "nameTypePay": "Anticipado",
        "dateCreation": 1517356800,
        "nameUserCreation": "Demoo Bsale",
        "docDetail": [
          {
            "href": "http://api.imagestion.cl/v1/order/21/doc_detail.json",
            "id": 28,
            "documentId": 21,
            "prodId": 3,
            "prodName": "Coca Cola 1lt",
            "prodCode": "1467670425",
            "uniName": "Unidad",
            "quantity": "10.0",
            "price": "1500.0",
            "orderDetailId": 67,
            "subtotalNet": "15000.0",
            "specialTax": "0.0",
            "pyName": "Sin Proyecto",
            "ctaName": "Maquinarias y equipos",
            "concName": "Sin Concepto",
            "ccostName": "12345",
            "typeProd": "Producto",
            "money": "Peso",
            "typePay": 1,
            "recoverableTax": 0,
            "unitDiscount": "0.0",
            "detailOc": 67,
            "idOc": 20
          }
        ]
      }
    ]
  }
}
```
# POST  un Documento

```json
POST /v1/document.json
```

Se debe enviar un Json con la siguiente estructura.

```json
{
        "nDocument": "123",
        "dateCreate": 1513209600,
        "dateReception": 1513209600,
        "providerRut": "1-9",
        "providerName": "SODIMAC",
        "valueDiscount": "0.0",
        "specialTax": "0.0",
        "typeTax": 1,
        "saleCondition": "30 Días",
        "expirationDate": 1515801600,
        "typeDoc": 0,
        "valueTax": 950,
        "valueNet": 5000,
        "valueTotal": 5950,
        "valueExempt": 0,
        "recoverableTax": 0,
        "Retention": 0,
        "transferStatus": "0",
        "stateCentralization": 1,
        "pathDocument": "0",
        "accountingMonth": 12,
        "accountingYear": 2017,
        "documentStatus": 0,
        "approvalDate": "2017-12-14",
        "idApprovalUser": "10",
        "approvalName": "Marcelo Soto",
        "documentNote": "",
        "documentNoteRejection": "",
        "datePay": 1513900800,
        "payNote": "",
        "nameTypePay": "Contado",
        "dateCreation": 1513209600,
        "nameUserCreation": "Marcelo Soto",
        "typeDoc": 1,
        "docDetail": [
          {
            "href": "http://api.imagestion.cl/v1/order/17/doc_detail.json",
            "id": 24,
            "documentId": 17,
            "prodId": 18,
            "prodName": "CAJA CHUQUI PLASTICA BLANCA",
            "prodCode": "123",
            "uniName": "Unidad",
            "quantity": "20.0",
            "price": "250.0",
            "orderDetailId": 54,
            "subtotalNet": "5000.0",
            "specialTax": "0.0",
            "pyName": "Sin Proyecto",
            "ctaName": "Insumos",
            "concName": "Sin Concepto",
            "ccostName": "7956 LICEO HOLANDA",
            "typeProd": "Producto",
            "money": "Peso",
            "typePay": 1,
            "recoverableTax": 0,
            "unitDiscount": "0.0",
            "detailOc": 54,
            "idOc": 8
          }
        ]
      
}
```

* **nDocument,** número del documento (Integer).
* **dateCreate,**  fecha del documento, se envía en formato GMT (Integer).
* **dateReception,** fecha de recepción documento, se envía en formato GMT (Integer).
* **providerRut,** rut del proveedor del documento (String).
* **providerName,** nombre del proveedor del documento (String).
* **valueDiscount,** valor del descuento del documento (Integer).
* **specialTax,** valor del impuesto especial del documento (Integer).
* **typeTax,** tipo de impuesto del documento (String).
* **saleCondition,** condición de venta del documento (String).
* **expirationDate,** fecha expiración del documento, se envía en formato GMT (Integer).
* **typeDoc,** tipo de documento (String).
* **valueTax,** valor de impuesto del documento (Integer).
* **valueNet,** valor del neto del documento (Integer).
* **valueTotal,** valor total del documento (Integer).
* **valueExempt,** monto exento del documento (Integer).
* **recoverableTax,** impuesto especial es recuperable (Integer).
* **Retention,** valor retención del documento (Integer).
* **transferStatus,** marca del documento transferido (Integer).
* **stateCentralization,** documento centralizado al sistema contable(Integer).
* **pathDocument,** ruta del documento sistema contable(String).
* **accountingMonth,** mes contable (Integer).
* **accountingYear,** año contable (Integer).
* **documentStatus,** estado del documento (Integer).
* **approvalDate,** fecha aprobación del documento, se envía en formato GMT (Integer).
* **idApprovalUser,** identificador del usuario que aprueba el documento (Integer).
* **approvalName,** nombre del usuario que aprueba el documento (String).
* **documentNote,** nota al pie del documento (String).
* **documentNoteRejection,** nota rechazo del documento (String).
* **datePay,** fecha pago del documento, se envía en formato GMT (Integer).
* **payNote,** nota del pago del documento (String).
* **nameTypePay,** nombre de la forma de pago del documento (String).
* **dateCreation,** fecha en que se creó el documento, se envía en formato GMT (Integer).
* **nameUserCreation,** nombre del usuario que creó el documento (String).
* **typeDoc,** identificador del tipo documenot(Integer).
* **docDetail,** nodo que contiene el detalle del documento.
* **href,** url del detalle del documento(String). 
* **id,** identificador único del documento (Integer).
* **documentId,** identificador único del detalle del documento (Integer).
* **prodId,** identificador único del producto (Integer).
* **prodName,** nombre del producto (String).
* **prodCode,** codigo interno del producto (String).
* **uniName,** nombre de la unidad de medida del producto (String).
* **quantity,** cantidad del producto (Integer).
* **price,** precio del producto (Integer).
* **orderDetailId,** identificador del detalle de la orden de compra (Integer).
* **subtotalNet,** monto del subtotal neto del documento (Integer).
* **specialTax,** monto del impuesto especial del documento (Integer).
* **pyName,** nombre del proyecto del documento (String).
* **ctaName,** nombre de la cuenta del documento (String).
* **concName,** nombre del concepto imputación del documento (String).
* **ccostName,** nombre del centro de costo del documento (String).
* **typeProd,** tipo producto del documento (String).
* **money,** moneda (String).
* **typePay,** tipo cambio (Integer).
* **recoverableTax,** marca si impuesto especial recupeable (Integer).
* **unitDiscount,** monto del descuento unitario (Integer).
* **detailOc,** identificador del detalle de la orden de compra (Integer).
* **idOc,** identificador de la orden de compra (Integer).


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/document/17.json",
    "id": 17,
    "nDocument": "123",
    "dateCreate": 1513209600,
    "dateReception": 1513209600,
    "providerRut": "1-9",
    "providerName": "SODIMAC",
    "valueDiscount": "0.0",
    "specialTax": "0.0",
    "typeTax": "IVA",
    "saleCondition": "30 Días",
    "expirationDate": 1515801600,
    "typeDoc": "Factura Electrónica",
    "valueTax": 950,
    "valueNet": 5000,
    "valueTotal": 5950,
    "valueExempt": 0,
    "recoverableTax": 0,
    "Retention": 0,
    "transferStatus": "0",
    "stateCentralization": 1,
    "pathDocument": "0",
    "accountingMonth": 12,
    "accountingYear": 2017,
    "documentStatus": 0,
    "approvalDate": "2017-12-14",
    "idApprovalUser": "10",
    "approvalName": "Marcelo Soto",
    "documentNote": "",
    "documentNoteRejection": "",
    "datePay": 1513900800,
    "payNote": "",
    "nameTypePay": "Contado",
    "dateCreation": 1513209600,
    "nameUserCreation": "Marcelo Soto",
    "docDetail": {
      "href": "https://api.imagestion.cl/v1/document/17/doc_detail.json"
    }
  }
}
```