# Enviar un GET

```VB
Imports System
Imports System.IO
Imports System.Net
Imports System.Text
Imports Newtonsoft.Json

Module Module1

    Sub Main()
        Console.WriteLine("Haciendo una peticion al servio de proveedores....")

        'se define la url del método de la api.
        Dim url As String = "https://api.imagestion.cl/v1/provider.json"
        Dim token As String = "tu token de acceso"

        'Se configura la peticion.
        Dim peticion As HttpWebRequest = WebRequest.Create(url)
        peticion.Headers.Add("access_token", token)
        peticion.ContentType = "application/json; charset=utf-8"
        peticion.Method = "GET"

        'Respuesta
        Try
            Dim respuesta As HttpWebResponse = peticion.GetResponse
            'Si la peticion fue correcta
            If CInt(respuesta.StatusCode) = 200 Then
                'Procesamos la respuesta del servicio
                Dim dataStream As Stream = respuesta.GetResponseStream()
                Dim reader As New StreamReader(dataStream)
                Dim s As String = reader.ReadToEnd()
                Dim arr = JsonConvert.DeserializeObject(s)
                Console.WriteLine(arr.ToString())
                Console.ReadLine()
            Else
                Console.WriteLine("error")
            End If
        Catch ex As Exception
            Console.WriteLine(ex.Message)
        End Try
    End Sub
End Module
```