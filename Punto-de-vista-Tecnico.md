# 1. Arquitectura

## - Detalles de cada servicio

**API Gateway**
- **Artefacto:** api-gateway
- **Descripción:** API Gateway para el correcto enrrutamiento de los microservicios.
- **Dependencias:**
  - Spring Cloud Starter Gateway
  - Spring Boot DevTools
  - Spring Boot Configuration Processor
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Cloud Starter Netflix Eureka Client
  - jjwt-api
  - jjwt-impl
  - jjwt-jackson
  - Spring Boot Starter Webflux

**Eureka Server (Discovery Server)**
- **Artefacto:** discovery-server
- **Descripción:** Servidor de descubrimiento de servicios y balanceador de carga(Eureka Server).
- **Dependencias:**
  - Spring Cloud Starter Netflix Eureka Server
  - Spring Boot DevTools
  - Spring Boot Configuration Processor
  - Project Lombok
  - Spring Boot Starter Test

**CRUD Service**
- **Artefacto:** CRUD-service
- **Descripción:** Microservicio de CRUD de usuarios.
- **Dependencias:**
  - Spring Boot Starter Data JPA
  - Spring Boot Starter Security
  - Spring Boot Starter Validation
  - Spring Boot Starter Web
  - Spring Boot DevTools
  - MySQL Connector J
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Security Test
  - Spring Cloud Starter Netflix Eureka Client
  - jjwt-api
  - jjwt-impl
  - jjwt-jackson
  - jacoco-maven-plugin

**Register Service**
- **Artefacto:** register-service
- **Descripción:** Microservicio de registro y login.
- **Dependencias:**
  - Spring Boot Starter Data JPA
  - Spring Boot Starter Security
  - Spring Boot Starter Validation
  - Spring Boot Starter Web
  - Spring Boot DevTools
  - MySQL Connector J
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Security Test
  - Spring Cloud Starter Netflix Eureka Client
  - jjwt-api
  - jjwt-impl
  - jjwt-jackson
  - dev.samstevens.totp
  - jacoco-maven-plugin

## - Spring Security

Para asegurar la seguridad de la aplicación, implementamos Spring Security con JWT. Este apartado consta con métodos como: 

**Generar Token JWT**

- **Descripción:** Genera un token JWT para el usuario proporcionado.
- **Método:** `getToken`
- **Parámetros:**
    - `user` - Detalles del usuario.
- **Respuesta:**
    - Tipo: `String`
    - Descripción: Token JWT generado.

**Verificar Validez del Token**

- **Descripción:** Verifica si un token JWT es válido para los detalles del usuario proporcionados.
- **Método:** `isTokenValid`
- **Parámetros:**
    - `token` - Token JWT a verificar.
    - `userDetails` - Detalles del usuario.
- **Respuesta:**
    - Tipo: `boolean`
    - Descripción: `true` si el token es válido, `false` en caso contrario.

**Obtener Clave de Firma**

- **Descripción:** Obtiene la clave utilizada para firmar los tokens JWT.
- **Método:** `getKey`
- **Respuesta:**
    - Tipo: `Key`
    - Descripción: Clave de firma.

## - Testing

Para tener un código que cubra todos los casos de uso posibles, desarrollamos test unitarios con las librerías que nos proporciona JUNIT. Creamos test en los servicios funcionales, como son principalmente CRUD-Service y Register-Service.   

## - SonarQube

Para tener un código de calidad, implementamos SonarQube donde comprobamos buenas practicas de código, posibles brechas de seguridad y cobertura del código. Además, nos apoyamos de la extensión SonarLint para realizar análisis en menor escala a medida que desarrollamos código. 

## - Requisitos del Sistema

- **Java:** Se requiere Java 17 o superior.
- **Maven:** Se requiere Apache Maven 3.9.6 o superior para la gestión de dependencias y la compilación del proyecto.
- **MySQL:** Se necesita un servidor de base de datos MySQL para el almacenamiento de datos.


***

# 2. Despliegue
   
## - DockerFile
- Dentro de la raíz de la carpeta de cada microservicio añade un documento llamado Dockerfile.
- Agrega `FROM tuJDK`. Este comando especifica la imagen base que se utilizará para construir la imagen de Docker. Esto significa que nuestra aplicación se ejecutará en un entorno Java dentro de un contenedor Docker basado en `tuJDK`.
- La siguiente línea es `COPY target/nombreArchivo-SNAPSHOT.jar tuApodoArchivo.jar`. Este comando copia el archivo JAR de la aplicación de destino (nombreArchivo-0.0.1-SNAPSHOT.jar) desde el directorio target del sistema de archivos del host al directorio raíz del contenedor Docker, y le da el nombre tuApodoArchivo.jar.
- Por último, tenemos `ENTRYPOINT ["java", "-jar", "discovery-server.jar"]`. Esto significa que nuestra aplicación Spring Boot se ejecutará cuando se inicie el contenedor Docker.

## - Docker Compose
[Ver archivo docker-compose.yml](docker-compose.yml)
- `version`: '4'. Este indica la versión de Docker Compose que se utilizará para interpretar el archivo. En este caso, se está utilizando la versión 4 de Docker Compose.
- `services`:
  Aquí comienza la sección donde se definen los servicios que se ejecutarán como contenedores Docker.
- `register-db`:
  Este es el primer servicio definido y se refiere al contenedor de la base de datos MySQL que se utilizará en el sistema. register-db es el nombre del servicio.
- `container_name`: register-db
  Esto establece el nombre del contenedor como register-db.
- `image`: mysql:5
  Esta línea especifica la imagen de Docker que se utilizará para crear el contenedor de MySQL. En este caso, se está utilizando la imagen oficial de MySQL con la versión 5.
- `restart`: always
  Esta configuración indica que el contenedor se reiniciará automáticamente en caso de fallo o reinicio del sistema.
- `environment`:
  Aquí se definen las variables de entorno que se pasarán al contenedor. En este caso, se establece la contraseña de root de MySQL y el nombre de la base de datos.
- `ports`:
  Esta sección mapea los puertos del contenedor al host. En este caso, el puerto 3306 del contenedor MySQL se mapea al puerto 3307 del host.
- `networks`:
  Aquí se especifica la red a la que pertenecerá el contenedor.
  Los siguientes bloques (register-service, crud-service, discovery-server, api-gateway) siguen una estructura similar, pero para cada uno se especifica su propio contenedor, imagen, puertos, variables de entorno y red.
- `networks`:
  Al final del archivo, se define una red llamada generics que será utilizada por todos los contenedores para que puedan comunicarse entre sí.

## - Posibles Problemas implementándolos
1. Puerto en uso:
   - Asegúrate de que ningún otro programa esté utilizando el puerto especificado.
   - Si el problema persiste, considera cambiar el puerto a uno diferente.
2. Problemas de Conexión del Microservicio a la Base de Datos:
   - Verifica que todos los atributos necesarios estén configurados correctamente para la conexión a la base de datos.
   - Confirma que tanto el DATABASE_USERNAME como el DATABASE_PASSWORD coincidan con las credenciales configuradas en la base de datos.
   - Aunque un microservicio no se comunique directamente con la base de datos, es necesario proporcionar la misma configuración en el archivo docker-compose.yml.
3. Problemas de Comunicación entre el Cliente y el Servidor:
   - Asegúrate de que las rutas estén correctamente configuradas en tu controlador.
   - Verifica que al levantar los contenedores, cada uno de ellos utilice el archivo .jar correspondiente.
4. Problemas de Recursos Insuficientes:
   - Si los contenedores se detienen inesperadamente, verifica si hay suficientes recursos asignados a Docker. Puedes ajustar la asignación de recursos en la configuración de Docker Desktop.
   - También puedes ejecutar el comando ``docker system prune -a`` para eliminar todos los datos antiguos y que no haya ningún posible conflicto con los actuales.
5. Errores de Compilación:
   - Si encuentras errores de compilación al construir las imágenes Docker, verifica que todas las dependencias estén correctamente configuradas y que el código esté actualizado. Ejecuta mvn clean install para asegurarte de que todas las dependencias se resuelvan correctamente.

## Nuestros propios problemas

- Creacion del docker compose dentro de la carpeta de un servicio.

Haciendo un analisis de de como levantaba todo, puertos y configuraciones: 
  Viendo los logs en docker desktop:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/b9f3028e-1eb3-4c74-a147-da515524f3a3)

  Usando docker ps:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/d8b2a7e3-6864-4e4b-a0b2-69372ab6e746)

  Usando en cmd: netstat -ano:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/81c328a9-432b-433b-a190-b713698021e1)

Nos dimos cuenta que los puertos no estaban funcionando correctamente, por lo que decidimos reorganizar todo. Sacar el docker-compose a un sitio apartado y levantar las imagenes 1 a 1 correctamente.





# 3. Automatización con Jenkins

## - Instalación de Jenkins

- [Instala Jenkins desde aqui](https://www.jenkins.io)

## - Inicialización de Jenkins

  - Pulsa `Windows + r` y escribe `services.msc`. Busca el servicio de Jenkins, haz click derecho sobre el y dale a iniciar.
  - Abre el navegador y escribe `localhost:8080` (el puerto dependerá del que hayas elegido, pero el predeterminado es el `8080`).
  - Escribe en el navegador de archivos la ruta que te aparece al ejecutar Jenkins por primera vez, esta te llevara a la contraseña que se establece inicialmente.

## - Configuración de Jenkins

  - Entra el `Administrar Jenkins`, luego pulsa en Tools y configúralo atendiendo a tus necesidades.
     -Añadir Sonar a Jenkins: 

## SonarQube en Jenkins

Los pasos a realizar para añadir SonarQube a Jenkins son los siguientes
1. Instalar el Plugin llamado SonarQube Scanner for Jenkins
2. Ir a la configuración de SonarQube
3. Ir al apartado de Security y crear un Token de tipo Global Analisis Token
4. Ir a la configuración de Jenkins en el Panel de control y ir a la configuración llamada System
5. Una vez que estés en System, te encuentras con el apartado SonarQube servers
6. Añadir un Servidor de Sonar donde te pedirá un nombre y la URL del Servidor
7.  Añadir un Server authentication token donde en el apartado Kind tienes que seleccionar secret text
8. Una vez que seleccionas secret text, en el apartado secret tienes que añadir el token creado en el apartado 3 y añades un nombre para el ID.
9. Una vez que lo añades, lo seleccionas en el el apartado Server authentication token.
10.  En el Pipeline, creamos un Stage con el nombre SonarQube
11. Creamos un Steps donde utilizando la función dir para para cambiar el directorio
12. ```groovy
    stage ('Sonarqube') {
    steps {
    dir('CRUD-service') {
          withSonarQubeEnv(installationName: 'Token', credentialsId: 'Token') {
          bat 'mvn clean package sonar:sonar'
                  }
              }
           }
       }    
13. Una vez que añades esto donde tanto el InstallationName como el credentialsId son los ids que has creado en el apartado 8
14. Una vez hecho el paso 13, solo tienes que construir el proyecto y ya tienes SonarQube en Jenkins 

## - Creación y configuración del Pipeline

  - Pulsa en `Nueva Tarea` y selecciona `Pipeline`
  - Una vez creada pincha en la casilla `GitHub proyect` e introduce la url de tu proyecto, como por ejemplo, `https://github.com/anavarroo/GestionGenericaP`
  - Si quieres automatizar el proyecto para que se ejecute el Jenkins cuando hagas un commit pincha también en `GitHub hook trigger for GITScm polling`
  - Por último personaliza el script según tus necesidades y las tareas que quieras automatizar.
  - Si cambias el `Pipeline` script a `Pipeline script from SCM` seleccionas `git` y pones la url a tu repositorio podrás crear el archivo `Jenkinsfile` en tu proyecto.

## - Construcción del proyecto

  - Pulsa en `Construir ahora` y espera a que todos los pasos se ejecuten correctamente, para ver la consola le puedes dar al botón `logs` y ver la consola.

## - Webhook

Para poder automatizar el proyecto de manera que al hacer un commit se ejecute automáticamente el Jenkins necesitas añadir un webhook a GitHub

1. Entra en tu repositorio y dale a `Settings`.
2. Pincha en `Webhooks` en el menú lateral de la derecha.
3. Añade la url de tu servidor Jenkins y dale a guardar

Hay que tener en cuenta que si estas ejecutando Jenkins en tu servidor local (`locahost`) es posible que te de fallo por que no se pueda comunicar bien con el servidor de Jenkins, para ello te explicaré una posible solución:

  - Entra en `Ngrok` y descárgalo. [Descargar ngrok](https://ngrok.com/download)
  - Inicia sesión y sigue los pasos que te pone en `Setup & Installation` sobre los comandos de la terminal.
  - Cuando hayas introducido el token pon el siguiente comando, `ngrok http http://localhost:8080`, ajusta el puesto al que tengas levantado.
  - Cuando hayas hecho eso Ngrok habrá creado un túnel seguro hacia tu servidor local y te proporciona una URL pública que redirige al servidor local.
  - Por último introduce la url que te proporciona Ngrok en tu webhook.