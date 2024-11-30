Aquí tienes el contenido mejorado con más detalles y formato enriquecido para la Wiki, con los elementos que has mencionado como estilo, imágenes y citas. También incluyo la imagen `infraestructura.png` desde la rama `main` del repositorio:

---

## **Home**
   - **Propósito**: Página principal del proyecto.
   - **Contenido**:
     - Descripción general del proyecto.
     - Últimos commits y cambios importantes.
     - Enlaces a páginas clave de la Wiki.

---

## **Introducción**
   - **Propósito**: Introducción al proyecto y sus componentes.
   - **Contenido**:
     - Este proyecto está diseñado para desplegar infraestructura en AWS utilizando **Terraform**. Su objetivo es soportar una aplicación compuesta por componentes móviles desarrollados en **Flutter**, aplicaciones web desarrolladas en **React** y un **backend API**. 
     - La infraestructura utiliza **MongoDB Atlas** para la base de datos y **Grafana** para la monitorización de los sistemas.
     - Terraform, en este contexto, se usa para definir la infraestructura como código, lo que permite gestionar y automatizar el despliegue de recursos en la nube de forma eficiente.

---

## **Requisitos**
   - **Propósito**: Explicar los requisitos previos para trabajar en el proyecto.
   - **Contenido**:
     - **Requisitos de software**:
       - **Terraform**: Para definir y gestionar la infraestructura.
       - **AWS CLI**: Para interactuar con la plataforma AWS desde la línea de comandos.
       - **Node.js**: Para el desarrollo y despliegue de la aplicación web React.
       - **MongoDB Atlas**: Para la gestión de bases de datos en la nube.
       - **Grafana**: Para la visualización y monitoreo de métricas.
     - **Requisitos de hardware** (si es relevante):
       - Recomendación de una máquina con al menos 8GB de RAM para manejar la infraestructura y las aplicaciones sin problemas.
     - **Dependencias de terceros**:
       - **Docker**: Para gestionar contenedores.
       - **Git**: Para la gestión del código fuente.

---

## **Explicación de Terraform**
   - **Propósito**: Explicar cómo se utiliza Terraform en este proyecto y cómo funciona la infraestructura como código.
   - **Contenido**:

     ### **Configuración de proveedores**
     En el archivo `main.tf`, se definen los proveedores de Terraform que permiten interactuar con los servicios de AWS, MongoDB Atlas y Grafana:

     ```hcl
     terraform {
       required_providers {
         aws = {
           source  = "hashicorp/aws"
           version = "~> 4.0"
         }
         mongodbatlas = {
           source  = "mongodb/mongodbatlas"
           version = "~> 1.10.0"
         }
         grafana = {
           source  = "grafana/grafana"
           version = "~> 1.28.0"
         }
       }
     }
     
     provider "aws" {
       region = "us-east-1"
     }
     
     provider "mongodbatlas" {
       public_key  = var.mongodb_atlas_public_key
       private_key = var.mongodb_atlas_private_key
     }
     
     provider "grafana" {
       cloud_api_key = var.grafana_cloud_api_key
     }
     ```

     - **AWS**: Configura la región de AWS (`us-east-1`).
     - **MongoDB Atlas**: Configura las claves públicas y privadas para autenticar con MongoDB Atlas.
     - **Grafana**: Configura la clave de API para Grafana Cloud.

     ### **Módulos de Infraestructura**
     El proyecto utiliza varios módulos de Terraform para organizar los recursos y facilitar su reutilización. A continuación se describen los módulos utilizados en el proyecto:

     #### **Módulo `grafana_resources`**
     Este módulo despliega los recursos necesarios para Grafana en la nube.

     ```hcl
     module "grafana_resources" {
       source = "./modules/grafana"
       
       providers = {
         grafana = grafana
       }

       mongodb_atlas_public_key  = var.mongodb_atlas_public_key
       mongodb_atlas_private_key = var.mongodb_atlas_private_key
       mongodb_atlas_org_id      = var.mongodb_atlas_org_id
     }
     ```

     #### **Módulo `mongodb`**
     Este módulo configura MongoDB Atlas para el almacenamiento de datos.

     ```hcl
     module "mongodb" {
       source = "./modules/mongodb"
       
       providers = {
         mongodbatlas = mongodbatlas
       }

       project_name  = var.mongodb_project_name
       atlas_org_id  = var.mongodb_atlas_org_id
       cluster_name  = var.mongodb_cluster_name
       region        = var.mongodb_region
       db_username   = var.mongodb_username
       db_password   = var.mongodb_password
       database_name = var.mongodb_database_name
     }
     ```

     #### **Módulo `web_app`**
     Este módulo configura la infraestructura para la aplicación web (React) en AWS S3.

     ```hcl
     module "web_app" {
       source = "./modules/web_app"
       
       app_bucket_name = var.react_app_bucket_name
       environment     = var.environment
     }
     ```

     #### **Módulo `mobile_app`**
     Este módulo configura la infraestructura para la aplicación móvil (Flutter) en AWS S3.

     ```hcl
     module "mobile_app" {
       source = "./modules/mobile_app"
       
       app_bucket_name = var.flutter_app_bucket_name
       environment     = var.environment
     }
     ```

     #### **Módulo `docker_host`**
     Este módulo configura un host Docker para desplegar las imágenes de la API backend en una instancia EC2.

     ```hcl
     module "docker_host" {
       source = "./modules/docker_host"
       
       environment = var.environment
       key_name    = var.ec2_key_name
       backend_images = [
         "josueamayatorres/api:v1",
         "palbertt/automatizacion:api2-v1.0.0"
       ]
     }
     ```

---

## **Estructura del Proyecto**
   - **Propósito**: Descripción de la estructura de archivos y carpetas en el repositorio.
   - **Contenido**:
     - **`main.tf`**: Archivo principal de Terraform para gestionar la infraestructura.
     - **`variables.tf`**: Archivo que define las variables utilizadas en el proyecto.
     - **`outputs.tf`**: Archivo donde se definen los valores que se desean exportar.
     - **`modules/`**: Carpeta que contiene los módulos reutilizables para cada componente (Grafana, MongoDB, Docker, etc.).
     - **`terraform.tfvars`**: Archivo para definir los valores de las variables.

---

## **Diagrama de Infraestructura**
   - **Propósito**: Explicar la arquitectura de la infraestructura.
   - **Contenido**:
     - A continuación, se muestra el diagrama de la infraestructura de este proyecto:
       
       ![Infraestructura](https://raw.githubusercontent.com/tu-repositorio/main/infraestructura.png)

     - Este diagrama visualiza la interacción entre los diferentes componentes de la infraestructura (S3, EC2, MongoDB Atlas, Grafana, etc.), mostrando cómo se comunican entre sí.

---

## **Cómo Contribuir**
   - **Propósito**: Instrucciones sobre cómo contribuir al proyecto.
   - **Contenido**:
     - Para contribuir, por favor sigue estos pasos:
       1. **Haz un fork del proyecto.**
       2. **Clona el repositorio a tu máquina local.**
       3. Realiza las modificaciones necesarias.
       4. **Haz un commit de los cambios** con un mensaje claro.
       5. **Crea un pull request** describiendo los cambios y su propósito.

---
