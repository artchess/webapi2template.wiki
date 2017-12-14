El siguiente documento contiene las librerías utilizadas en el template Web Api 2, su descripción y documentación con el fin de entender todas sus partes.

###  1.	Swashbucke v.5.6.0. 

Paquete nuget que combina ApiExplorer y Swagger/swagger-ui para proveer un rico descubrimiento de la api, crear su documentación además de un entorno de pruebas para los consumidores de la API. El paquete nuget instala como dependencia Swashbucke.Core

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/1.png|alt=imagen1]]

Originalmente Swashbucke crea un archivo de configuración en la carpeta App_Start, este se eliminó y sustituyo por la configuración dentro del archivo WebApiConfig.cs en la misma carpeta, en este archivo se encuentra la configuración de Swagger. 

A continuación se exponen los puntos principales de la configuración:

i)	Por medio de las siguientes líneas dentro de la configuración se habilita el manejo de Bearer Tokens para enviar el token de autenticación (Json Web Token) vía cabecera de las peticiones.

                        swagger.ApiKey("Token")
                            .Description("Bearer {token}")
                            .Name("Authotization")
                           .In("header");

En la configuración de swagger-ui se se habilita el token de autenticación para enviarse por medio de la cabecera:

                       swagger.EnableApiKeySupport("Authorization", "header");

Al correr la aplicación verificaremos que con esta configuración es posible proporcionar un token de autenticación para que se envíe en cada petición:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/2.png|alt=imagen2]]

ii)	También se especifica la construcción del documento de swagger y su endpoint para cada versión de API descubierta en el código. (Esta configuración necesita instalar las librerías Microsoft.AspNet.WebApi.Versioning y Microsoft.AspNet.WebApi.Versioning.ApiExplorer descritas más adelante):


      swagger.MultipleApiVersions((apiDescription, version) => apiDescription.GetGroupName() == version,
           info =>
           {
                 foreach (var group in apiExplorer.ApiDescriptions)
                 {
                      var description = "Api con Swagger (Swashbuckle), API versioning, OAuth para Autenticación basado en JWT.";
                      if (@group.IsDeprecated)
                      {
                           description += " Esta versión de API ha sido deprecada.";
                      }

                      info.Version(@group.Name, $"Template API {@group.ApiVersion}")
                          .Contact(c => c.Name("@Contacto").Email("contacto@somewhere.com"))
                          .Description(description)
                          .License(l => l.Name("MIT").Url("https://opensource.org/licenses/MIT"))
                          .TermsOfService("Shareware");
            } 
        });

El bloque de código anterior, además de construir los documentos swagger por versión, configura la información de cabecera de la documentación en la UI, en la siguiente imagen se marca en rojo la información configurada en el código anterior:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/3.png|alt=imagen3]]

Es importante configurar el UI de swagger para que habilite las URL descubiertas lo cual nos permitirá cambiar la versión de la API por medio de un combo, la configuración es la siguiente:

                     swagger.EnableDiscoveryUrlSelector();

Podremos cambiar la versión por medio del combo y al dar clic en el botón “Explore”:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/4.png|alt=imagen4]]

iii)	En la configuración de Swagger se integran los comentarios vía XML, estos comentarios se generan a partir de los comentarios en los controladores y acciones de constrolador de api, al construir la aplicación se genera un archivo en bin\WebApiTemplate.xml:

La siguiente línea en la configuración de Swagger, toma los comentarios del XML generado y los pinta en la UI de pruebas:

                     swagger.IncludeXmlComments(XmlCommentsFilePath);

A continuación, se muestra un ejemplo de comentarios en una acción de un controlador:

        /// <summary>
        /// Elimina un usuario
        /// </summary>
        /// <param name="id">El identificador del usuario.</param>
        /// <returns>Id del usuario eliminado.</returns>
        /// <response code="200">Eliminación satisfactoria.</response>
        [HttpDelete, Route("{id}")]
        public IHttpActionResult Delete(int id)
        {
            return Ok(id);
        }

En la UI se muestran los comentarios de la siguiente forma:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/5.png|alt=imagen5]]

Para poder generar el archivo .XML, se necesita configurar en las propiedades del Build del proyecto que genere un output .XML con la documentación al compilar:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/6.png|alt=imagen6]]

iv)	Se crea un OperationFilter que será el encargado de setear los valores default de la configuración, en concreto, se corrige la descripción y el valor default de los parámetros y además se especifica que la versión se mande por medio de la cabecera. Se utiliza la clase SwaggerDefaultValues que hereda de IOperationFilters para realizar estas acciones (ver clase SwaggerDefaultValues para más detalles):

                     swagger.OperationFilter<SwaggerDefaultValues>();
 
* Ligas de interés:
1. Swagger: https://swagger.io/ 
2. SwaggerHub: https://swaggerhub.com   

### 2.	Newtonsoft.Json v.10.0.3

Framework de JSON que se utiliza para configurar que aplique cammelCase a las propiedades a la hora de parsear y mandar los datos como respuesta JSON de los requests. Esto lo hace automáticamente al convertir un objeto C# a un objeto Json. La configuración necesaria para serializar correctamente los objetos se encuentra en el archivo WebApiConfig.cs y es la que se presenta a continuación:

      	config.Formatters.JsonFormatter.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
            config.Formatters.JsonFormatter.UseDataContractJsonSerializer = false;

* Ligas de interés:
1. Newtonsoft: https://www.newtonsoft.com/json
 

### 3.	Microsoft.AspNet.WebApi.Owin v.5.2.3

Este paquete permite hostear ASP.NET Web API dentro de un servidor OWIN y proporciona acceso a funciones OWIN adicionales. Web API no trae ninguna dependencia sobre Sistem.Web.dll, lo que lo hace completamente independiente del IIS. Por su naturaleza se pueden hospedar Web API en procesos por ejemplo una aplicación de consola. 

OWIN es una abstracción entre los servidores web y los componentes del Framework .NET. Entre otras cosas proporciona la posibilidad de cambiar entre diferentes hosts o incluso tener aplicaciones web hospedadas en su propio proceso. 

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/7.png|alt=imagen7]]

* Ligas de interés:
1. OWIN: http://www.variablenotfound.com/2013/09/owin-i-introduccion.html 

### 4.	Microsoft.Owin.Host.SystemWeb v3.1.0

Este paquete es el servidor de OWIN que habilita que nuestra Web API basada en OWIN se corra sobre IIS usando el request pipeline de ASP.NET.

### 5.	Microsoft.Owin.Cors v3.1.0

Este paquete contiene los componentes para habilitar Cross-Origin Resource Sharing (CORS) en el middleware de OWIN. 

CORS es un mecanismo que utiliza encabezados adicionales HTTP para permitir que un user agent obtenga permiso para acceder a los recursos seleccionados desde un servidor, en un origen distinto (domino), al que pertenece.

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/8.png|alt=imagen8]]

La configuración de CORS se puede encontrar en el archivo de inicialización de OWIN, el archivo Startup.cs que se encuentra en la raíz del proyecto. Esta configuración se realiza para permitir cualquier origen de petición de la siguiente manera:

                       app.UseCors(CorsOptions.AllowAll);

Para un mejor control (agregando elementos de seguridad) se recomienda proveer una política de CORS, más información en http://benfoster.io/blog/aspnet-webapi-cors  

* Ligas de interés: 
1. CORS: https://developer.mozilla.org/es/docs/Web/HTTP/Access_control_CORS 

### 6.	Microsoft.Owin.Security.Jwt v3.1.0

Este paquete es responsable de proteger los recursos de la API usando Json Web Token, solamente se encarga de validar y deserealizar tokens JWT. 

Ver Microsoft.Owin.Security.OAuth para más información.

### 7.	Microsoft.Owin.Security.OAuth v3.1.0

Middleware de OWIN que habilita a una aplicación para soportar cualquier estándar de workflow de autenticación de OAuth 2.0

OAuth 2.0 es un protocolo estándar de industria para autorización, permite flujos de autorización específicos para aplicaciones web. La Graph API de Facebook sólo admite OAuth 2.0. Google admite OAuth 2.0 como el mecanismo de autenticación recomendado para todas sus API. Microsoft también admite OAuth 2.0 para varias API y su servicio Azure Active Directory, que se utiliza para proteger muchas API de Microsoft y de terceros. Github sólo admite OAuth 2.0 como mecanismo de autenticación para sus API.

Para el caso del presente template, en lugar de implementar una solución customizada basada en API Key, utilizamos este estándar que nos permitirá consumir tokens de manera estandarizada y con interoperabilidad alta. 

La implementación de este template de Web API está basada en el siguiente artículo http://bitoftech.net/2014/10/27/json-web-token-asp-net-web-api-2-jwt-owin-authorization-server/ en donde se podrá encontrar también la manera de implementar el servidor de autorización que sería el que va a emitir los tokens basados en Json Web Token. 

La implementación de OAuth utilizando JWT es la implementación más importante del presente template de Web API, pues se encargará de dar confiabilidad a los tokens que sean emitidos por un servidor de autenticación específico. A continuación se muestra la implementación:

            var issuer = ConfigurationManager.AppSettings["AuthenticationServerIssuerUrl"];
            var audiences = ConfigurationManager.AppSettings["ClientIdsAllowed"].Split(',');
            var secret = TextEncodings.Base64Url.Decode(ConfigurationManager.AppSettings["Base64Secret"]);

            app.UseJwtBearerAuthentication(
                new JwtBearerAuthenticationOptions
                {
                    AuthenticationMode = AuthenticationMode.Active,
                    AllowedAudiences = audiences,
                    IssuerSecurityTokenProviders = new IIssuerSecurityTokenProvider[]
                    {
                        new SymmetricKeyIssuerSecurityTokenProvider(issuer, secret)
                    }
            });

Se provee la URL del servidor de autenticación (issuer), las audiencias (Ids de clientes permitidos) y la llave simétrica compartida que se obtuvo una vez que se registró la aplicación en el servidor de autorización. (esto añade más seguridad a la aplicación Web API)

Para asegurar un controlador o una acción se utiliza el atributo [Authorize]:
    
               /// <summary>
               /// Controlador de ejemplo que solicita autenticacion
               /// </summary>
               [Authorize]
               [RoutePrefix("api/autenticado")]
               public class AutenticadoController : ApiController


Para el caso en que se requiera obtener los Claims del JWT, se puede acceder por medio del contexto del request HTTP de la siguiente manera:

            var identity = HttpContext.Current.User.Identity as ClaimsIdentity;
	        var claims = identity.Claims;


* Ligas de interés:
1. Asegurar Web API con OAuth https://blog.jayway.com/2014/09/25/securing-asp-net-web-api-endpoints-using-owin-oauth-2-0-and-claims/
2. Implementación basada en: 
http://bitoftech.net/2014/10/27/json-web-token-asp-net-web-api-2-jwt-owin-authorization-server/
3. Se recomienda implementar Refresh Tokens (no implementado):
http://bitoftech.net/2014/07/16/enable-oauth-refresh-tokens-angularjs-app-using-asp-net-web-api-2-owin/ 

### 8.	Microsoft.AspNet.WebApi.Versioning v2.1.0

Este paquete proporciona una manera poderosa, pero un método fácil de usar para añadir versionamiento en la API de manera semántica. Las extensiones de versionamiento de API definen atributos de metadatos simples y convenciones que se usan para describir que versiones de API son implementadas por el servicio Web. No es necesario aprender ningún concepto de ruteo nuevo o cambiar la manera en que se implementa la API gracias a este paquete. 

En el presente template se deja a manera de ejemplo dos controladores con el mismo nombre utilizando diferentes versiones:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/9.png|alt=imagen9]]

Los dos controladores tienen acciones similares, la versión 1 utiliza enteros para los ids de los recursos y la versión 2 utiliza identificadores únicos (Guid) para los ids. Se utilizan atributos a nivel controlador para especificar la versión:

        [ApiVersion("2.0")]

A continuación se muestra la captura de pantalla en la respuesta de la UI de Swagger para las dos versiones:

(1)	Para la versión 1.0:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/10.png|alt=imagen10]]

(2)	Para la versión 2.0:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/11.png|alt=imagen11]]

Como se podrá notar en las imágenes, se especifica la versión hacia el mismo path de la API por medio de la cabecera “version”, lo cual resultará en un resultado distinto.

La configuración para el versionado en el template se encuentra en el archivo WebApiConfig.cs y se implementa mediante las siguientes líneas de código:

            config.AddApiVersioning(o =>
            {
                //en la cabecera de la respuestas se reporta las versiones de la api disponibles
                o.ReportApiVersions = true;
                //version default de la api
                o.DefaultApiVersion = new ApiVersion(1, 0);
                //permite cualquier cliente usar la API sin especificar la versión, toma la 1.0 como default
                o.AssumeDefaultVersionWhenUnspecified = true;
                //se lee la versión desde la cabecera de la petición
                o.ApiVersionReader = new HeaderApiVersionReader(ConfigurationManager.AppSettings["VersionParamName"]);
            });

Esta configuración reporta en la cabecera de cada respuesta las versiones disponibles:

[[https://github.com/artchess/wikiimages/blob/master/Documentaci%C3%B3n%20Template%20Web%20Api/12.png|alt=imagen12]]

Se especifica la versión por default si es que el cliente no manda la cabecera “version”

                 o.DefaultApiVersion = new ApiVersion(1, 0);

Y se configura el reader de la versión basado en la cabecera del request:

                 o.ApiVersionReader = new HeaderApiVersionReader(ConfigurationManager.AppSettings["VersionParamName"]);

Nota: es importante cambiar el combo de la versión del documento swagger para ejecutar la versión correcta.

* Ligas de interés:
1. ASP.net API Versioning (muy importante) https://github.com/Microsoft/aspnet-api-versioning
2. Se recomienda informarse de WebApi.Versioning visualizando el siguiente video: https://www.youtube.com/watch?v=K5cIzbdU9WI 

### Librerías recomendadas (no utilizadas)

1. Unity.WebAPI para integrar el contenedor Unity para IoC
2. Implementación de Refresh token, más en: http://bitoftech.net/2014/07/16/enable-oauth-refresh-tokens-angularjs-app-using-asp-net-web-api-2-owin/

### Más Documentación:

1. Las implementación para autenticación y autorización con OAuth2 Owin usando JWT se basa en las siguientes ligas, aquí se encontrará la documentación de como crear el servidor de autorización que emite los JWT:

http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/
http://bitoftech.net/2014/10/27/json-web-token-asp-net-web-api-2-jwt-owin-authorization-server/
