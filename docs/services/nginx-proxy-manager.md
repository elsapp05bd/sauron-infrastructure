# Nginx Proxy Manager

## 1. Descripción del servicio

Nginx Proxy Manager (NPM) es una herramienta de código abierto que permite administrar un servidor proxy inverso Nginx mediante una interfaz gráfica web.

Su principal función consiste en recibir las peticiones procedentes de Internet y redirigirlas al servicio interno correspondiente en función del dominio solicitado por el usuario.

En la infraestructura Sauron se utiliza para centralizar el acceso a los servicios desplegados mediante Docker, gestionar los dominios y subdominios y facilitar la utilización de certificados SSL/TLS mediante Let's Encrypt.

Gracias a este servicio, los usuarios pueden acceder a las aplicaciones mediante nombres de dominio y conexiones HTTPS, sin necesidad de conocer los puertos internos de cada aplicación.

## 2. Objetivos del servicio

- Centralizar el acceso a los servicios web.
- Gestionar dominios y subdominios.
- Configurar servidores proxy inversos.
- Obtener certificados SSL/TLS.
- Facilitar la renovación automática de certificados.
- Reducir la exposición de puertos internos.
- Simplificar la administración de los servicios dockerizados.
- Mejorar la seguridad de las comunicaciones.

## 3. Ficha técnica

| Parámetro | Configuración |
|---|---|
| Servicio | Nginx Proxy Manager |
| Abreviatura | NPM |
| Servidor | VPS Sauron |
| Proveedor | OVHcloud |
| Sistema operativo | Debian |
| Despliegue | Docker Compose |
| Imagen oficial | jc21/nginx-proxy-manager |
| Puerto HTTP | 80 |
| Puerto HTTPS | 443 |
| Puerto de administración | 81 |
| Red Docker compartida | proxy |
| Dominio principal | asirsauron.es |
| Certificados | Let's Encrypt |
| Administración | Interfaz gráfica web |
| Persistencia | Volúmenes o directorios persistentes |

Los puertos indicados corresponden a los puertos habituales de Nginx Proxy Manager. La publicación efectiva de estos puertos depende de la configuración de Docker Compose y del cortafuegos.

## 4. Concepto de proxy inverso

Un proxy inverso es un servidor intermediario situado entre los clientes y los servidores que proporcionan las aplicaciones.

Cuando un usuario solicita una página web, la petición llega primero al proxy inverso. Este analiza el dominio solicitado y determina a qué servicio debe enviar la petición.

El servicio interno procesa la solicitud y devuelve una respuesta al proxy, que posteriormente la entrega al usuario.

### Diferencia entre proxy directo e inverso

| Característica | Proxy directo | Proxy inverso |
|---|---|---|
| Representa a | Clientes | Servidores |
| Ubicación lógica | Delante del cliente | Delante de los servidores |
| Función | Gestionar las conexiones salientes | Gestionar las conexiones entrantes |
| Ejemplo | Proxy de navegación | Nginx Proxy Manager |

## 5. Arquitectura del servicio

```mermaid
flowchart TD
    A[Usuario] --> B[Internet]
    B --> C[DNS - asirsauron.es]
    C --> D[Nginx Proxy Manager]

    E[Let's Encrypt] -. Certificados SSL .-> D

    subgraph SAURON[VPS Sauron]
        D
        D --> F[Uptime Kuma]
        D --> G[Portainer]
        D --> H[osTicket]
        D --> I[Servidor web Apache]
        D --> J[WebDAV]
    end
```

El diagrama representa la arquitectura lógica del acceso a los servicios.

Nginx Proxy Manager actúa como punto central de entrada a las aplicaciones web.

Los servicios que se encuentren desplegados y configurados como Proxy Hosts podrán recibir peticiones a través de sus respectivos dominios.

## 6. Funcionamiento de la resolución DNS

Para acceder a un servicio mediante un dominio, es necesario que exista un registro DNS que permita localizar el servidor.

En la infraestructura Sauron se utilizan dominios y subdominios asociados al VPS.

Por ejemplo:

| Dominio | Servicio |
|---|---|
| asirsauron.es | Página web principal |
| kuma.asirsauron.es | Uptime Kuma |
| portainer.asirsauron.es | Portainer |

Los registros DNS de tipo A permiten asociar un nombre de dominio con una dirección IPv4.

Los registros de tipo AAAA permiten asociar un nombre de dominio con una dirección IPv6.

Los registros de tipo CNAME permiten asociar un nombre de dominio con otro nombre de dominio.

### Comprobación de la resolución DNS

```bash
dig +short kuma.asirsauron.es
```

Este comando consulta la resolución DNS del subdominio de Uptime Kuma.

La dirección obtenida debe corresponder al destino configurado para acceder al servicio.

También se puede realizar la comprobación mediante:

```bash
nslookup kuma.asirsauron.es
```

Este comando muestra información sobre la resolución del nombre de dominio.

## 7. Administración mediante Docker Compose

Nginx Proxy Manager se administra mediante Docker Compose, lo que permite definir su configuración en un archivo YAML y gestionar su ciclo de vida mediante comandos.

### Localizar el contenedor

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
```

Este comando muestra los nombres, las imágenes y los puertos de los contenedores que se encuentran en ejecución.

Permite identificar el contenedor correspondiente a Nginx Proxy Manager.

### Localizar el directorio del proyecto

```bash
docker compose ls
```

Muestra los proyectos de Docker Compose existentes y sus archivos de configuración.

Una vez identificado el directorio correspondiente a Nginx Proxy Manager, se debe acceder a él mediante el comando cd.

Los siguientes comandos deben ejecutarse desde el directorio del proyecto.

### Comprobar el estado

```bash
docker compose ps
```

Muestra el estado de los contenedores pertenecientes al proyecto.

Permite comprobar si Nginx Proxy Manager está en ejecución.

### Iniciar el servicio

```bash
docker compose up -d
```

Crea o inicia los contenedores definidos en el archivo de configuración.

El parámetro -d permite ejecutar los contenedores en segundo plano.

### Detener el servicio

```bash
docker compose stop
```

Detiene los contenedores sin eliminarlos.

Al detener Nginx Proxy Manager, los servicios que dependen de él pueden dejar de estar accesibles mediante sus dominios.

### Volver a iniciar el servicio

```bash
docker compose start
```

Inicia los contenedores existentes que se encuentran detenidos.

### Reiniciar el servicio

```bash
docker compose restart
```

Reinicia los contenedores del proyecto.

Esta operación puede producir una interrupción temporal del acceso a las aplicaciones.

### Consultar los registros

```bash
docker compose logs --tail=100
```

Muestra las últimas 100 líneas de los registros de los contenedores del proyecto.

Resulta útil para detectar errores relacionados con certificados, conexiones y configuración.

Para consultar los registros en tiempo real:

```bash
docker compose logs -f
```

El parámetro -f permite seguir la aparición de nuevos mensajes.

Para salir de la visualización se utiliza Ctrl+C.

### Validar el archivo de configuración

```bash
docker compose config --quiet
```

Comprueba si la configuración de Docker Compose es válida.

Si existen errores de sintaxis o configuración, el comando mostrará los mensajes correspondientes.

## 8. Configuración de Docker Compose

El siguiente archivo representa un ejemplo de despliegue de Nginx Proxy Manager conectado a una red Docker externa denominada proxy.

Debe adaptarse a la configuración real del servidor antes de utilizarlo.

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped

    ports:
      - "80:80"
      - "127.0.0.1:81:81"
      - "443:443"

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt

    networks:
      - proxy

networks:
  proxy:
    external: true
```

### Explicación de los parámetros

| Parámetro | Función |
|---|---|
| services | Define los servicios del proyecto |
| image | Especifica la imagen utilizada |
| restart | Define la política de reinicio |
| ports | Configura la publicación de puertos |
| volumes | Configura la persistencia de datos |
| networks | Define las redes utilizadas |
| external | Indica que la red existe fuera del proyecto |

La configuración del puerto 81 sobre 127.0.0.1 limita el acceso directo al panel de administración desde el propio servidor.

Esta configuración es un ejemplo de endurecimiento de seguridad y no implica que sea la configuración actualmente desplegada en Sauron.

En producción resulta recomendable utilizar una versión concreta de la imagen en lugar de latest, para controlar las actualizaciones.

## 9. Red Docker compartida

La utilización de una red Docker compartida permite que Nginx Proxy Manager se comunique con otros contenedores sin necesidad de publicar todos sus puertos directamente en Internet.

### Arquitectura de la red

```mermaid
flowchart TD
    A[Internet] --> B[Puertos 80 y 443]

    subgraph RED[Red Docker proxy]
        B --> C[Nginx Proxy Manager]
        C --> D[Uptime Kuma]
        C --> E[Portainer]
        C --> F[osTicket]
        C --> G[Servidor web]
    end
```

### Consultar las redes existentes

```bash
docker network ls
```

Muestra las redes Docker disponibles en el servidor.

### Inspeccionar la red proxy

```bash
docker network inspect proxy
```

Muestra información detallada sobre la red, incluyendo los contenedores conectados, sus direcciones IP internas y la configuración de red.

### Crear la red si no existe

```bash
docker network create proxy
```

Este comando únicamente debe ejecutarse si la red todavía no existe.

La utilización de nombres de servicio dentro de una red Docker compartida facilita la comunicación entre contenedores y evita depender de direcciones IP internas que pueden cambiar.

## 10. Acceso al panel de administración

Nginx Proxy Manager dispone de una interfaz gráfica de administración que utiliza habitualmente el puerto 81.

El acceso al panel debe estar restringido a usuarios autorizados.

Si el puerto está publicado únicamente en localhost, puede utilizarse un túnel SSH desde el equipo cliente:

```bash
ssh -N -L 8181:127.0.0.1:81 usuario@asirsauron.es
```

Se debe sustituir usuario por el usuario SSH correspondiente.

Posteriormente, se accede desde el navegador a:

http://localhost:8181

El túnel SSH permite transportar las conexiones del navegador hasta el puerto de administración del servidor mediante una conexión cifrada.

### Elementos principales del panel

| Elemento | Función |
|---|---|
| Dashboard | Resumen general del servicio |
| Proxy Hosts | Configuración de proxies inversos |
| Redirection Hosts | Redirecciones entre dominios |
| Streams | Reenvío de conexiones TCP o UDP |
| Access Lists | Restricciones de acceso |
| SSL Certificates | Administración de certificados |
| Users | Gestión de usuarios |
| Audit Log | Registro de acciones administrativas |

## 11. Creación de un Proxy Host

Un Proxy Host permite asociar un dominio público con una aplicación interna.

### Procedimiento

1. Acceder al panel de administración.
2. Seleccionar Hosts.
3. Entrar en Proxy Hosts.
4. Pulsar Add Proxy Host.
5. Introducir el dominio correspondiente.
6. Seleccionar el protocolo del servicio interno.
7. Introducir el nombre o dirección del servicio interno.
8. Indicar el puerto interno de la aplicación.
9. Configurar las opciones adicionales necesarias.
10. Guardar la configuración.

### Parámetros principales

| Parámetro | Descripción |
|---|---|
| Domain Names | Dominio público del servicio |
| Scheme | Protocolo HTTP o HTTPS del destino |
| Forward Hostname / IP | Nombre o dirección del servicio interno |
| Forward Port | Puerto interno del servicio |
| Cache Assets | Almacenamiento en caché de determinados recursos |
| Block Common Exploits | Protección frente a determinados patrones de ataque |
| Websockets Support | Compatibilidad con conexiones WebSocket |
| Access List | Restricciones de acceso |

La opción Block Common Exploits proporciona una protección adicional, pero no sustituye a las medidas de seguridad de cada aplicación.

## 12. Configuración de Uptime Kuma

Uptime Kuma constituye un ejemplo de servicio publicado mediante Nginx Proxy Manager.

### Parámetros del Proxy Host

| Parámetro | Valor |
|---|---|
| Domain Names | kuma.asirsauron.es |
| Scheme | http |
| Forward Hostname | ukuma |
| Forward Port | 3001 |
| Websockets Support | Activado |
| SSL | Let's Encrypt |
| Force SSL | Activado |

El nombre ukuma corresponde al servicio Docker documentado para Uptime Kuma.

Para utilizarlo como destino, ambos contenedores deben compartir una red Docker que permita resolver dicho nombre.

### Flujo de conexión

```mermaid
sequenceDiagram
    participant U as Usuario
    participant N as Nginx Proxy Manager
    participant K as Uptime Kuma

    U->>N: HTTPS kuma.asirsauron.es
    N->>K: HTTP puerto 3001
    K-->>N: Respuesta de la aplicación
    N-->>U: Respuesta HTTPS
```

El usuario establece una conexión HTTPS con Nginx Proxy Manager.

El proxy recibe la petición y la reenvía al servicio Uptime Kuma mediante su puerto interno.

La conexión entre el usuario y el proxy está cifrada. La conexión interna utiliza el protocolo configurado en el Proxy Host.

## 13. Configuración de certificados SSL/TLS

Los certificados SSL/TLS permiten establecer conexiones HTTPS y verificar la identidad del servidor.

Nginx Proxy Manager facilita la obtención de certificados gratuitos mediante Let's Encrypt.

### Requisitos previos

- Disponer de un dominio válido.
- Configurar correctamente la resolución DNS.
- Permitir las conexiones necesarias para la validación del dominio.
- Evitar conflictos con otros servicios que utilicen los puertos 80 y 443.

### Procedimiento

1. Acceder a Proxy Hosts.
2. Seleccionar el servicio correspondiente.
3. Pulsar Edit.
4. Acceder a la pestaña SSL.
5. Seleccionar Request a new SSL Certificate.
6. Configurar las opciones necesarias.
7. Aceptar las condiciones de Let's Encrypt.
8. Guardar la configuración.

### Opciones SSL

| Opción | Función |
|---|---|
| SSL Certificate | Certificado utilizado por el dominio |
| Force SSL | Redirige las conexiones HTTP a HTTPS |
| HTTP/2 Support | Habilita el protocolo HTTP/2 cuando está disponible |
| HSTS Enabled | Indica al navegador que debe utilizar HTTPS |
| HSTS Subdomains | Extiende la política HSTS a los subdominios |

HSTS debe activarse con precaución, especialmente cuando se aplica a todos los subdominios.

Antes de habilitar esta opción, es necesario comprobar que los servicios afectados funcionan correctamente mediante HTTPS.

### Renovación de certificados

Nginx Proxy Manager gestiona la renovación automática de los certificados de Let's Encrypt.

Para que la renovación funcione correctamente, deben mantenerse las condiciones necesarias para validar el dominio.

Se recomienda supervisar periódicamente la fecha de caducidad de los certificados.

## 14. Comprobación del funcionamiento

### Comprobar el acceso HTTPS

```bash
curl -I https://kuma.asirsauron.es
```

El parámetro -I permite consultar las cabeceras HTTP de la respuesta.

Una respuesta satisfactoria o una redirección esperada indica que existe comunicación con el servicio.

### Comprobar la redirección HTTP a HTTPS

```bash
curl -I http://kuma.asirsauron.es
```

Si Force SSL está correctamente configurado, se espera una respuesta de redirección hacia la dirección HTTPS.

### Comprobar los puertos del servidor

```bash
ss -tulpn | grep -E ':(80|81|443)\b'
```

Este comando permite consultar los sockets de red asociados a los puertos indicados.

| Parámetro | Función |
|---|---|
| -t | Muestra conexiones TCP |
| -u | Muestra conexiones UDP |
| -l | Muestra sockets en escucha |
| -p | Muestra los procesos asociados |
| -n | Muestra valores numéricos |

La publicación de puertos Docker también debe comprobarse mediante docker ps, ya que no todas las configuraciones aparecen de la misma forma en ss.

### Comprobar el certificado

```bash
openssl s_client \
  -connect kuma.asirsauron.es:443 \
  -servername kuma.asirsauron.es \
  </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates
```

Este comando permite consultar información sobre el certificado presentado por el servicio.

Muestra el titular, la entidad emisora y las fechas de validez.

## 15. Administración de Access Lists

Las listas de acceso permiten establecer restricciones adicionales sobre los servicios publicados.

Pueden utilizarse para limitar el acceso a determinadas direcciones IP o solicitar autenticación adicional.

### Ejemplos de utilización

- Restringir el acceso a herramientas administrativas.
- Permitir únicamente conexiones desde direcciones IP autorizadas.
- Proteger aplicaciones destinadas a usuarios internos.
- Añadir autenticación adicional cuando sea compatible con la aplicación.

Las listas de acceso no sustituyen a los mecanismos de autenticación propios de cada servicio.

## 16. Persistencia de datos

Nginx Proxy Manager necesita conservar sus configuraciones y certificados aunque el contenedor sea eliminado o recreado.

Para ello se utilizan volúmenes Docker o directorios persistentes.

| Directorio interno | Contenido |
|---|---|
| /data | Configuración, registros y datos de la aplicación |
| /etc/letsencrypt | Certificados y claves privadas |

### Consultar los volúmenes

```bash
docker volume ls
```

Muestra los volúmenes Docker existentes.

### Consultar los montajes de un contenedor

```bash
docker inspect NOMBRE_CONTENEDOR \
  --format '{{json .Mounts}}'
```

Se debe sustituir NOMBRE_CONTENEDOR por el nombre real del contenedor de Nginx Proxy Manager.

El resultado permite identificar el origen y el destino de los montajes persistentes.

### Importancia de la persistencia

Sin almacenamiento persistente, la eliminación de un contenedor podría provocar la pérdida de configuraciones, certificados y otros datos necesarios para el funcionamiento del servicio.

Por este motivo, los directorios y volúmenes persistentes deben incluirse en la estrategia de copias de seguridad.

## 17. Copias de seguridad

Las copias de seguridad permiten recuperar la configuración de Nginx Proxy Manager ante fallos, errores administrativos o pérdidas de información.

Se recomienda conservar:

- El archivo Docker Compose.
- Los datos persistentes de la aplicación.
- Los certificados y sus claves privadas.
- La configuración de la base de datos, si existe una base de datos externa.
- La documentación de los dominios y servicios publicados.

Las copias deben realizarse de forma consistente con el sistema de almacenamiento y la base de datos utilizada.

Si es necesario detener el servicio para realizar una copia consistente, debe planificarse una ventana de mantenimiento.

Los archivos de copia de seguridad que contengan credenciales o claves privadas deben almacenarse cifrados y con acceso restringido.

No deben publicarse en GitHub.

## 18. Resolución de incidencias

### Error 502 Bad Gateway

Este error suele indicar que Nginx Proxy Manager no puede comunicarse correctamente con el servicio de destino.

Posibles causas:

- El contenedor de destino está detenido.
- El puerto interno es incorrecto.
- El nombre del servicio no puede resolverse.
- Los contenedores no comparten la red necesaria.
- El protocolo HTTP o HTTPS está mal configurado.

Comandos de comprobación:

```bash
docker ps
docker network inspect proxy
docker compose logs --tail=100
```

### Error 504 Gateway Timeout

Indica que el proxy no ha recibido una respuesta del servicio interno dentro del tiempo establecido.

Se debe comprobar el estado de la aplicación, la conectividad interna y los recursos disponibles en el servidor.

### Error 404 Not Found

Puede producirse cuando el dominio solicitado no tiene un Proxy Host correctamente configurado o cuando la aplicación de destino no encuentra el recurso solicitado.

Se debe revisar el dominio, la configuración del proxy y la ruta solicitada.

### Error al obtener un certificado

Posibles causas:

- Resolución DNS incorrecta.
- Puertos necesarios bloqueados.
- Dominio no accesible.
- Problemas durante la validación.
- Límites de emisión de certificados.

Se debe comprobar la resolución DNS y consultar los registros antes de repetir la solicitud.

### Conflicto de puertos

Nginx Proxy Manager necesita disponer de los puertos publicados en su configuración.

Si otro servidor web utiliza los mismos puertos, Docker puede impedir el inicio del contenedor.

```bash
ss -tulpn | grep -E ':(80|443)\b'
```

También se debe comprobar:

```bash
docker ps
```

Esto permite identificar otros contenedores que puedan estar utilizando dichos puertos.

### Resumen de incidencias

| Incidencia | Comprobación principal |
|---|---|
| 502 Bad Gateway | Servicio interno y red Docker |
| 504 Gateway Timeout | Tiempo de respuesta del destino |
| 404 Not Found | Dominio, Proxy Host y ruta |
| Error SSL | Certificado y resolución DNS |
| Puerto ocupado | Procesos y contenedores activos |
| Panel inaccesible | Puerto 81, túnel SSH y cortafuegos |

## 19. Seguridad y buenas prácticas

Para mantener la seguridad de Nginx Proxy Manager se recomienda:

- Utilizar contraseñas robustas.
- Restringir el acceso al panel de administración.
- Evitar publicar innecesariamente el puerto 81.
- Utilizar HTTPS en los servicios públicos.
- Mantener actualizadas las imágenes Docker.
- Revisar periódicamente los certificados.
- Realizar copias de seguridad.
- Limitar la exposición de puertos internos.
- Revisar los registros de actividad.
- Aplicar restricciones de acceso cuando sea necesario.
- Mantener actualizado el sistema operativo.
- No publicar credenciales ni claves privadas en GitHub.

### Comprobación del cortafuegos

Si el servidor utiliza UFW, puede consultarse su configuración mediante:

```bash
ufw status numbered
```

Este comando muestra las reglas existentes junto con su numeración.

La configuración del cortafuegos debe revisarse conjuntamente con la publicación de puertos Docker, ya que Docker puede gestionar sus propias reglas de red.

## 20. Actualización del servicio

Antes de actualizar Nginx Proxy Manager se debe comprobar la compatibilidad de la nueva versión y realizar una copia de seguridad.

Desde el directorio del proyecto:

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

### Explicación de los comandos

| Comando | Función |
|---|---|
| docker compose pull | Descarga la imagen correspondiente a la etiqueta configurada |
| docker compose up -d | Aplica la configuración y recrea los contenedores cuando es necesario |
| docker compose ps | Comprueba el estado de los contenedores |
| docker compose logs | Permite revisar posibles errores |

Después de actualizar, se debe verificar el funcionamiento del panel de administración y de los servicios publicados.

## 21. Integración con Uptime Kuma

Uptime Kuma permite supervisar la disponibilidad de los servicios publicados mediante Nginx Proxy Manager.

La monitorización mediante HTTPS permite detectar problemas relacionados con:

- Disponibilidad de las aplicaciones.
- Resolución DNS.
- Funcionamiento del proxy inverso.
- Certificados SSL/TLS.
- Tiempo de respuesta.

```mermaid
flowchart LR
    A[Uptime Kuma] --> B[Comprobación HTTPS]
    B --> C[Nginx Proxy Manager]
    C --> D[Servicio interno]
    D --> E[Resultado]
    E --> A
```

Esta integración facilita la detección de incidencias y permite supervisar el funcionamiento general de la infraestructura.

## 22. Integración con Portainer

Portainer permite administrar gráficamente el contenedor de Nginx Proxy Manager y consultar los recursos Docker asociados.

Desde Portainer es posible:

- Comprobar el estado del contenedor.
- Consultar sus registros.
- Inspeccionar su configuración.
- Consultar las redes asociadas.
- Revisar los montajes persistentes.
- Reiniciar el contenedor cuando sea necesario.

Se debe mantener la coherencia entre las modificaciones realizadas desde Portainer y los archivos Docker Compose originales.

## 23. Documentación y control de versiones

La documentación de Nginx Proxy Manager forma parte del proyecto Sauron Infrastructure.

Se utiliza la metodología Docs as Code para mantener la documentación técnica en archivos Markdown almacenados en GitHub y publicados mediante GitBook.

```mermaid
flowchart LR
    A[Documentación Markdown] --> B[GitHub]
    B --> C[Git Sync]
    C --> D[GitBook]
    D --> E[Portal de documentación]
```

Esta metodología permite conservar un historial de modificaciones y mantener actualizada la documentación de la infraestructura.

## 24. Conclusiones

Nginx Proxy Manager constituye un componente fundamental de la infraestructura Sauron, ya que centraliza el acceso a los servicios web y facilita la administración de dominios y certificados SSL/TLS.

Su integración con Docker permite organizar los servicios de forma modular y reducir la necesidad de exponer directamente sus puertos internos.

La combinación de Nginx Proxy Manager, Portainer y Uptime Kuma proporciona herramientas complementarias para la publicación, administración y monitorización de los servicios informáticos.

## 25. Documentación oficial

- [Nginx Proxy Manager - Página oficial](https://nginxproxymanager.com/)
- [Nginx Proxy Manager - Documentación](https://nginxproxymanager.com/guide/)
- [Nginx Proxy Manager - GitHub](https://github.com/NginxProxyManager/nginx-proxy-manager)
- [Documentación oficial de Docker](https://docs.docker.com/)
- [Documentación de Docker Compose](https://docs.docker.com/compose/)
- [Let's Encrypt](https://letsencrypt.org/)
- [Repositorio Sauron Infrastructure](https://github.com/elsapp05bd/sauron-infrastructure)

---

**Autora:** Elsa Pérez

**Ciclo formativo:** 2.º ASIR

**Centro:** IES Politécnico Jesús Marín

**Curso:** 2026-2027

**Proyecto:** Sauron - Infraestructura de servicios IT
