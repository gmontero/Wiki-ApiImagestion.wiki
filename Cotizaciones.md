# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/quotation/39.json",
     "id": 39,  
     "provId": 1,
     "provName": "Inersiones DTA SA",
     "prodId": 1,
     "prodName": "Producto de Prueba",
     "dateQuoted": 1475625600,
     "priceQuoted": "285600.0",      
     "unitId": 1,
     "unitQuoted": "Unidad",
     "moneyQuoted": "peso",
     "exangerateQuoted": "1.0",
     "datevalidQuote": 1475625600,
     "discountQuote": "0.0"
  }  
}
```

* **href,** url del servicio (String).         
* **id,** identificador único de la cotización (Integer).
* **provId,** identificador único del proveedor (Integer).
* **provName,** nombre o razón social del proveedor (String).  
* **prodId,** identificador único del producto (Integer).
* **prodName,** nombre del producto (String).  
* **dateQuoted,** fecha de la cotización, se envía en formato GMT (Integer).
* **unitId,** identificador de la unidad de medida (Integer).
* **unitQuoted,** nombre de la unidad de medida (String).
* **moneyQuoted,** nombre de la moneda (String).
* **exangeRateQuoted,** tipo cambio de la moneda (String).
* **datevalidQuoted,** fecha del requerimiento, se envía en formato GMT (Integer).
* **discountQuoted,** descuento de la cotización (String).

# GET Lista de Cotizaciones

```json 
GET /v1/quotation.json
```

####Parametros

* id, Permite filtrar por id de la cotizacion.
* provId, Permite filtrar por id del proveedor.
* date, Permite filtrar por fecha cotización.

####Ejemplos

* GET /v1/quotation/1.json
* GET /v1/quotation .json?provId=1
* GET /v1/quotation.json?dateQuote=2017-05-21

####Respuesta

```json
{
  "code": 200,    
  "data": {
     "href": "https://api.imagestion.cl/v1/quotation/39.json",
     "id": 39,  
     "provId": 1,
     "provName": "Inersiones DTA SA",
     "prodId": 1,
     "prodName": "Producto de Prueba",
     "dateQuoted": 1475625600,
     "priceQuoted": "285600.0",      
     "unitId": 1,
     "unitQuoted": "Unidad",
     "moneyQuoted": "peso",
     "exangerateQuoted": "1.0",
     "datevalidQuote": 1475625600,
     "discountQuote": "0.0"
  }  
}
```

# POST  una Cotización por Id del producto

```json
POST /v1/quotation.json
```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "productId": "1",
  "metringId": "1",
  "price": "1200",
  "discount": "0",
  "money" : "peso",
  "exchangeRate": "1",
  "quotationDate": 1475625600,
  "expirationDate": 1475625600,
  "provisionerId": "1",
  "provisioner" : 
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
}
```

* **productId,** identificador del producto (Integer).         
* **metringId,** identificador de la unidad de medida (Integer).
* **price,** valor del precio de la cotización (Integer).
* **dicount,** valor del descuento 0.0 por defecto (Integer).  
* **money,** nombre de la moneda (String).
* **exchangeRate,** tipo de cambio de la moneda 1 para moneda Peso chileno (String).  
* **quotationDate,** fecha de la cotización, se envía en formato GMT (Integer).
* **expirationDate,** fecha de expiración de la cotización, se envía en formato GMT (Integer).
* **provisionerId,** identificador único del proveedor (String).
* **provCode,** rut(rol único tributario) del proveedor (String).
* **provName,** nombre del proveedor(String).
* **provActivity,** giro del proveedor (String).
* **provAddress,** dirección del proveedor (String).
* **provCity,** ciudad del proveedor (String).
* **provPhone,** fono del proveedor (String).
* **provContact,** contacto del proveedor (String).
* **provEmail,** email del proveedor (String).


####Respuesta

```json
{
 "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/quotation/40.json",
    "id": 40,
    "provId": 1,
    "provName": "Inersiones DTA SA",
    "prodId": 1,
    "prodName": "Producto de Prueba",
    "dateQuoted": 1475625600,
    "priceQuoted": "1200.0",
    "unitId": 1,
    "unitQuoted": "Unidad",
    "moneyQuoted": "peso",
    "exangerateQuoted": "1.0",
    "datevalidQuote": 1475625600,
    "discountQuote": "0.0",
    "exangeRateQuoted": "1.0",
    "datevalidQuoted": 1475625600,
    "discountQuoted": "0.0"
  }
}
```

# POST  una Cotización por SKU del producto

```json
POST /v1/quotation.json
```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "sku": "AB78DMKC5",
  "metringId": "1",
  "price": "1200",
  "discount": "0",
  "money" : "peso",
  "exchangeRate": "1",
  "quotationDate": 1475625600,
  "expirationDate": 1475625600,
  "provisionerId": "1",
  "provisioner" : 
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
}
```

* **sku,** texto del sku del producto (String).         
* **metringId,** identificador de la unidad de medida (Integer).
* **price,** valor del precio de la cotización (Integer).
* **dicount,** valor del descuento 0.0 por defecto (Integer).  
* **money,** nombre de la moneda (String).
* **exchangeRate,** tipo de cambio de la moneda 1 para moneda Peso chileno (String).  
* **quotationDate,** fecha de la cotización, se envía en formato GMT (Integer).
* **expirationDate,** fecha de expiración de la cotización, se envía en formato GMT (Integer).
* **provisionerId,** identificador único del proveedor (String).
* **provCode,** rut(rol único tributario) del proveedor (String).
* **provName,** nombre del proveedor(String).
* **provActivity,** giro del proveedor (String).
* **provAddress,** dirección del proveedor (String).
* **provCity,** ciudad del proveedor (String).
* **provPhone,** fono del proveedor (String).
* **provContact,** contacto del proveedor (String).
* **provEmail,** email del proveedor (String).


####Respuesta

```json
{
 "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/quotation/40.json",
    "id": 40,
    "provId": 1,
    "provName": "Inersiones DTA SA",
    "prodId": 1,
    "prodName": "Producto de Prueba",
    "dateQuoted": 1475625600,
    "priceQuoted": "1200.0",
    "unitId": 1,
    "unitQuoted": "Unidad",
    "moneyQuoted": "peso",
    "exangerateQuoted": "1.0",
    "datevalidQuote": 1475625600,
    "discountQuote": "0.0",
    "exangeRateQuoted": "1.0",
    "datevalidQuoted": 1475625600,
    "discountQuoted": "0.0"
  }
}
```

# PUT  de una Cotización
```json
PUT  /v1/quotation.json
```

Asocia cotización a Requerimiento.

####Parametros

* number, numero del id del requerimiento.
* quotationId, id de la cotización.

####Ejemplo
```json
GET /v1/quotation/1.json?quotationId=30
```

####Respuesta
```json
{
 "200":"Registrado Exitosamente"
}
```

# DELETE  de una Cotización

```json
DELETE  /v1/quotation.json
```
Des asocia cotización  a Requerimiento.

####Parametros

* number, numero del id del requerimiento.
####Ejemplo

* GET /v1/quotation/1.json

####Respuesta

```json
{
 "200":"Registrado Exitosamente"
}
```

# PUT  de una Cotización

```json
PUT  /v1/quotation.json
```

Modifica cotización

Se debe enviar un Json con la siguiente estructura.

```json
{
   "quotationId": "1",      
   "productId": "1",
   "metringId": "1",
   "price": "1200",
   "discount": "0",
   "money" : "peso",
   "exchangeRate": "1",
   "quotationDate": 1475625600,
   "expirationDate": 1475625600,
   "provisionerId": "1"
}
```

* **quotationId,** identificador de la cotización (Integer).         
* **productId,** identificador del producto (Integer).
* **metringId,** identificador de la unidad de medida (Integer).
* **price,** valor del precio de la cotización (Integer).  
* **discount,** valor del descuento de la cotización (0.0 por defecto) (Integer).
* **money,** nombre de la moneda de la cotización (Integer).
* **exchangeRate,** tipo de cambio de la moneda 1 para moneda Peso chileno (String).  
* **quotationDate,** fecha de la cotización, se envía en formato GMT (Integer)..
* **expirationDate,** fecha de expiración de la cotización, se envía en formato GMT (Integer)..
* **provisionerId,** identificador único del proveedor (String).


####Respuesta

```json
{
 "200":"Cotización Modificada Exitosamente"
}
```

# DELETE  de una Cotización

```json
DELETE  /v1/quotation.json
```

Elimina cotización.

####Parametros

number, numero del id del requerimiento.
####Ejemplo
GET /v1/quotation/1.json

####Respuesta

```json
{
   "200":"Registrado Exitosamente"
}
```