# Descripción
La segunda fase va relacionada con las **implementaciones** de ciertos **componentes** que toda aplicación debe de tener, los términos de **validaciones**, tanto en la capa de aplicación, como del dominio y conjuntamente **excepciones** del dominio, todo estos generan registros (**Log**), en los diferentes niveles de la aplicación, con el objetivo de monitorear el proceso en si del sistema en su totalidad.

Para terminar este fase, es de entender que toda **API** contienes infinidades de recursos, que son necesarios exponer para que los clientes puedas realizar sus diferentes implementación, es por ellos que con **Swagger** podemos generar un documentación Limpia y amigable de como implementar las API y su composición.  

_Dicho esto vamos a ir especificando cada sección de cada proyecto, para así tener un nivel de comprensión desde el mas bajo nivel alta el mas alto._ 
 
* _(v)_ : Validaciones
* _(e)_ : Excepciones 
* _(s)_ : Swagger

# Contenido
### Capa Dominio
* _(e)_ Creación de folder **Exceptions** y clase para el manejo de las excepciones 
* _(e)_ Implementación de la excepción de un **Aggregate **
### Capa Aplicación
* _(v)_ Implementación de **FluentValidation.AspNetCore** para realizar la validaciones de forma fluida y limpia
* _(v)_ Creación de folder y clase para **validar** la creación de item  
### API
* _(s)_ Implementar la generación de metadatos de API **Swagger** con el paquete **NSwag** (Startup)
* _(v)_ Implementación del servicio de **FluentValidation** (Startup)
* _(v)_ Implementación de **Validations** de la creación de item (Startup)
* _(e)_ Creación de folder **Infrastruture** para el control de excepciones que vengas de cualquier nivel de la aplicación
* _(e)_ Creación de clase **HttpGlobalExceptionFilter** para la manipulación de la excepción. 
* _(e)_ Implementación del servicio de filtro de control de excepciones (Startup) 


### Aspectos faltante a tratar por los momentos
* Implementar mensajes **Log**
* ... 