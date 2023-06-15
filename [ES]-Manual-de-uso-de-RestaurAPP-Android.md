
## Pantalla de Inicio de Sesión
<p align="center">
  <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_in_page.png" width="25%" align="center">
</p

Esta es la pantalla que veremos la primera vez que iniciemos la aplicación. En ella se lleva a cabo un proceso de inicio de sesión, que es posible tanto con cuenta de Google como con tu correo electrónico y contraseña. El inicio de sesión cuenta con una validación que avisarán al usuario cuando la información de inicio de sesión presente algún error (bien sea porque no hay conexión a Internet, porque los credenciales no son válidos...). Agregar también que para el inicio de sesión con Google puedes utilizar cualquier cuenta de Google, si la cuenta de Google no estaba registrada en la aplicación, el registro y acceso es automático.

Además, esta pantalla permite la opción de cambio de idioma, entre Inglés o Español, en el botón de arriba a la derecha del cuadro blanco, al pulsarlo se desplegará un menú donde podremos seleccionar un idioma y este cambiará automáticamente.
<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/change_language_signin.png" width="25%">
</p>
Finalmente, si no disponemos aun de una cuenta, y no contamos con una cuenta de Google, podemos pulsar en el texto inferior para acceder a la pantalla de registro.

## Pantalla de Registro
<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_up_page.png" width="25%">
</p>
Esta pantalla presenta utilidad cuando queremos crear una cuenta nueva de correo electrónico y contraseña. 
Al igual que la página de inicio de sesión, cuenta con la opción de cambio de idioma. Y, con una validación que guiará al usuario para poder crear una cuenta en caso de que los datos que haya agregado sean incorrectos o presenten un defecto.

También, cuenta con un botón para poder ver la contraseña que estás escribiendo, y así guiar al usuario y que no se confunda.
Al crear una nueva cuenta, serás direccionado a la siguiente parte de la aplicación, al igual que ocurre si inicias sesión.

## Aplicación una vez realizado el registro
Al inciar sesión en la aplicación, el usuario accederá a una barra inferior donde se podrán escoger entre tres opciones:
- Páginas de creación de comanda
- Páginas de visualización de comandas
- Página de ajustes

Cada una está destinada a una funcionalidad que veremos en los siguientes apartados de la guía.

## Páginas de creación de comanda

### Pantalla de Selección de Mesas

<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_page.png" width="25%">
</p>

Esta es la primera pantalla para la creación de una comanda, lo primero que un camarero debe hacer es seleccionar la mesa donde se va a tomar la comanda. 
Esta pantalla toma las mesas creadas en la [aplicación híbrida](https://github.com/alecueto/restauraap) y sus datos, número e información adicional.

Cuando el camarero sepa a qué mesa va a atender, sólo debe clickar en esta para acceder a la siguiente pantalla.

### Pantalla de Selección de Platos

<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_page.png" width="25%">
</p>

Una vez seleccionada la mesa, estaremos listos para poder crear una comanda. 
La barra inferior ahora muestra un menú donde se incluyen datos como el precio total de la comanda, y dos botones, el botón de más opciones y el de crear comanda, que veremos a continuación.

En la zona superior podemos ver, el botón para volver atrás a la zona principal de la aplicación, y el número de mesa para el que estamos tomando la comanda.

En la zona central veremos la lista de platos creados con la [aplicación híbrida](https://github.com/alecueto/restauraap), estos platos serán seleccionados a gusto personal del cliente y se agregarán a la comanda. No se podrá crear una comanda sin platos añadidos.

Debajo del número de mesa podemos observar una barra de búsqueda, esta nos permitirá poder filtrar por el plato deseado por el cliente y facilitar y agilizar la creación de la comanda.

<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_search_function_page.png" width="25%">
</p>

Una vez seleccionados los platos, podremos pulsar el botón marrón con un símbolo de más (+) para crear la comanda si así deseamos.

En caso de que queramos aportar o modificar información en la comanda, podemos pulsar el botón de los tres puntos o botón de más información.
Este botón nos abrirá un menú de opciones para aportar en la comanda antes de la creación.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_more_page.png" width="25%">
</p>

El menú de más información de la comanda nos permite:
- Ver los platos que hemos agregado actualmente a la comanda.
- Eliminar los platos ya agregados a la comanda con el botón rojo.
- Añadir información adicional a la comanda, título y descripción.

Una vez tengamos aportada toda la información, solo basta con pulsar el botón de crear comanda (+) para que esta se genere sin problema.

Si las casillas de título o descripción de la comanda están vacías se mostrarán posteriormente estos valores como Comanda sin título y sin descripción añadida respectivamente, podremos modificar estos campos posteriormente en la página de edición de comandas, pero para ello tendremos que acceder a la página de listado de comandas.
