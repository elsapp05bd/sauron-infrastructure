## 25. Inventario real de la infraestructura Sauron

> Actualización: 1 de diciembre de 2026.
>
> Información obtenida mediante la inspección directa del VPS Sauron utilizando comandos Docker.

### 25.1. Estado de la infraestructura

La infraestructura dispone de 9 proyectos Docker Compose activos y 15 contenedores en ejecución.

| Stack | Contenedores | Estado |
|---|---:|---|
| bookstack | 2 | Activo |
| wikijs | 2 | Activo |
| nextcloud | 2 | Activo |
| npm | 1 | Activo |
| osticket | 2 | Activo |
| p12-web | 1 | Activo |
| p8-duplicati | 1 | Activo |
| portainer | 1 | Activo |
| ukuma | 1 | Activo |

Además, existen dos contenedores independientes: debian-php y lamp-sauron.

### 25.2. Directorios reales de despliegue

```text
/root/stacks/
├── bookstack/
│   └── docker-compose.yml
├── wikijs/
│   └── compose.yaml
├── nextcloud/
│   └── compose.yaml
├── npm/
│   └── compose.yaml
├── osticket/
│   └── compose.yaml
├── p12-web/
│   └── compose.yaml
├── portainer/
│   └── compose.yaml
├── ukuma/
│   └── compose.yaml
├── uptime-kuma/
├── debian-php/
└── lamp/

/opt/p8-duplicati/
└── compose.yaml
```

### 25.3. Imágenes Docker utilizadas

| Servicio | Imagen |
|---|---|
| Nginx Proxy Manager | jc21/nginx-proxy-manager:2.17.1 |
| Uptime Kuma | louislam/uptime-kuma:2 |
| Portainer | portainer/portainer-ce:lts |
| osTicket | ghcr.io/dtsoden/osticket:1.18.4 |
| Base de datos osTicket | mariadb:11.4 |
| Wiki.js | ghcr.io/requarks/wiki:2 |
| Base de datos Wiki.js | postgres:16-alpine |
| BookStack | lscr.io/linuxserver/bookstack:latest |
| Base de datos BookStack | mariadb:11.4 |
| Nextcloud | nextcloud:apache |
| Base de datos Nextcloud | postgres:17 |
| Duplicati | duplicati/duplicati:latest |
| Página web | elsapp05/p12-web:1.0 |
| Debian PHP | debian-php:v1 |
| LAMP | lamp-sauron:v1 |

### 25.4. Arquitectura actualizada

```mermaid
flowchart TD
    U[Usuario] --> DNS[DNS - asirsauron.com]
    DNS --> N[Nginx Proxy Manager]
    SSL[Let's Encrypt] -. Certificados TLS .-> N

    subgraph Sauron
        subgraph proxy
            N --> WEB[Pagina web]
            N --> UK[Uptime Kuma]
            N --> OS[osTicket]
            N --> PT[Portainer]
            N --> WK[Wiki.js]
            N --> BS[BookStack]
        end

        subgraph wikijs_interna
            WK --> PG[PostgreSQL 16]
        end

        subgraph bookstack_interna
            BS --> MDB[MariaDB 11.4]
        end

        subgraph osticket_default
            OS --> ODB[MariaDB 11.4]
        end

        subgraph nextcloud_default
            NC[Nextcloud] --> NDB[PostgreSQL 17]
        end

        subgraph duplicati
            DP[Duplicati]
        end

        subgraph bridge
            PHP[Debian PHP]
            LAMP[LAMP]
        end
    end
```

### 25.5. Redes Docker verificadas

| Red | Finalidad |
|---|---|
| proxy | Comunicación entre Nginx Proxy Manager y los servicios web |
| wikijs_interna | Comunicación entre Wiki.js y PostgreSQL |
| bookstack_interna | Comunicación entre BookStack y MariaDB |
| osticket_default | Comunicación entre osTicket y MariaDB |
| nextcloud_default | Comunicación entre Nextcloud y PostgreSQL |
| p8-duplicati_default | Red propia del proyecto Duplicati |
| uptime-kuma_default | Red existente de Uptime Kuma |
| bridge | Contenedores independientes |
| host | Red estándar de Docker |
| none | Red sin conectividad externa |

Las bases de datos de Wiki.js, BookStack y osTicket no están conectadas directamente a la red proxy.

### 25.6. Volúmenes persistentes

| Volumen | Destino dentro del contenedor |
|---|---|
| bookstack_bookstack_config | /config |
| bookstack_bookstack_db | /var/lib/mysql |
| wikijs_db_data | /var/lib/postgresql/data |
| nextcloud_nextcloud_data | /var/www/html |
| nextcloud_postgres_data | /var/lib/postgresql/data |
| osticket_mariadb_data | /var/lib/mysql |
| osticket_osticket_data | /data |
| portainer_portainer_data | /data |
| uptime-kuma_uptime_data | /app/data |
| p8-duplicati_configuracion | /data |

Wiki.js dispone adicionalmente de un volumen anónimo montado en `/wiki/data/content`.

### 25.7. Bind mounts

| Servicio | Ruta del servidor | Destino |
|---|---|---|
| NPM | /root/stacks/npm/data | /data |
| NPM | /root/stacks/npm/letsencrypt | /etc/letsencrypt |
| Portainer | /var/run/docker.sock | /var/run/docker.sock |
| Duplicati | /opt/p8-duplicati/origen | /origen |
| Duplicati | /opt/p8-duplicati/almacen | /almacen |

Los bind mounts permiten acceder desde los contenedores a recursos específicos del servidor anfitrión.

### 25.8. Puertos y exposición de servicios

| Servicio | Puerto | Exposición |
|---|---|---|
| NPM HTTP | 80 | Interfaces del servidor |
| NPM HTTPS | 443 | Interfaces del servidor |
| NPM administración | 81 | Localhost |
| Wiki.js | 3000 | Interno de Docker |
| BookStack | 80 | Interno de Docker |
| osTicket | 80 | Interno de Docker |
| Uptime Kuma | 3001 | Interno de Docker |
| Portainer | 9000 / 9443 | Interno de Docker |
| Página web | 80 | Interno de Docker |
| Nextcloud | 8080 | Interfaces del servidor |
| Duplicati | 18200 | Localhost |
| Debian PHP | 8085 | Localhost |
| LAMP | 8086 | Localhost |

La publicación de Nextcloud en todas las interfaces debe revisarse junto con las reglas del cortafuegos.

## 26. Despliegue de Wiki.js

### 26.1. Configuración instalada

| Parámetro | Valor |
|---|---|
| Directorio | /root/stacks/wikijs |
| Archivo | compose.yaml |
| Imagen | ghcr.io/requarks/wiki:2 |
| Base de datos | PostgreSQL 16 Alpine |
| Red compartida | proxy |
| Red propia | wikijs_interna |
| Puerto interno | 3000 |
| Dominio | wiki.asirsauron.com |

### 26.2. Administración del stack

```bash
cd /root/stacks/wikijs
docker compose config --quiet
docker compose ps
docker compose logs --tail=50
```

Para iniciar el proyecto utilizando su configuración existente:

```bash
docker compose up -d
```

### 26.3. Acceso y documentación

- [Acceso a Wiki.js](https://wiki.asirsauron.com)
- [Documentación técnica de Wiki.js](services/wikijs.md)
- [Documentación oficial](https://docs.requarks.io/)

## 27. Despliegue de BookStack

### 27.1. Configuración instalada

| Parámetro | Valor |
|---|---|
| Directorio | /root/stacks/bookstack |
| Archivo | docker-compose.yml |
| Imagen | lscr.io/linuxserver/bookstack:latest |
| Base de datos | MariaDB 11.4 |
| Red compartida | proxy |
| Red propia | bookstack_interna |
| Puerto interno | 80 |
| Dominio | bookstack.asirsauron.com |

### 27.2. Administración del stack

```bash
cd /root/stacks/bookstack
docker compose config --quiet
docker compose ps
docker compose logs --tail=50
```

Para iniciar el proyecto utilizando su configuración existente:

```bash
docker compose up -d
```

### 27.3. Seguridad

BookStack permite la consulta pública de la documentación mediante un rol de invitado con permisos de lectura.

Las operaciones de creación, edición, eliminación y administración están reservadas a usuarios autorizados.

### 27.4. Acceso y documentación

- [Acceso a BookStack](https://bookstack.asirsauron.com)
- [Documentación técnica de BookStack](services/bookstack.md)
- [Manual de administración y uso](https://bookstack.asirsauron.com/books/pi-1/page/guia-de-administracion-y-uso-de-bookstack)
- [Documentación oficial](https://www.bookstackapp.com/docs/)

## 28. Verificación de la infraestructura real

Los siguientes comandos se utilizaron para obtener el inventario técnico del servidor:

```bash
docker compose ls
docker ps
docker network ls
docker network inspect proxy
docker volume ls
ls -la /root/stacks
```

Para comprobar las imágenes utilizadas:

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
```

Para comprobar las redes y los montajes:

```bash
docker inspect $(docker ps -q) --format '{{.Name}} | Redes: {{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}} | Montajes: {{range .Mounts}}{{.Type}}:{{.Source}} -> {{.Destination}}; {{end}}'
```

Estas comprobaciones son operaciones de consulta que no modifican la infraestructura.

Los archivos Docker Compose originales se conservan en el servidor. Las credenciales y los archivos de configuración confidenciales no se publican en la documentación.

## 29. Conclusión de la actualización

La infraestructura Sauron incorpora servicios de documentación, monitorización, administración de contenedores, gestión de incidencias, almacenamiento y copias de seguridad.

Wiki.js y BookStack amplían las posibilidades de documentación del Proyecto Intermodular, mientras que GitHub y GitBook permiten aplicar la metodología Docs as Code.

El inventario refleja los contenedores, imágenes, redes y montajes comprobados el 1 de diciembre de 2026.

Las configuraciones de referencia de los apartados anteriores deben contrastarse con los archivos Compose originales antes de reproducir el despliegue.
