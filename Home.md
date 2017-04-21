# Gmaildesknotif wiki!

## Install
La instalación requiere dos partes. La primera es la configuración de acceso a la API de google desde la pagina web, y la autenticación del proyecto instalado localmente a la API de google. Y la segunda parte es el setup en sí de la aplicacion de forma local. 

### Confirugación API Google
Es necesario crear/registrar el proyecto mediante el cual se le dará acceso a la aplicacion. Una vez creado el proyecto y creadas las credenciales OAuth, se baja en un archivo json que será usado por la aplicación. 
La URL para generar el proyecto y las credenciales OAuth es: 
[Habilitar API](https://console.developers.google.com/flows/enableapi?apiid=gmail)

_Se debe habilitar con la cuenta de mail desde la cual se desean recibir las notificaciones._ 

El instructivo para habilitar el api desde la web de google se puede seguir aqui: [Develpers Python](https://developers.google.com/gmail/api/quickstart/python)

+ Use this wizard to create or select a project in the Google Developers Console and automatically turn on the API. Click **Continue**, then **Go to credentials**.
+ On the **Add credentials to your project page**, click the **Cancel** button.
+ At the top of the page, select the **OAuth consent screen** tab. Select an **Email address**, enter a **Product name** if not already set, and click the Save button.
+ Select the **Credentials** tab, click the **Create credentials** button and select **OAuth client ID**.
+ Select the application type **Other**, enter the name "Gmail API Quickstart" (or anything else), and click the **Create** button.
+ Click **OK** to dismiss the resulting dialog.
+ Click the **file_download (Download JSON)** button to the right of the client ID.
+ Move this file to your working directory and rename it **client_secret.json**.  

### Instalación de la app ###
Bajar el ultimo tag: 
