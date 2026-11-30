
# osTicket

## 1. Descripción del servicio

osTicket es una aplicación de código abierto destinada a la gestión de incidencias, solicitudes de asistencia y soporte técnico mediante un sistema de tickets.

En la infraestructura Sauron se utiliza como herramienta de gestión de incidencias informáticas, permitiendo centralizar las solicitudes de los usuarios, realizar un seguimiento de los problemas y organizar las tareas del personal técnico.

La aplicación dispone de dos interfaces diferenciadas:

- Portal de clientes: permite crear incidencias y consultar su estado.
- Panel de administración y agentes: permite gestionar, asignar y resolver las incidencias recibidas.

## 2. Objetivos del servicio

- Centralizar las incidencias informáticas.
- Facilitar la comunicación entre usuarios y técnicos.
- Registrar las solicitudes de soporte.
- Clasificar las incidencias según su prioridad.
- Asignar tareas al personal técnico.
- Mantener un historial de las actuaciones realizadas.
- Mejorar la organización del servicio de soporte.
- Facilitar el seguimiento y la resolución de problemas.

## 3. Ficha técnica

| Parámetro | Configuración |
|---|---|
| Servicio | osTicket |
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Despliegue | Docker Compose |
| Tipo de aplicación | Gestión de incidencias |
| Base de datos | Compatible con MySQL/MariaDB |
| Proxy inverso | Nginx Proxy Manager |
| Dominio base | asirsauron.es |
| Certificados | Let's Encrypt |
| Protocolo de acceso | HTTPS |
| Interfaz | Aplicación web |
| Portal de clientes | Subdominio específico |
| Panel de administración | Subdominio específico |

Los nombres exactos de los contenedores, los puertos internos, la imagen de Docker y los volúmenes deben contrastarse con la configuración del servidor.

## 4. Concepto de sistema de tickets

Un ticket es un registro que contiene la información relacionada con una incidencia o solicitud de asistencia.

Cada ticket dispone de un identificador que permite localizarlo y realizar un seguimiento desde su creación hasta su resolución.

Entre los datos que puede contener se encuentran:

- Número de ticket.
- Nombre del solicitante.
- Correo electrónico.
- Asunto.
- Descripción del problema.
- Fecha de creación.
- Prioridad.
- Departamento responsable.
- Agente asignado.
- Estado.
- Historial de respuestas.

### Ciclo de vida de una incidencia

```mermaid
flowchart TD
    A[Usuario detecta un problema] --> B[Creación del ticket]
    B --> C[Recepción de la incidencia]
    C --> D[Clasificación y prioridad]
    D --> E[Asignación a un técnico]
    E --> F[Investigación del problema]
    F --> G[Propuesta de solución]
    G --> H{Problema resuelto}
    H -->|No| F
    H -->|Sí| I[Cierre del ticket]
    I --> J[Registro histórico]
```

Este procedimiento permite mantener un registro organizado de las actuaciones realizadas y evitar que las solicitudes de asistencia se pierdan.

## 5. Arquitectura del servicio

```mermaid
flowchart TD
    A[Cliente] --> C[Internet]
    B[Administrador o agente] --> C
    C --> D[DNS]
    D --> E[Nginx Proxy Manager]

    subgraph Sauron[VPS Sauron]
        E -->|Portal de clientes| F[osTicket]
        E -->|Panel de administración| F
        F --> G[Base de datos]
        G --> H[Almacenamiento persistente]
    end

    I[Let's Encrypt] -. Certificados SSL .-> E
    F -. Notificaciones .-> J[Servidor de correo SMTP]
```

El usuario accede mediante un navegador web utilizando el dominio correspondiente.

El sistema DNS permite localizar el servidor Sauron.

Nginx Proxy Manager recibe las peticiones y las dirige hacia la aplicación osTicket.

La aplicación consulta la base de datos para recuperar la información de los usuarios, las incidencias y la configuración del sistema.

El almacenamiento persistente permite conservar los datos aunque los contenedores se detengan o se vuelvan a crear.

El servidor SMTP permite enviar notificaciones por correo electrónico cuando se encuentra correctamente configurado.

## 6. Administración mediante Docker Compose

Docker Compose permite gestionar los componentes de osTicket de manera conjunta mediante un archivo de configuración YAML.

### Localizar los contenedores

```bash
docker ps -a
```

Este comando muestra los contenedores existentes, incluyendo aquellos que se encuentran detenidos.

Para filtrar los resultados:

```bash
docker ps -a --format "{{.Names}}\t{{.Image}}\t{{.Status}}" | grep -Ei 'osticket|mysql|mariadb'
```

### Localizar el directorio del proyecto

```bash
docker compose ls -a
```

Este comando muestra los proyectos administrados mediante Docker Compose.

También permite identificar la ubicación de sus archivos de configuración.

Otra posibilidad consiste en buscar el archivo de configuración:

```bash
find /root/stacks -iname '*compose*.yml' -o -iname '*compose*.yaml'
```

Una vez localizado el proyecto de osTicket, se debe acceder a su directorio antes de ejecutar los siguientes comandos.

### Comprobar el estado del servicio

```bash
docker compose ps
```

Permite comprobar el estado de los contenedores asociados al proyecto.

### Iniciar el servicio

```bash
docker compose up -d
```

El parámetro `-d` permite ejecutar los contenedores en segundo plano.

### Detener el servicio

```bash
docker compose stop
```

Detiene los contenedores sin eliminarlos.

### Volver a iniciar el servicio

```bash
docker compose start
```

Inicia los contenedores previamente detenidos.

### Reiniciar el servicio

```bash
docker compose restart
```

Reinicia los contenedores del proyecto.

Durante esta operación puede producirse una interrupción temporal del servicio.

### Consultar los registros

```bash
docker compose logs --tail=100
```

Muestra las últimas 100 líneas de los registros de los servicios.

Para visualizar los registros en tiempo real:

```bash
docker compose logs -f
```

Para finalizar la visualización se utiliza `Ctrl + C`.

### Validar el archivo de configuración

```bash
docker compose config --quiet
```

Comprueba que la configuración de Docker Compose es válida sin mostrar las variables de entorno resueltas.

## 7. Configuración de Docker Compose

El despliegue de osTicket requiere una aplicación web y un sistema gestor de bases de datos compatible.

La configuración de Docker Compose permite definir:

- Imagen de la aplicación.
- Imagen de la base de datos.
- Variables de entorno.
- Redes Docker.
- Volúmenes persistentes.
- Dependencias entre servicios.
- Política de reinicio.
- Configuración de conectividad.

### Variables de entorno

Las variables de entorno permiten proporcionar parámetros de configuración a los contenedores.

Dependiendo de la imagen utilizada, pueden incluir:

| Parámetro | Función |
|---|---|
| Usuario de base de datos | Identifica al usuario utilizado por la aplicación |
| Contraseña de base de datos | Permite autenticar la conexión |
| Nombre de base de datos | Identifica la base de datos de osTicket |
| Servidor de base de datos | Indica dónde se encuentra el gestor de base de datos |
| INSTALL_EMAIL | Correo asociado al proceso de instalación, según la imagen |
| ADMIN_EMAIL | Correo del administrador, según la imagen |

Los nombres y funciones exactos de estas variables dependen de la imagen Docker utilizada.

Los valores sensibles deben almacenarse de manera segura y no deben publicarse en GitHub ni en GitBook.

### Archivo .env

El archivo `.env` permite almacenar variables de entorno utilizadas por Docker Compose.

Se recomienda excluirlo del control de versiones mediante un archivo `.gitignore`.

```gitignore
.env
.env.*
!.env.example
```

El archivo `.env.example` puede utilizarse para documentar las variables necesarias sin incluir contraseñas reales.

## 8. Base de datos

La base de datos almacena la información necesaria para el funcionamiento de osTicket.

Entre los datos almacenados se encuentran:

- Usuarios.
- Agentes.
- Departamentos.
- Tickets.
- Respuestas.
- Configuración.
- Historial de incidencias.
- Información de autenticación.

La aplicación debe utilizar un usuario de base de datos con los permisos necesarios para su funcionamiento, evitando utilizar una cuenta administrativa global cuando no sea necesario.

### Comprobar la comunicación con la base de datos

```bash
docker compose ps
```

Este comando permite comprobar si los servicios asociados a la aplicación y la base de datos están ejecutándose.

Para consultar posibles errores:

```bash
docker compose logs --tail=100
```

Los errores de conexión pueden deberse a credenciales incorrectas, problemas de red, nombres de servicio incorrectos o a que la base de datos todavía no se encuentra disponible.

## 9. Almacenamiento persistente

Los contenedores Docker pueden eliminarse y volver a crearse.

Por este motivo, es necesario utilizar almacenamiento persistente para conservar la información de osTicket.

### Consultar los volúmenes

```bash
docker volume ls
```

Muestra los volúmenes Docker existentes.

### Inspeccionar un volumen

```bash
docker volume inspect NOMBRE_DEL_VOLUMEN
```

Se debe sustituir `NOMBRE_DEL_VOLUMEN` por el nombre real del volumen.

El comando permite consultar información sobre su ubicación y configuración.

No se deben eliminar los volúmenes asociados a osTicket sin disponer de una copia de seguridad.

En particular, debe evitarse ejecutar:

```bash
docker compose down -v
```

El parámetro `-v` puede eliminar los volúmenes administrados por el proyecto y provocar la pérdida de información.

## 10. Configuración del proxy inverso

Nginx Proxy Manager permite publicar osTicket mediante nombres de dominio y conexiones HTTPS.

### Configuración DNS

Los subdominios utilizados para el portal de clientes y el panel de administración deben resolver hacia la dirección IP pública del VPS Sauron.

Esta configuración se realiza mediante los registros DNS del proveedor del dominio.

### Configuración del Proxy Host

Desde Nginx Proxy Manager:

1. Acceder al panel de administración.
2. Seleccionar Hosts.
3. Seleccionar Proxy Hosts.
4. Pulsar Add Proxy Host.
5. Introducir el nombre del dominio.
6. Seleccionar el esquema utilizado por el servicio interno.
7. Introducir el nombre o dirección del contenedor.
8. Indicar el puerto interno de la aplicación.
9. Guardar la configuración.

El nombre del contenedor debe ser accesible desde la red utilizada por Nginx Proxy Manager.

### Configuración HTTPS

Desde la pestaña SSL del Proxy Host:

1. Solicitar o seleccionar un certificado válido.
2. Utilizar un certificado de Let's Encrypt.
3. Activar Force SSL cuando HTTPS funcione correctamente.
4. Guardar los cambios.
5. Comprobar el acceso mediante el navegador.

HTTPS permite cifrar las comunicaciones entre el usuario y el proxy inverso.

### Separación de interfaces

En Sauron se utilizan subdominios diferenciados para facilitar el acceso al portal de clientes y al panel de administración.

Habitualmente, osTicket utiliza la ruta `/scp/` para el acceso de agentes y administradores.

La utilización de dos subdominios no constituye por sí misma una medida de control de acceso.

Es necesario mantener la autenticación y aplicar restricciones adicionales cuando corresponda.

## 11. Portal de clientes

El portal de clientes permite a los usuarios solicitar asistencia técnica sin acceder a las herramientas internas de administración.

### Crear una incidencia

1. Acceder al portal de clientes.
2. Seleccionar la opción de abrir un nuevo ticket.
3. Introducir los datos de contacto.
4. Seleccionar el tema de ayuda correspondiente.
5. Introducir un asunto descriptivo.
6. Explicar detalladamente el problema.
7. Adjuntar archivos si resulta necesario.
8. Enviar la solicitud.

Una vez creado el ticket, el sistema registra la incidencia y permite realizar su seguimiento.

### Ejemplo de incidencia

| Campo | Ejemplo |
|---|---|
| Asunto | No puedo acceder a Uptime Kuma |
| Categoría | Servicios web |
| Descripción | El navegador muestra un error al acceder al servicio |
| Servicio afectado | Uptime Kuma |
| Prioridad orientativa | Media |

Una descripción detallada facilita el diagnóstico y reduce el tiempo necesario para resolver la incidencia.

### Consultar una incidencia

El usuario puede consultar el estado de sus solicitudes mediante las opciones disponibles en el portal.

Dependiendo de la configuración, puede ser necesario iniciar sesión o utilizar los datos de identificación del ticket.

## 12. Panel de administración y agentes

El panel de administración permite gestionar la configuración general de osTicket.

El panel de agentes permite gestionar las incidencias y realizar las tareas de soporte técnico.

### Diferencia entre administrador y agente

| Perfil | Función |
|---|---|
| Administrador | Configura y administra el sistema |
| Agente | Gestiona y resuelve incidencias |
| Cliente | Crea y consulta solicitudes de soporte |

### Funciones del administrador

- Crear departamentos.
- Configurar agentes.
- Gestionar roles y permisos.
- Configurar temas de ayuda.
- Configurar cuentas de correo.
- Establecer acuerdos de nivel de servicio.
- Administrar las opciones generales.

### Funciones del agente

- Consultar tickets.
- Asignar incidencias.
- Responder a los usuarios.
- Añadir notas internas.
- Modificar prioridades.
- Transferir incidencias.
- Cerrar tickets.

## 13. Gestión de departamentos

Los departamentos permiten organizar las incidencias según el área responsable de resolverlas.

Una posible organización para la infraestructura Sauron es la siguiente:

| Departamento | Responsabilidad |
|---|---|
| Sistemas | Administración del VPS y sistema operativo |
| Redes | Conectividad, DNS y comunicaciones |
| Servicios web | Apache, Nginx y aplicaciones web |
| Contenedores | Docker, Docker Compose y Portainer |
| Seguridad | Certificados, accesos e incidencias de seguridad |
| Soporte general | Consultas y solicitudes de usuarios |

Esta clasificación constituye una propuesta de organización y puede adaptarse a las necesidades del proyecto.

### Crear un departamento

1. Acceder al panel de administración.
2. Seleccionar la sección de agentes.
3. Acceder a Departments.
4. Seleccionar la opción de crear un departamento.
5. Introducir su nombre.
6. Configurar los permisos y opciones correspondientes.
7. Guardar los cambios.

## 14. Gestión de agentes

Los agentes son los usuarios encargados de atender las solicitudes de soporte.

Cada agente puede pertenecer a un departamento y disponer de permisos específicos.

### Crear un agente

1. Acceder al panel de administración.
2. Seleccionar Agents.
3. Seleccionar Add New Agent.
4. Introducir los datos del agente.
5. Asignar el departamento correspondiente.
6. Configurar su rol y permisos.
7. Guardar los cambios.

Se recomienda aplicar el principio de mínimo privilegio, proporcionando únicamente los permisos necesarios para realizar las tareas asignadas.

## 15. Temas de ayuda

Los temas de ayuda permiten clasificar las solicitudes de soporte desde el momento de su creación.

Ejemplos de temas de ayuda para Sauron:

- Problemas de acceso.
- Incidencias de conectividad.
- Fallos de servicios web.
- Problemas con contenedores Docker.
- Errores de certificados SSL.
- Solicitudes de mantenimiento.
- Consultas generales.

Los temas de ayuda pueden asociarse a departamentos, prioridades y otras opciones de gestión.

## 16. Prioridades de las incidencias

La prioridad permite determinar la importancia de una incidencia y organizar el orden de atención.

| Prioridad | Descripción | Ejemplo |
|---|---|---|
| Baja | Problema de impacto reducido | Consulta sobre documentación |
| Normal | Incidencia que afecta parcialmente al servicio | Error de configuración |
| Alta | Problema que afecta significativamente al funcionamiento | Servicio web inaccesible |
| Urgente | Incidencia crítica | Caída general del VPS |

La prioridad debe establecerse teniendo en cuenta el impacto y la urgencia de cada problema.

## 17. Estados de los tickets

Los estados permiten identificar la situación en la que se encuentra una incidencia.

Entre los estados habituales o configurables se encuentran:

| Estado | Significado |
|---|---|
| Abierto | Incidencia pendiente de resolución |
| En progreso | Incidencia en proceso de investigación |
| Pendiente | Incidencia a la espera de información |
| Resuelto | Se ha aplicado una solución |
| Cerrado | Se ha finalizado la gestión |

La disponibilidad y denominación de estos estados depende de la configuración de osTicket.

## 18. Acuerdos de nivel de servicio

Un SLA (Service Level Agreement) es un acuerdo de nivel de servicio que establece los compromisos de atención y resolución de incidencias.

Permite definir plazos y detectar tickets que han superado el tiempo establecido.

### Ejemplo de planificación

| Prioridad | Tiempo objetivo de atención |
|---|---|
| Baja | 48 horas |
| Normal | 24 horas |
| Alta | 8 horas |
| Urgente | 2 horas |

Estos tiempos son orientativos y representan una propuesta para la infraestructura Sauron.

No corresponden necesariamente a los SLA configurados actualmente.

## 19. Gestión del correo electrónico

osTicket permite utilizar el correo electrónico para comunicar información relacionada con las incidencias.

Entre sus funcionalidades se encuentran:

- Confirmación de creación de tickets.
- Avisos a los agentes.
- Notificaciones de respuestas.
- Comunicación con los clientes.
- Avisos de cambios en las incidencias.

### Protocolo SMTP

SMTP (Simple Mail Transfer Protocol) es el protocolo utilizado para enviar mensajes de correo electrónico.

Para configurar el envío de notificaciones se necesita conocer:

- Servidor SMTP.
- Puerto.
- Usuario.
- Método de autenticación.
- Contraseña o credencial de aplicación.
- Tipo de cifrado.

### Puertos habituales

| Puerto | Uso habitual |
|---|---|
| 25 | Transferencia SMTP entre servidores |
| 465 | SMTP con TLS implícito |
| 587 | Envío autenticado, normalmente con STARTTLS |

La configuración concreta depende del proveedor de correo electrónico.

### Comprobación del correo

Después de configurar el servidor SMTP, se debe realizar una prueba de envío.

Si el correo no llega, se recomienda comprobar:

- Dirección de correo del destinatario.
- Credenciales SMTP.
- Puerto y cifrado.
- Restricciones del proveedor.
- Carpeta de correo no deseado.
- Registros de errores.
- Conectividad desde el servidor.

La recepción automática de correos para convertirlos en tickets requiere una configuración adicional, normalmente mediante IMAP, POP3 u otros mecanismos compatibles.

## 20. Ejemplo práctico de gestión de una incidencia

### Incidencia: Uptime Kuma no responde

Un usuario comunica que no puede acceder al servicio de monitorización.

### Recepción

El usuario crea un ticket indicando el servicio afectado y el mensaje de error.

### Clasificación

El agente clasifica la incidencia dentro del departamento responsable de los servicios web o contenedores.

### Investigación

El técnico accede al VPS Sauron y comprueba los contenedores.

```bash
docker ps -a
```

Después consulta los registros del servicio afectado.

```bash
docker logs --tail=100 NOMBRE_DEL_CONTENEDOR
```

También comprueba la respuesta HTTP del servicio.

```bash
curl -I https://kuma.asirsauron.es
```

Si el servicio responde correctamente, se debe revisar si el problema se encuentra en el navegador, el DNS, el proxy inverso o la conexión del usuario.

### Resolución

Una vez identificada la causa, el técnico aplica la solución correspondiente.

### Comunicación

El agente responde al usuario explicando las actuaciones realizadas.

### Cierre

Después de comprobar que el servicio vuelve a funcionar, se procede al cierre de la incidencia.

El ticket queda registrado como evidencia de las actuaciones realizadas.

## 21. Monitorización mediante Uptime Kuma

osTicket puede supervisarse mediante Uptime Kuma para detectar interrupciones del servicio.

### Crear un monitor

1. Acceder a Uptime Kuma.
2. Seleccionar Add New Monitor.
3. Elegir el tipo HTTP(s).
4. Introducir un nombre identificativo.
5. Introducir la URL del portal de osTicket.
6. Configurar el intervalo de comprobación.
7. Guardar el monitor.

Se pueden crear monitores diferenciados para el portal de clientes y el panel de administración.

### Interpretación de resultados

| Estado | Significado |
|---|---|
| UP | El servicio responde según los criterios configurados |
| DOWN | La comprobación ha fallado |
| PENDING | La comprobación se encuentra pendiente |

Una respuesta HTTP correcta no garantiza que todas las funcionalidades internas de osTicket estén operativas.

Por ello, también deben realizarse pruebas funcionales de creación y gestión de tickets.

## 22. Resolución de incidencias

### El servicio no responde

Comprobar el estado de los contenedores:

```bash
docker compose ps
```

Consultar los registros:

```bash
docker compose logs --tail=100
```

### Error 502 Bad Gateway

Este error puede indicar que Nginx Proxy Manager no consigue comunicarse con el servicio interno.

Se debe comprobar:

- Estado del contenedor.
- Puerto interno.
- Nombre del servicio.
- Red Docker.
- Configuración del Proxy Host.

Para consultar las redes:

```bash
docker network ls
```

Para inspeccionar una red:

```bash
docker network inspect NOMBRE_DE_LA_RED
```

### Error de conexión con la base de datos

Se debe revisar:

- Estado del contenedor de base de datos.
- Credenciales configuradas.
- Nombre de la base de datos.
- Nombre del servidor interno.
- Conectividad entre contenedores.
- Registros de la aplicación y la base de datos.

### Error de certificado SSL

Comprobar:

- Resolución DNS.
- Validez del certificado.
- Configuración del Proxy Host.
- Accesibilidad de los puertos necesarios para la validación.
- Fecha de caducidad.

### No llegan las notificaciones

Comprobar la configuración SMTP, las credenciales, el cifrado, los registros y las restricciones del proveedor de correo.

### No se puede iniciar sesión

Comprobar:

- Nombre de usuario.
- Contraseña.
- Estado de la cuenta.
- Portal de acceso utilizado.
- Permisos asignados.
- Procedimiento oficial de recuperación de contraseña.

No se recomienda modificar directamente la base de datos sin disponer de una copia de seguridad y conocer las consecuencias de la operación.

## 23. Copias de seguridad

Las copias de seguridad permiten recuperar la información en caso de fallo, pérdida de datos o actualización incorrecta.

Se deben conservar:

- Base de datos.
- Archivos adjuntos almacenados fuera de la base de datos.
- Volúmenes persistentes.
- Archivo Docker Compose.
- Configuración de la aplicación.
- Variables de entorno, almacenadas de forma segura.
- Configuración del proxy inverso.

### Copia de seguridad de la base de datos

La herramienta utilizada depende del gestor de base de datos instalado.

En MariaDB puede utilizarse `mariadb-dump`, mientras que en MySQL se utiliza habitualmente `mysqldump`.

Antes de realizar la copia se deben identificar los nombres reales de los servicios, las credenciales y la base de datos.

Las copias deben almacenarse fuera del contenedor y, preferiblemente, también fuera del VPS.

Es importante comprobar periódicamente que las copias pueden restaurarse correctamente.

## 24. Seguridad y mantenimiento

Para garantizar un funcionamiento seguro se recomienda:

- Utilizar conexiones HTTPS.
- Mantener osTicket actualizado.
- Utilizar contraseñas robustas.
- Limitar los permisos de los agentes.
- Proteger el acceso administrativo.
- Evitar publicar credenciales en GitHub.
- No exponer directamente la base de datos a Internet.
- Revisar periódicamente los registros.
- Realizar copias de seguridad.
- Supervisar la disponibilidad mediante Uptime Kuma.
- Limitar los archivos adjuntos permitidos.
- Proteger los datos personales de los usuarios.
- Evitar publicar capturas que contengan información confidencial.

### Actualización del servicio

Antes de actualizar se debe comprobar la compatibilidad de las imágenes, consultar la documentación correspondiente y realizar una copia de seguridad.

Desde el directorio del proyecto:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

El primer comando descarga las imágenes correspondientes a las etiquetas configuradas.

El segundo recrea los contenedores cuando resulta necesario.

El tercero permite comprobar su estado.

Si la configuración utiliza versiones fijas, será necesario revisar y modificar las etiquetas de las imágenes siguiendo el procedimiento de actualización recomendado.

Después de actualizar se debe comprobar el acceso, la base de datos, la creación de tickets y el envío de notificaciones.

## 25. Integración con la infraestructura Sauron

```mermaid
flowchart LR
    A[Uptime Kuma] -->|Detecta incidencias| B[Administrador]
    C[Usuarios] -->|Solicitan asistencia| D[osTicket]
    B -->|Registra incidencias| D
    D --> E[Investigación]
    E --> F[Portainer]
    E --> G[Docker CLI]
    E --> H[Nginx Proxy Manager]
    F --> I[Resolución]
    G --> I
    H --> I
    I --> J[Cierre del ticket]
    J --> K[Documentación en GitBook]
```

La integración de estas herramientas permite establecer un procedimiento organizado de administración de sistemas.

Uptime Kuma facilita la detección de problemas.

osTicket permite registrar y gestionar las incidencias.

Portainer y Docker CLI permiten administrar los contenedores.

Nginx Proxy Manager facilita la gestión del acceso a los servicios.

GitBook permite documentar los procedimientos y las soluciones aplicadas.

El diagrama representa un flujo de trabajo de administración y no implica que exista una integración automática entre todas las herramientas.

## 26. Ventajas del servicio

- Centralización de las solicitudes de soporte.
- Organización del trabajo técnico.
- Seguimiento de incidencias.
- Registro histórico de actuaciones.
- Clasificación por departamentos y prioridades.
- Mejora de la comunicación con los usuarios.
- Acceso mediante navegador web.
- Posibilidad de integración con el correo electrónico.
- Facilidad de despliegue mediante contenedores.
- Mejora de la trazabilidad de las incidencias.

## 27. Documentación oficial

- [Página oficial de osTicket](https://osticket.com/)
- [Documentación de osTicket](https://docs.osticket.com/)
- [Repositorio oficial de osTicket](https://github.com/osTicket/osTicket)
- [Documentación de Docker](https://docs.docker.com/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Let's Encrypt](https://letsencrypt.org/)

---

**Proyecto:** Sauron - Infraestructura de servicios IT

**Autora:** Elsa Pérez

**Curso:** 2.º ASIR - 2026/2027

**Centro:** IES Politécnico Jesús Marín
