
# Uptime Kuma

## 1. Descripción del servicio

Uptime Kuma es una herramienta de monitorización de código abierto que permite comprobar la disponibilidad de servicios informáticos, páginas web y aplicaciones.

En la infraestructura Sauron se utiliza para supervisar el funcionamiento de los servicios desplegados y facilitar la detección de incidencias.

## 2. Ficha técnica

| Parámetro | Configuración |
|---|---|
| Servicio | Uptime Kuma |
| Servidor | VPS Sauron |
| Sistema operativo | Debian |
| Despliegue | Docker Compose |
| Servicio Docker | ukuma |
| Puerto interno | 3001 |
| Red Docker | proxy |
| Proxy inverso | Nginx Proxy Manager |
| Certificado | Let's Encrypt |
| Protocolo | HTTPS |
| Directorio | /root/stacks/ukuma |
| URL | https://kuma.asirsauron.es |

## 3. Arquitectura del servicio

```mermaid
flowchart TD
    A[Usuario] --> B[HTTPS - Puerto 443]
    B --> C[Nginx Proxy Manager]
    C --> D[Red Docker proxy]
    D --> E[Uptime Kuma - Puerto 3001]
    E --> F[Datos persistentes]
    E --> G[Servicios monitorizados]
```

El usuario accede mediante HTTPS. Nginx Proxy Manager recibe la petición y la redirige al servicio Uptime Kuma mediante la red compartida de Docker.

## 4. Administración mediante Docker Compose

Para acceder al directorio del servicio:

```bash
cd /root/stacks/ukuma
```

Para comprobar el estado:

```bash
docker compose ps
```

Para iniciar el servicio:

```bash
docker compose up -d
```

Para consultar los registros:

```bash
docker compose logs --tail=30
```

Para reiniciar el servicio:

```bash
docker compose restart
```

Para consultar la configuración efectiva:

```bash
docker compose config
```

## 5. Configuración del proxy inverso

El acceso externo se gestiona mediante Nginx Proxy Manager.

| Parámetro | Valor |
|---|---|
| Domain Names | kuma.asirsauron.es |
| Scheme | http |
| Forward Hostname | ukuma |
| Forward Port | 3001 |
| Websockets Support | Activado |
| Certificado SSL | Let's Encrypt |

Websockets Support permite la comunicación en tiempo real necesaria para el funcionamiento del panel de monitorización.

## 6. Creación de monitores

Para supervisar un servicio web:

1. Acceder al panel de Uptime Kuma.
2. Iniciar sesión.
3. Pulsar Añadir nuevo monitor.
4. Seleccionar el tipo HTTP(s).
5. Introducir un nombre identificativo.
6. Introducir la URL del servicio.
7. Configurar el intervalo de comprobación.
8. Guardar el monitor.
9. Comprobar el resultado.

Un ejemplo de aplicación es la monitorización del portal de clientes de osTicket.

## 7. Interpretación de resultados

| Estado | Significado |
|---|---|
| Up | El servicio responde correctamente según los criterios del monitor. |
| Down | La comprobación ha fallado. |
| Pending | Comprobación pendiente. |
| Maintenance | Servicio en mantenimiento. |

El tiempo de respuesta se expresa en milisegundos.

El porcentaje de disponibilidad representa las comprobaciones satisfactorias durante el periodo seleccionado.

Una comprobación HTTP satisfactoria no garantiza que todas las funciones internas de una aplicación estén operativas.

## 8. Notificaciones

Uptime Kuma permite configurar diferentes canales de notificación para informar de posibles incidencias.

Entre las opciones disponibles se encuentran:

- Correo electrónico.
- Telegram.
- Discord.
- Webhooks.

La configuración depende del canal seleccionado.

## 9. Resolución de incidencias

| Incidencia | Comprobación recomendada |
|---|---|
| El panel no carga | Revisar el estado del contenedor. |
| Error 502 | Comprobar el proxy inverso y la red Docker. |
| Error de certificado | Revisar la configuración SSL. |
| Monitor en estado Down | Comprobar la URL y el servicio supervisado. |
| No llegan notificaciones | Revisar el canal de notificación. |

Comandos de diagnóstico:

```bash
docker compose ps
docker compose logs --tail=30
docker network inspect proxy
curl -I https://kuma.asirsauron.es
```

## 10. Seguridad y mantenimiento

Se recomienda:

- Utilizar conexiones HTTPS.
- Emplear contraseñas robustas.
- Mantener actualizada la aplicación.
- Realizar copias de seguridad de los datos persistentes.
- Evitar la exposición innecesaria de puertos.
- No publicar credenciales en GitHub.

## 11. Documentación oficial

- [Acceso a Uptime Kuma](https://kuma.asirsauron.es)
- [Repositorio oficial](https://github.com/louislam/uptime-kuma)
- [Wiki oficial](https://github.com/louislam/uptime-kuma/wiki)
- [Proyecto Sauron](https://github.com/elsapp05bd/sauron-infrastructure)
