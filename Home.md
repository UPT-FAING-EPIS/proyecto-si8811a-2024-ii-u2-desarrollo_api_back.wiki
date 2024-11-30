---

## **Home**
   - **Propósito**: Página principal del proyecto.
   - **Contenido**:
     - Descripción general del proyecto.
     - Últimos commits y cambios importantes.
     - Enlaces a páginas clave de la Wiki.

## **Introducción**
   - **Propósito**: Introducción al proyecto y sus componentes.
   - **Contenido**:
     - Descripción general del proyecto: despliegue de infraestructura en AWS utilizando Terraform para soportar una aplicación con componentes móviles (Flutter), web (React) y un backend API.
     - Breve explicación sobre Terraform y su importancia en la gestión de infraestructura como código.

## **Requisitos**
   - **Propósito**: Explicar los requisitos previos para trabajar en el proyecto.
   - **Contenido**:
     - Requisitos de software: Terraform, AWS CLI, Node.js, MongoDB Atlas, Grafana.
     - Requisitos de hardware (si es relevante).
     - Dependencias de terceros.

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

     - Desplegar recursos para Grafana utilizando claves de MongoDB Atlas.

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

     - Despliega un cluster de MongoDB en Atlas con credenciales y parámetros de configuración.

     #### **Módulo `web_app`**
     Este módulo configura la infraestructura para la aplicación web (React) en AWS S3.

     ```hcl
     module "web_app" {
       source = "./modules/web_app"
       
       app_bucket_name = var.react_app_bucket_name
       environment     = var.environment
     }
     ```

     - Despliega la aplicación React en un bucket de S3.

     #### **Módulo `mobile_app`**
     Este módulo configura la infraestructura para la aplicación móvil (Flutter) en AWS S3.

     ```hcl
     module "mobile_app" {
       source = "./modules/mobile_app"
       
       app_bucket_name = var.flutter_app_bucket_name
       environment     = var.environment
     }
     ```

     - Despliega la aplicación Flutter en un bucket de S3.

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

     - Despliega instancias EC2 para ejecutar contenedores Docker con las imágenes de la API.

## **Estructura del Proyecto**
   - **Propósito**: Descripción de la estructura de archivos y carpetas en el repositorio.
   - **Contenido**:
     - **`main.tf`**: Archivo principal de Terraform para gestionar la infraestructura.
     - **`variables.tf`**: Archivo que define las variables utilizadas en el proyecto.
     - **`outputs.tf`**: Archivo donde se definen los valores que se desean exportar.
     - **`modules/`**: Carpeta que contiene los módulos reutilizables para cada componente (Grafana, MongoDB, Docker, etc.).
     - **`terraform.tfvars`**: Archivo para definir los valores de las variables.

## **Diagrama de Infraestructura**
   - **Propósito**: Explicar la arquitectura de la infraestructura.
   - **Contenido**:
     - Diagrama visual de la infraestructura (S3, EC2, MongoDB Atlas, Grafana, etc.).
     - Descripción de cómo interactúan los componentes.
