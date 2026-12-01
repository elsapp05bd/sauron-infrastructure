
# BookStack

> Plataforma de documentación técnica de la infraestructura Sauron.
> Proyecto Intermodular · 2º ASIR.

## 1. Descripción del servicio

BookStack es una plataforma de documentación de código abierto que permite crear, organizar y compartir información mediante una interfaz web.

En la infraestructura Sauron se utiliza para documentar prácticas, proyectos, manuales y procedimientos de administración de sistemas.

## 2. Ficha técnica

| Parámetro | Descripción |
|---|---|
| Servicio | BookStack |
| Versión | 26.09.3 |
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Despliegue | Docker y Docker Compose |
| Proxy inverso | Nginx Proxy Manager |
| Dominio | bookstack.asirsauron.com |
| Protocolo | HTTPS |
| Certificado SSL | Let's Encrypt |
| Acceso público | Solo lectura |
| Administración | Acceso autenticado |

## 3. Acceso al servicio

https://bookstack.asirsauron.com

Los visitantes pueden consultar la documentación pública sin necesidad de iniciar sesión.

Los usuarios administradores disponen de permisos para crear, editar y gestionar los contenidos.

## 4. Arquitectura del servicio

```mermaid
flowchart TD
    A[Usuario] --> B[Internet]
    B --> C[DNS - Nominalia]
    C --> D[Nginx Proxy Manager]
    D --> E[BookStack]
    E --> F[Base de datos]
    G[Let's Encrypt] -. SSL .-> D
```

Nginx Proxy Manager recibe las peticiones HTTPS y las redirige al servicio BookStack alojado en el VPS Sauron.

## 5. Funcionalidades principales

- Organización jerárquica de la documentación.
- Creación de estanterías, libros, capítulos y páginas.
- Editor visual de contenidos.
- Buscador integrado.
- Gestión de usuarios y roles.
- Control de permisos.
- Historial de revisiones.
- Exportación de documentación para usuarios autorizados.
- Personalización de la interfaz.

## 6. Organización de la documentación

La documentación se organiza mediante la siguiente estructura:

```text
Sauron · Documentación ASIR
└── Prácticas de 2º ASIR
    └── PI-1
        ├── Introducción y objetivos
        │   └── Presentación de la práctica
        └── Manual de BookStack
            └── Guía de administración y uso de BookStack
```

Esta organización facilita la clasificación y consulta de las prácticas del ciclo formativo.

## 7. Personalización visual

Se ha personalizado la plataforma para mantener la identidad visual de la infraestructura Sauron.

- Nombre: Sauron · Documentación ASIR.
- Cabecera de color azul oscuro.
- Elementos y enlaces con detalles en rosa.
- Índice automático de contenidos.
- Navegación jerárquica.

## 8. Seguridad y permisos

La seguridad del servicio se basa en:

- Acceso mediante HTTPS.
- Certificados SSL de Let's Encrypt.
- Utilización de un proxy inverso.
- Autenticación de administradores.
- Gestión de usuarios y roles.
- Configuración de permisos de acceso.

Se ha habilitado el acceso público mediante la opción Allow public access.

El rol Guest dispone de permisos de lectura sobre estanterías, libros, capítulos y páginas.

Los visitantes no disponen de permisos de creación, edición, eliminación, exportación ni consulta del historial de revisiones.

## 9. Mantenimiento

Para garantizar el funcionamiento del servicio se recomienda:

- Comprobar el estado de los contenedores.
- Revisar los registros de funcionamiento.
- Realizar copias de seguridad de la base de datos y los archivos persistentes.
- Mantener actualizadas las imágenes Docker.
- Comprobar la renovación de los certificados SSL.
- Monitorizar la disponibilidad mediante Uptime Kuma.

Comandos generales de comprobación:

```bash
docker ps
docker compose ps
docker compose logs --tail=50
```

Los comandos de Docker Compose deben ejecutarse desde el directorio correspondiente al stack de BookStack.

## 10. Comprobación del funcionamiento

- [x] Acceso mediante dominio personalizado.
- [x] Acceso mediante HTTPS.
- [x] Creación de estanterías.
- [x] Creación de libros.
- [x] Creación de capítulos.
- [x] Creación y edición de páginas.
- [x] Personalización visual.
- [x] Configuración del acceso público.
- [x] Configuración de permisos del rol Guest.
- [x] Publicación del manual de administración.
- [x] Comprobación del acceso público en modo incógnito.

## 11. Comparativa con Wiki.js

| Característica | BookStack | Wiki.js |
|---|---|---|
| Organización | Estanterías, libros, capítulos y páginas | Páginas y rutas jerárquicas |
| Editor utilizado | Visual | Markdown |
| Control de acceso | Usuarios y roles | Usuarios y grupos |
| Personalización | Disponible | Disponible |
| Acceso público | Configurable | Configurable |
| Uso principal | Manuales estructurados | Documentación técnica flexible |

## 12. Manual de administración y uso

El manual completo se encuentra publicado en la propia plataforma:

[Consultar el manual de BookStack](https://bookstack.asirsauron.com/books/pi-1/page/guia-de-administracion-y-uso-de-bookstack)

## 13. Conclusión

La incorporación de BookStack a la infraestructura Sauron permite disponer de una plataforma de documentación organizada, accesible y protegida mediante HTTPS.

Su estructura jerárquica facilita la elaboración de manuales técnicos y la organización de las prácticas de administración de sistemas.

## 14. Webgrafía

- [BookStack](https://www.bookstackapp.com/)
- [Documentación oficial de BookStack](https://www.bookstackapp.com/docs/)
- [Docker](https://docs.docker.com/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Let's Encrypt](https://letsencrypt.org/)
- [ChatGPT](https://chatgpt.com/)
