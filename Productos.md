# Estructura JSON

Al realizar una petición HTTPS, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/product/1.json",
    "id": 1,
    "nameProduct": "Producto de Prueba",
    "typeProduct": "Producto",
    "statusProduct": "activo",
    "familyProduct": "Familia General",
    "categoryProduct": "Categoria General",
    "internalcodeProduct": "123",
    "accountcodeProduct": 1
  }
}
```
* **id,** identificador único del producto (Integer).
* **nameProduct,** nombre del producto(String).
* **typeProduct,** tipo producto(servicio/producto) (String).
* **statusProduct,** estado del producto (String).
* **familyProduct,** familia del producto (String).
* **categoryProduct,** categoria del producto (String).
* **internalcodeProduct,** codigo interno del producto (String).
* **accountcodeProduct,** codigo de la cuenta contable asociada al producto (Integer).

# GET Lista de Productos

```json GET /v1/products.json ```

####Parametros

* internalCode, Permite filtrar por el codigo interno del producto.
* nameProd, Permite filtrar por el nombre del producto.
* limit, (opcional)Permite limitar la consulta a un numero determinado de resultados.
* offset, (opcional)Permite indicar desde donde comienza el límite de resultados.

####Ejemplos

* GET /v1/products.json?internalCode=123
* GET /v1/products.json?nameProd=coca
* GET /v1/products.json?limit=50&offset=50
* GET /v1/product/1.json

####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/products.json",
    "count": 9,
    "limit": 5,
    "offset": 0,
    "products": [
      {
        "href": "https://api.imagestion.cl/v1/product/1.json",
        "id": 1,
        "nameProduct": "Producto de Prueba",
        "typeProduct": "Producto",
        "statusProduct": "activo",
        "familyProduct": "Familia General",
        "categoryProduct": "Categoria General",
        "internalcodeProduct": "123",
        "accountcodeProduct": 1
      },
      {
        "href": "https://api.imagestion.cl/v1/product/2.json",
        "id": 2,
        "nameProduct": "Servicio de Prueba",
        "typeProduct": "Servicio",
        "statusProduct": "activo",
        "familyProduct": "Familia General",
        "categoryProduct": "Categoria General",
        "internalcodeProduct": "1110000000000",
        "accountcodeProduct": 10
      },
      {
        "href": "https://api.imagestion.cl/v1/product/3.json",
        "id": 3,
        "nameProduct": "Coca Cola 1lt",
        "typeProduct": "Producto",
        "statusProduct": "activo",
        "familyProduct": "Familia General",
        "categoryProduct": "Categoria General",
        "internalcodeProduct": "1467670425",
        "accountcodeProduct": 4
      },
      {
        "href": "https://api.imagestion.cl/v1/product/4.json",
        "id": 4,
        "nameProduct": "Coca Cola 2 Lt",
        "typeProduct": "Producto",
        "statusProduct": "Activo",
        "familyProduct": "Familia General",
        "categoryProduct": "Categoria General",
        "internalcodeProduct": "1467671882",
        "accountcodeProduct": 0
      },
      {
        "href": "https://api.imagestion.cl/v1/product/5.json",
        "id": 5,
        "nameProduct": "Coca Cola 3LT",
        "typeProduct": "Producto",
        "statusProduct": "Activo",
        "familyProduct": "Familia General",
        "categoryProduct": "Categoria General",
        "internalcodeProduct": "1467759501",
        "accountcodeProduct": 0
      }
    ]
  }
}
```