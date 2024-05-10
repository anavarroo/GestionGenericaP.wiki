# Aplicación de Gestión Genérica

Aplicación para la gestión de usuarios, operaciones CRUD para el manejo de los mismos con un registro con posibilidad de 2Outh para el registro en ella.

En esta documentación explicamos nuestro proyecto desde dos puntos de vista diferentes:
 - Punto de vista del Usuario, donde se explica como desplegar el proyecto tanto en local como con contenedores Docker.
 - Punto de vista técnico, donde se explica la Arquitectura, Elementos del despliegue y problemas/soluciones que nos han surgido.

## Punto de vista usuario
1. [Guía de instalación del entorno](#Entorno)
   
      - [Configuración local](#Configuracion-Local)
      - [Usando Docker](#ConfiguracionConDocker) 

## Punto de vista técnico
1. [Arquitectura](#Arquitectura)

      - [Explicación de cada servicio](#Servicios)
      - [Spring Security](#Spring-Security)
      - [Testing](#Testing)
      - [SonarQube](#SonarQube)
       
3. [Despliegue](#Despligue)
   
      - [Elementos](#estructura)
         - DockerFile
         - Docker Compose
         - Jenkins File
      - [Experiencia/Problemas implementándolos](#Problemas) 
