# Portainer

## 1. Descripción del servicio

Portainer es una herramienta de administración gráfica que permite gestionar entornos Docker mediante una interfaz web, facilitando la administración de contenedores, imágenes, redes, volúmenes y stacks.

En la infraestructura Sauron se utiliza para centralizar la gestión de los servicios dockerizados y facilitar las tareas de administración, mantenimiento y resolución de incidencias.

## 2. Ficha técnica

| Parámetro | Configuración |
|---|---|
| Servicio | Portainer |
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Despliegue | Docker Compose |
| Servicio Docker | portainer |
| Directorio | /root/stacks/portainer |
| Volumen persistente | portainer_portainer_data |
| Dominio | portainer.asirsauron.es |
| Protocolo de acceso | HTTPS |
| Puerto interno | Pendiente de verificar |
| Red Docker | Pendiente de verificar |

### Acceso al servicio

https://portainer.asirsauron.es/

El acceso al panel requiere autenticación mediante una cuenta autorizada.

## 3. Arquitectura del servicio

```mermaid
flowchart TD
    A[Administrador] --> B[Navegador web]
    B -->|HTTPS| C[portainer.asirsauron.es]
    C --> D[Proxy inverso]
    D --> E[Portainer]
    E --> F[Motor Docker]
    E --> G[(Volumen persistente)]
    F --> H[Contenedores]
    F --> I[Imágenes]
    F --> J[Redes]
    F --> K[Volúmenes]
    F --> L[Stacks]
```

Portainer actúa como intermediario entre el administrador y el motor Docker.

Mediante su interfaz gráfica es posible realizar operaciones de administración sin necesidad de ejecutar manualmente todos los comandos desde la terminal.

El volumen persistente conserva la configuración y los datos internos de Portainer.

## 4. Administración mediante Docker Compose

Para administrar Portainer desde la terminal, se establece una conexión SSH con Sauron mediante Bitvise.

### Acceder al directorio del proyecto

```bash
cd /root/stacks/portainer
```

Este comando permite acceder al directorio donde se encuentra la configuración del servicio.

### Comprobar el estado

```bash
docker compose ps
```

Muestra el estado del contenedor y los puertos publicados.

### Iniciar el servicio

```bash
docker compose up -d
```

Crea o inicia los contenedores definidos en Docker Compose y los mantiene ejecutándose en segundo plano.

### Detener el servicio

```bash
docker compose stop
```

Detiene Portainer sin eliminar sus contenedores ni sus datos persistentes.

### Volver a iniciar el servicio

```bash
docker compose start
```

Inicia los contenedores que se encuentran detenidos.

### Reiniciar Portainer

```bash
docker compose restart portainer
```

Reinicia el servicio de administración.

### Consultar los registros

```bash
docker compose logs --tail=50 portainer
```

Muestra las últimas 50 líneas de los registros del servicio y permite identificar posibles errores.

### Consultar la configuración

```bash
docker compose config
```

Muestra la configuración efectiva del proyecto Docker Compose.

No se deben publicar contraseñas, tokens ni otras variables sensibles que puedan aparecer en esta salida.

## 5. Acceso mediante HTTPS

Portainer dispone de un subdominio propio dentro de la infraestructura Sauron:

https://portainer.asirsauron.es/

El acceso mediante HTTPS permite cifrar las comunicaciones entre el navegador y el punto de terminación TLS.

La arquitectura de Sauron utiliza Nginx Proxy Manager para centralizar el acceso a los servicios web.

El destino interno, el esquema de conexión y el puerto utilizados específicamente por Portainer deberán comprobarse en la configuración del Proxy Host.

## 6. Administración de contenedores

Desde el panel de Portainer se accede al entorno Docker y posteriormente al apartado Containers.

Este apartado permite visualizar los contenedores existentes y consultar su estado.

| Operación | Función |
|---|---|
| Start | Iniciar un contenedor detenido |
| Stop | Detener un contenedor |
| Restart | Reiniciar un contenedor |
| Kill | Forzar la detención |
| Remove | Eliminar un contenedor |
| Logs | Consultar los registros |
| Inspect | Consultar la configuración |
| Stats | Consultar el consumo de recursos |
| Console | Acceder a una terminal del contenedor |

### Equivalencia con comandos Docker

| Operación gráfica | Comando |
|---|---|
| Listar contenedores | docker ps -a |
| Iniciar | docker start CONTENEDOR |
| Detener | docker stop CONTENEDOR |
| Reiniciar | docker restart CONTENEDOR |
| Consultar registros | docker logs CONTENEDOR |
| Inspeccionar | docker inspect CONTENEDOR |
| Consultar recursos | docker stats |
| Eliminar | docker rm CONTENEDOR |

Portainer facilita estas operaciones mediante una interfaz gráfica, aunque Docker sigue siendo el responsable de ejecutarlas.

## 7. Administración de stacks

Un stack es un conjunto de servicios relacionados que se definen mediante un archivo Docker Compose.

Por ejemplo, una aplicación web puede necesitar varios contenedores, una base de datos, redes y volúmenes persistentes.

### Crear un stack

1. Acceder al entorno Docker desde Portainer.
2. Entrar en Stacks.
3. Pulsar Add stack.
4. Introducir un nombre identificativo.
5. Introducir el contenido del archivo Docker Compose.
6. Revisar la configuración.
7. Pulsar Deploy the stack.

Portainer procesa la configuración y despliega los recursos definidos.

### Stacks de la infraestructura Sauron

| Stack o servicio | Función |
|---|---|
| Portainer | Administración de Docker |
| Uptime Kuma | Monitorización de servicios |
| Nginx Proxy Manager | Proxy inverso y certificados |
| osTicket | Gestión de incidencias |
| Nextcloud | Almacenamiento y gestión de archivos |
| Duplicati | Copias de seguridad |
| p12-web | Servicio web dockerizado |

Los proyectos creados previamente desde la terminal pueden aparecer en Portainer con capacidades de administración limitadas.

Para evitar inconsistencias, los stacks gestionados originalmente mediante Docker Compose deben modificarse desde sus archivos originales, salvo que se realice una migración controlada.

## 8. Administración de imágenes, redes y volúmenes

### Imágenes

Las imágenes contienen los elementos necesarios para crear y ejecutar contenedores.

Desde Images es posible consultar, descargar y eliminar imágenes Docker.

Comandos equivalentes:

```bash
docker images
docker pull nginx
```

### Redes

Las redes Docker permiten establecer comunicaciones entre contenedores.

Desde Networks se pueden consultar las redes existentes y los contenedores conectados a ellas.

```bash
docker network ls
docker network inspect proxy
```

La red proxy forma parte de la infraestructura Sauron y permite la comunicación entre Nginx Proxy Manager y los servicios conectados a ella.

### Volúmenes

Los volúmenes permiten conservar los datos de las aplicaciones independientemente del ciclo de vida de sus contenedores.

```bash
docker volume ls
docker volume inspect portainer_portainer_data
```

El volumen portainer_portainer_data almacena los datos persistentes de Portainer.

No debe eliminarse sin disponer previamente de una copia de seguridad.

## 9. Recuperación de la contraseña del administrador

Si se pierde la contraseña del administrador inicial, Portainer proporciona una herramienta oficial para restablecerla.

### Preparar la herramienta

```bash
cd /root/stacks/portainer

docker volume inspect portainer_portainer_data --format '{{.Name}}'

docker pull portainer/helper-reset-password
```

El primer comando permite acceder al proyecto.

El segundo comprueba que existe el volumen de datos.

El tercero descarga la imagen oficial de recuperación de contraseña.

### Detener Portainer y restablecer la contraseña

```bash
docker compose stop portainer && \
docker run --rm \
  --mount type=volume,source=portainer_portainer_data,target=/data \
  portainer/helper-reset-password
```

La herramienta accede al volumen persistente para actualizar las credenciales del administrador.

La opción --rm elimina automáticamente el contenedor auxiliar cuando termina su ejecución.

La terminal muestra el usuario y la nueva contraseña generada.

Estas credenciales deben almacenarse de forma privada y nunca publicarse en GitHub ni GitBook.

### Volver a iniciar Portainer

```bash
docker compose start portainer
docker compose ps
```

Finalmente, se accede al panel mediante el navegador y se comprueba que las nuevas credenciales funcionan.

https://portainer.asirsauron.es/

## 10. Resolución de incidencias

### Portainer no carga

Comprobar el estado del servicio:

```bash
cd /root/stacks/portainer
docker compose ps
```

Consultar los registros:

```bash
docker compose logs --tail=50 portainer
```

Comprobar que Docker está activo:

```bash
systemctl is-active docker
```

### El dominio no resuelve

Desde Windows PowerShell:

```powershell
nslookup portainer.asirsauron.es
```

Si el dominio no resuelve correctamente, se debe revisar la configuración DNS.

### Error 502 Bad Gateway

Este error puede indicar que el proxy inverso no consigue comunicarse con Portainer.

Se debe comprobar:

- Estado del contenedor.
- Puerto interno del servicio.
- Esquema HTTP o HTTPS del destino.
- Configuración del Proxy Host.
- Conectividad entre el proxy y Portainer.

### Problemas con el certificado

Comprobar que el certificado corresponde al dominio utilizado, que no está caducado y que se encuentra correctamente asignado.

### Pérdida de contraseña

Utilizar el procedimiento de recuperación descrito en el apartado 9.

## 11. Seguridad y mantenimiento

Portainer es un servicio especialmente sensible porque permite administrar la infraestructura Docker.

Una cuenta con acceso administrativo podría modificar o eliminar servicios y acceder a recursos del servidor.

Por este motivo, se recomienda aplicar las siguientes medidas:

- Utilizar contraseñas robustas y únicas.
- Mantener Portainer actualizado.
- Utilizar conexiones HTTPS.
- Restringir el acceso administrativo mediante VPN, túneles SSH o listas de acceso cuando sea posible.
- Evitar la exposición innecesaria de puertos.
- Realizar copias de seguridad de los datos persistentes.
- Revisar periódicamente los registros.
- No publicar credenciales en repositorios.
- Limitar los permisos de los usuarios.
- No exponer directamente el socket de Docker a Internet.

### Actualización del servicio

Antes de actualizar, se debe comprobar la compatibilidad de la nueva versión y realizar una copia de seguridad.

```bash
cd /root/stacks/portainer
docker compose pull
docker compose up -d
docker compose ps
```

El primer comando accede al proyecto.

El segundo descarga la imagen correspondiente a la etiqueta configurada.

El tercero recrea el contenedor cuando es necesario.

El último permite comprobar el estado del servicio después de la actualización.

## 12. Documentación oficial

- [Página oficial de Portainer](https://www.portainer.io/)
- [Documentación oficial de Portainer](https://docs.portainer.io/)
- [Repositorio oficial de Portainer](https://github.com/portainer/portainer)
- [Recuperación de contraseña](https://docs.portainer.io/advanced/reset-admin)
- [Documentación oficial de Docker](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

---

Documentación técnica de la infraestructura Sauron.

Elsa Pérez · 2.º ASIR

IES Politécnico Jesús Marín

Curso 2026-2027
