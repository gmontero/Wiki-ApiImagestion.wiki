# Enviar un GET

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Net;
using System.IO;
using Newtonsoft.Json;


namespace get_imagestion_api
{
    class Program
    {
        static void Main(string[] args)
        {
            {
                Console.WriteLine("Haciendo una petición al servio de requerimientos....");

                //se define la url del método de la api.
                string url = "https://api.imagestion.cl/v1/requirement/1.json";
                string token = "tu token de acceso";

                //Se configura la petición.
                HttpWebRequest peticion;
                peticion = WebRequest.Create(url) as HttpWebRequest;
                peticion.Headers.Add("access_token", token);
                peticion.ContentType = "application/json; charset=utf-8";
                peticion.Method = "GET";

                // Respuesta
                try
                {
                    HttpWebResponse respuesta = peticion.GetResponse() as HttpWebResponse;
                    //Si la peticion fue correcta
                    if ((int)respuesta.StatusCode == 200)
                    {
                        var reader = new StreamReader(respuesta.GetResponseStream());
                        string s = reader.ReadToEnd();
                        var arr = JsonConvert.DeserializeObject(s);
                        Console.WriteLine(arr.ToString());
                        Console.ReadLine();
                    }
                    else
                    {
                        Console.WriteLine("error");
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine(ex.Message);
                }

            }
        }
    }
}
```

# Enviar un POST

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Net;
using System.IO;
using System.Dynamic;
using Newtonsoft.Json;

namespace http_post_console_csharp
{
    class Program
    {
        static void Main(string[] args)
        {
            //Se define la estructura JSON de forma dinámica.
            dynamic cotizacion = new ExpandoObject();
            cotizacion.productId = 5;
            cotizacion.metringId = "1";
            cotizacion.price = "1400";
            cotizacion.discount = "0.0";
            cotizacion.money = "peso";
            cotizacion.exchangeRate = "1";
            cotizacion.quotationDate": "1431475200";
            cotizacion.expirationDate": "1434153600";

            dynamic proveedor = new ExpandoObject();
            proveedor.provCode = "1-9";
            proveedor.provName = "Acierto ST";
            proveedor.provActivity = "Comunicaciones y Publicidad";
            proveedor.provAddress = "O'higgins 154";
            proveedor.provCity = "puerto montt";
            proveedor.provPhone = "5665365658";
            proveedor.provContact = "juan perez";
            proveedor.provEmail = "jp@acierto.cl";
                        
            cotizacion.proveedor = proveedor;
            
            //Se serializa el objeto a JSON
            string json_data = JsonConvert.SerializeObject(cotizacion);
            Console.WriteLine(json_data);

            //Se define la url del método de la api.
            string url = "https://api.imagestion.cl/v1/quotation.json";
            string token = "tu token de acceso";
                       
            //Se configura la petición.
            HttpWebRequest peticion;
            peticion = WebRequest.Create(url) as HttpWebRequest;
            peticion.Headers.Add("access_token", token);
            peticion.ContentType = "application/json; charset=utf-8";
            peticion.Method = "POST";

            //Body de la petición
            using (var streamWriter = new StreamWriter(peticion.GetRequestStream()))
            {
                streamWriter.Write(json_data);
                streamWriter.Flush();
                streamWriter.Close();
            }

            try
            {
                // Respuesta
                HttpWebResponse respuesta = peticion.GetResponse() as HttpWebResponse;
                //Si la peticion fue correcta
                if ((int)respuesta.StatusCode == 201)
                {
                    var reader = new StreamReader(respuesta.GetResponseStream());
                    string s = reader.ReadToEnd();
                    var arr = JsonConvert.DeserializeObject(s);
                    Console.WriteLine(arr.ToString());
                    Console.ReadLine();
                }
                else
                {
                    Console.WriteLine("error");
                    Console.ReadLine();
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                Console.ReadLine();
            }
        }
    }
}
```