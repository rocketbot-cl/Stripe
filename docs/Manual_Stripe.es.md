



# Stripe
  
Módulo para enviar registros al Rocketbot Orchestrator y alertas a los correos electrónicos configurados en el proceso.  

*Read this in other languages: [English](Manual_Stripe.md), [Português](Manual_Stripe.pr.md), [Español](Manual_Stripe.es.md)*
  
![banner](imgs/Banner_Stripe.png)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  


## Descripción de los comandos

### Acceso
  
Ingrese el ID de cliente del token nuevo y el secreto del cliente para obtener el token de acceso
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del cliente del token nuevo||ID|
|Tiempo de espera opcional (segundos)|Tiempo máximo de espera de la respuesta de Stripe, en segundos. Por defecto 60 segundos.|60|

### Crear Factura
  
Crea una factura para el cliente
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Días hasta el vencimiento|Días que tiene el cliente para pagar la factura|1-1-2030|

### Enviar factura
  
Enviar factura al cliente
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |

### Añadir artículo
  
Agregar un artículo a la factura
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Nombre del árticulo|Nombre del árticulo que se agregará a la factura|art 1|
|Precio|Precio del árticulo que se agregará a la factura|200|
|Cantidad|Cantidad del árticulo que se agregará a la factura|5|
|Divisa|Divisa de la factura|currency|

### Agregar cliente
  
Agregar un destinatario a la factura
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Nombre del cliente|Nombre del cliente que se agregará a la factura|John Doe|
|Correo electrónico|Correo electrónico del cliente que se agregará a la factura|johndoe@mail.com|
|Dirección 1|Dirección 1 del cliente|Av. Siempre viva|
|Dirección 2|Dirección 2 del cliente|742|
|Ciudad|Ciudad del cliente|Springfield|
|País|País del cliente|United States|
|Estado|Estado del cliente|Oregon|
|Código postal|Código postal del cliente|1234|
|Teléfono|Teléfono del cliente|4155550123|
