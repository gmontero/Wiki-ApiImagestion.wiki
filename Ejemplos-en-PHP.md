# Enviar un GET

```php
<?php
    $url='https://api.imagestion.cl/v1/providers/1.json';
    $access_token='tu token de acceso';

    // Inicia cURL
    $session = curl_init($url);


    // Indica a cURL que retorne data
    curl_setopt($session, CURLOPT_RETURNTRANSFER, true);

    // Configura cabeceras
    $headers = array(
        'access_token: ' . $access_token,
        'Accept: application/json',
        'Content-Type: application/json'
    );
    curl_setopt($session, CURLOPT_HTTPHEADER, $headers);

    // Ejecuta cURL
    $response = curl_exec($session);
    $code = curl_getinfo($session, CURLINFO_HTTP_CODE);

    // Cierra la sesión cURL
    curl_close($session);

    //Esto es sólo para poder visualizar lo que se está retornando
    print_r($response);
?>
```

# Enviar un POST

```php
<?php
    $url='https://api.imagestion.cl/v1/provider.json';
    $access_token='tu token de acceso';

    $estructura_json = array(
        'provCode' => '1-9',
        'provName' => 'Acierto ST',
        'provActivity' =>  'Comunicaciones y Publicidad',
        'provAddress' =>  'avda.circunvalacion 125',
        'provCity' =>  'Puerto Montt',
        'provPhone' =>  '5665365658',
        'provContact' =>  'juan perez',
        'provEmail' =>  'jp@acierto.cl'
    );

    // Parsea a JSON
    $data =  json_encode( $estructura_json );

    // Inicia cURL
    $session = curl_init($url);


    // Indica a cURL que retorne data
    curl_setopt($session, CURLOPT_RETURNTRANSFER, true);

    // Activa SSL
    curl_setopt($handle, CURLOPT_SSL_VERIFYHOST, true);

    // Configura cabeceras
    $headers = array(
        'access_token: ' . $access_token,
        'Accept: application/json',
        'Content-Type: application/json'
    );
    curl_setopt($session, CURLOPT_HTTPHEADER, $headers);

    // Indica que se va ser una petición POST
    curl_setopt($session, CURLOPT_POST, true);

    // Agrega parámetros
    curl_setopt($session, CURLOPT_POSTFIELDS, $data);

    // Ejecuta cURL
    $response = curl_exec($session);
    $code = curl_getinfo($session, CURLINFO_HTTP_CODE);

    // Cierra la sesión cURL
    curl_close($session);

    //Esto es sólo para poder visualizar lo que se está retornando
    print_r($response);
?>
```