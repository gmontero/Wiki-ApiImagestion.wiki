# Api Imagestión

El equipo de Imagestión ha dejado disponible a la comunidad de desarrolladores una API, la cual permite acceder a un conjunto de métodos orientados a facilitar la integración, desde sistemas externos hacia Imagestión. Estos métodos permitirán obtener información desde Imagestión o enviar información hacia la aplicación. Así, por ejemplo, se puede obtener la lista de requerimientos, generar cotizaciones, obtener las órdenes de compra  generadas, etc..

Esta API permite llamadas del tipo REST y utiliza JSON para el envío y recepción de información.

Convenciones utilizadas

* Peticiones sobre SSL
* Se usan sustantivos, no verbos.
* Se utilizan dos urls base por recurso "/requirements.json", "requirements/1.json"
* Siempre se usa el nombre del recurso en plural.
* Se envía la url del recurso.
* Respuesta en una estructura JSON con los atributos en camelCase.
* todas las respuestas son en ingles (atributos y mensajes).
* Manejo de errores y estados en las respuestas.
* Paginacion de la respuesta JSON.
* Permitir acceder a las relaciones de un recurso a través de la variable expand en una sola petición.
* Las fechas se trabaja como enteros, por ejemplo 1388545200 corresponde a la fecha 2014-01-01, la conversión es realizada utilizando el Tiempo Unix.