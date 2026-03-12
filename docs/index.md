# Instalación y uso de Proxmox

En esta documentación voy a explicar el proceso de instalación y configuración básica de un servidor utilizando Proxmox VE. Este sistema permite gestionar máquinas virtuales y contenedores desde una interfaz web, lo que facilita mucho la administración de servidores.

La idea de esta documentación es recoger los pasos principales que he seguido durante las pruebas realizadas en el laboratorio.

---

## ¿Qué es Proxmox?

Proxmox VE (Virtual Environment) es una plataforma de virtualización basada en Debian que permite gestionar máquinas virtuales y contenedores desde un mismo entorno.

Entre sus características principales destacan:

- Gestión de máquinas virtuales con KVM
- Contenedores ligeros mediante LXC
- Administración desde interfaz web
- Soporte para clustering de servidores
- Copias de seguridad integradas

---

## ¿Para qué se utiliza?

Proxmox se suele utilizar en entornos de laboratorio o en empresas para:

- Crear servidores virtuales
- Probar diferentes sistemas operativos
- Centralizar la gestión de infraestructura
- Aprovechar mejor el hardware disponible

---

## Contenido de la documentación

En esta guía se explican los siguientes apartados:

- Instalación del sistema Proxmox
- Configuración inicial del servidor
- Creación de máquinas virtuales
- Gestión básica desde la interfaz web