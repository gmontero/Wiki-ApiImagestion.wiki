# Enviar un GET

```ruby
require 'net/http'
require 'openssl'
require 'json'

url = 'https://api.imagestion.cl/v1/provider/1.json'
uri = URI.parse(url)
http = Net::HTTP.new(uri.host, uri.port)

# Activa SSL
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Get.new(uri.request_uri)

# Configura cabeceras
request['Content-Type'] = 'application/json'
request['access_token'] = 'tu token de acceso'
response = http.request(request)
respuesta = JSON.parse(response.body)

#Esto es sólo para poder visualizar lo que se está retornando
puts respuesta
```

# Enviar un POST

```ruby
require 'net/http'
require 'openssl'
require 'json'

url = 'https://api.imagestion.cl/v1/providers.json'

estructura_json = {
    :provCode => '15329172-1',
    :provName => 'Acierto ST',
    :provActivity =>  'Comunicaciones y Publicidad',
    :provAddress =>  'avda.circunvalacion 125',
    :provCity =>  'puerto montt',
    :provPhone =>  '5665365658',
    :provContact =>  'juan perez',
    :provEmail =>  'jp@acierto.cl'
}

uri = URI.parse(url)
http = Net::HTTP.new(uri.host, uri.port)

# Activa SSL
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(uri.request_uri)

# Configura cabeceras
request['Content-Type'] = 'application/json'
request['access_token'] = 'tu token de acceso'

#Parametros
request.body = estructura_json.to_json

response = http.request(request)
respuesta = JSON.parse(response.body)

#Esto es sólo para poder visualizar lo que se está retornando
puts respuesta
```