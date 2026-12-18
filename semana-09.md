# Semana 9: Recolección de logs con Alloy

## Objetivo

Hacer que los logs de mis dos máquinas virtuales lleguen a Loki, para
poder consultarlos desde Grafana. En la Semana 8 dejé instalados Loki y
Grafana, pero Loki estaba vacío. Esta semana lo llené: instalé el
recolector en `gateway` y en `appserver` y lo configuré para que lea los
logs relevantes y los envíe.

## Arquitectura

```
 gateway                                  appserver
 ├─ journal de systemd                    ├─ contenedores Docker
 │   (SSH, fail2ban, kernel)              │   (hoy: Loki y Grafana)
 ├─ log de acceso y de errores de Nginx   │
 └─ Alloy ───────────────┐                └─ Alloy ──────┐
                         │                               │
                         └──── red interna ──────> Loki ─┘
                                                    │
                                                 Grafana
                                           (consultas y paneles)
```

- **gateway** genera los logs de seguridad más interesantes: conexiones
  SSH, eventos de fail2ban y accesos a Nginx.
- **appserver** corre Loki, Grafana y las aplicaciones en contenedores.
- Los logs viajan de una VM a otra por la red interna, sin pasar por la
  LAN.

## Qué hace cada pieza

- **Alloy** es el recolector. Corre en cada máquina, lee los logs, les
  agrega etiquetas (de qué máquina y de qué servicio vienen) y los envía
  a Loki. No guarda nada ni los muestra.
- **Loki** almacena los logs. Solo indexa las etiquetas y no el texto de
  cada línea, por eso consume poco. Responde las consultas y borra lo
  que supera la retención de 14 días.
- **Grafana** muestra los logs. Consulta a Loki con un lenguaje llamado
  LogQL y presenta el resultado.

En resumen: Alloy manda, Loki almacena y Grafana muestra.

Una línea de log recorre este camino: el servicio la escribe en el
journal, Alloy la lee y le pone etiquetas, viaja por la red interna,
Loki la guarda y Grafana la muestra cuando la consulto.

## Configuración de Alloy

Alloy se configura con componentes encadenados: cada uno hace una tarea
y le pasa el resultado al siguiente.

**En gateway:**

- `loki.source.journal` lee el journal de systemd (SSH, fail2ban y
  mensajes del kernel). Un `discovery.relabel` copia el nombre del
  servicio de systemd a una etiqueta `unit`, para poder filtrar por
  servicio.
- `local.file_match` y `loki.source.file` leen el log de acceso y el
  log de errores de Nginx, con etiquetas `job` y `log_type`.
- Todo lleva la etiqueta `host="gateway"` y se envía con `loki.write`.

**En appserver:**

- `discovery.docker` encuentra los contenedores a través del socket de
  Docker.
- Una regla de `discovery.relabel` copia el nombre del contenedor
  (sin la barra inicial que agrega Docker) a la etiqueta `container`.
- `loki.source.docker` lee los logs de cada contenedor, con las
  etiquetas `job="docker"` y `host="appserver"`, y los envía con
  `loki.write`.

En ambos casos el destino es el puerto de entrada de Loki en la red
interna: `http://<IP_LOKI>:3100/loki/api/v1/push`.

## Decisiones de diseño

- **Alloy en lugar de Promtail.** El plan original usaba Promtail, pero
  llegó al fin de vida el 2 de marzo de 2026 y Grafana lo reemplazó por
  Alloy.
- **Journal en lugar de `/var/log/auth.log`.** El plan pedía leer ese
  archivo, pero en Debian 13 no existe: los eventos de SSH y fail2ban
  están en el journal de systemd. Alloy puede leerlo directamente.
- **Loki publicado solo en la red interna.** En la Semana 8 no tenía
  ningún puerto abierto. Para que gateway pueda enviarle logs, lo publiqué
  únicamente en la IP interna de appserver, así que no es alcanzable
  desde la LAN. Loki no tiene autenticación, por eso lo mantengo acotado.
- **Permisos mínimos para Alloy.** Alloy corre con un usuario propio sin
  privilegios. En gateway lo agregué a los grupos `systemd-journal` (para
  el journal) y `adm` (para los logs de Nginx).
- **Repositorio externo.** Alloy se instala desde el repositorio oficial
  de Grafana, firmado con su clave, y entra en la rutina de
  actualizaciones junto con Docker.
- **Se envía todo el journal.** En máquinas tan chicas el volumen es
  bajo, y es más simple enviar todo y filtrar por `unit` al consultar.
  Si el ruido molesta más adelante, se puede descartar con una etapa de
  filtrado en Alloy.

## Trabajo realizado

### Día 1: instalación de Alloy en gateway

Agregué el repositorio de Grafana (con su clave de firma), instalé
Alloy como servicio de systemd y comprobé la versión y que el servicio
estuviera activo.

### Días 2 y 3: configuración y envío de logs desde gateway

- Agregué al usuario de Alloy a los grupos que necesita para leer el
  journal y los logs de Nginx.
- Publiqué el puerto de Loki en la red interna y comprobé desde gateway
  que respondía como listo.
- Escribí la configuración de Alloy y reinicié el servicio.
- Verifiqué en Grafana, en la sección Explore, que llegaran los logs.

### Día 4: Alloy en appserver

Instalé Alloy con el mismo procedimiento y lo configuré para leer los
logs de los contenedores. Hoy solo corren Loki y Grafana (las
aplicaciones están detenidas), así que los logs que llegan son los de
esos dos servicios.

### Día 5: verificación y documentación

Reinicié todas las máquinas y comprobé que los logs siguieran llegando.
Alloy arranca solo, y los logs de gateway aparecen desde el primer
segundo del arranque, incluidos los mensajes del kernel.

## Verificación

En Grafana, Explore, con la fuente Loki:

- `{host="gateway", unit="ssh.service"}` muestra las conexiones SSH.
  Cada conexión deja líneas como `Accepted publickey`, que indica quién
  entró, desde qué IP y con qué método, y la apertura de la sesión.
- `{job="nginx"}` muestra los accesos a Nginx. Con la aplicación
  detenida, cada pedido queda registrado con código 502. El log de
  errores explica la causa: Nginx intentó reenviar el pedido a la
  aplicación y la conexión fue rechazada. Los dos logs se
  complementan: el de acceso dice qué pasó y el de errores dice por qué.
- `{job="docker"}` y `{host="appserver"}` muestran los logs de los
  contenedores.

## Observaciones

- **Ruido de los servicios de monitoreo.** Como Alloy recolecta todos
  los contenedores, también recoge los logs internos de Loki y Grafana
  (tareas de mantenimiento y avisos repetitivos). Es poco volumen y no
  indica un problema. Se pueden filtrar al consultar (por ejemplo, con
  `!= "manifest"`) o descartar en Alloy si molestan.
- **Nivel de severidad sin definir.** Los logs aparecen con nivel
  `unknown` o `unk` porque todavía no definí una etiqueta `level`. Se
  puede agregar con una regla de reetiquetado. Queda para la Semana 10.
- **Husos horarios.** Grafana muestra mi hora local (UTC-3), mientras
  que algunos mensajes traen la hora en UTC dentro del texto. Es la
  misma hora en dos formatos y conviene tenerlo presente al comparar.
- **Privacidad de los datos.** Los logs contienen IPs, usuarios y
  eventos de autenticación. Por eso Loki no se expone fuera de la red
  interna y la retención se limita a 14 días.

## Estado y próximos pasos

- Hecho: logs de SSH, journal y Nginx de gateway y logs de contenedores
  de appserver llegando a Loki y visibles en Grafana.
- Por verificar: los eventos de fail2ban (baneos) en un caso real.
- Pendiente (Semana 10): LogQL y dashboards (intentos fallidos de SSH,
  tráfico de Nginx), y la etiqueta de nivel.
- Mejora opcional: descartar en Alloy las líneas de ruido antes de
  guardarlas.