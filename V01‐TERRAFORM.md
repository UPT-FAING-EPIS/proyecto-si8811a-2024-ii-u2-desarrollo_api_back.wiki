Aquí tienes la documentación en formato Markdown con los emojis para hacerla más llamativa, lista para tu Wiki de GitHub sobre el archivo `V01-TERRAFORM`:

---

# V01-TERRAFORM 🌍

Este archivo de Terraform configura los recursos de infraestructura necesarios para el proyecto, utilizando servicios en la nube como AWS, MongoDB Atlas, y Grafana, y gestionando la implementación de las aplicaciones web y móviles. 🚀

## Estructura de Archivos 🗂️

### **main.tf** 📄
El archivo `main.tf` define los proveedores, módulos y recursos de infraestructura a desplegar. A continuación, se detallan los componentes principales de este archivo.

#### **Proveedores** 🔌
Terraform utiliza proveedores para interactuar con diferentes servicios en la nube y herramientas externas. En este caso, se están utilizando tres proveedores principales:

1. **AWS** 🌩️: Para gestionar recursos en la nube de Amazon Web Services.
2. **MongoDB Atlas** 🗄️: Para configurar y gestionar el servicio de bases de datos MongoDB en la nube.
3. **Grafana** 📊: Para gestionar instancias de Grafana Cloud.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
    mongodbatlas = {
      source  = "mongodb/mongodbatlas"
      version = "~> 1.0"
    }
    grafana = {
      source  = "grafana/grafana"
      version = "~> 1.28.0"
    }
  }
}
```

#### **Proveedores Configurados** ⚙️
Cada proveedor está configurado con sus respectivas credenciales y parámetros específicos.

- **AWS**: Define la región en la que se desplegarán los recursos.
- **MongoDB Atlas**: Utiliza las claves públicas y privadas para interactuar con el servicio.
- **Grafana**: Configura la clave API para acceder a Grafana Cloud.

```hcl
provider "aws" {
  region = var.aws_region
}

provider "mongodbatlas" {
  public_key  = var.mongodb_atlas_public_key
  private_key = var.mongodb_atlas_private_key
}

provider "grafana" {
  cloud_api_key = var.grafana_cloud_api_key
}
```

#### **Módulos** 🛠️
El archivo principal también incluye la configuración de módulos reutilizables que implementan diferentes componentes de la infraestructura:

1. **Grafana** 📊: Configura los recursos de Grafana para la monitorización.
2. **MongoDB Atlas** 🗄️: Configura la base de datos MongoDB en la nube.
3. **Web App** 🌐: Despliega la aplicación React en un bucket S3.
4. **Mobile App** 📱: Despliega la aplicación Flutter en un bucket S3.
5. **Docker Host** 🐳: Configura un servidor EC2 para ejecutar imágenes Docker.

```hcl
module "grafana_resources" {
  source = "./modules/grafana"
  providers = {
    grafana = grafana
  }
}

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

module "web_app" {
  source = "./modules/web_app"
  app_bucket_name = var.react_app_bucket_name
  environment     = var.environment
}

module "mobile_app" {
  source = "./modules/mobile_app"
  app_bucket_name = var.flutter_app_bucket_name
  environment     = var.environment
}

module "docker_host" {
  source = "./modules/docker_host"
  environment   = var.environment
  key_name      = var.ec2_key_name
  backend_images = [
    "josueamayatorres/api:v1",
    "palbertt/automatizacion:api2-v1.0.0"
  ]
}
```

### **variables.tf** 🔑
El archivo `variables.tf` contiene la definición de todas las variables que se utilizan en el archivo `main.tf`. Cada variable tiene una descripción y un valor por defecto, o en algunos casos, requiere un valor explícito durante el despliegue.

#### Variables Definidas 📝
- **aws_region**: Región de AWS para desplegar los recursos.
- **mongodb_region**: Región de MongoDB Atlas.
- **environment**: Define el entorno de despliegue (por ejemplo, "dev").
- **react_app_bucket_name**: Nombre del bucket de S3 para la aplicación React.
- **flutter_app_bucket_name**: Nombre del bucket de S3 para la aplicación Flutter.
- **mongodb_*_name**: Configuración de MongoDB, incluyendo el nombre del proyecto, la organización y la base de datos.
- **grafana_cloud_api_key**: Clave API para interactuar con Grafana Cloud.

```hcl
variable "aws_region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "us-west-2"
}

variable "mongodb_region" {
  description = "mongodb region to deploy resources"
  type        = string
  default     = "US_WEST_2"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "react_app_bucket_name" {
  description = "Name of the S3 bucket for React app"
  type        = string
}

variable "flutter_app_bucket_name" {
  description = "Name of the S3 bucket for Flutter app"
  type        = string
}

variable "api_gateway_name" {
  description = "Name of the API Gateway"
  type        = string
}

variable "grafana_instance_type" {
  description = "Instance type for Grafana server"
  type        = string
  default     = "t2.micro"
}

variable "mongodb_project_name" {
  description = "The name of the MongoDB Atlas project"
  type        = string
}

variable "mongodb_atlas_org_id" {
  description = "The organization ID for MongoDB Atlas"
  type        = string
}

variable "mongodb_cluster_name" {
  description = "The name of the MongoDB cluster"
  type        = string
}

variable "mongodb_username" {
  description = "The username for the MongoDB database"
  type        = string
}

variable "mongodb_password" {
  description = "The password for the MongoDB database"
  type        = string
}

variable "mongodb_database_name" {
  description = "The name of the database to create in MongoDB"
  type        = string
}

variable "mongodb_atlas_public_key" {
  description = "mongodb_atlas_public_key"
  type        = string
}

variable "mongodb_atlas_private_key" {
  description = "mongodb_atlas_private_key"
  type        = string
}

variable "grafana_cloud_api_key" {
  description = "grafana_cloud_api_key"
  type        = string
}

variable "ec2_key_name" {
  description = "The key pair name for EC2 instance"
  type        = string
}
```

---

## Despliegue 🚀

Para desplegar la infraestructura, asegúrate de tener configuradas las variables de entorno adecuadas y ejecutar los comandos de Terraform para inicializar y aplicar la configuración:

1. Inicializa Terraform:  
   ```bash
   terraform init
   ```

2. Aplica la configuración:  
   ```bash
   terraform apply
   ```
