# Arquitectura de la infraestructura

## 1. Introducción

La infraestructura Sauron está basada en un servidor VPS alojado en OVHcloud, sobre el que se ejecuta Debian como sistema operativo.

Los servicios se gestionan mediante Docker y Docker Compose, utilizando Nginx Proxy Manager como proxy inverso para facilitar el acceso mediante dominios y conexiones HTTPS.

## 2. Arquitectura general

```mermaid
flowchart TD
    A[Usuario] --> B[Internet]
    B --> C[DNS - asirsauron.com]
    C --> D[Nginx Proxy Manager]

    subgraph VPS Sauron
        D --> E[Pagina web]
        D --> F[Uptime Kuma]
        D --> G[osTicket]
        D --> H[Portainer]
        D --> J[Wiki.js]
        D --> K[BookStack]
    end

    I[Let's Encrypt] -. Certificados SSL .-> D
```

El usuario accede a los servicios mediante un navegador web. El DNS permite localizar el servidor y Nginx Proxy Manager dirige cada petición al servicio correspondiente.

Los certificados de Let's Encrypt permiten cifrar las comunicaciones mediante HTTPS.

## 3. Componentes de la infraestructura

| Componente | Funcion |
|---|---|
| VPS Sauron | Servidor que aloja la infraestructura |
| Debian | Sistema operativo del servidor |
| Docker | Ejecucion aislada de aplicaciones |
| Docker Compose | Definicion y gestion de servicios |
| Nginx Proxy Manager | Proxy inverso y gestion de certificados |
| Uptime Kuma | Monitorizacion de disponibilidad |
| osTicket | Gestion de incidencias |
| Portainer | Administracion grafica de Docker |
| GitHub | Control de versiones |
| GitBook | Publicacion de documentacion |

## 4. Arquitectura de contenedores

```mermaid
flowchart TD
    A[VPS Sauron] --> B[Debian]
    B --> C[Docker Engine]
    C --> D[Nginx Proxy Manager]
    C --> E[Uptime Kuma]
    C --> F[osTicket]
    C --> G[Portainer]
    E --> H[Almacenamiento persistente]
    F --> I[Base de datos]
    G --> J[Configuracion persistente]
```

Docker permite ejecutar aplicaciones en contenedores independientes, facilitando su administracion, actualizacion y mantenimiento.

El almacenamiento persistente permite conservar los datos aunque los contenedores se detengan o se vuelvan a crear.

## 5. Flujo de acceso a los servicios

```mermaid
sequenceDiagram
    participant U as Usuario
    participant DNS as DNS
    participant NPM as Proxy inverso
    participant S as Servicio

    U->>DNS: Resolver nombre de dominio
    DNS-->>U: Direccion IP del servidor
    U->>NPM: Peticion HTTPS
    NPM->>S: Reenvio de la peticion
    S-->>NPM: Respuesta
    NPM-->>U: Respuesta HTTPS
```

El proxy inverso centraliza el acceso a las aplicaciones y evita que el usuario tenga que introducir manualmente el puerto interno de cada servicio.

## 6. Arquitectura de la documentacion

```mermaid
flowchart LR
    A[Administradora] --> B[Archivos Markdown]
    B --> C[GitHub]
    C -->|Git Sync| D[GitBook]
    D --> E[Documentacion publica]
```

La documentacion sigue la metodologia Docs as Code.

Los archivos Markdown se almacenan en GitHub, donde se registra el historial de modificaciones. GitBook sincroniza el contenido y lo presenta mediante una interfaz web navegable.

## 7. Seguridad

La arquitectura contempla las siguientes medidas de seguridad:

- Cifrado de las comunicaciones mediante HTTPS.
- Gestion centralizada de certificados SSL/TLS.
- Control de acceso a los servicios administrativos.
- Aislamiento de aplicaciones mediante contenedores.
- Proteccion de credenciales y variables de entorno.
- Monitorizacion de la disponibilidad de los servicios.
- Copias de seguridad de los datos persistentes.

Las contrasenas, claves privadas y archivos de configuracion que contengan secretos no deben publicarse en el repositorio.

## 8. Estado de la arquitectura

Los diagramas representan una vision logica de la infraestructura utilizada como entorno de prueba.

La configuracion exacta de redes, puertos, volumenes y medidas de seguridad se verificara durante la elaboracion de la guia de despliegue.

[Volver al inicio](README.md)
