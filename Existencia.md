# Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:

```json
 {
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/stock.json",
    "count": 1,
    "limit": 25,
    "offset": 0,
    "stocks": [
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 13,
        "nameProduct": "Mueble de Caja",
        "idUnit": 61,
        "unitMeasurement": "MUEBLE DE CAJA",
        "stock": "100.0",
        "pricePesos": "30000000.0",
        "averageCellar": "277.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      }
    ]
  }
}
```


* **href,** url del stock (String).         
* **idCellar,** identificador de la bodega (Integer).
* **cellarDescription,** nombre de la bodega(String).
* **idProduct,** identificador del producto (Integer).
* **nameProduct,** nombre del producto (String).
* **idUnit,** identificador de la unidad de medida (Integer).
* **unitMeasurement,** nombre de la unidad de medida (String).
* **stock,** total de stock disponible (Integer).
* **pricePesos,** monto del precio del producto (Integer).
* **averageCellar,** valor promedio dias del producto en bodega (Integer).
* **idcenterCost,** identificador del centro de costo (Integer).
* **centerCost,** nombre del centro de costo (String).
* **idProject,** identificador del proyecto (Integer).
* **nameProject,** nombre del proyecto (String).

# GET Existencias

`GET /v1/stock.json`

####Parametros

* ccostId, Permite filtrar por id del centro de costo.
* projectId, Permite filtrar por id del proyecto.
* productName, Permite filtrar por el nombre del producto.
* cellarName, Permite filtrar por el nombre de una bodega.

####Ejemplos

* GET /v1/stock.json.json?ccostId=Todos
* GET /v1/stock.json.json?ccostId=Todos&projectId=Todos
* GET /v1/stock.json.json?ccostId=Todos&projectId=Todos&cellarName=Todos
* GET /v1/stock.json.json?ccostId=Todos&projectId=Todos&productName=cocacola
* GET /v1/stock.json.json?ccostId=Todos&projectId=Todos&cellarName=central
* GET /v1/stock.json.json?ccostId=Todos&projectId=Todos&productName=cocacola&cellarName=central
* GET /v1/stock.json.json?cellarName=central
* GET /v1/stock.json.json?productName=cocacola


####Respuesta

```json
{
  "code": 200,
  "data": {
    "href": "https://api.imagestion.cl/v1/stock.json",
    "count": 12,
    "limit": 25,
    "offset": 0,
    "stocks": [
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 18,
        "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "1.0",
        "pricePesos": "150.0",
        "averageCellar": "52.0",
        "idcenterCost": 10,
        "centerCost": "LOCAL-MALL DEL CENTRO-RANCAGUA",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 15,
        "nameProduct": "Clavo 4\"",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "10.0",
        "pricePesos": "10000.0",
        "averageCellar": "35.0",
        "idcenterCost": 2,
        "centerCost": "centro de costo 1",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 3,
        "nameProduct": "Coca Cola 1lt",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "7846.0",
        "pricePesos": "1245000.0",
        "averageCellar": "93.6",
        "idcenterCost": 4,
        "centerCost": "7956 LICEO HOLANDA",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 4,
        "nameProduct": "Coca Cola 2 Lt",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "160.0",
        "pricePesos": "164500.0",
        "averageCellar": "379.8",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 5,
        "nameProduct": "Coca Cola 3LT",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "10020.0",
        "pricePesos": "3021000.0",
        "averageCellar": "507.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 13,
        "nameProduct": "Mueble de Caja",
        "idUnit": 61,
        "unitMeasurement": "MUEBLE DE CAJA",
        "stock": "100.0",
        "pricePesos": "30000000.0",
        "averageCellar": "277.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 12,
        "nameProduct": "producto 50",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "10.0",
        "pricePesos": "100000.0",
        "averageCellar": "176.0",
        "idcenterCost": 3,
        "centerCost": "Centro de Costo 2",
        "idProject": 2,
        "nameProject": "Proyecto 1"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 1,
        "nameProduct": "Producto de Prueba",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "120.0",
        "pricePesos": "7934000.0",
        "averageCellar": "294.25",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 14,
        "nameProduct": "Trasabilidad",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "100.0",
        "pricePesos": "20000.0",
        "averageCellar": "157.0",
        "idcenterCost": 5,
        "centerCost": "12345",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 9,
        "nameProduct": "zapatilla talla 37",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "10.0",
        "pricePesos": "0.0",
        "averageCellar": "519.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 6,
        "nameProduct": "zapatilla talla 43",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "1165.0",
        "pricePesos": "2549550.0",
        "averageCellar": "496.5",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 1,
        "cellarDescription": "Bodega Central",
        "idProduct": 8,
        "nameProduct": "zapatilla talla 50",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "35.0",
        "pricePesos": "1575000.0",
        "averageCellar": "519.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 18,
        "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "12.0",
        "pricePesos": "3000.0",
        "averageCellar": "58.0",
        "idcenterCost": 4,
        "centerCost": "7956 LICEO HOLANDA",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 3,
        "nameProduct": "Coca Cola 1lt",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "67.0",
        "pricePesos": "35000.0",
        "averageCellar": "552.3333",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 4,
        "nameProduct": "Coca Cola 2 Lt",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "10.0",
        "pricePesos": "10000.0",
        "averageCellar": "515.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 9,
        "nameProduct": "zapatilla talla 37",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "100.0",
        "pricePesos": "120000.0",
        "averageCellar": "515.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 6,
        "nameProduct": "zapatilla talla 43",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "55.0",
        "pricePesos": "450450.0",
        "averageCellar": "549.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 2,
        "cellarDescription": "Bodega Transito",
        "idProduct": 8,
        "nameProduct": "zapatilla talla 50",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "125.0",
        "pricePesos": "5625000.0",
        "averageCellar": "516.0",
        "idcenterCost": 1,
        "centerCost": "Centro Costo General",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      },
      {
        "idCellar": 10,
        "cellarDescription": "PUERTO VARAS",
        "idProduct": 18,
        "nameProduct": "CAJA CHUQUI PLASTICA BLANCA",
        "idUnit": 1,
        "unitMeasurement": "Unidad",
        "stock": "5.0",
        "pricePesos": "750.0",
        "averageCellar": "52.0",
        "idcenterCost": 10,
        "centerCost": "LOCAL-MALL DEL CENTRO-RANCAGUA",
        "idProject": 1,
        "nameProject": "Sin Proyecto"
      }
    ]
  }
}
```

* **href,** url del stock (String). 
* **count,** cantidad de detalles de la existencia (Integer).
* **limit,** límite de existencias desplegados en JSON (Integer).
* **offset,** permite paginar los items de una respuesta JSON, por defecto el offset es 0.        
* **idCellar,** identificador de la bodega (Integer).
* **cellarDescription,** nombre de la bodega(String).
* **idProduct,** identificador del producto (Integer).
* **nameProduct,** nombre del producto (String).
* **idUnit,** identificador de la unidad de medida (Integer).
* **unitMeasurement,** nombre de la unidad de medida (String).
* **stock,** total de stock disponible (Integer).
* **pricePesos,** monto del precio del producto (Integer).
* **averageCellar,** valor promedio dias del producto en bodega (Integer).
* **idcenterCost,** identificador del centro de costo (Integer).
* **centerCost,** nombre del centro de costo (String).
* **idProject,** identificador del proyecto (Integer).
* **nameProject,** nombre del proyecto (String).