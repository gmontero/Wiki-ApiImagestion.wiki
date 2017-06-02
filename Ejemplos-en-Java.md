# Enviar un GET

```java
package testimagestion;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.MalformedURLException;
import org.apache.http.HttpResponse;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.DefaultHttpClient;

public class Testimagestion {
    public static void main(String[] args) {

        String error;
        try {
            // Url base de la API
            String url = "https://api.imagestion.cl/v1/provider.json";

            // Inicia el proveedor
            DefaultHttpClient httpProveedor = new DefaultHttpProveedor();
            HttpGet request = new HttpGet(url);

            // Configura cabeceras
            request.setHeader("access_token", "tu token de acceso");
            request.setHeader("Accept-Type", "application/json");
            request.setHeader("Content-Type", "application/json");

            HttpResponse response = httpClient.execute(request);

            BufferedReader br = new BufferedReader(
                    new InputStreamReader((response.getEntity().getContent())));

            //Esto es sólo para poder visualizar lo que se está retornando
            String output;
            System.out.println("Respuesta de Imagestion: \n");
            while ((output = br.readLine()) != null) {
                System.out.println(output);
            }

            httpClient.getConnectionManager().shutdown();

        } catch (MalformedURLException e) {

            e.printStackTrace();

        } catch (IOException e) {

            e.printStackTrace();
        }
    }

}
```

# Enviar un POST

```java
package testimagestion;

import org.json.simple.JSONObject;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.MalformedURLException;
import org.apache.http.HttpResponse;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.entity.StringEntity;
import org.apache.http.impl.client.DefaultHttpClient;

public class Testimagestion {
    public static void main(String[] args) {

        String error;
        try {
            // Url base de la API
            String url = "https://api.imagestion.cl/v1/provider.json";

            JSONObject estructura_json = new JSONObject();

            estructura_json.put("provCode", "1-9");
            estructura_json.put("provName", "Acierto ST");
            estructura_json.put("provActivity", "Comunicaciones y Publicidad");
            estructura_json.put("provAddress", "O'higgins 154");
            estructura_json.put("provCity", "Puerto Montt");
            estructura_json.put("provPhone", "5665365658");
            estructura_json.put("provContact", "juan perez");
            estructura_json.put("provEmail", "jp@acierto.cl");

            // Inicia el proveedor
            DefaultHttpClient httpProveedor = new DefaultHttpProveedor();
            HttpPost request = new HttpPost(url);

            // Configura cabeceras
            request.setHeader("access_token", "tu token de acceso");
            request.setHeader("Accept-Type", "application/json");
            request.setHeader("Content-Type", "application/json");

            StringEntity parametros = new StringEntity(estructura_json.toString());
            parametros.setContentType("application/json");

            request.setEntity(parametros);

            HttpResponse response = httpClient.execute(request);

            BufferedReader br = new BufferedReader(
                    new InputStreamReader((response.getEntity().getContent())));

            //Esto es sólo para poder visualizar lo que se está retornando
            String output;
            System.out.println("Respuesta de Imagestion: \n");
            while ((output = br.readLine()) != null) {
                System.out.println(output);
            }

            httpClient.getConnectionManager().shutdown();

        } catch (MalformedURLException e) {

            e.printStackTrace();

        } catch (IOException e) {

            e.printStackTrace();

        }
    }
}
```