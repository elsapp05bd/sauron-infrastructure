
# Wiki.js

> Plataforma de documentación técnica de la infraestructura Sauron.
> Proyecto Intermodular · 2º ASIR.

## 1. Descripción del servicio

Wiki.js es una plataforma de documentación de código abierto que permite crear, organizar, editar y compartir información mediante una interfaz web.

En la infraestructura Sauron se utiliza como portal centralizado de documentación técnica de prácticas, proyectos, servicios y procedimientos de administración de sistemas.

## 2. Ficha técnica

| Parámetro | Descripción |
|---|---|
| Servicio | Wiki.js |
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Despliegue | Docker y Docker Compose |
| Proxy inverso | Nginx Proxy Manager |
| Dominio | wiki.asirsauron.com |
| Protocolo | HTTPS |
| Certificado SSL | Let's Encrypt |
| Acceso público | Lectura |
| Administración | Acceso autenticado |

## 3. Acceso al servicio

La plataforma está disponible en:

https://wiki.asirsauron.com

Los visitantes pueden consultar la documentación pública sin necesidad de iniciar sesión.

La creación, modificación y administración de contenidos queda reservada a los usuarios con los permisos correspondientes.

## 4. Arquitectura del servicio

```mermaid
flowchart TD
    A[Usuario] --> B[Internet]
    B --> C[DNS - Nominalia]
    C --> D[Nginx Proxy Manager]
    D --> E[Wiki.js]
    E --> F[Base de datos]
    G[Let's Encrypt] -. SSL .-> D
```

Nginx Proxy Manager recibe las peticiones HTTPS y las redirige al servicio Wiki.js alojado en el VPS Sauron.

## 5. Funcionalidades principales

- Creación y edición de páginas.
- Editor de contenidos Markdown.
- Organización jerárquica de la documentación.
- Menú de navegación personalizado.
- Buscador integrado.
- Gestión de usuarios y grupos.
- Control de permisos.
- Historial de modificaciones.
- Personalización de la interfaz.
- Incorporación de imágenes, tablas y bloques de código.

## 6. Organización de la documentación

La plataforma dispone de una estructura organizada para facilitar la consulta de las prácticas y proyectos.

```text
Sauron · Wiki ASIR
├── Inicio
└── PI-1 · Proyecto Intermodular
    └── Manual de Wiki.js
```

Esta estructura permite incorporar nuevas prácticas y manuales conforme crece la infraestructura.

## 7. Personalización visual

Se ha personalizado la plataforma para mantener una identidad visual propia de la infraestructura Sauron.

- Nombre del sitio: Sauron · Wiki ASIR.
- Logotipo personalizado.
- Cabecera de color negro.
- Menú lateral azul.
- Encabezados con detalles en rosa.
- Navegación personalizada.
- Índice automático de contenidos.

## 8. Seguridad

La seguridad del servicio se basa en:

- Acceso mediante HTTPS.
- Certificados SSL de Let's Encrypt.
- Utilización de un proxy inverso.
- Autenticación de administradores.
- Gestión de usuarios, grupos y permisos.
- Separación entre acceso público y administrativo.

Los visitantes pueden consultar la documentación pública, pero no modificarla.

## 9. Mantenimiento

Para garantizar la disponibilidad del servicio se recomienda:

- Comprobar periódicamente el estado de los contenedores.
- Revisar los registros de funcionamiento.
- Realizar copias de seguridad de la base de datos.
- Mantener actualizadas las imágenes Docker.
- Comprobar la renovación de los certificados SSL.
- Monitorizar la disponibilidad mediante Uptime Kuma.

Comandos generales de comprobación:

```bash
docker ps
docker compose ps
docker compose logs --tail=50
```

Los comandos de Docker Compose deben ejecutarse desde el directorio correspondiente al stack de Wiki.js.

## 10. Comprobación del funcionamiento

Durante la realización del Proyecto Intermodular se han comprobado los siguientes aspectos:

- [x] Acceso mediante el dominio personalizado.
- [x] Acceso mediante HTTPS.
- [x] Creación de páginas.
- [x] Edición mediante Markdown.
- [x] Personalización visual.
- [x] Configuración del menú de navegación.
- [x] Publicación del manual de usuario.
- [x] Acceso público desde una ventana de incógnito.

## 11. Manual de administración y uso

El manual completo se encuentra publicado en la propia plataforma:

[Consultar el manual de Wiki.js](https://wiki.asirsauron.com/es/pi-1/manual-wikijs)

## 12. Conclusión

La incorporación de Wiki.js a la infraestructura Sauron permite disponer de un sistema centralizado de documentación técnica, accesible mediante Internet y protegido mediante HTTPS.

Su integración facilita la organización de las prácticas, la consulta de procedimientos y el mantenimiento de la infraestructura.

## 13. Webgrafía

- [Página oficial de Wiki.js](https://js.wiki/)
- [Documentación oficial de Wiki.js](https://docs.requarks.io/)
- [Docker](https://docs.docker.com/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Let's Encrypt](https://letsencrypt.org/)
- [ChatGPT](https://chatgpt.com/)
