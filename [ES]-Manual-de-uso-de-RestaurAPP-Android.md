En este Manual de uso podrás ver una explicación de las funciones disponibles de la aplicación de RestaurAPP Android, así como visualizar todas sus pantallas, su uso y todas las opciones que estas nos prestan.


## Pantalla de Inicio de Sesión
<p align="center">
  <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_in_page.png" width="35%" align="center">
</p

Esta es la pantalla que veremos la primera vez que iniciemos la aplicación. En ella se lleva a cabo un proceso de inicio de sesión, que es posible tanto con cuenta de Google como con tu correo electrónico y contraseña. El inicio de sesión cuenta con una validación que avisarán al usuario cuando la información de inicio de sesión presente algún error (bien sea porque no hay conexión a Internet, porque los credenciales no son válidos...). Agregar también que para el inicio de sesión con Google puedes utilizar cualquier cuenta de Google, si la cuenta de Google no estaba registrada en la aplicación, el registro y acceso es automático.

Además, esta pantalla permite la opción de cambio de idioma, entre Inglés o Español, en el botón de arriba a la derecha del cuadro blanco, al pulsarlo se desplegará un menú donde podremos seleccionar un idioma y este cambiará automáticamente.
<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/change_language_signin.png" width="35%">
</p>
Finalmente, si no disponemos aun de una cuenta, y no contamos con una cuenta de Google, podemos pulsar en el texto inferior para acceder a la pantalla de registro.

## Pantalla de Registro
<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/sign_up_page.png" width="35%">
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
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_page.png" width="35%">
</p>

Esta es la primera pantalla para la creación de una comanda, lo primero que un camarero debe hacer es seleccionar la mesa donde se va a tomar la comanda. 
Esta pantalla toma las mesas creadas en la [aplicación híbrida](https://github.com/alecueto/restauraap) y sus datos, número e información adicional.

Cuando el camarero sepa a qué mesa va a atender, sólo debe clickar en esta para acceder a la siguiente pantalla.

### Pantalla de Selección de Platos

<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_page.png" width="35%">
</p>

Una vez seleccionada la mesa, estaremos listos para poder crear una comanda. 
La barra inferior ahora muestra un menú donde se incluyen datos como el precio total de la comanda, y dos botones, el botón de más opciones y el de crear comanda, que veremos a continuación.

En la zona superior podemos ver, el botón para volver atrás a la zona principal de la aplicación, y el número de mesa para el que estamos tomando la comanda.

En la zona central veremos la lista de platos creados con la [aplicación híbrida](https://github.com/alecueto/restauraap), estos platos serán seleccionados a gusto personal del cliente y se agregarán a la comanda. No se podrá crear una comanda sin platos añadidos.

Debajo del número de mesa podemos observar una barra de búsqueda, esta nos permitirá poder filtrar por el plato deseado por el cliente y facilitar y agilizar la creación de la comanda.

<p align="center">
   <img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_search_function_page.png" width="35%">
</p>

Una vez seleccionados los platos, podremos pulsar el botón marrón con un símbolo de más (+) para crear la comanda si así deseamos.

En caso de que queramos aportar o modificar información en la comanda, podemos pulsar el botón de los tres puntos o botón de más información.
Este botón nos abrirá un menú de opciones para aportar en la comanda antes de la creación.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/create_com_more_page.png" width="35%">
</p>

El menú de más información de la comanda nos permite:
- Ver los platos que hemos agregado actualmente a la comanda.
- Eliminar los platos ya agregados a la comanda con el botón rojo.
- Añadir información adicional a la comanda, título y descripción.

Una vez tengamos aportada toda la información, solo basta con pulsar el botón de crear comanda (+) para que esta se genere sin problema.

Si las casillas de título o descripción de la comanda están vacías se mostrarán posteriormente estos valores como Comanda sin título y sin descripción añadida respectivamente, podremos modificar estos campos posteriormente en la página de edición de comandas, pero para ello tendremos que acceder a la página de listado de comandas.

## Páginas de listado de comanda

### Pantalla de lista de comandas

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_page.png" width="35%">
</p>

Si pulsamos el botón central de navegación, accederemos a la página de listado de comandas. En esta página podemos ver todas las comandas ya creadas en este restaurante, así como filtrarlas al igual que pasaba en la creación de comandas. En cada comanda podemos ver título, descripción, número de mesa, y precio total de cada comanda. 

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/search_function_list_page.png" width="35%">
</p>

Si queremos eliminar una comanda, debemos mantener pulsado durante un tiempo en una de estas para que se despliegue un menú con el botón de eliminar.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/delete_function_page.png" width="35%">
</p>

Al pulsar sobre eliminar, se abrirá otro menú para confirmar la elección.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/delete_popup_function_page.png" width="35%">
</p>

Al pulsar sobre eliminar, se eliminará definitivamente la comanda tanto local como de la base de datos de Firebase.

Si lo que queremos es acceder a más información u otras funcionalidades de la aplicación relacionadas a una comanda en concreto, deberemos pulsar en la comanda con una pulsación normal en la comanda a nuestra elección, esto nos cambiará la pantalla a la de visualización de comanda.

### Pantalla de visualización de comanda

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_view_page.png" width="35%">
</p>

Esta es la pantalla de visualización de comanda, aquí podremos ver con mayor detalle la comanda que hayamos seleccionado.
Tenemos tanto número de mesa, título, descripción, precio total y además una lista de platos que son los platos que han sido agregados a esa comanda, en conjunto a su respectivo precio.

En la parte superior, tenemos tres botones, que analizaremos de izquierda a derecha:
- Botón de exportar a .CSV : Al utilizar este botón se generará un archivo JSON con la información de la comanda, que será recogido por un script de Pyhon ejecutado mediante Chaquopy que retomará los datos de ese JSON y generará un archivo .CSV mediante un DataFrame de Pandas. Es decir, este botón servirá para generar un archivo .CSV que será posteriormente descargado donde se mostrará la cuenta del cliente que haya pedido esa comanda. Esto permitirá ahorrar tiempo y papel tanto para el cliente como para el restaurante. 

![command_example](https://github.com/DavidAntunezPerez/RestaurAPP_Android/assets/91873698/7472cb88-9935-4d77-b459-f76c3856a7e1)

- Botón de editar comanda: Este botón nos llevará a la siguiente pantalla, la de edición de una comanda, de la que hablaremos posteriormente.

- Botón de cerrar: Este botón cierra la pantalla de visualización de comanda y abrirá de nuevo la de lista de comandas para volver a todas las comandas.

### Pantalla de edición de comanda

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/list_edit_com_page.png" width="35%">
</p>

Al pulsar sobre el botón de editar comanda, se nos abrirá otra pantalla, esta pantalla está designada a la edición de la información de una comanda.
En esta pantalla podemos observar los datos de la anterior pantalla en cuadros de edición. Tanto número de mesa como precio total son sólo datos de visualización, pero podremos cambiar el título y descripción de la comanda en sus respectivos cuadros y pulsar el botón de guardar para aplicar los cambios.

También disponemos de un botón arriba a la derecha que nos vuelve a la página de visualización de comandas.

Una vez pulsemos guardar, los cambios se aplicarán y volveremos a la página de listado de comandas.

## Pantalla de Ajustes

Por último, tenemos la opción de navegar a la pantalla de ajustes, en esta pantalla se podrá editar cierta información sobre el restaurante, así como cambiar la imagen de perfil de este y también el idioma.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/settings_page.png" width="35%">
</p>

En esta pantalla, tenemos tres campos con información que podemos cambiar a nuestro gusto, la información es nombre del restaurante, descripción de este y ubicación del restaurante. Además, podemos elegir un idioma entre los dos disponibles actualmente (Inglés y Español). 

Una vez hayamos seleccionado y cambiado los campos a nuestro gusto, al pulsar en ajustes estos valores cambiarán automáticamente.

Otra función importante es la de cambiar la imágen de perfil del restaurante. Al acceder la primera vez, vemos la imágen predeterminada de la aplicación designada a un restaurante. Podemos cambiar esta imagen pulsando el botón de editar situado en la esquina inferior derecha de esta.

Al pulsar este botón, se nos abrirá una ventana con tres opciones para editar nuestra imagen:

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/select_image_page.png" width="35%">
</p>

- Elegir una imagen desde la galería

- Sacar una imágen con la cámara

- Eliminar imagen actual y volver a la imágen predeterminada

Con la primera opción, accederás a la galería de tu dispositivo, donde podrás seleccionar una imagen a tu gusto (máximo 5MB) y al seleccionarla será cargada automáticamente como imagen de perfil del restaurante.

Con la segunda opción, se te exigirá permitir el uso de la cámara de tu dispositivo para capturar una imagen

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_permission_page.png" width="35%">
</p>

En caso de que seleccionemos la opción de denegar permisos, la próxima vez que selecciones esta opción se te pedirá acceder a los ajustes para dar los permisos de acceso a la cámara

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_permission_denied_page.png" width="35%">
</p>

En caso de que la cámara tenga permisos, accederás a la cámara de tu dispositivo, donde podrás sacar una foto a tu gusto, y tras pulsar aceptar la imagen se cargará automáticamente como tu imagen de perfil de restaurante.

<p align="center">
<img src="https://raw.githubusercontent.com/DavidAntunezPerez/RestaurAPP_Android/master/images/camera_takepicture_page.png" width="35%">
</p>

Finalmente, contamos con el botón de Cerrar sesión de la esquina superior derecha, con este botón podremos cerrar nuestra sesión actual para volver a la pantalla de inicio de sesión y, si queremos, acceder con otra cuenta.