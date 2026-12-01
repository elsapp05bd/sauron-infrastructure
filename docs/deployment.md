# Guía de despliegue de la infraestructura Sauron

## 1. Introducción

Este documento describe el procedimiento necesario para desplegar desde cero la infraestructura de servicios informáticos Sauron.

La infraestructura está basada en un servidor VPS alojado en OVHcloud, con Debian como sistema operativo y Docker como tecnología de contenerización.

Los servicios se gestionan mediante Docker Compose, mientras que Nginx Proxy Manager centraliza el acceso mediante dominios, subdominios y conexiones HTTPS.

El objetivo de esta guía es facilitar la reproducción, administración, mantenimiento y recuperación de la infraestructura.

## 2. Requisitos previos

### 2.1. Requisitos de hardware

Para reproducir la infraestructura se recomienda disponer de los siguientes recursos:

| Recurso | Requisito recomendado |
|---|---|
| Procesador | 2 vCPU o superior |
| Memoria RAM | 4 GB o superior |
| Almacenamiento | 40 GB o superior |
| Conectividad | Conexión permanente a Internet |
| Dirección IP | IP pública |

Estos valores son orientativos y no representan necesariamente los recursos contratados en el VPS Sauron.

### 2.2. Requisitos de software

- Sistema operativo Debian.
- Acceso remoto mediante SSH.
- Docker Engine.
- Docker Compose.
- Git.
- Curl.
- Dominio propio.
- Acceso al panel de administración DNS.
- Navegador web.

### 2.3. Servicios que se van a desplegar

| Servicio | Función |
|---|---|
| Nginx Proxy Manager | Proxy inverso y certificados SSL/TLS |
| Uptime Kuma | Monitorización de servicios |
| Portainer | Administración gráfica de Docker |
| osTicket | Gestión de incidencias |
| Página web | Presentación de la infraestructura |

## 3. Arquitectura del despliegue

```mermaid
flowchart TD
    A[VPS Sauron] --> B[Debian]
    B --> C[Docker Engine]
    C --> D[Docker Compose]
    D --> E[Red Docker proxy]
    E --> F[Nginx Proxy Manager]
    E --> G[Uptime Kuma]
    E --> H[Portainer]
    E --> I[osTicket]
    F --> J[Dominios y HTTPS]
    J --> K[Usuarios]
```

Docker permite ejecutar los servicios de forma independiente mediante contenedores.

Docker Compose permite definir la configuración de cada aplicación mediante archivos YAML.

La red Docker compartida facilita la comunicación entre el proxy inverso y los servicios que necesitan acceso desde Internet.

## 4. Preparación del servidor

### 4.1. Conexión mediante SSH

Desde el equipo cliente se establece una conexión remota con el VPS.

```bash
ssh usuario@IP_DEL_SERVIDOR
```

Se debe sustituir el usuario y la dirección IP por los correspondientes al servidor.

### 4.2. Comprobación del sistema operativo

```bash
cat /etc/os-release
```

Este comando muestra la distribución Linux instalada y su versión.

### 4.3. Comprobación del nombre del servidor

```bash
hostnamectl
```

Permite consultar el nombre del equipo, el sistema operativo y otros datos del sistema.

### 4.4. Actualización del sistema

```bash
sudo apt update
sudo apt upgrade -y
```

El primer comando actualiza el listado de paquetes disponibles.

El segundo instala las actualizaciones disponibles.

### 4.5. Instalación de herramientas auxiliares

```bash
sudo apt install -y curl wget git ca-certificates nano
```

Estas herramientas facilitan la descarga de archivos, la edición de configuraciones y la administración del servidor.

## 5. Instalación de Docker y Docker Compose

Para instalar Docker se recomienda utilizar el repositorio oficial.

### 5.1. Preparación del repositorio

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
```

Se crea el directorio destinado a almacenar las claves utilizadas para verificar los repositorios.

### 5.2. Descarga de la clave oficial

```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

La clave permite verificar la autenticidad de los paquetes distribuidos por Docker.

### 5.3. Configuración del repositorio

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Este comando añade el repositorio oficial correspondiente a la arquitectura y versión de Debian.

### 5.4. Instalación de Docker

```bash
sudo apt update

sudo apt install -y docker-ce docker-ce-cli \
containerd.io docker-buildx-plugin docker-compose-plugin
```

Se instalan los componentes necesarios para ejecutar contenedores, construir imágenes y gestionar proyectos mediante Docker Compose.

### 5.5. Activación del servicio

```bash
sudo systemctl enable --now docker
```

Docker se inicia inmediatamente y queda configurado para arrancar automáticamente con el sistema.

### 5.6. Verificación de la instalación

```bash
docker --version
docker compose version
sudo systemctl status docker
```

Para comprobar que Docker puede ejecutar contenedores:

```bash
sudo docker run --rm hello-world
```

Si aparece el mensaje de bienvenida, Docker funciona correctamente.

## 6. Organización de directorios

Cada servicio debe disponer de un directorio independiente.

Esto facilita la administración, la modificación de configuraciones y la realización de copias de seguridad.

### 6.1. Estructura propuesta

```text
/root/stacks/
├── nginx-proxy-manager/
│   └── docker-compose.yml
├── uptime-kuma/
│   └── docker-compose.yml
├── portainer/
│   └── docker-compose.yml
└── osticket/
    ├── docker-compose.yml
    └── .env
```

Los nombres de los directorios deben adaptarse a los utilizados realmente en el servidor.

### 6.2. Creación de directorios

Desde una sesión con permisos de administración:

```bash
mkdir -p /root/stacks/nginx-proxy-manager
mkdir -p /root/stacks/uptime-kuma
mkdir -p /root/stacks/portainer
mkdir -p /root/stacks/osticket
```

El parámetro `-p` permite crear los directorios necesarios sin producir errores si ya existen.

### 6.3. Comprobación de la estructura

```bash
ls -la /root/stacks
```

Permite comprobar los directorios disponibles.

Para localizar proyectos existentes:

```bash
docker compose ls
```

Este comando muestra los proyectos administrados mediante Docker Compose.

## 7. Configuración de redes Docker

### 7.1. Creación de la red compartida

```bash
docker network create proxy
```

La red `proxy` permite comunicar Nginx Proxy Manager con los contenedores que ofrecen servicios web.

Este comando solamente debe ejecutarse si la red todavía no existe.

### 7.2. Comprobación de redes

```bash
docker network ls
```

### 7.3. Inspección de la red

```bash
docker network inspect proxy
```

Permite consultar los parámetros de la red y los contenedores conectados.

### 7.4. Utilización desde Docker Compose

Los servicios que necesiten utilizar la red compartida deben incluir una configuración equivalente a la siguiente:

```yaml
networks:
  proxy:
    external: true
```

La propiedad `external: true` indica que la red ya existe y que Docker Compose no debe crearla ni eliminarla.

## 8. Variables de entorno

Las variables de entorno permiten separar determinados parámetros de configuración del archivo principal de Docker Compose.

Entre estos parámetros pueden encontrarse:

- Contraseñas.
- Usuarios de bases de datos.
- Direcciones de correo electrónico.
- Nombres de bases de datos.
- Parámetros de instalación.
- Configuración de aplicaciones.

### 8.1. Archivo de ejemplo

Se recomienda proporcionar un archivo `.env.example` sin credenciales reales.

```dotenv
DB_HOST=db
DB_NAME=nombre_base_datos
DB_USER=usuario_base_datos
DB_PASSWORD=CAMBIAR_CONTRASENA
INSTALL_EMAIL=instalacion@example.com
ADMIN_EMAIL=administracion@example.com
```

Los nombres de las variables deben coincidir con los admitidos por la imagen Docker utilizada.

### 8.2. Creación del archivo de configuración

```bash
cp .env.example .env
nano .env
chmod 600 .env
```

Se copia la plantilla, se introducen los valores correspondientes y se restringen los permisos del archivo.

### 8.3. Protección de credenciales

El repositorio debe disponer de un archivo `.gitignore` que impida publicar archivos con información confidencial.

```gitignore
.env
.env.*
!.env.example
*.key
*.pem
secrets/
backups/
```

Las contraseñas reales nunca deben almacenarse en un repositorio público.

## 9. Despliegue de Nginx Proxy Manager

Nginx Proxy Manager debe desplegarse antes que los servicios que dependan del proxy inverso.

### 9.1. Acceso al directorio

```bash
cd /root/stacks/nginx-proxy-manager
```

### 9.2. Archivo Docker Compose de referencia

El siguiente archivo representa una configuración básica reproducible.

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped

    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:81:81"

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt

    networks:
      - proxy

networks:
  proxy:
    external: true
```

En un entorno estable se recomienda sustituir la etiqueta `latest` por una versión concreta previamente comprobada.

### 9.3. Explicación de la configuración

| Parámetro | Función |
|---|---|
| image | Imagen utilizada para crear el contenedor |
| restart | Política de reinicio automático |
| Puerto 80 | Recepción de conexiones HTTP |
| Puerto 443 | Recepción de conexiones HTTPS |
| Puerto 81 | Panel de administración restringido a localhost |
| /data | Almacenamiento persistente de la configuración |
| /etc/letsencrypt | Almacenamiento de certificados |
| proxy | Red compartida con otros servicios |

### 9.4. Validación del archivo

```bash
docker compose config --quiet
```

Comprueba que la configuración de Docker Compose es válida.

### 9.5. Inicio del servicio

```bash
docker compose up -d
```

El parámetro `-d` permite ejecutar los contenedores en segundo plano.

### 9.6. Comprobación

```bash
docker compose ps
docker compose logs --tail=50
```

### 9.7. Acceso al panel de administración

Con la configuración propuesta, el panel no se encuentra expuesto directamente a Internet.

Desde el equipo cliente se puede establecer un túnel SSH:

```bash
ssh -L 8181:127.0.0.1:81 usuario@IP_DEL_SERVIDOR
```

A continuación, se accede desde el navegador a:

http://localhost:8181

Se debe completar la configuración inicial y establecer credenciales seguras.

### 9.8. Manual de administración

Consultar el manual específico:

[Nginx Proxy Manager](services/nginx-proxy-manager.md)

## 10. Despliegue de Uptime Kuma

Uptime Kuma permite supervisar la disponibilidad de los servicios desplegados.

### 10.1. Acceso al directorio

```bash
cd /root/stacks/uptime-kuma
```

### 10.2. Archivo Docker Compose de referencia

```yaml
services:
  ukuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped

    volumes:
      - uptime_kuma_data:/app/data

    networks:
      - proxy

volumes:
  uptime_kuma_data:

networks:
  proxy:
    external: true
```

El servicio utiliza el puerto interno 3001.

No es necesario publicar este puerto directamente en Internet porque Nginx Proxy Manager puede acceder al contenedor mediante la red compartida.

La versión de la imagen debe adaptarse a la utilizada en el despliegue real.

### 10.3. Inicio del servicio

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 10.4. Configuración del proxy inverso

Desde Nginx Proxy Manager se crea un Proxy Host con los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Domain Names | kuma.asirsauron.com |
| Scheme | http |
| Forward Hostname | ukuma |
| Forward Port | 3001 |
| Websockets Support | Activado |
| Certificado | Let's Encrypt |
| Force SSL | Activado |

### 10.5. Acceso al servicio

https://kuma.asirsauron.com

### 10.6. Configuración inicial

- Crear la cuenta de administración.
- Añadir los servicios que se desean monitorizar.
- Configurar los intervalos de comprobación.
- Configurar las notificaciones.
- Verificar los resultados de los monitores.

### 10.7. Manual de administración

[Uptime Kuma](services/uptime-kuma.md)

## 11. Despliegue de Portainer

Portainer proporciona una interfaz gráfica para administrar Docker.

### 11.1. Acceso al directorio

```bash
cd /root/stacks/portainer
```

### 11.2. Archivo Docker Compose de referencia

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    restart: unless-stopped

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

    networks:
      - proxy

volumes:
  portainer_data:

networks:
  proxy:
    external: true
```

El volumen `portainer_data` permite conservar la configuración de la aplicación.

El socket de Docker permite que Portainer se comunique con Docker Engine y administre los recursos del servidor.

El acceso a este socket concede permisos muy elevados, por lo que el panel de administración debe protegerse adecuadamente.

### 11.3. Inicio del servicio

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 11.4. Configuración del proxy inverso

| Parámetro | Valor de referencia |
|---|---|
| Domain Names | portainer.asirsauron.com |
| Scheme | https |
| Forward Hostname | portainer |
| Forward Port | 9443 |
| Websockets Support | Activado |
| Certificado público | Let's Encrypt |
| Force SSL | Activado |

### 11.5. Acceso al servicio

https://portainer.asirsauron.com

### 11.6. Configuración inicial

- Crear la cuenta de administración.
- Seleccionar el entorno Docker local.
- Comprobar los contenedores existentes.
- Revisar las imágenes, redes y volúmenes.
- Verificar el funcionamiento de los stacks.

### 11.7. Manual de administración

[Portainer](services/portainer.md)

## 12. Despliegue de osTicket

osTicket permite gestionar incidencias y solicitudes de asistencia técnica.

La aplicación necesita una base de datos compatible para almacenar usuarios, tickets, configuraciones y otros datos.

### 12.1. Arquitectura del servicio

```mermaid
flowchart TD
    A[Cliente] --> C[Nginx Proxy Manager]
    B[Administrador] --> C
    C --> D[Contenedor osTicket]
    D --> E[Base de datos]
    E --> F[Almacenamiento persistente]
```

### 12.2. Acceso al directorio

```bash
cd /root/stacks/osticket
```

### 12.3. Preparación de la configuración

Para reproducir el despliegue se necesita:

- Archivo docker-compose.yml.
- Archivo .env.example.
- Imagen Docker de osTicket.
- Imagen de la base de datos.
- Variables de entorno compatibles con las imágenes.
- Almacenamiento persistente.
- Red interna para la base de datos.
- Conexión del servicio web a la red proxy.

La imagen, las variables y los volúmenes deben obtenerse del archivo Docker Compose utilizado realmente en Sauron.

No deben sustituirse por configuraciones de imágenes diferentes sin comprobar previamente su compatibilidad.

### 12.4. Configuración de variables

```bash
cp .env.example .env
nano .env
chmod 600 .env
```

Se deben introducir los valores correspondientes a la base de datos, la instalación y las cuentas de correo.

### 12.5. Validación del proyecto

```bash
docker compose config --quiet
```

### 12.6. Descarga de imágenes

```bash
docker compose pull
```

Descarga las imágenes definidas en el archivo Docker Compose.

### 12.7. Inicio del servicio

```bash
docker compose up -d
```

### 12.8. Comprobación de los contenedores

```bash
docker compose ps
docker compose logs --tail=100
```

Se debe comprobar que tanto la aplicación como la base de datos funcionan correctamente.

### 12.9. Configuración del acceso web

En Nginx Proxy Manager se configuran los subdominios correspondientes al portal de clientes y al acceso administrativo.

Ambos deben apuntar al servicio web de osTicket según la configuración utilizada.

El panel de agentes de osTicket utiliza habitualmente la ruta `/scp/`.

La utilización de subdominios diferentes no sustituye los mecanismos de autenticación y autorización de la aplicación.

### 12.10. Configuración inicial

- Configurar la cuenta de administración.
- Configurar los departamentos.
- Crear los agentes necesarios.
- Configurar las categorías de incidencias.
- Configurar el correo electrónico.
- Crear un ticket de prueba.
- Comprobar el ciclo de resolución de una incidencia.

### 12.11. Manual de administración

[osTicket](services/osticket.md)

## 13. Configuración DNS

El sistema DNS permite asociar los nombres de dominio con la dirección IP pública del servidor.

### 13.1. Registros DNS

Desde el proveedor del dominio se deben configurar los registros correspondientes.

| Tipo | Nombre | Destino |
|---|---|---|
| A | @ | IP pública del VPS |
| A | kuma | IP pública del VPS |
| A | portainer | IP pública del VPS |
| A | Subdominio de clientes | IP pública del VPS |
| A | Subdominio administrativo | IP pública del VPS |

Los nombres definitivos deben coincidir con los configurados en la infraestructura.

### 13.2. Comprobación de la resolución

```bash
nslookup asirsauron.com
nslookup kuma.asirsauron.com
nslookup portainer.asirsauron.com
```

Estos comandos permiten comprobar que los dominios resuelven hacia la dirección IP correspondiente.

Si la herramienta no está instalada:

```bash
sudo apt install -y dnsutils
```

## 14. Configuración de certificados HTTPS

Nginx Proxy Manager permite solicitar certificados SSL/TLS gratuitos mediante Let's Encrypt.

### 14.1. Procedimiento

1. Acceder al panel de Nginx Proxy Manager.
2. Seleccionar Hosts.
3. Seleccionar Proxy Hosts.
4. Crear o editar el Proxy Host correspondiente.
5. Introducir el nombre de dominio.
6. Configurar el contenedor y puerto de destino.
7. Acceder a la pestaña SSL.
8. Solicitar un nuevo certificado.
9. Aceptar las condiciones de Let's Encrypt.
10. Guardar la configuración.
11. Activar Force SSL cuando el certificado esté disponible.
12. Comprobar el acceso mediante HTTPS.

Para la validación HTTP habitual de Let's Encrypt, el dominio debe resolver correctamente y el puerto 80 debe ser accesible.

### 14.2. Flujo de acceso HTTPS

```mermaid
sequenceDiagram
    participant U as Usuario
    participant D as DNS
    participant N as Nginx Proxy Manager
    participant S as Servicio Docker

    U->>D: Resolver dominio
    D-->>U: Dirección IP del VPS
    U->>N: Petición HTTPS
    N->>S: Petición al servicio interno
    S-->>N: Respuesta
    N-->>U: Respuesta HTTPS
```

El proxy inverso recibe la petición y la dirige al servicio correspondiente según el dominio solicitado.

## 15. Comprobación del despliegue

### 15.1. Contenedores activos

```bash
docker ps
```

Muestra los contenedores que se encuentran en ejecución.

### 15.2. Todos los contenedores

```bash
docker ps -a
```

Incluye los contenedores detenidos.

### 15.3. Proyectos Docker Compose

```bash
docker compose ls
```

### 15.4. Redes disponibles

```bash
docker network ls
```

### 15.5. Volúmenes disponibles

```bash
docker volume ls
```

### 15.6. Puertos abiertos

```bash
ss -tulpn
```

Permite consultar los puertos en escucha y los procesos asociados.

### 15.7. Consumo de recursos

```bash
docker stats --no-stream
```

Muestra el consumo de CPU, memoria y otros recursos de los contenedores.

### 15.8. Comprobación HTTP y HTTPS

```bash
curl -I https://asirsauron.com
curl -I https://kuma.asirsauron.com
curl -I https://portainer.asirsauron.com
```

Una respuesta HTTP 200 indica que la petición se ha procesado correctamente.

Los códigos 301 y 302 pueden corresponder a redirecciones válidas.

También pueden aparecer respuestas de autenticación dependiendo de la configuración del servicio.

### 15.9. Lista de comprobación

- [ ] Docker está instalado.
- [ ] Docker Compose funciona correctamente.
- [ ] La red proxy está creada.
- [ ] Nginx Proxy Manager está operativo.
- [ ] Uptime Kuma está operativo.
- [ ] Portainer está operativo.
- [ ] osTicket está operativo.
- [ ] La base de datos funciona correctamente.
- [ ] Los dominios resuelven correctamente.
- [ ] Los certificados HTTPS son válidos.
- [ ] Los datos se almacenan de forma persistente.
- [ ] Las credenciales están protegidas.
- [ ] Los servicios están monitorizados.

Esta lista debe completarse después de verificar el despliegue.

## 16. Administración de los servicios

Los siguientes comandos deben ejecutarse desde el directorio del proyecto correspondiente.

| Comando | Función |
|---|---|
| docker compose up -d | Crear e iniciar los servicios |
| docker compose stop | Detener los servicios |
| docker compose start | Iniciar servicios detenidos |
| docker compose restart | Reiniciar los servicios |
| docker compose ps | Consultar el estado |
| docker compose logs | Consultar los registros |
| docker compose pull | Descargar imágenes |
| docker compose config --quiet | Validar la configuración |
| docker compose down | Eliminar contenedores y redes propias del proyecto |

La opción `docker compose down -v` elimina también determinados volúmenes del proyecto y puede provocar la pérdida de datos.

No debe utilizarse sin comprobar previamente sus consecuencias.

## 17. Resolución de incidencias

### 17.1. Un contenedor no arranca

```bash
docker compose ps -a
docker compose logs --tail=100
docker compose config --quiet
```

Se debe revisar el estado del contenedor, sus registros y la validez de la configuración.

### 17.2. Error 502 Bad Gateway

Este error puede indicar que el proxy inverso no consigue comunicarse con el servicio de destino.

Se debe comprobar:

- Que el contenedor está iniciado.
- Que el nombre del servicio es correcto.
- Que el puerto interno es correcto.
- Que el protocolo HTTP o HTTPS coincide con el servicio.
- Que ambos contenedores comparten la red correspondiente.

```bash
docker network inspect proxy
docker ps
```

### 17.3. Error de resolución DNS

```bash
nslookup kuma.asirsauron.com
```

Se debe comprobar que el registro DNS apunta a la dirección IP correcta.

### 17.4. Error de certificado SSL/TLS

Se debe comprobar:

- Resolución DNS.
- Accesibilidad de los puertos necesarios.
- Nombre de dominio configurado.
- Estado del certificado.
- Registros de Nginx Proxy Manager.

### 17.5. Conflicto de puertos

```bash
ss -tulpn
```

Permite identificar qué proceso está utilizando un puerto.

Antes de detener un servicio se debe comprobar si otras aplicaciones dependen de él.

### 17.6. Falta de espacio en disco

```bash
df -h
docker system df
```

Estos comandos permiten comprobar el almacenamiento disponible y el espacio ocupado por los recursos Docker.

No se deben eliminar imágenes, contenedores o volúmenes sin verificar previamente su utilización.

## 18. Seguridad de la infraestructura

Para reducir los riesgos de seguridad se recomienda:

- Utilizar contraseñas robustas y diferentes.
- Utilizar autenticación SSH mediante claves.
- Mantener actualizado el sistema operativo.
- Mantener actualizadas las imágenes Docker.
- Evitar publicar puertos innecesarios.
- Proteger los paneles de administración.
- Utilizar certificados HTTPS.
- Restringir el acceso a las bases de datos.
- No publicar archivos .env.
- Realizar copias de seguridad.
- Revisar periódicamente los registros.
- Monitorizar la disponibilidad de los servicios.

### 18.1. Puertos principales

| Puerto | Función | Acceso recomendado |
|---|---|---|
| SSH | Administración remota | Restringido |
| 80 | HTTP | Público |
| 443 | HTTPS | Público |
| 81 | Administración de NPM | Restringido |
| 3001 | Uptime Kuma | Red interna |
| 9443 | Portainer | Red interna |
| 3306 | MySQL/MariaDB | Red interna |

La configuración del cortafuegos debe adaptarse al puerto SSH real y a las necesidades de cada servicio.

## 19. Copias de seguridad

Las copias de seguridad permiten recuperar la infraestructura ante errores, pérdidas de información o fallos del servidor.

Se deben conservar:

- Archivos Docker Compose.
- Archivos de configuración.
- Variables de entorno protegidas.
- Datos persistentes.
- Bases de datos.
- Certificados y configuraciones del proxy inverso.

### 19.1. Identificación de volúmenes

```bash
docker volume ls
```

### 19.2. Inspección de un volumen

```bash
docker volume inspect NOMBRE_DEL_VOLUMEN
```

### 19.3. Copia de los archivos de configuración

```bash
mkdir -p /root/backups
chmod 700 /root/backups

tar -czf /root/backups/stacks-$(date +%F).tar.gz \
-C /root stacks

chmod 600 /root/backups/stacks-$(date +%F).tar.gz
```

Este procedimiento permite archivar los directorios de los proyectos.

La copia puede contener información confidencial y debe almacenarse de forma segura.

No sustituye una copia consistente de las bases de datos ni de los volúmenes Docker externos.

Para las bases de datos se deben utilizar las herramientas de exportación correspondientes.

También se recomienda almacenar copias cifradas fuera del VPS y comprobar periódicamente su restauración.

## 20. Actualización de los servicios

Antes de actualizar un servicio se debe realizar una copia de seguridad y comprobar la compatibilidad de la nueva versión.

Desde el directorio correspondiente:

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=50
```

Después de actualizar se debe comprobar el funcionamiento de la aplicación, la persistencia de los datos y el acceso mediante HTTPS.

Se recomienda utilizar versiones concretas de las imágenes para facilitar la reproducción del despliegue y evitar actualizaciones inesperadas.

## 21. Metodología Docs as Code

La documentación de la infraestructura se almacena en GitHub utilizando Markdown.

GitBook permite publicar esta documentación como un portal web mediante Git Sync.

```mermaid
flowchart LR
    A[Documentación Markdown] --> B[GitHub]
    B --> C[Control de versiones]
    B --> D[Git Sync]
    D --> E[GitBook]
    E --> F[Documentación publicada]
```

Esta metodología facilita:

- El control de versiones.
- La actualización de los manuales.
- El seguimiento de modificaciones.
- La organización de la documentación.
- La reproducción de la infraestructura.
- La colaboración entre administradores.

## 22. Documentación relacionada

- [Presentación del proyecto](README.md)
- [Arquitectura de la infraestructura](architecture.md)
- [Manual de Uptime Kuma](services/uptime-kuma.md)
- [Manual de Portainer](services/portainer.md)
- [Manual de Nginx Proxy Manager](services/nginx-proxy-manager.md)
- [Manual de osTicket](services/osticket.md)

## 23. Documentación oficial

- [Debian](https://www.debian.org/)
- [Docker Engine](https://docs.docker.com/engine/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
- [Portainer](https://docs.portainer.io/)
- [osTicket](https://docs.osticket.com/)
- [Let's Encrypt](https://letsencrypt.org/)
- [GitHub](https://docs.github.com/)
- [GitBook](https://gitbook.com/docs)

## 24. Conclusión

La utilización de Docker y Docker Compose permite organizar los servicios de la infraestructura Sauron de forma modular y facilita su despliegue, administración y mantenimiento.

Nginx Proxy Manager centraliza el acceso a las aplicaciones, mientras que Uptime Kuma permite supervisar su disponibilidad, Portainer facilita la administración de los contenedores y osTicket proporciona un sistema de gestión de incidencias.

La documentación mediante GitHub y GitBook permite mantener un registro organizado de la infraestructura y facilita su reproducción en otros entornos.

Las configuraciones de referencia deben contrastarse con los archivos reales del servidor antes de considerar completamente validado el procedimiento de despliegue.## 25. Inventario real de la infraestructura Sauron

> Actualización: 1 de diciembre de 2026.
>
> Información obtenida mediante la inspección directa del VPS Sauron utilizando comandos Docker.
>
> 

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
