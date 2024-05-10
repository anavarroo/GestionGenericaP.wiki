
# 1. Guía de instalación del entorno
   
## - Configuración local

1. Escribe en la terminal el comando `git clone https://github.com/anavarroo/GestionGenericaP.git`
2. Comprueba que tienes todas las versiones correctas de [Entorno](https://github.com/anavarroo/GestionGenericaP/wiki/Punto-de-vista-Tecnico#--requisitos-del-sistema)
3. Escribe en la terminal el comando `mvn clean verify -DskipTest` para entrar en cada carpeta y construit la aplicación.
4. Despues ejecuta `mvn spring-boot:run` para entrar en cada carpeta y iniciar la aplicación.

## - Usando Docker

1. Escribe en la terminal el comando `git clone https://github.com/anavarroo/GestionGenericaP.git`
2. Escribe en la terminal el comando `mvn clean package -DskipTest` para limpiar la aplicación.
3. Escibe `docker-compose up` para iniciar la aplicación.

# 2. Como usar la aplicación

Al iniciar la aplicación, se presentará una pantalla de autenticación o registro. Para registrarse, se solicitará al usuario ingresar su nombre, apellidos, correo electrónico y contraseña. Además, se ofrecerá la opción de habilitar la autenticación de doble factor (2FA) para una mayor seguridad. Para activar el 2FA, el usuario deberá escanear el código QR generado con Google Authenticator y luego ingresar el código proporcionado.

Una vez completado el registro correctamente, se redirigirá al usuario a la pantalla de inicio de sesión. Aquí, podrá iniciar sesión con sus credenciales registradas. En caso de haber activado el 2FA, se solicitará al usuario que ingrese el código generado por la aplicación. Antes de poder iniciar sesión, la cuenta del usuario deberá ser aprobada por un administrador de la aplicación.

## - Aprobación de usuarios


Para aprobar el registro de un usuario, el administrador deberá iniciar sesión en la aplicación utilizando su cuenta de administrador y luego dirigirse al menú de Usuarios. Una vez dentro de la sección de Usuarios, encontrará la opción "Aprobar Registros". Al seleccionar esta opción, se mostrarán varias tarjetas que representan a los usuarios que han solicitado registrarse en la aplicación.

Si el administrador desea aprobar el registro de un usuario, simplemente deberá hacer clic en el icono de verificación (tick) correspondiente a ese usuario. Esto permitirá que el usuario pueda iniciar sesión con sus credenciales en cualquier momento. En caso contrario, si el administrador decide rechazar el registro del usuario, deberá hacer clic en el icono de eliminación (x), lo que cancelará la solicitud de registro del usuario y eliminará sus datos de la base de datos de la aplicación.

Si no hay solicitudes de registro pendientes, el sistema mostrará un aviso indicando que no hay solicitudes de registros disponibles.

## - CRUD Usuarios

Dentro del menú de usuarios, se encuentran las opciones básicas de un CRUD (Crear, Leer, Actualizar y Eliminar). El usuario encontrará un menú lateral que presenta las siguientes opciones: Crear, Consultar, Modificar y Eliminar.

1. Crear: Al seleccionar esta opción, se desplegará un formulario con los campos necesarios para crear un nuevo usuario. Después de completar todos los campos requeridos, se mostrará un mensaje de confirmación indicando si el usuario se ha creado correctamente o no.
2. Consultar: Esta opción permite buscar un usuario mediante diferentes atributos como nombre, apellidos, edad, correo, dirección y teléfono. Al seleccionar un atributo y proporcionar el contenido de búsqueda, se mostrarán varias tarjetas con los datos del usuario que coincida con la búsqueda.
3. Modificar: Al seleccionar esta opción, se desplegará un formulario con los datos necesarios para modificar un usuario. Si se proporciona el correo electrónico del usuario a modificar, se completarán los demás campos con los datos actuales del usuario. Después de realizar los cambios necesarios y pulsar el botón de editar, se mostrará un mensaje indicando si la modificación se ha realizado correctamente.
4. Eliminar: Esta opción requiere que se ingrese el correo del usuario que se desea eliminar. Después de proporcionar el correo y pulsar el botón de eliminar, se mostrará un mensaje indicando si el usuario se ha eliminado correctamente o no.
