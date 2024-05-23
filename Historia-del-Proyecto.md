En este apartado describimos la historia del proyecto. Su organización, duración y mencionamos las tecnologías usadas en cada fase/sprint. 

Este proyecto comenzó el 22/04/24 y terminará el 12/06/24.

Para el desarrollo del mismo hemos seguido la Metodología Ágil SCRUM y usado la herramientas Trello, dividiéndonos la carga de trabajo en Sprints de 1 semana aproximadamente. Estos periodos de tiempo los organizamos de la siguiente manera:  

- Comienzo del Sprint, reunión mas extensa donde tratamos: 
  - Review/Demo del Sprint anterior
  - Retro del Sprint anterior
  - Planning del siguiente Sprint
- Reuniones diarias (daily) con Emilio, nuestro encargado el cual ejerce tanto de SCRUM MASTER como de PRODUCT OWNER. En estas reuniones comentamos posibles problemas, avances y estado general de las tareas.

En cada Spring hemos abarcado las siguientes tareas y tecnologías: 

### SPRINT 1 (22-26 de Abril)

- Seguimiento de buenas practicas SOLID.
- Creación del esqueleto básico (BackEnd) con Spring Boot, JPA, MySQL, Maven.
- Creación del esqueleto básico (FrontEnd) con Node.JS
- Gestión de usuarios (CRUD-Service) + Test Unitarios con JUnit.
- Instalación, configuración y testeo de SonarLint y SonarQube.

### SPRINT 2 (29 de Abril 04 - 3 de Mayo)

- Aplicar GitFlow al proyecto para un correcto control de versiones
- Implementación de Servicio de registro/login (Register-Service) en la aplicación + Spring Security + 2FA con QR.
- Implementación de la aprobación de registro de un usuario por un administrador.
- Detalles de diseño del FrontEnd.
- Modularizar el BackEnd en servicios independientes + API Gateway + Eureka Server.

### SPRINT 3 (6-10 de Mayo)

- Uso de Docker/Docker Compose para crear contenedores de los servicios.
- Pruebas de los contenedores desplegados.
- DevOps: 
   - Con Jenkins, donde creamos un pipeline que realiza : Build, Test Unitarios, SonarQube, Docker imágenes, subida de contenedores a Docker Hub + Automatización donde por cada COMMIT al repositorio de GitHub, se ejecuta el Pipeline de Jenkins.
  - Con GitHub Actions para facilitar la automatización del workflow (pipeline e Jenkins) al hacer el commit.
- Detalles de diseño del FrontEnd.
- Creación de la documentación del proyecto (Punto de vista técnico y del usuario).

### SPRINT 4 (13-17 de Mayo)

- Cambio de todo el FrontEnd a Angular.
- Despliegue en Azure usando Kubernetes y automatizándolo con el WorkFlow de GitHub Actions.

### SPRINT 5 (20-24 de Mayo)

- Auditar todo el trafico REQUESTS de la aplicación con un servicio independiente (Audit-Service)
- Implementación de aspectos con Spring AOP.
- Monitorización de los datos con Prometheus.
- Actualizacion de la documentación.








