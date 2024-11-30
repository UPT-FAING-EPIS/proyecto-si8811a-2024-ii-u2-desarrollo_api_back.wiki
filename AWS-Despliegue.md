### Infraestructura de Terraform para el Proyecto de Juegos Florales

Este proyecto utiliza **Terraform** para gestionar y automatizar la infraestructura tecnológica necesaria para el evento "Juegos Florales de la UPT". A continuación se detalla cómo está organizada la infraestructura de Terraform a través de los archivos `main.tf` y `variables.tf`.

---

### **1. Archivo `main.tf`** – Configuración Principal

El archivo **`main.tf`** define los proveedores y módulos que se utilizan para gestionar recursos en la nube. Aquí se especifican los servicios principales como AWS, MongoDB Atlas y Grafana.

#### **Proveedores Configurados:**

- **AWS Provider**: Se configura para desplegar recursos en la región `us-east-1`.
- **MongoDB Atlas Provider**: Permite interactuar con MongoDB Atlas para gestionar bases de datos.
- **Grafana Provider**: Permite gestionar y configurar la instancia de Grafana en la nube.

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
```

#### **Módulos:**

Se utilizan **módulos** para organizar el código y facilitar la reutilización de componentes. Cada módulo tiene un propósito específico y se configura según las necesidades del proyecto:

1. **Módulo Grafana**: Se encarga de gestionar los recursos relacionados con Grafana, como la configuración de paneles de monitoreo.
2. **Módulo MongoDB Atlas**: Gestiona la creación de una base de datos MongoDB en la nube.
3. **Módulo Web App**: Despliega la aplicación web (React).
4. **Módulo Mobile App**: Despliega la aplicación móvil (Flutter).
5. **Módulo Docker Host**: Configura el host EC2 para ejecutar contenedores Docker con imágenes específicas.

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
  
  environment  = var.environment
  key_name     = var.ec2_key_name
  backend_images = [
    "josueamayatorres/api:v1",
    "palbertt/automatizacion:api2-v1.0.0"
  ]
}
```

---

### **2. Archivo `variables.tf`** – Definición de Variables

En el archivo **`variables.tf`**, se definen todas las variables necesarias para la configuración de los recursos. Estas variables permiten que el código sea flexible y fácilmente configurable en distintos entornos.

#### **Variables Clave:**

- **Región de AWS y MongoDB**: Se definen para indicar las regiones en las que se desplegarán los recursos.
- **Credenciales de MongoDB y Grafana**: Claves de acceso para interactuar con los servicios de MongoDB Atlas y Grafana.
- **Parámetros de la Aplicación Web y Móvil**: Nombres de los buckets S3 y configuraciones de entorno para las aplicaciones.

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
```

---

### **3. Explicación General de la Infraestructura**

- **AWS**: Se utiliza para gestionar instancias EC2, S3 y API Gateway. Terraform permite automatizar el despliegue y la configuración de estas instancias de forma eficiente.
- **MongoDB Atlas**: Se encarga de la gestión de bases de datos, y su integración con Terraform facilita la creación, configuración y escalado automático de clusters de MongoDB.
- **Grafana**: Se configura en la nube para proporcionar monitoreo en tiempo real, permitiendo visualizar métricas sobre el rendimiento de la infraestructura y las aplicaciones.

### **Beneficios del Uso de Terraform:**
- **Automatización del despliegue**: Terraform automatiza la creación y configuración de recursos, reduciendo el riesgo de errores manuales.
- **Reusabilidad y escalabilidad**: Los módulos permiten reutilizar configuraciones y escalarlas según las necesidades del proyecto.
- **Facilidad de gestión**: La infraestructura como código (IaC) facilita el mantenimiento y la replicación de entornos.

---

### **4. Conclusión**

El uso de **Terraform** para gestionar la infraestructura del evento **Juegos Florales de la UPT** garantiza un despliegue automatizado, eficiente y escalable de los recursos tecnológicos. La integración de servicios como **AWS**, **MongoDB Atlas** y **Grafana** permite crear una solución robusta y fácilmente gestionable.