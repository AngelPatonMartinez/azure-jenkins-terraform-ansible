# Automatización CI/CD e Infraestructura como Código en Azure (Jenkins + Terraform + Ansible)

Proyecto práctico de automatización **end-to-end** que integra **Jenkins**, **Terraform** y **Ansible** sobre **Microsoft Azure** para aprovisionar infraestructura de red, desplegar máquinas virtuales y configurar servicios de forma desatendida y sin credenciales estáticas.

---

## Arquitectura y Flujo del Pipeline

    [GitHub Repo] ──(Trigger / CI)──> [Jenkins Controller (Azure VM + Managed Identity)]
                                              │
                     ┌────────────────────────┼────────────────────────┐
                     ▼                        ▼                        ▼
          1. Validación CI          2. Aprovisionamiento        3. Configuración CM
         (terraform fmt/val)       (Terraform: VNet, NSG,      (Ansible vía SSH con
                                    Subnet, IP y VM Linux)      claves efímeras: Nginx)

### Fases de ejecución del `Jenkinsfile`:
1. **Checkout & Validación CI:** Descarga el código desde GitHub y ejecuta `terraform fmt -check` y `terraform validate` para garantizar la sintaxis antes de aplicar cambios en la nube.
2. **Aprovisionamiento con Terraform:** Crea de forma idempotente el Grupo de Recursos, Red Virtual (VNet), Subred, Network Security Group (NSG) y una máquina virtual Ubuntu en Azure.
3. **Generación de inventario y claves efímeras:** Obtiene dinámicamente la IP pública desplegada, genera un par de claves SSH temporales para la sesión y construye el inventario de Ansible al vuelo.
4. **Configuración con Ansible:** Se conecta a la instancia recién creada, instala y configura el servidor web **Nginx** y limpia los artefactos temporales al finalizar.

---

## Seguridad Aplicada

* **Zero Static Secrets en Azure:** La máquina de Jenkins se autentica contra Azure Resource Manager mediante **System-Assigned Managed Identity**, eliminando la necesidad de almacenar `client_secret` o contraseñas en el código o en Jenkins.
* **Variables sensibles desacopladas:** El `subscription_id` se inyecta en tiempo de ejecución desde el almacén cifrado de credenciales de Jenkins mediante variables de entorno (`TF_VAR_subscription_id`).
* **Acceso SSH efímero:** Las claves SSH utilizadas por Ansible se generan dinámicamente durante la ejecución del pipeline y no se almacenan en el repositorio.

---

## Evolución hacia Entorno Enterprise / Producción

Este laboratorio está diseñado como prueba de concepto funcional sobre un único nodo. Para escalarlo a un entorno corporativo multi-equipo, los siguientes pasos de arquitectura serían:

* **Gestión de estado colaborativo:** Migrar el archivo `terraform.tfstate` local a un **Remote Backend** en Azure Blob Storage con **State Locking** nativo para evitar conflictos de concurrencia.
* **Arquitectura Jenkins Híbrida:** Desacoplar el controlador de la ejecución mediante **agentes efímeros en contenedores** (Kubernetes / OpenShift) usando etiquetas (`label`) y *Shared Libraries* en Groovy.
* **Estrategia Multi-rama:** Configurar un *Multibranch Pipeline* que ejecute `terraform plan` en cada *Pull Request* y reserve `terraform apply` exclusivamente para fusiones aprobadas en la rama `main`.

## Evidencia de Despliegue

### 1. Ejecución del Pipeline en Jenkins (CI/CD)
<img width="698" height="202" alt="image" src="https://github.com/user-attachments/assets/73ac74ab-6356-4df8-8ebb-db7dd7ec1921" />

### 2. Recursos Aprovisionados en Azure (Terraform)
<img width="2220" height="626" alt="image" src="https://github.com/user-attachments/assets/e16b08e0-0d1f-4a53-8851-0254524135c2" />

### 3. Servicio Web Configurado (Ansible + Nginx)
<img width="1282" height="586" alt="image" src="https://github.com/user-attachments/assets/e89469d1-1509-4948-81e0-55901514d208" />
