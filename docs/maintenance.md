# Mantenimiento y resolución de incidencias

## 1. Introducción

Este documento recoge los procedimientos de mantenimiento, supervisión y resolución de incidencias de la infraestructura de servicios informáticos Sauron.

La infraestructura está desplegada sobre un servidor VPS alojado en OVHcloud, utilizando Debian como sistema operativo, Docker como tecnología de contenerización y Nginx Proxy Manager como proxy inverso.

El mantenimiento permite garantizar la disponibilidad de los servicios, detectar problemas, reducir los riesgos de seguridad y facilitar la recuperación ante posibles fallos.

## 2. Objetivos del mantenimiento

- Garantizar la disponibilidad de los servicios.
- Detectar errores de funcionamiento.
- Supervisar los recursos del servidor.
- Mantener actualizado el sistema operativo.
- Administrar las imágenes y contenedores Docker.
- Proteger los datos persistentes.
- Realizar copias de seguridad.
- Comprobar la validez de los certificados SSL/TLS.
- Facilitar la resolución de incidencias.
- Mantener actualizada la documentación técnica.

## 3. Tipos de mantenimiento

| Tipo | Descripción |
|---|---|
| Preventivo | Actuaciones realizadas para evitar posibles fallos. |
| Correctivo | Actuaciones destinadas a solucionar incidencias existentes. |
| Predictivo | Supervisión de indicadores para anticipar posibles problemas. |
| Evolutivo | Incorporación de mejoras y nuevas funcionalidades. |

En la infraestructura Sauron se propone combinar estos tipos de mantenimiento para mejorar la estabilidad y seguridad de los servicios.

## 4. Arquitectura de mantenimiento

```mermaid
flowchart TD
    A[Administrador] --> B[Servidor VPS Sauron]
    B --> C[Debian]
    B --> D[Docker]
    D --> E[Portainer]
    D --> F[Uptime Kuma]
    D --> G[Nginx Proxy Manager]
    D --> H[osTicket]
    F --> I[Deteccion de incidencias]
    I --> J[Registro y seguimiento]
    H --> J
    J --> K[Resolucion]
    K --> L[Documentacion]
    L --> M[GitHub]
    M --> N[GitBook]
```

Uptime Kuma permite detectar problemas de disponibilidad, Portainer facilita la administración de los contenedores y osTicket permite registrar y gestionar las incidencias.

GitHub y GitBook permiten documentar las actuaciones realizadas y conservar un historial de modificaciones.

## 5. Comprobación del estado del servidor

### 5.1. Identificación del servidor

```bash
hostname
```

Muestra el nombre asignado al servidor.

En esta infraestructura, el servidor se identifica como Sauron.

### 5.2. Información del sistema operativo

```bash
cat /etc/os-release
```

Permite consultar la distribución Linux instalada y su versión.

### 5.3. Tiempo de funcionamiento

```bash
uptime
```

Muestra el tiempo que lleva encendido el servidor, el número de usuarios conectados y la carga media del sistema.

### 5.4. Consumo de memoria RAM

```bash
free -h
```

El parámetro `-h` muestra los valores en unidades fácilmente legibles.

Se debe prestar especial atención a la memoria disponible, ya que un consumo excesivo puede afectar al funcionamiento de los contenedores.

### 5.5. Espacio de almacenamiento

```bash
df -h
```

Permite comprobar el espacio utilizado y disponible en los sistemas de archivos.

La falta de espacio puede impedir el funcionamiento de las bases de datos, la creación de registros y la actualización de imágenes Docker.

### 5.6. Procesos del sistema

```bash
top
```

Muestra en tiempo real los procesos que se están ejecutando y su consumo de CPU y memoria.

Para salir de la herramienta se pulsa la tecla `q`.

### 5.7. Comprobación de servicios fallidos

```bash
systemctl --failed
```

Permite identificar servicios del sistema operativo que han presentado errores.

### 5.8. Comprobación de interfaces de red

```bash
ip -br addr
```

Muestra de forma resumida las interfaces de red y sus direcciones IP.

### 5.9. Comprobación de puertos

```bash
ss -tulpn
```

Permite consultar los puertos en escucha y los procesos asociados.

Significado de los parámetros:

- `-t`: conexiones TCP.
- `-u`: conexiones UDP.
- `-l`: sockets en escucha.
- `-p`: procesos asociados.
- `-n`: muestra valores numéricos.

Esta comprobación permite detectar servicios que están utilizando puertos inesperados.

## 6. Mantenimiento de Docker

### 6.1. Comprobar el servicio Docker

```bash
systemctl status docker
```

Permite comprobar si el motor Docker está activo.

El estado esperado es `active (running)`.

### 6.2. Consultar los contenedores activos

```bash
docker ps
```

Muestra los contenedores que se encuentran actualmente en ejecución.

### 6.3. Consultar todos los contenedores

```bash
docker ps -a
```

Incluye tanto los contenedores activos como los detenidos.

Resulta útil para identificar contenedores que han dejado de funcionar.

### 6.4. Consultar el consumo de recursos

```bash
docker stats --no-stream
```

Muestra el consumo de CPU, memoria y recursos de red de los contenedores activos.

El parámetro `--no-stream` realiza una única consulta en lugar de actualizar continuamente los resultados.

### 6.5. Consultar las imágenes disponibles

```bash
docker images
```

Muestra las imágenes almacenadas localmente en el servidor.

### 6.6. Consultar las redes Docker

```bash
docker network ls
```

Permite comprobar las redes virtuales existentes.

En Sauron, la red `proxy` facilita la comunicación entre Nginx Proxy Manager y los servicios conectados a ella.

### 6.7. Inspeccionar la red proxy

```bash
docker network inspect proxy
```

Muestra la configuración de la red y los contenedores conectados.

Esta comprobación resulta especialmente útil cuando el proxy inverso no puede comunicarse con una aplicación.

### 6.8. Consultar los volúmenes

```bash
docker volume ls
```

Muestra los volúmenes Docker existentes.

Los volúmenes permiten conservar los datos de las aplicaciones aunque sus contenedores sean eliminados o recreados.

### 6.9. Consultar el espacio ocupado por Docker

```bash
docker system df
```

Muestra el almacenamiento utilizado por imágenes, contenedores, volúmenes y caché de construcción.

### 6.10. Limpieza de imágenes

```bash
docker image prune
```

Permite eliminar imágenes sin etiqueta que no estén asociadas a contenedores.

Antes de realizar cualquier limpieza se debe comprobar qué recursos se necesitan conservar.

No se recomienda eliminar volúmenes de forma indiscriminada, ya que pueden contener bases de datos y configuraciones importantes.

## 7. Administración mediante Docker Compose

Docker Compose permite gestionar los servicios mediante archivos YAML que definen los contenedores, redes, volúmenes y variables de entorno.

### 7.1. Localizar los proyectos

```bash
docker compose ls -a
```

Muestra los proyectos Docker Compose conocidos, incluidos los detenidos.

También se pueden consultar los archivos de configuración almacenados en el directorio de stacks:

```bash
find /root/stacks -type f \( \
-name "docker-compose.yml" -o \
-name "docker-compose.yaml" -o \
-name "compose.yml" -o \
-name "compose.yaml" \)
```

Este comando presupone que los proyectos se encuentran bajo `/root/stacks`. Si se utiliza otra ubicación, se debe adaptar la ruta.

### 7.2. Comprobar el estado de un proyecto

Desde el directorio correspondiente:

```bash
docker compose ps -a
```

Muestra el estado de los contenedores pertenecientes al proyecto.

### 7.3. Iniciar un servicio

```bash
docker compose up -d
```

Crea o inicia los contenedores definidos en el archivo Compose.

El parámetro `-d` permite ejecutarlos en segundo plano.

### 7.4. Detener un servicio

```bash
docker compose stop
```

Detiene los contenedores sin eliminarlos.

### 7.5. Volver a iniciar un servicio

```bash
docker compose start
```

Inicia los contenedores previamente detenidos.

### 7.6. Reiniciar un servicio

```bash
docker compose restart
```

Reinicia los contenedores del proyecto.

Este procedimiento puede resultar útil ante errores temporales, aunque previamente se deben consultar los registros para identificar la causa de la incidencia.

### 7.7. Consultar los registros

```bash
docker compose logs --tail=100
```

Muestra las últimas 100 líneas de los registros del proyecto.

Para observar los registros en tiempo real:

```bash
docker compose logs -f
```

Se puede salir mediante `Ctrl + C` sin detener los contenedores.

### 7.8. Validar la configuración

```bash
docker compose config --quiet
```

Comprueba que el archivo Compose tiene una configuración válida.

Esta opción evita mostrar por pantalla la configuración completa, que podría contener información confidencial.

## 8. Monitorización mediante Uptime Kuma

Uptime Kuma permite supervisar la disponibilidad de los servicios desplegados en la infraestructura.

Acceso:

[https://kuma.asirsauron.es](https://kuma.asirsauron.es)

### 8.1. Indicadores de monitorización

| Indicador | Significado |
|---|---|
| UP | El servicio responde correctamente. |
| DOWN | El servicio no responde como se esperaba. |
| Pending | La comprobación está pendiente o esperando confirmación. |
| Response Time | Tiempo de respuesta del servicio. |
| Uptime | Porcentaje de disponibilidad durante un periodo. |

### 8.2. Procedimiento ante una alerta

1. Identificar el servicio afectado.
2. Consultar el historial del monitor.
3. Comprobar el acceso mediante el navegador.
4. Verificar la resolución DNS.
5. Comprobar el estado del contenedor.
6. Consultar los registros.
7. Aplicar la solución correspondiente.
8. Verificar que el servicio vuelve a estar disponible.
9. Documentar la incidencia.

### 8.3. Limitaciones de la monitorización

Uptime Kuma permite comprobar la disponibilidad de los servicios, pero no sustituye a una herramienta completa de monitorización de recursos.

Además, al encontrarse alojado en el mismo VPS, una caída completa del servidor podría afectar también al sistema de monitorización.

Como mejora futura se recomienda disponer de monitorización externa.

## 9. Mantenimiento de Nginx Proxy Manager

Nginx Proxy Manager centraliza el acceso a los servicios web mediante dominios y conexiones HTTPS.

### 9.1. Comprobar la resolución DNS

```bash
dig +short kuma.asirsauron.es
```

Permite consultar la dirección IP asociada al dominio.

Si la herramienta no está instalada:

```bash
apt install dnsutils
```

La dirección obtenida debe corresponder con el destino previsto en la configuración DNS.

### 9.2. Comprobar el acceso HTTPS

```bash
curl -I https://kuma.asirsauron.es
```

Permite consultar las cabeceras HTTP devueltas por el servicio.

### 9.3. Interpretación de códigos HTTP

| Código | Significado |
|---|---|
| 200 | Petición realizada correctamente. |
| 301 | Redirección permanente. |
| 302 | Redirección temporal. |
| 401 | Se requiere autenticación. |
| 403 | Acceso prohibido. |
| 404 | Recurso no encontrado. |
| 500 | Error interno del servidor. |
| 502 | Respuesta incorrecta del servicio de destino. |
| 503 | Servicio no disponible. |
| 504 | Tiempo de espera agotado. |

Una redirección o una respuesta de autenticación no implica necesariamente que el servicio esté averiado.

### 9.4. Comprobar los Proxy Hosts

Desde el panel de administración de Nginx Proxy Manager se debe revisar:

- Nombre de dominio configurado.
- Protocolo del servicio de destino.
- Nombre o dirección del contenedor.
- Puerto interno.
- Conectividad entre contenedores.
- Certificado SSL/TLS asociado.
- Configuración de WebSocket cuando sea necesaria.
- Restricciones de acceso.

### 9.5. Comprobar los certificados SSL/TLS

```bash
openssl s_client \
-connect kuma.asirsauron.es:443 \
-servername kuma.asirsauron.es \
</dev/null 2>/dev/null | openssl x509 -noout -dates
```

Este comando permite consultar las fechas de inicio y caducidad del certificado presentado por el servicio.

Nginx Proxy Manager facilita la renovación automática de los certificados de Let's Encrypt, siempre que se mantengan las condiciones necesarias para realizar la validación.

## 10. Actualización del sistema operativo

### 10.1. Actualizar los repositorios

```bash
apt update
```

Descarga la información actualizada de los paquetes disponibles.

### 10.2. Consultar las actualizaciones

```bash
apt list --upgradable
```

Muestra los paquetes que disponen de una versión más reciente.

### 10.3. Instalar las actualizaciones

```bash
apt upgrade
```

Instala las actualizaciones disponibles.

Antes de confirmar la operación se deben revisar los cambios propuestos.

Los comandos de administración del sistema deben ejecutarse como root o mediante `sudo`, según corresponda.

### 10.4. Reinicio del servidor

Cuando una actualización requiera reiniciar el sistema, se debe planificar una ventana de mantenimiento.

```bash
reboot
```

Este comando reinicia completamente el VPS, provocando una interrupción temporal de los servicios.

Después del reinicio se debe comprobar:

```bash
uptime
systemctl status docker
docker ps
systemctl --failed
```

También se debe verificar el acceso a las aplicaciones desde el navegador.

## 11. Actualización de contenedores Docker

La actualización de los contenedores permite incorporar correcciones de seguridad, mejoras y nuevas funcionalidades.

### 11.1. Comprobaciones previas

Antes de actualizar un servicio:

1. Consultar las notas de la nueva versión.
2. Comprobar la compatibilidad.
3. Realizar una copia de seguridad.
4. Registrar la versión actualmente instalada.
5. Planificar una posible interrupción.
6. Preparar un procedimiento de recuperación.

### 11.2. Descargar las imágenes

Desde el directorio del proyecto:

```bash
docker compose pull
```

Descarga las imágenes correspondientes a las etiquetas configuradas en el archivo Compose.

Si se utiliza una etiqueta de versión fija, puede ser necesario modificarla previamente para instalar una versión diferente.

### 11.3. Aplicar la actualización

```bash
docker compose up -d
```

Recrea los contenedores cuando detecta cambios en las imágenes o en la configuración.

### 11.4. Verificar el funcionamiento

```bash
docker compose ps
docker compose logs --tail=100
```

Finalmente, se debe comprobar el funcionamiento de la aplicación mediante el navegador y Uptime Kuma.

No se recomienda actualizar todos los servicios simultáneamente sin haber realizado previamente las comprobaciones necesarias.

## 12. Copias de seguridad

### 12.1. Importancia de las copias de seguridad

Las copias de seguridad permiten recuperar la infraestructura ante errores humanos, fallos del almacenamiento, actualizaciones incorrectas o pérdidas de información.

Se deben proteger especialmente:

- Archivos Docker Compose.
- Archivos de configuración.
- Variables de entorno.
- Volúmenes persistentes.
- Bases de datos.
- Certificados y configuración del proxy inverso.
- Documentación técnica.

### 12.2. Estrategia 3-2-1

Como buena práctica se propone aplicar la estrategia 3-2-1:

- Mantener tres copias de los datos.
- Utilizar dos soportes o sistemas de almacenamiento diferentes.
- Conservar una copia fuera del servidor principal.

```mermaid
flowchart TD
    A[Datos originales de Sauron] --> B[Copia local]
    A --> C[Copia externa]
    B --> D[Verificacion]
    C --> D
    D --> E[Prueba de restauracion]
```

### 12.3. Preparar un directorio de copias

```bash
mkdir -p /root/backups
chmod 700 /root/backups
```

El primer comando crea el directorio destinado a almacenar las copias.

El segundo restringe el acceso al propietario.

### 12.4. Copia de los archivos de configuración

```bash
tar \
--exclude='*/data' \
--exclude='*/db' \
-czf /root/backups/stacks-$(date +%F).tar.gz \
-C /root stacks
```

Este comando crea un archivo comprimido del directorio de stacks, excluyendo directorios llamados `data` y `db`.

Significado de los parámetros:

- `-c`: crea un archivo.
- `-z`: utiliza compresión gzip.
- `-f`: especifica el archivo de destino.
- `-C`: cambia al directorio indicado.
- `date +%F`: incorpora la fecha al nombre.

Las exclusiones deben adaptarse a la estructura real de los proyectos.

Esta copia no garantiza por sí sola la protección de todos los datos persistentes ni la consistencia de las bases de datos.

### 12.5. Comprobar la copia

```bash
ls -lh /root/backups
```

Permite consultar los archivos generados y su tamaño.

Para comprobar el contenido de una copia:

```bash
tar -tzf /root/backups/stacks-$(date +%F).tar.gz
```

### 12.6. Copias de bases de datos

Las bases de datos deben respaldarse utilizando las herramientas correspondientes a su motor.

En el caso de MySQL o MariaDB se pueden utilizar herramientas como `mysqldump` o `mariadb-dump`.

No se recomienda copiar directamente los archivos de una base de datos mientras se encuentra en funcionamiento sin utilizar un procedimiento que garantice su consistencia.

### 12.7. Copias de volúmenes Docker

Antes de realizar una copia de un volumen se debe identificar:

- El nombre del volumen.
- La aplicación que lo utiliza.
- El tipo de información almacenada.
- La necesidad de detener temporalmente el servicio.
- El procedimiento adecuado de restauración.

La copia debe realizarse siguiendo las recomendaciones de la aplicación correspondiente.

### 12.8. Almacenamiento externo

Las copias no deben conservarse únicamente dentro del VPS.

Se recomienda disponer de una copia externa cifrada y protegida mediante controles de acceso.

Los archivos `.env`, las contraseñas y las copias que contengan información confidencial no deben publicarse en GitHub.

## 13. Restauración de servicios

La restauración permite recuperar una aplicación después de una pérdida de información o un fallo grave.

### 13.1. Procedimiento general

1. Identificar el servicio afectado.
2. Determinar la causa del fallo.
3. Seleccionar una copia de seguridad válida.
4. Detener el servicio cuando sea necesario.
5. Recuperar los archivos de configuración.
6. Restaurar los datos persistentes.
7. Restaurar la base de datos si corresponde.
8. Iniciar nuevamente el servicio.
9. Comprobar su funcionamiento.
10. Registrar las actuaciones realizadas.

### 13.2. Verificar una copia antes de restaurar

```bash
tar -tzf /ruta/copia.tar.gz
```

Permite revisar los archivos incluidos antes de extraerlos.

Se recomienda realizar inicialmente la restauración en un directorio temporal para evitar sobrescribir información existente.

### 13.3. Verificación posterior

```bash
docker compose ps
docker compose logs --tail=100
```

Además de comprobar el estado de los contenedores, se debe verificar que la aplicación conserva sus datos y funcionalidades.

## 14. Resolución de incidencias

### 14.1. Procedimiento general de diagnóstico

```mermaid
flowchart TD
    A[Incidencia detectada] --> B[Identificar servicio]
    B --> C[Comprobar conectividad y DNS]
    C --> D[Comprobar contenedores]
    D --> E[Consultar registros]
    E --> F[Identificar causa]
    F --> G[Aplicar solucion]
    G --> H{Servicio recuperado?}
    H -->|Si| I[Verificar funcionamiento]
    H -->|No| E
    I --> J[Documentar incidencia]
    J --> K[Cerrar ticket]
```

### 14.2. El contenedor está detenido

Comprobar todos los contenedores:

```bash
docker ps -a
```

Consultar los registros:

```bash
docker logs --tail=100 NOMBRE_CONTENEDOR
```

Una vez identificada la causa, acceder al proyecto correspondiente e iniciar el servicio:

```bash
docker compose up -d
```

### 14.3. Error 502 Bad Gateway

Este error suele indicar que el proxy inverso no puede obtener una respuesta válida del servicio de destino.

Posibles causas:

- Contenedor detenido.
- Puerto interno incorrecto.
- Nombre del contenedor incorrecto.
- Contenedores conectados a redes diferentes.
- Aplicación todavía iniciándose.
- Protocolo de destino incorrecto.

Comprobaciones:

```bash
docker ps -a
docker network inspect proxy
```

También se debe revisar el Proxy Host correspondiente en Nginx Proxy Manager.

### 14.4. Error de resolución DNS

```bash
dig +short kuma.asirsauron.es
```

Se debe comprobar que el registro DNS existe y apunta al destino correcto.

Si se han realizado modificaciones recientemente, puede ser necesario esperar a que caduquen las entradas almacenadas en caché.

### 14.5. Certificado SSL caducado

Se debe acceder a Nginx Proxy Manager y comprobar:

- Estado del certificado.
- Fecha de caducidad.
- Configuración del dominio.
- Resolución DNS.
- Método de validación.
- Accesibilidad de los puertos necesarios.

Después se debe solicitar o renovar el certificado según corresponda.

### 14.6. Falta de espacio en disco

```bash
df -h
docker system df
```

Para localizar los directorios que ocupan más espacio:

```bash
du -h --max-depth=1 /var/lib/docker
```

Antes de eliminar información se debe comprobar su función y realizar una copia de seguridad cuando sea necesario.

### 14.7. Consumo excesivo de memoria

```bash
free -h
docker stats --no-stream
```

Estos comandos permiten identificar posibles problemas de consumo de recursos.

Se debe investigar qué aplicación está utilizando más memoria antes de reiniciar o modificar los servicios.

### 14.8. Problemas de conexión con la base de datos

Posibles causas:

- Base de datos detenida.
- Credenciales incorrectas.
- Variables de entorno incorrectas.
- Problemas de conectividad entre contenedores.
- Falta de espacio en disco.

Se deben consultar los registros de la aplicación y de la base de datos, evitando publicar información confidencial.

### 14.9. Tabla de incidencias frecuentes

| Incidencia | Comprobación inicial | Posible solución |
|---|---|---|
| Contenedor detenido | docker ps -a | Identificar el error e iniciar el servicio. |
| Error 502 | Redes y registros | Revisar el destino del proxy inverso. |
| Error DNS | dig | Revisar los registros DNS. |
| Certificado caducado | Nginx Proxy Manager | Revisar y renovar el certificado. |
| Disco lleno | df -h | Liberar espacio de forma controlada. |
| Memoria insuficiente | free -h | Identificar procesos y revisar recursos. |
| Base de datos inaccesible | Registros y redes | Revisar conectividad y configuración. |
| Servicio lento | docker stats | Investigar el consumo de recursos. |

## 15. Gestión de incidencias mediante osTicket

osTicket permite centralizar las incidencias detectadas durante la administración de la infraestructura.

Cada incidencia debe incluir:

- Identificador del ticket.
- Fecha de detección.
- Servicio afectado.
- Descripción del problema.
- Prioridad.
- Técnico responsable.
- Comprobaciones realizadas.
- Causa identificada.
- Solución aplicada.
- Resultado de la verificación.

### 15.1. Ejemplo de registro de incidencia

El siguiente caso es un ejemplo ilustrativo y no corresponde necesariamente a una incidencia real.

| Campo | Información |
|---|---|
| Identificador | INC-001 |
| Servicio | Uptime Kuma |
| Incidencia | Error 502 Bad Gateway |
| Prioridad | Alta |
| Diagnóstico | Contenedor detenido |
| Actuación | Consulta de registros e inicio del servicio |
| Verificación | Acceso HTTPS correcto |
| Estado | Resuelta |

### 15.2. Ciclo de vida de una incidencia

```mermaid
flowchart LR
    A[Abierta] --> B[Asignada]
    B --> C[En proceso]
    C --> D[Resuelta]
    D --> E[Verificada]
    E --> F[Cerrada]
```

La incidencia debe cerrarse después de comprobar que el servicio funciona correctamente.

## 16. Seguridad de la infraestructura

### 16.1. Acceso SSH

Se recomienda:

- Utilizar autenticación mediante claves SSH.
- Restringir los accesos administrativos.
- Evitar contraseñas débiles.
- Revisar los intentos de autenticación.
- Mantener actualizado el servidor SSH.

### 16.2. Comprobar los registros de SSH

```bash
journalctl -u ssh --since today
```

Permite consultar los registros del servicio SSH correspondientes al día actual.

### 16.3. Comprobar el cortafuegos

Si se utiliza UFW:

```bash
ufw status verbose
```

Si se utiliza nftables:

```bash
nft list ruleset
```

Se debe comprobar que únicamente se permiten las conexiones necesarias.

También se deben revisar los puertos publicados por Docker, ya que su configuración de red puede interactuar con las reglas del cortafuegos.

### 16.4. Protección de credenciales

No se deben publicar en GitHub:

- Contraseñas.
- Claves privadas SSH.
- Tokens de acceso.
- Archivos `.env` con valores reales.
- Credenciales de bases de datos.
- Copias de seguridad confidenciales.

Se recomienda utilizar archivos `.env.example` con valores ficticios para documentar las variables necesarias.

### 16.5. Protección de interfaces administrativas

Las interfaces administrativas deben disponer de mecanismos de autenticación y controles de acceso adecuados.

Especialmente:

- Portainer.
- Nginx Proxy Manager.
- Panel administrativo de osTicket.
- Administración de Uptime Kuma.

Se debe evitar exponer innecesariamente los puertos internos de estas aplicaciones.

## 17. Plan de mantenimiento preventivo

La siguiente planificación constituye una propuesta de mantenimiento para la infraestructura.

| Frecuencia | Tarea | Herramienta |
|---|---|---|
| Diaria | Comprobar disponibilidad | Uptime Kuma |
| Diaria | Revisar incidencias abiertas | osTicket |
| Diaria | Comprobar contenedores | Portainer / Docker |
| Semanal | Revisar almacenamiento | df -h |
| Semanal | Revisar memoria y CPU | free / docker stats |
| Semanal | Consultar registros | Docker logs |
| Semanal | Comprobar actualizaciones | APT / Docker |
| Diaria o según criticidad | Copias de datos | Herramientas de backup |
| Mensual | Revisar certificados | Nginx Proxy Manager |
| Mensual | Revisar seguridad | SSH / Firewall |
| Mensual | Probar restauraciones | Copias de seguridad |
| Tras cada cambio | Actualizar documentación | GitHub / GitBook |

## 18. Lista de comprobación

### Comprobaciones del servidor

- [ ] El VPS responde correctamente.
- [ ] El sistema operativo funciona correctamente.
- [ ] Existe espacio de almacenamiento suficiente.
- [ ] Existe memoria disponible.
- [ ] No hay servicios críticos fallidos.

### Comprobaciones de Docker

- [ ] Docker está activo.
- [ ] Los contenedores necesarios están en ejecución.
- [ ] Las redes están correctamente configuradas.
- [ ] Los volúmenes persistentes están disponibles.
- [ ] No existen errores críticos en los registros.

### Comprobaciones de servicios

- [ ] Uptime Kuma funciona correctamente.
- [ ] Portainer funciona correctamente.
- [ ] Nginx Proxy Manager funciona correctamente.
- [ ] osTicket funciona correctamente.
- [ ] Los dominios resuelven correctamente.
- [ ] Los certificados SSL/TLS son válidos.

### Comprobaciones de seguridad

- [ ] Los accesos administrativos están protegidos.
- [ ] No existen puertos innecesariamente expuestos.
- [ ] Las credenciales se almacenan de forma segura.
- [ ] Las copias de seguridad están actualizadas.
- [ ] Se ha comprobado la posibilidad de restauración.

## 19. Mantenimiento de la documentación

La documentación de Sauron se gestiona mediante la metodología Docs as Code.

Los documentos se redactan utilizando Markdown y se almacenan en GitHub.

Mediante Git Sync, los cambios se sincronizan con GitBook, facilitando su publicación como documentación técnica.

```mermaid
flowchart LR
    A[Modificacion de infraestructura] --> B[Actualizar Markdown]
    B --> C[Commit en GitHub]
    C --> D[Git Sync]
    D --> E[Publicacion en GitBook]
    E --> F[Verificacion]
```

Cada modificación importante de la infraestructura debe quedar reflejada en la documentación correspondiente.

Esto permite conservar un historial de cambios y facilita la administración futura del proyecto.

## 20. Registro de mantenimiento

Se propone utilizar una tabla como la siguiente para registrar las actuaciones realizadas.

| Fecha | Servicio | Actuación | Resultado | Responsable |
|---|---|---|---|---|
| Pendiente | VPS Sauron | Revisión general | Pendiente | Administrador |
| Pendiente | Docker | Revisión de contenedores | Pendiente | Administrador |
| Pendiente | Nginx Proxy Manager | Revisión de certificados | Pendiente | Administrador |
| Pendiente | Copias de seguridad | Prueba de restauración | Pendiente | Administrador |

Esta tabla deberá actualizarse conforme se realicen las tareas de mantenimiento.

## 21. Documentación relacionada

- [Arquitectura de la infraestructura](architecture.md)
- [Guía de despliegue](deployment.md)
- [Manual de Uptime Kuma](services/uptime-kuma.md)
- [Manual de Portainer](services/portainer.md)
- [Manual de Nginx Proxy Manager](services/nginx-proxy-manager.md)
- [Manual de osTicket](services/osticket.md)

## 22. Documentación oficial

- [Debian](https://www.debian.org/doc/)
- [Docker](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Portainer](https://docs.portainer.io/)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [osTicket](https://docs.osticket.com/)
- [Let's Encrypt](https://letsencrypt.org/docs/)
- [GitHub](https://docs.github.com/)
- [GitBook](https://gitbook.com/docs)

## 23. Conclusión

El mantenimiento de la infraestructura Sauron constituye una parte fundamental de su administración.

La combinación de Docker, Portainer, Uptime Kuma, Nginx Proxy Manager y osTicket permite disponer de herramientas para la gestión de contenedores, monitorización, acceso seguro y resolución de incidencias.

La aplicación de procedimientos de mantenimiento preventivo, copias de seguridad y controles de seguridad contribuye a mejorar la disponibilidad y fiabilidad de los servicios.

Finalmente, la metodología Docs as Code permite mantener la documentación organizada, versionada y accesible, facilitando la evolución y administración de la infraestructura.

## 24. Mantenimiento de Wiki.js

### 24.1. Comprobación del servicio

Wiki.js se encuentra desplegado mediante Docker Compose en el VPS Sauron, utilizando PostgreSQL como base de datos.

```bash
cd /root/stacks/wikijs
docker compose ps
docker compose logs --tail=50
```

### 24.2. Reinicio del servicio

```bash
cd /root/stacks/wikijs
docker compose restart
```

### 24.3. Elementos que deben protegerse

- Archivo compose.yaml.
- Variables de entorno y credenciales.
- Base de datos PostgreSQL.
- Volumen wikijs_db_data.
- Volumen de contenido montado en /wiki/data/content.
- Configuración del proxy inverso.

### 24.4. Comprobación del acceso HTTPS

```bash
curl -I https://wiki.asirsauron.com
```

## 25. Mantenimiento de BookStack

### 25.1. Comprobación del servicio

```bash
cd /root/stacks/bookstack
docker compose ps
docker compose logs --tail=50
```

### 25.2. Reinicio del servicio

```bash
cd /root/stacks/bookstack
docker compose restart
```

### 25.3. Elementos que deben protegerse

- Archivo docker-compose.yml.
- Variables de entorno y credenciales.
- Clave APP_KEY de la aplicación.
- Base de datos MariaDB 11.4.
- Volumen bookstack_bookstack_config.
- Volumen bookstack_bookstack_db.
- Configuración del proxy inverso.

### 25.4. Comprobación del acceso HTTPS

```bash
curl -I https://bookstack.asirsauron.com
```

### 25.5. Revisión de permisos

Se debe comprobar periódicamente que los usuarios invitados únicamente disponen de permisos de lectura sobre el contenido autorizado.

Las operaciones de creación, edición, eliminación y administración deben permanecer restringidas a usuarios autorizados.

## 26. Mantenimiento de las bases de datos

La infraestructura utiliza PostgreSQL y MariaDB para almacenar la información de diferentes aplicaciones.

| Aplicación | Base de datos | Versión |
|---|---|---|
| Wiki.js | PostgreSQL | 16 Alpine |
| BookStack | MariaDB | 11.4 |
| osTicket | MariaDB | 11.4 |
| Nextcloud | PostgreSQL | 17 |

### 26.1. Comprobación de los contenedores

```bash
docker logs --tail=50 wikijs-wikijs-db-1
docker logs --tail=50 bookstack-bookstack-db-1
docker logs --tail=50 osticket-db-1
docker logs --tail=50 nextcloud-db-1
```

### 26.2. Copias de seguridad

Para realizar copias consistentes de las bases de datos se recomienda utilizar las herramientas propias de cada motor:

- PostgreSQL: pg_dump y pg_dumpall.
- MariaDB: mariadb-dump.

Las copias deben almacenarse en una ubicación protegida y, preferiblemente, externa al VPS.

Las credenciales utilizadas para realizar las copias no deben publicarse en GitHub ni GitBook.

## 27. Protección de los datos persistentes

### 27.1. Inventario de volúmenes

```bash
docker volume ls
docker system df -v
```

### 27.2. Volúmenes identificados en Sauron

| Volumen | Servicio |
|---|---|
| wikijs_db_data | Wiki.js |
| bookstack_bookstack_config | BookStack |
| bookstack_bookstack_db | MariaDB de BookStack |
| osticket_mariadb_data | MariaDB de osTicket |
| osticket_osticket_data | osTicket |
| nextcloud_nextcloud_data | Nextcloud |
| nextcloud_postgres_data | PostgreSQL de Nextcloud |
| portainer_portainer_data | Portainer |
| uptime-kuma_uptime_data | Uptime Kuma |
| p8-duplicati_configuracion | Duplicati |

Wiki.js dispone adicionalmente de un volumen anónimo destinado al almacenamiento de contenido.

### 27.3. Precauciones

No deben eliminarse volúmenes sin comprobar previamente su contenido y su relación con los servicios instalados.

Especialmente, debe evitarse ejecutar docker compose down -v o docker volume prune sin una revisión previa y una copia de seguridad.

## 28. Actualización controlada de los servicios

Antes de actualizar un servicio se recomienda:

1. Consultar las novedades de la versión.
2. Comprobar la compatibilidad con la base de datos.
3. Realizar una copia de seguridad.
4. Conservar la configuración original.
5. Descargar la imagen correspondiente.
6. Recrear los contenedores.
7. Comprobar los registros.
8. Verificar el funcionamiento desde el navegador.

Ejemplo de actualización de un stack:

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=50
```

Este procedimiento debe ejecutarse desde el directorio correspondiente al servicio y únicamente después de realizar las comprobaciones previas.

## 29. Comprobación de certificados HTTPS

Nginx Proxy Manager centraliza el acceso HTTPS a los servicios conectados a la red proxy.

### 29.1. Verificación de Wiki.js y BookStack

```bash
curl -I https://wiki.asirsauron.com
curl -I https://bookstack.asirsauron.com
```

### 29.2. Comprobación de caducidad

```bash
echo | openssl s_client -connect wiki.asirsauron.com:443 -servername wiki.asirsauron.com 2>/dev/null | openssl x509 -noout -dates
```

```bash
echo | openssl s_client -connect bookstack.asirsauron.com:443 -servername bookstack.asirsauron.com 2>/dev/null | openssl x509 -noout -dates
```

También debe comprobarse el estado de los certificados desde el apartado SSL Certificates de Nginx Proxy Manager.

## 30. Plan de mantenimiento preventivo

| Frecuencia recomendada | Tarea |
|---|---|
| Diaria | Comprobar la disponibilidad de los servicios |
| Diaria | Revisar las alertas de Uptime Kuma |
| Diaria | Comprobar el resultado de las copias programadas |
| Semanal | Revisar los registros de Docker |
| Semanal | Comprobar el espacio disponible |
| Semanal | Revisar las incidencias de osTicket |
| Mensual | Revisar las actualizaciones disponibles |
| Mensual | Comprobar los certificados HTTPS |
| Mensual | Revisar usuarios y permisos |
| Mensual | Realizar una prueba de restauración en un entorno aislado |
| Tras cada cambio | Actualizar GitHub y GitBook |

## 31. Recuperación ante incidencias

En caso de fallo de un servicio se recomienda seguir el siguiente procedimiento:

```mermaid
flowchart TD
    A[Incidencia detectada] --> B[Comprobar contenedores]
    B --> C[Revisar registros]
    C --> D[Comprobar redes y almacenamiento]
    D --> E[Identificar la causa]
    E --> F[Aplicar solucion]
    F --> G[Verificar funcionamiento]
    G --> H{Servicio recuperado}
    H -->|Si| I[Documentar incidencia]
    H -->|No| J[Evaluar restauracion]
    J --> G
```

La restauración debe realizarse utilizando copias previamente verificadas y evitando sobrescribir información válida sin autorización.

## 32. Comprobación general de Sauron

Los siguientes comandos permiten consultar el estado general de la infraestructura:

```bash
docker compose ls
docker ps
docker stats --no-stream
docker network ls
docker volume ls
docker system df
df -h
free -h
uptime
```

Estos comandos son de consulta y no modifican la configuración del servidor.

## 33. Documentación relacionada

- [Manual de Wiki.js](services/wikijs.md)
- [Manual de BookStack](services/bookstack.md)
- [Guía de despliegue](deployment.md)
- [Arquitectura de la infraestructura](architecture.md)
- [Documentación oficial de Wiki.js](https://docs.requarks.io/)
- [Documentación oficial de BookStack](https://www.bookstackapp.com/docs/)
- [Documentación oficial de PostgreSQL](https://www.postgresql.org/docs/)
- [Documentación oficial de MariaDB](https://mariadb.com/kb/en/)
- [ChatGPT](https://chatgpt.com/)

## 34. Conclusión de la actualización

La incorporación de Wiki.js y BookStack amplía los servicios de documentación de la infraestructura Sauron.

El mantenimiento preventivo, la protección de los datos persistentes, las copias de seguridad y la revisión de los permisos contribuyen a garantizar la disponibilidad, integridad y seguridad de los servicios.

La documentación se mantiene mediante GitHub y GitBook, aplicando la metodología Docs as Code.

Actualización del inventario y de los procedimientos: 1 de diciembre de 2026.
