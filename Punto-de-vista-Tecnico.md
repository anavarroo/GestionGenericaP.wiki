# 1. Arquitectura

## - Microservicios

### **- API Gateway**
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

**Configuración de `RestTemplate` en `AppConfig`**

En el archivo `AppConfig`, se define un bean de `RestTemplate`. Este bean se utiliza para realizar solicitudes HTTP desde el API Gateway a los microservicios detrás de él.

**Filtro de autenticación en `AuthenticationFilter`**

El filtro `AuthenticationFilter` se encarga de la autenticación de las solicitudes entrantes.
- Extiende la clase `AbstractGatewayFilterFactory`, que es una clase base para la creación de filtros personalizados en Spring Cloud Gateway.
- El método `apply()` implementa la lógica de filtrado. Verifica si la solicitud entrante está asegurada y si contiene un token de autorización en la cabecera.
- Si la solicitud está asegurada y no contiene un token de autorización, se lanza una excepción indicando que falta el encabezado de autorización.
- Luego, el filtro valida el token JWT utilizando el objeto `JwtUtil`. Si el token no es válido, se lanza una excepción indicando acceso no autorizado.
- Finalmente, el filtro llama a `chain.filter(exchange)` para pasar la solicitud al siguiente filtro en la cadena de filtros.

**Validación de rutas en `RouteValidator`**

La clase `RouteValidator` define una lista de rutas que no requieren autenticación. Estas rutas son accesibles públicamente y no necesitan un token de autorización.
- El predicado `isSecured` se utiliza para verificar si una solicitud necesita autenticación o no. Si la ruta de la solicitud coincide con alguna de las rutas públicas definidas, se considera no asegurada y no se aplica el filtro de autenticación.

**Utilidad JWT en `JwtUtil`**

`JwtUtil` proporciona métodos para validar tokens JWT.
- El método `validateToken` se encarga de validar un token JWT utilizando la clave secreta definida en `SECRET`.
- La clave secreta se obtiene utilizando el método `getSignKey()` que decodifica la clave en formato Base64.

**Configuración de rutas en el archivo `application.yml`**

En el archivo de configuración `application.yml`, se definen las rutas y los microservicios correspondientes a las que se redirigirán las solicitudes.
- Cada ruta está asociada a un microservicio específico, y se especifica el filtro de autenticación `AuthenticationFilter` para las rutas que requieren autenticación JWT.


### **- Eureka Server (Discovery Server)**
- **Artefacto:** discovery-server
- **Descripción:** Servidor de descubrimiento de servicios y balanceador de carga(Eureka Server).
- **Dependencias:**
  - Spring Cloud Starter Netflix Eureka Server
  - Spring Boot DevTools
  - Spring Boot Configuration Processor
  - Project Lombok
  - Spring Boot Starter Test

**Servidor de Descubrimiento Eureka**

El servidor de descubrimiento Eureka es una parte fundamental de la arquitectura de microservicios. Permite a los microservicios registrarse y descubrir otros servicios en el entorno.

**Clase principal `DiscoveryServerApplication`**

En la clase `DiscoveryServerApplication`, se configura y arranca el servidor de descubrimiento Eureka.
- `@SpringBootApplication`: Anota la clase como una aplicación Spring Boot.
- `@EnableEurekaServer`: Habilita el servidor de descubrimiento Eureka en esta aplicación.

**Método `main()`**

El método `main()` inicia la aplicación Spring Boot, lo que inicia el servidor de descubrimiento Eureka.

**Configuración en el archivo `application.properties`**

En el archivo de configuración `application.properties`, se especifican las configuraciones relacionadas con el servidor de descubrimiento Eureka.
- `spring.application.name=discovery-server`: Establece el nombre de la aplicación como "discovery-server".
- `eureka.client.register-with-eureka: false`: Indica que este servidor de descubrimiento no se registrará con otro servidor de descubrimiento.
- `eureka.client.fetch-registry: false`: Indica que este servidor de descubrimiento no recuperará registros de otros servidores de descubrimiento.
- `server.port: 8761`: Especifica el puerto en el que se ejecutará el servidor de descubrimiento Eureka.

Estas configuraciones definen el comportamiento y la funcionalidad del servidor de descubrimiento Eureka.


### **- CRUD Service**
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

**Funcionamiento del Servicio CRUD de Usuarios**

El Servicio CRUD de Usuarios proporciona operaciones para crear, leer, actualizar y eliminar usuarios en un sistema. Este servicio está diseñado para gestionar la persistencia de los datos de usuario, así como para proporcionar funcionalidades relacionadas con la gestión de usuarios, como la aprobación de registros y la consulta de usuarios por diferentes criterios.

**Componentes Principales**

1. **Modelo de Usuario (`User`)**:
   - Este modelo representa la estructura de los datos de usuario y se mapea a una tabla en la base de datos mediante JPA.
   - Contiene campos como nombre, apellidos, edad, correo electrónico, dirección, teléfono, contraseña y fechas de creación y edición.
   - Implementa la interfaz `UserDetails` de Spring Security para permitir la integración con la autenticación y autorización.

2. **Repositorio de Usuarios (`UserRepositoryI`)**:
   - Este repositorio define métodos para realizar operaciones CRUD en la base de datos relacionadas con los usuarios.
   - Proporciona métodos para buscar usuarios por diferentes criterios como nombre, apellidos, correo electrónico, etc.

3. **Servicio de Usuarios (`UserServiceI` y `UserServiceImp`)**:
   - La interfaz `UserServiceI` define métodos para realizar operaciones relacionadas con la gestión de usuarios.
   - La clase `UserServiceImp` proporciona la implementación concreta de estos métodos, incluyendo la creación, actualización, eliminación y consulta de usuarios.

4. **Controlador de Usuarios (`UserController`)**:
   - Este controlador maneja las solicitudes HTTP relacionadas con la gestión de usuarios.
   - Define puntos finales para crear, actualizar, eliminar y consultar usuarios, así como para aprobar registros pendientes.

5. **Cliente de Auditoría (`RestClient`)**:
   - Este cliente se encarga de enviar datos de auditoría al servicio de auditoría.
   - Utiliza `RestTemplate` para realizar solicitudes HTTP al servicio de auditoría y enviar objetos de datos de auditoría.

**Flujo de Funcionamiento**

1. Cuando se realiza una solicitud HTTP POST al punto final `/api/v1/usuarios/crear`, el controlador `UserController` captura la solicitud y llama al método `crearUsuario` del servicio de usuarios.
2. El servicio de usuarios (`UserServiceImp`) encripta la contraseña del usuario, guarda el usuario en la base de datos a través del repositorio de usuarios y envía datos de auditoría al servicio de auditoría utilizando el cliente de auditoría (`RestClient`).
3. Una vez completada la operación, se devuelve una respuesta HTTP con el objeto de usuario creado y un código de estado 201 (CREATED).

Este flujo se repite para otras operaciones como actualización, eliminación y consulta de usuarios, manteniendo un registro de auditoría de las acciones realizadas en el sistema.

**Spring Security en CRUD Service**

**JWTAuthenticationFilter**
- **Propósito**: Este filtro maneja la autenticación basada en JWT para las solicitudes entrantes.
- **Proceso**:
  1. Extrae el token del encabezado de autorización de la solicitud HTTP.
  2. Si no se proporciona ningún token, permite que la solicitud continúe sin autenticación.
  3. Si se proporciona un token, valida su autenticidad y establece la autenticación en el contexto de seguridad si es válido.
- **Métodos clave**:
  - `doFilterInternal`: Procesa las solicitudes entrantes, extrae y valida los tokens JWT.
  - `getTokenFromRequest`: Extrae el token del encabezado de autorización de la solicitud.

**JWTServiceI y JWTServiceImpl**
- **Propósito**: Define y proporciona servicios para la generación, validación y manipulación de tokens JWT.
- **Funcionalidades**:
  - Generación de tokens JWT para usuarios.
  - Verificación de la validez del token para un UserDetails específico.
  - Extracción de reclamos del token JWT.
- **Métodos clave**:
  - `getToken`: Genera un token JWT para un usuario dado.
  - `isTokenValid`: Verifica si un token JWT dado es válido para un UserDetails específico.

**ApplicationConfig**
- **Propósito**: Configura los beans necesarios para la autenticación, como el gestor de autenticación, el proveedor de autenticación personalizado, el servicio de detalles de usuario y el codificador de contraseñas.
- **Beans**:
  - `authenticationManager`: Obtiene el gestor de autenticación.
  - `authenticationProvider`: Proporciona un proveedor de autenticación personalizado.
  - `userDetailsService`: Proporciona un servicio de detalles de usuario personalizado.
  - `passwordEncoder`: Proporciona un codificador de contraseñas.

**SecurityConfig**
- **Propósito**: Configura la seguridad HTTP para la aplicación, incluida la autorización de rutas y la adición del filtro de autenticación JWT.
- **Configuraciones**:
  - Deshabilita CSRF.
  - Autoriza ciertas rutas sin autenticación.
  - Configura la política de creación de sesiones como STATELESS.
  - Agrega el filtro de autenticación JWT antes del filtro de autenticación por nombre de usuario y contraseña.

Este código implementa la autenticación basada en JWT con Spring Security en un servicio CRUD.



### **- Register Service**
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

**Modelos de Persistencia**

**User**
- **Propósito**: Representa los datos de un usuario en el sistema.
- **Atributos**:
  - `id`: Identificador único del usuario.
  - `nombre`, `apellidos`, `edad`: Detalles personales del usuario.
  - `correo`: Correo electrónico del usuario (único).
  - `direccion`, `telefono`: Datos de contacto del usuario.
  - `contrasena`: Contraseña del usuario.
  - `estado`: Estado de aprobación del registro.
  - `role`: Rol del usuario.
  - `mfaEnabled`: Indica si la autenticación de doble factor está habilitada.
  - `secret`: Clave secreta para la autenticación de doble factor.
  - `createDate`, `editionDate`: Fechas de creación y edición del usuario.

**UserDtoRegister**
- **Propósito**: DTO para registrar nuevos usuarios.
- **Atributos**:
  - `nombre`, `apellidos`, `correo`: Detalles personales y correo electrónico del usuario.
  - `mfaEnabled`, `secret`: Configuración de autenticación de doble factor.

**UserDto**
- **Propósito**: DTO para representar los datos del usuario.
- **Atributos**: Similar a UserDtoRegister, incluyendo detalles personales, contacto, configuración de doble factor, y secreto.

**AuditingDataDto**
- **Propósito**: DTO para datos de auditoría.
- **Atributos**:
  - `id`: Identificador único del registro de auditoría.
  - `createdBy`: Usuario que creó la entrada de auditoría.
  - `createdDate`: Fecha de creación de la entrada de auditoría.
  - `typeRequest`: Tipo de solicitud auditada.

**Manejo de Excepciones**

**CustomExceptionHandler**
- **Propósito**: Maneja las excepciones personalizadas lanzadas en la aplicación.
- **Excepciones Manejadas**:
  - `UsernameNotFoundException`: Maneja la excepción cuando no se encuentra un usuario.
  - `UsuarioNoHabilitadoExeption`: Maneja la excepción cuando un usuario no está habilitado.

**Configuración y Cliente HTTP**

**AppConfig**
- **Propósito**: Configura beans necesarios para la aplicación.
- **Beans**:
  - `restTemplate`: Configura un bean RestTemplate para realizar solicitudes HTTP.

**RestClient**
- **Propósito**: Cliente HTTP para enviar datos de auditoría al servicio de auditoría.
- **Funcionalidades**:
  - `sendAudit`: Envía datos de auditoría al servicio de auditoría.

**Clase `AuthResponse`**
- **Objetivo**: Representa una respuesta de autenticación.
- **Atributos**:
  - `token`: El token de autenticación generado.
  - `mfaEnabled`: Indica si la autenticación multifactor está habilitada.
  - `secretImageUri`: URI de la imagen secreta utilizada para la autenticación multifactor.

**Clase `LoginRequest`**
- **Objetivo**: Representa una solicitud de inicio de sesión.
- **Atributos**:
  - `correo`: El nombre de usuario o correo electrónico proporcionado en la solicitud de inicio de sesión.
  - `contrasena`: La contraseña proporcionada en la solicitud de inicio de sesión.

**Clase `RegisterRequest`**
- **Objetivo**: Representa una solicitud de registro enviada por el usuario.
- **Atributos**:
  - `nombre`: El nombre proporcionado en la solicitud de registro.
  - `apellidos`: Los apellidos proporcionados en la solicitud de registro.
  - `edad`: La edad proporcionada en la solicitud de registro.
  - `correo`: El correo electrónico proporcionado en la solicitud de registro.
  - `direccion`: La dirección proporcionada en la solicitud de registro.
  - `telefono`: El número de teléfono proporcionado en la solicitud de registro.
  - `contrasena`: La contraseña proporcionada en la solicitud de registro.
  - `estado`: El estado del usuario en la solicitud de registro.
  - `mfaEnabled`: Indica si la autenticación multifactor está habilitada en la solicitud de registro.
  - `secret`: El secreto para la autenticación multifactor proporcionado en la solicitud de registro.

**Clase `VerificationRequest`**
- **Objetivo**: Representa una solicitud de verificación.
- **Atributos**:
  - `email`: El correo electrónico para la verificación.
  - `code`: El código de verificación.

**Clase `JWTAuthenticationFilter**`
- **Objetivo**: Filtro para autenticación basada en JWT. Extrae el token del encabezado de autorización, valida el token y establece la autenticación en el contexto de seguridad.

**Clase `AuthServiceImpl`**
- **Objetivo**: Implementación del servicio de autenticación.

**Clase `JWTServiceImpl`**
- **Objetivo**: Implementación del servicio para la gestión de tokens JWT.

**Clase `TwoFactorAuthenticationService`**
- **Objetivo**: Servicio para la autenticación de dos factores (2FA).

**Clase `AuthController`**
- **Objetivo**: Controlador para la gestión de autenticación.


### **- Audit-Service**
- **Artefacto:** audit-service
- **Descripción:** Servicio para gestionar la auditoría de usuarios.
- **Dependencias:**
  - Spring Boot Starter
  - Spring Boot DevTools (opcional, para desarrollo)
  - MySQL Connector J
  - Spring Boot Starter Web
  - Spring Boot Starter Test
  - Spring Boot Starter Data JPA
  - Lombok (opcional, para la generación de código boilerplate)
  - Spring Cloud Commons
  - Spring Cloud Starter Netflix Eureka Client

**Funcionamiento de la Clase de Auditoría de Usuarios**

La clase de auditoría de usuarios es un componente diseñado para registrar información sobre las acciones realizadas por los usuarios en un sistema. Este registro es fundamental para mantener un seguimiento de las actividades del usuario y puede ser utilizado para diversos fines, como la seguridad, la resolución de problemas y la generación de informes.

**Componentes Principales**

1. **Modelo de Auditoría (`AuditingData`)**:
   - Este modelo define la estructura de los datos que se registrarán durante la auditoría. Contiene campos como el ID de la auditoría, el autor de la acción, la fecha de creación y el tipo de solicitud (endpoint) realizada.
   - Anotado con `@Entity`, este modelo se mapea a una tabla en la base de datos a través de JPA (Java Persistence API).
   - La anotación `@Data` de Lombok simplifica la generación de getters, setters y otros métodos de acceso a los campos.
   
2. **Repositorio de Auditoría (`AuditorRepositoryI`)**:
   - Este repositorio define las operaciones de persistencia para el modelo de auditoría. Extiende `JpaRepository` de Spring Data JPA, lo que proporciona métodos predefinidos para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en la base de datos.
   
3. **Servicio de Auditoría (`AuditingServiceI` y `AuditingServiceImpl`)**:
   - La interfaz `AuditingServiceI` define los métodos que deben implementarse para gestionar la auditoría.
   - La clase `AuditingServiceImpl` proporciona la implementación concreta de estos métodos. En este caso, el método `saveAudit` guarda la información de auditoría en la base de datos utilizando el repositorio correspondiente.
   
4. **Controlador de Auditoría (`AuditingController`)**:
   - El controlador maneja las solicitudes HTTP relacionadas con la auditoría de usuarios. En este caso, el controlador tiene un punto final (`/api/audit`) para recibir y procesar las solicitudes de auditoría mediante el método `createAudit`.
   - El controlador utiliza el servicio de auditoría para guardar los datos de auditoría recibidos en el cuerpo de la solicitud HTTP.

**Flujo de Funcionamiento**

1. Cuando se realiza una solicitud HTTP POST al punto final `/api/audit`, el controlador `AuditingController` captura la solicitud.
2. El controlador extrae los datos de auditoría del cuerpo de la solicitud y los pasa al servicio de auditoría (`AuditingServiceImpl`).
3. El servicio de auditoría guarda los datos de auditoría en la base de datos utilizando el repositorio de auditoría (`AuditorRepositoryI`).
4. Una vez que se completa la operación de guardado, se devuelve una respuesta HTTP con el objeto de auditoría guardado, junto con un código de estado 201 (CREATED).

Este flujo asegura que todas las solicitudes de auditoría sean registradas y almacenadas de manera adecuada en la base de datos, proporcionando así un registro detallado de las acciones realizadas por los usuarios en el sistema.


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
- Por último, tenemos `ENTRYPOINT ["java", "-jar", "nombreArchivo.jar"]`. Esto significa que nuestra aplicación Spring Boot se ejecutará cuando se inicie el contenedor Docker.

## - Docker Compose
[Ver archivo docker-compose.yml](https://github.com/anavarroo/GestionGenericaP/blob/main/docker-compose.yml)
- `version`: '4'. Este indica la versión de Docker Compose que se utilizará para interpretar el archivo. En este caso, se está utilizando la versión 4 de Docker Compose.
- `services`:
  Aquí comienza la sección donde se definen los servicios que se ejecutarán como contenedores Docker.
- `generics-db`:
  Contenedor de la base de datos MySQL que se utilizará en el sistema. 
- `generics-db-audit`:
  Contenedor de la base de datos MySQL de auditoria de usuarios que se utilizará en el sistema. 
- `register-service`:
  Contenedor del servicio de registro y login de la aplicación.
- `crud-service`:
  Contenedor del servicio de funciones CRUD del usuario.
- `audit-service`
  Contenedor del servicio de auditoria de usuarios.
- `generics-front`:
  Contenedor del servicio del front con Node.js
- `api-gateway`:
  Contenedor del servico de la api-gateway para redirigor a los otros servicios.
- `discovery-server`:
  Contenedor del servicio de eureka para balancear la carga de los servicios.
- `networks`:
  Red específica definida para los contenedores.
- `volumes`:
  Volumenes para guardar los datos de cada base de datos sin que se pierdan al parar docker.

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

## - Nuestros propios problemas

- Creacion del docker compose dentro de la carpeta de un servicio.

Haciendo un analisis de de como levantaba todo, puertos y configuraciones: 
  Viendo los logs en docker desktop:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/b9f3028e-1eb3-4c74-a147-da515524f3a3)

  Usando docker ps:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/d8b2a7e3-6864-4e4b-a0b2-69372ab6e746)

  Usando en cmd: netstat -ano:
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/81c328a9-432b-433b-a190-b713698021e1)

Nos dimos cuenta que los puertos no estaban funcionando correctamente, por lo que decidimos reorganizar todo. Sacar el docker-compose a un sitio apartado y levantar las imagenes 1 a 1 correctamente.

# 3. Automatización

# - JENKINS

## - Instalación de Jenkins

- [Instala Jenkins desde aqui](https://www.jenkins.io)

## - Inicialización de Jenkins

  - Pulsa `Windows + r` y escribe `services.msc`. Busca el servicio de Jenkins, haz click derecho sobre el y dale a iniciar.
  - Abre el navegador y escribe `localhost:8080` (el puerto dependerá del que hayas elegido, pero el predeterminado es el `8080`).
  - Escribe en el navegador de archivos la ruta que te aparece al ejecutar Jenkins por primera vez, esta te llevara a la contraseña que se establece inicialmente.

## - Configuración de Jenkins

  - Entra el `Administrar Jenkins`, luego pulsa en Tools y configúralo atendiendo a tus necesidades.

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

# - GitHub Actions

## - Creación del workflow. 
[Ejemplo workflow](https://github.com/anavarroo/GestionGenericaP/blob/main/.github/workflows/docker-hub.yml)

- Crea en la raíz del proyecto una carpeta `.github` y dentro una carpeta `workflows`.
- Dentro de esta carpeta podrás definir los workflows que necesites. Puedes definir tantos como funciones quieras automatizar. La extensión de este archivo es `.yml`.

## - Ajuste en GitHub

- Podrás ver tu workflow ejecutarse en la pestaña de `Actions` que hay en tu repositorio de GitHub.
- Para definir usuarios y contraseñas, dirígete a la pestaña `Settings` del repositorio. Dentro de esta, abre `Secrets and Variables` y pulsa en `Actions`. Ahí podrás definir tus usuarios y contraseñas para no hardcodearlos en el código.

## - Explicación del archivo workflow

El archivo de workflow en GitHub Actions (normalmente con extensión `.yml`) es donde defines las acciones que deseas automatizar en tu repositorio. Aquí hay una explicación de los elementos clave que puedes incluir en este archivo:

- **Nombre del archivo:** Normalmente se encuentra en la ruta `.github/workflows` en tu repositorio y tiene una extensión `.yml`.
  
- **Eventos de activación:** Puedes especificar cuándo quieres que se active el workflow, como un push a una rama específica, la creación de una nueva versión, etc.

- **Jobs:** Un workflow puede contener uno o más "jobs", que son unidades de trabajo independientes. Cada job se ejecuta en un entorno separado y puede contener una serie de pasos para realizar tareas específicas.

- **Pasos (steps):** Cada job está compuesto por una serie de pasos, que son las acciones individuales que se realizan durante la ejecución del job. Estos pasos pueden incluir la compilación del código, la ejecución de pruebas, el despliegue de la aplicación, entre otros.

- **Acciones (actions):** Puedes utilizar acciones predefinidas de GitHub o acciones personalizadas para realizar tareas específicas en tus pasos. Estas acciones son unidades reutilizables de código que se pueden utilizar en tus workflows.

- **Variables de entorno y secretos:** Puedes definir variables de entorno y secretos que se pueden utilizar en tu workflow para almacenar información sensible, como contraseñas o tokens de acceso.

- **Matriz de trabajos (matrix):** Si deseas ejecutar un conjunto de trabajos con diferentes configuraciones, puedes utilizar una matriz de trabajos para definir las variaciones.

- **Flujo de ejecución:** Cuando se activa un evento que desencadena el workflow, GitHub Actions ejecuta los jobs y pasos definidos en el archivo de workflow de acuerdo con las especificaciones que has proporcionado.

- **Registro de ejecución:** Después de que se complete la ejecución del workflow, puedes revisar el registro de ejecución para ver el resultado de cada paso y diagnosticar cualquier problema que pueda haber ocurrido.

# 4. Despliegue en Azure

## - Creación de recursos

1. **Servidor MySQL**
2. **Maquina Virtual**
3. **Registro de contenedores** (Si se suben las imágenes de Docker a un repositorio Azure)
4. **Cluster** (Si se va a utilizar Kubernetes para el despliegue)

## - Configuración de recursos

 - **Servidor MySql:** entra en `redes` y activa `Reglas del fireware` y modifícalas según tus preferencias, introduce almenos la ip de la maquina virtual.
 - **Maquina Virtual:** En `Redes/Configuración de red` crea `ACL del puerto/Regla de puerto de entrada` y añade reglas por cada puerto que vas a usar en tu proyecto.
 - **Registro de contenedores:** Dirígete a `Configuración/Clave de acceso` y permite la opción `Usuario administrador` y usa las credenciales proporcionadas si necesitas acceder al al registro.
 - **Cluster:** Pulsa `Conectar` y sigue los pasos que pone en el menú que se desplegará con los comandos necesarios.

## - Despliegue con .jar

1. Ejecuta en tu proyecto `mvn clean install`.
2. Entra en WinSCP e introduce en la maquina virtual los archivos .jar de tu proyecto que se genera en la carpeta `target` al hacer clean e install.
3. Entra en Putty, instala java y pon el comando `java -jar (nombre archivo.jar)` para ejecutar el proyecto.

## - Desplegar con Docker Compose

1. Introduce el archivo `docker-compose` en la maquina virtual (puedes eliminar los .jar introducidos en los pasos anteriores)
2. Si las imágenes de tu `docker-compose` son imágenes construidas en local, haz un build antes de ejecutarlas, si las descargas de docker-hub no hay que hacer el build.
3. Para ejecutar el proyecto introduce `docker-compose -f docker-compose.yml up`

## - Desplegar con Kubernetes

1. Crea una carpeta `manifest` en la raíz del proyecto dentro de la maquina virtual.
2. Dentro de ella crea dos archivos:
 - deployment.yaml: este archivo servirá para desplegar tus servicios. Aquí tienes un ejemplo, [deployment.yaml](https://github.com/anavarroo/GestionGenericaP/blob/main/manifests/deployment.yaml).
 - service.yaml: este archivo servira para hacer públicos tus servicios y que se pueda acceder a ellos. Aquí tienes un ejemplo, [service.yaml](https://github.com/anavarroo/GestionGenericaP/blob/main/manifests/service.yaml).
3. Entra en el Putty y realiza los siguientes comandos:
 - `kubectl create ns (nombre del espacio)`: para crear un namespace
 - `kubectl apply -f deployment.yaml -n (nombre del espacio)`: para levantar los despliegues
 - `kubectl apply -f service.yaml -n (nombre del espacio)`: para levantar el servicio que hace publico los despliegues

 **Otros comandos utiles:**
 - `kubectl get namespace`: para ver los namespace disponibles
 - `kubectl get deployments -n (nombre del espacio)`: para mostrar los despliegues
 - `kubectl get services -n (nombre del espacio)`: para mostrar los servicios
 - `kubectl delete deployment -n (nombre del espacio)`: para eliminar el despliegue
 - `kubectl delete service -n (nombre del espacio)`: para eliminar el servicio
 - `kubectl describe service (tag dado al service.yaml) -n (nombre del espacio)`: para mostrar información de los servicios
 - `kubectl get pod - n (nombre del espacio)`: muestra la información de un pod
 - `kubectl logs -n (nombre del espacio) (nombre del pod) (nombre del servicio)`: muestra los logs del servicio

# 5. Monitorización + AOP

## - Grafana

**Instalación**

1. Visitar grafana.com/grafana/download
2. Seleccionar Windows y descargar Standalone Windows Binaries
3. Una vez descargado y descomprimido el archivo, ir a la carpeta bin y ejecutar en administrador tanto grafana.exe como grafana-server.exe
4. Ir a localhost:3000 y iniciar sesión cuya clave es admin para usuario como para contraseña

**Conectar base de datos de MySQL con Grafana**

1. Ir a la carpeta CONF del directorio descargado de Grafana
2. Abrir defaults.ini
3. En el apartado database añadir los campos de la base de datos
4. Quita los puntos y coma para que esas líneas de código dejen de estar comentadas.
5. Volver a ejecutar grafana.exe y grafana-server.exe.
6. Crear un dashboard donde te pedirá configurar una nueva fuente de datos, seleccionas MySQL y añades los campos que te pide.
7. Hacer click en save&test.
8. Ya lo tienes conectado a tu base de datos SQL en MySQL.
9. El último paso es crear las querys para la visualización de los datos.

**Casos de usos**

**Calcular el número de usuarios a través de la  fecha de creación.**
<img width="725" alt="usuarios creados" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/94a9b727-be47-4c6f-a4d9-4e8f8338cf12">

**Calcular el número de modificaciones de perfiles en la aplicación.**
<img width="727" alt="usuarios modificados" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/808a53ef-75f3-4da9-bc35-5e652fe60bba">

**Calcular el porcentaje de usuarios que crean y modifican en la aplicación anualmente.**
<img width="724" alt="BarChart" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/469c03b9-dfe7-4c67-9f5b-dfdb2db3e47b">

**Calcular la edad media de los usuarios.**
<img width="608" alt="edad" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/60489b71-e856-4abc-bd18-c424c4ffb468">

**Calcular la hora punta de la creación de usuarios.**
<img width="631" alt="hora creacion" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/be489418-7b75-4b97-9b8c-97e3670fbc9c">

**Calcular el número de usuarios entre rangos de edad.**
<img width="628" alt="rango de edad" src="https://github.com/anavarroo/GestionGenericaP/assets/117476105/a3824519-a42e-422b-9083-16a9e5c08b33">

## **- Spring AOP**

Con la **programación de Spring Orientada a Aspectos** conseguimos una depuración de los **LOGS** que nos permiten ver detalles e información extra de todas las **REQUESTS** que pasan por la **API Gateway**, que es el punto por donde pasan todas las **REQUESTS**. 

Aquí mostramos un ejemplo: 
![image](https://github.com/anavarroo/GestionGenericaP/assets/117681310/5d97c28e-05b7-4fe0-bf57-d44314431deb)

Donde con: `c.v.a.aspects.RequestMetricsAspect       : Fecha y hora: 2024-05-23 18:13:23 - IP del cliente: 172.29.0.9 - Request: POST /auth/register [Content-Type: application/json, User-Agent: axios/1.6.8] - Estado: Entrante - Codigo de respuesta: 200 - ID de trace: 4ebf24c2-8fde-4632-acc0-d173c56aed8c - Duracion: 2 ms`

Donde sacamos informacion del log de la Request como: 

**Fecha y hora:**

Indica el momento exacto en el que se registró la solicitud.

**IP del cliente:**

La dirección IP desde la cual se realizó la solicitud.

**Request**:

Detalles de la solicitud HTTP realizada.

**Estado:**

El estado de la solicitud en el momento de registro.

**Código de respuesta:**

El código de estado HTTP que indica el resultado de la solicitud.

**ID de trace:**

Un identificador único para rastrear la solicitud a través del sistema, útil para depuración y monitoreo.

**Duración:**

Descripción: El tiempo que tomó procesar la solicitud.


























