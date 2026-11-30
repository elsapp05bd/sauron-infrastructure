# Manual de usuario

## 1. Introducción

Este manual tiene como finalidad facilitar el uso de los servicios informáticos disponibles en la infraestructura Sauron.

Está dirigido tanto a usuarios finales como a personal técnico encargado de utilizar, supervisar y administrar los diferentes servicios.

La infraestructura proporciona un conjunto de aplicaciones accesibles mediante un navegador web, utilizando nombres de dominio y conexiones seguras HTTPS.

## 2. Requisitos de acceso

Para utilizar los servicios de la infraestructura es necesario disponer de:

- Un dispositivo con conexión a Internet.
- Un navegador web actualizado.
- La dirección URL del servicio correspondiente.
- Credenciales de acceso, cuando el servicio lo requiera.
- Los permisos necesarios para realizar las operaciones correspondientes.

No es necesario instalar Docker ni disponer de acceso SSH al servidor para utilizar las interfaces web.

## 3. Tipos de usuarios

| Usuario | Funciones |
|---|---|
| Usuario final | Utilización de los servicios disponibles y comunicación de incidencias. |
| Técnico | Supervisión de servicios y resolución de incidencias. |
| Administrador | Gestión de contenedores, configuración de servicios y mantenimiento de la infraestructura. |

Cada usuario debe disponer únicamente de los permisos necesarios para realizar sus funciones.

## 4. Servicios disponibles

| Servicio | Función principal |
|---|---|
| Uptime Kuma | Monitorización de la disponibilidad de servicios. |
| Portainer | Administración gráfica de Docker. |
| Nginx Proxy Manager | Gestión del proxy inverso y certificados SSL/TLS. |
| osTicket | Gestión de incidencias y soporte técnico. |

## 5. Uptime Kuma

Uptime Kuma permite consultar el estado de los servicios informáticos y detectar posibles interrupciones.

### Acceso

[Acceder a Uptime Kuma](https://kuma.asirsauron.es)

### Funciones principales

- Consultar el estado de los servicios.
- Comprobar la disponibilidad de las aplicaciones.
- Consultar los tiempos de respuesta.
- Revisar el historial de disponibilidad.
- Configurar monitores y notificaciones con los permisos correspondientes.

### Manual específico

Para consultar el funcionamiento detallado de la aplicación, acceder al siguiente documento:

[Manual de Uptime Kuma](services/uptime-kuma.md)

## 6. Portainer

Portainer permite administrar los recursos Docker mediante una interfaz gráfica web.

Su utilización está destinada principalmente al personal técnico y a los administradores de la infraestructura.

### Acceso

[Acceder a Portainer](https://portainer.asirsauron.es)

### Funciones principales

- Consultar los contenedores disponibles.
- Comprobar el estado de los contenedores.
- Iniciar, detener y reiniciar contenedores.
- Consultar los registros de funcionamiento.
- Administrar imágenes Docker.
- Gestionar redes y volúmenes.
- Administrar stacks.

Las operaciones que modifican el estado de los contenedores deben realizarse únicamente por personal autorizado.

### Manual específico

[Manual de Portainer](services/portainer.md)

## 7. Nginx Proxy Manager

Nginx Proxy Manager permite gestionar el acceso a los servicios mediante dominios, subdominios y certificados SSL/TLS.

Se trata de una herramienta de administración destinada al personal autorizado.

### Funciones principales

- Crear y administrar Proxy Hosts.
- Configurar dominios y subdominios.
- Asociar dominios a servicios internos.
- Solicitar certificados SSL/TLS.
- Configurar conexiones HTTPS.
- Gestionar las restricciones de acceso.

Una configuración incorrecta del proxy inverso puede afectar a la disponibilidad de los servicios, por lo que cualquier modificación debe realizarse de forma controlada.

### Manual específico

[Manual de Nginx Proxy Manager](services/nginx-proxy-manager.md)

## 8. osTicket

osTicket es la plataforma de soporte técnico utilizada para registrar, gestionar y resolver incidencias informáticas.

Dispone de dos interfaces diferenciadas:

- Portal de clientes.
- Panel de administración y agentes.

### 8.1. Portal de clientes

El portal de clientes permite comunicar problemas y realizar un seguimiento de las solicitudes de soporte.

Para comunicar una incidencia:

1. Acceder al portal de clientes.
2. Seleccionar la opción de creación de un nuevo ticket.
3. Introducir los datos solicitados.
4. Indicar el asunto de la incidencia.
5. Describir detalladamente el problema.
6. Adjuntar capturas de pantalla cuando sea necesario.
7. Enviar la solicitud.
8. Conservar el identificador del ticket para consultar su estado.

### 8.2. Panel de administración y agentes

El personal técnico puede utilizar este panel para:

- Consultar las incidencias recibidas.
- Clasificar los tickets.
- Establecer prioridades.
- Asignar incidencias.
- Responder a los usuarios.
- Registrar las actuaciones realizadas.
- Resolver y cerrar tickets.

### Manual específico

[Manual de osTicket](services/osticket.md)

## 9. Comunicación de incidencias

Cuando un usuario detecte un problema en alguno de los servicios, deberá comunicarlo mediante la plataforma osTicket, siempre que esta se encuentre disponible.

La incidencia deberá incluir información suficiente para facilitar su diagnóstico.

| Información | Ejemplo |
|---|---|
| Servicio afectado | Uptime Kuma |
| Asunto | Error de acceso al servicio |
| Descripción | La aplicación no carga desde el navegador |
| Fecha y hora | Momento en el que se detectó el problema |
| Mensaje de error | Error 502 Bad Gateway |
| Evidencias | Captura de pantalla |

No deben incluirse contraseñas, claves privadas ni otros datos confidenciales en los tickets.

## 10. Resolución de problemas habituales

| Problema | Posible solución |
|---|---|
| La página no carga | Comprobar la conexión a Internet y la dirección URL. |
| Error de autenticación | Revisar las credenciales de acceso. |
| Error 403 | Comprobar los permisos del usuario. |
| Error 404 | Revisar que la dirección solicitada sea correcta. |
| Error 502 | Comunicar la incidencia al administrador. |
| Error 503 | Comprobar la disponibilidad del servicio o contactar con soporte. |
| Advertencia de certificado | No continuar hasta verificar la seguridad de la conexión. |
| Servicio no disponible | Consultar Uptime Kuma y comunicar la incidencia. |

Si el problema persiste, deberá ser comunicado al personal técnico.

## 11. Buenas prácticas de seguridad

Para garantizar un uso adecuado de la infraestructura se recomienda:

- Utilizar contraseñas seguras.
- No compartir las credenciales de acceso.
- Utilizar conexiones HTTPS.
- Mantener actualizado el navegador.
- Cerrar sesión al finalizar.
- No realizar modificaciones sin autorización.
- No publicar información confidencial.
- Comunicar cualquier actividad sospechosa.
- Respetar los permisos asignados a cada usuario.

## 12. Documentación complementaria

La infraestructura dispone de documentación técnica adicional para facilitar su administración y mantenimiento.

- [Presentación del proyecto](README.md)
- [Arquitectura de la infraestructura](architecture.md)
- [Guía de despliegue](deployment.md)
- [Mantenimiento y resolución de incidencias](maintenance.md)

## 13. Conclusión

La infraestructura Sauron proporciona un entorno centralizado de servicios informáticos que facilita la monitorización, administración de contenedores, gestión del acceso web y resolución de incidencias.

Este manual permite conocer las funciones principales de cada servicio y acceder a su documentación específica, facilitando su utilización de forma organizada y segura.
