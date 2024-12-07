### Página V02‐TERRAFORM

La versión V02-TERRAFORM de nuestra infraestructura en la nube introduce varias mejoras y ajustes con respecto a la versión anterior (V01). Aquí destacamos los principales cambios realizados:

#### 1. **Actualización de Proveedores**
En la versión anterior (V01), los proveedores de **AWS**, **MongoDB Atlas**, y **Grafana** estaban definidos con versiones específicas, pero en la versión V02, se han ajustado algunas versiones para mejorar la compatibilidad y aprovechar nuevas funcionalidades. Los detalles de los proveedores son los siguientes:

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

#### 2. **Modularización Mejorada**
En la V02, se ha mejorado la modularización de la infraestructura para facilitar su escalabilidad y mantenimiento. Se han creado módulos independientes para gestionar los recursos de Grafana, MongoDB, Web App, Mobile App y Docker Host. Esto mejora la reutilización de código y simplifica el despliegue en diferentes entornos.

- **Módulo de Grafana**: Ahora se gestiona de forma más eficiente, separando la infraestructura relacionada con las visualizaciones y paneles de control.
- **Módulo MongoDB**: Se configura el acceso a MongoDB Atlas de manera centralizada, permitiendo mayor flexibilidad en los parámetros de conexión.

#### 3. **Mejor Gestión de Variables**
Las variables en **V02** se han estructurado de forma más detallada para permitir mayor flexibilidad en la configuración y el despliegue de los recursos. Algunos ejemplos de las nuevas variables son:

```hcl
variable "aws_region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "us-west-2"
}

variable "mongodb_region" {
  description = "MongoDB region to deploy resources"
  type        = string
  default     = "US_WEST_2"
}

variable "grafana_cloud_api_key" {
  description = "Grafana cloud API key"
  type        = string
}
```

#### 4. **Despliegue en EC2 para Docker**
En la V02, hemos optimizado el despliegue de instancias EC2 para ejecutar aplicaciones Docker. En lugar de configurar las imágenes manualmente, ahora las imágenes de backend se configuran a través de una variable `backend_images` para permitir una mayor flexibilidad.

```hcl
resource "aws_instance" "docker_host" {
  ami           = data.aws_ami.amazon_linux_2.id
  instance_type = "t2.micro"
  key_name      = "intentoterraform"
  user_data     = <<-EOF
                  #!/bin/bash
                  amazon-linux-extras install docker
                  service docker start
                  usermod -a -G docker ec2-user
                  ${join("\n", [for i, image in var.backend_images : "docker run -d -p ${8080 + i}:80 ${image}"])}
                  EOF
}
```

#### 5. **Nuevo Módulo de Web App y Mobile App**
Ahora, el despliegue de aplicaciones web y móviles se gestiona a través de los módulos `web_app` y `mobile_app`, que configuran los buckets de S3 para almacenar las aplicaciones React y Flutter respectivamente.

```hcl
resource "aws_s3_bucket" "react_app_bucket" {
  bucket = var.app_bucket_name
}
```

#### 6. **Configuración de MongoDB Atlas**
En la V02, se ha añadido soporte completo para crear y gestionar proyectos y clústeres en **MongoDB Atlas** de forma más eficiente, incluyendo el uso de variables para definir los parámetros de la base de datos y las credenciales de acceso.

```hcl
resource "mongodbatlas_cluster" "cluster" {
  project_id = mongodbatlas_project.project.id
  name       = var.cluster_name
  provider_name               = "TENANT"
  backing_provider_name       = "AWS"
  provider_region_name        = var.region
  provider_instance_size_name = "M0"
}
```

#### 7. **Módulo Docker Host Mejorado**
La configuración de los **contenedores Docker** en EC2 ha sido mejorada, ahora se utilizan imágenes de Docker que se cargan dinámicamente a través de la variable `backend_images`.

#### Resumen de los Cambios:
1. **Actualización de versiones de proveedores** para mejorar la compatibilidad.
2. **Modularización de la infraestructura** para mayor flexibilidad.
3. **Mejor gestión de variables** con mayor granularidad.
4. **Despliegue optimizado en EC2** para aplicaciones Docker.
5. **Soporte completo para MongoDB Atlas** con mejor configuración de credenciales y clústeres.
6. **Módulos para Web App y Mobile App** gestionados de manera más eficiente.

La versión V02-TERRAFORM es una mejora significativa respecto a la V01, con una arquitectura más flexible, escalable y fácil de mantener.