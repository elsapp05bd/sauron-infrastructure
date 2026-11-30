
# Sauron - Infraestructura de servicios IT

## Presentación

Este proyecto recoge la documentación técnica de la infraestructura informática desplegada en el VPS Sauron, desarrollada durante el segundo curso del ciclo formativo de Administración de Sistemas Informáticos en Red (ASIR).

## Objetivos

- Centralizar la documentación técnica de los servicios desplegados.
- Aplicar la metodología Docs as Code.
- Gestionar las versiones de la documentación mediante GitHub.
- Publicar y mantener la documentación mediante GitBook.
- Facilitar la administración, el mantenimiento y la resolución de incidencias.

## Infraestructura del proyecto

| Elemento | Tecnología |
|---|---|
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Contenedores | Docker |
| Orquestación de servicios | Docker Compose |
| Proxy inverso | Nginx Proxy Manager |
| Certificados SSL | Let's Encrypt |
| Dominio principal | asirsauron.es |
| Control de versiones | GitHub |
| Documentación | GitBook |

## Servicios de la infraestructura

| Servicio | Función |
|---|---|
| Uptime Kuma | Monitorización y disponibilidad de servicios |
| Portainer | Administración gráfica de contenedores Docker |
| Nginx Proxy Manager | Gestión del proxy inverso y certificados SSL |
| osTicket | Gestión de incidencias y soporte técnico |
| Apache | Alojamiento de servicios web |
| WebDAV | Gestión remota de archivos |

## Metodología Docs as Code

La documentación se redacta utilizando Markdown y se almacena en un repositorio de GitHub.

Mediante Git Sync, GitBook permite sincronizar el contenido del repositorio y publicarlo como un portal de documentación técnica accesible desde Internet.

Esta metodología permite mantener un historial de modificaciones, controlar las versiones y actualizar la documentación de forma organizada.

## Enlaces del proyecto

- [Página web de Sauron](https://asirsauron.es)
- [Repositorio del proyecto](https://github.com/elsapp05bd/sauron-infrastructure)
- [Documentación en GitBook](https://asirsauron.gitbook.io/asirsauron-docs/)
- [Perfil de GitHub](https://github.com/elsapp05bd)

## Autora

- **Autora:** Elsa Pérez
- **Ciclo formativo:** 2.º ASIR
- **Centro educativo:** IES Politécnico Jesús Marín
- **Curso académico:** 2026-2027

## Estado del proyecto

Documentación en proceso de elaboración y ampliación continua.
