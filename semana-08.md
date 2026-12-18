# Semana 8: Observabilidad de logs con Loki y Grafana

## Objetivo

Armar la base de un sistema de monitoreo centralizado de logs en mi
homelab. La idea es que los logs de SSH, fail2ban y Nginx (que hoy
están repartidos en cada máquina) terminen en un solo lugar, donde pueda
buscarlos, graficarlos y, más adelante, generar alertas.

Esta semana dejé instalados y conectados el almacén de logs (Loki) y la
herramienta de visualización (Grafana). El envío de logs reales
llega en la Semana 9.

## Por qué centralizar los logs

Cuando algo falla o alguien intenta entrar, la evidencia queda en
archivos o en el journal de cada máquina. Revisarlos uno por uno es
lento, y si una VM se rompe o se reinstala, sus logs se pierden.
Centralizarlos permite comparar eventos entre máquinas, buscar patrones
(por ejemplo, intentos fallidos de SSH repetidos) y conservar la
información aunque la máquina de origen cambie.

## Arquitectura

La pila se llama PLG (Promtail, Loki y Grafana). Yo la armé con Alloy en
lugar de Promtail, por el motivo que explico más abajo.

```
 gateway                                appserver
 ├─ journald (SSH, fail2ban)            ├─ Loki     (guarda los logs)
 ├─ log de acceso de Nginx              ├─ Grafana  (los muestra)
 └─ Alloy (recolector, Semana 9) ──────>│
                                        └─ Alloy (logs de contenedores,
                                           Semana 9)
```

- **Gateway** es la puerta de entrada de mi red: tiene Nginx, el
  firewall, fail2ban y la VPN. Es donde se generan los logs de
  seguridad más interesantes.
- **Appserver** es la VM de aplicaciones, que vive en la red interna.
  Ahí corren Loki y Grafana, cada uno en su contenedor Docker.
- Los logs viajan de gateway a appserver por la red interna, sin salir
  a ninguna otra red.

## Qué hace cada componente

**Loki (almacén de logs).** Recibe los logs y los guarda. Es distinto de
una base de datos normal: no indexa el contenido de cada línea, solo las
etiquetas que lleva cada flujo de logs (por ejemplo, de qué máquina y de
qué servicio viene). Eso lo hace liviano en memoria y disco, y por eso
es adecuado para un equipo con recursos limitados. Cuando hago una
consulta, primero filtra por etiquetas y recién después busca el texto.

**Grafana (visualización).** Se conecta a Loki, ejecuta consultas en un
lenguaje llamado LogQL y muestra el resultado como tablas, gráficos o
paneles. Es la parte que uso para mirar, no guarda los logs.

**Alloy (recolector, pendiente).** Corre en cada máquina donde hay logs
para leer. Los lee, les agrega etiquetas ("viene de gateway, del
servicio SSH") y los envía a Loki. Lo instalo en la Semana 9.

**Etiquetas.** Son el concepto clave de Loki. Una consulta como
`{host="gateway", unit="ssh.service"} |= "Failed"` pide las líneas del
servicio SSH de gateway que contienen la palabra "Failed". Con esto voy
a armar el panel de intentos fallidos de la Semana 10.

## Decisiones de diseño

- **Alloy en lugar de Promtail.** El plan original usaba Promtail, pero
  según la documentación de Grafana llegó al fin de vida el 2 de marzo
  de 2026 y el desarrollo pasó a Grafana Alloy. Prefería no montar algo
  sin soporte que después tuviera que migrar.
- **Un compose aparte.** Loki y Grafana tienen su propio archivo
  (`docker-compose.logging.yml`), separado del de la app de finanzas,
  para que cada stack se pueda levantar, detener o actualizar sin
  afectar al otro.
- **Loki sin puertos publicados.** Solo Grafana, que está en su misma
  red de Docker, puede hablarle. Loki no tiene autenticación, así que
  no quise exponerlo mientras no hiciera falta. Cuando lo abra en la
  Semana 9, será solo hacia la red interna.
- **Grafana solo accesible desde la propia máquina.** Su puerto escucha
  únicamente en localhost y accedo con un túnel SSH, igual que con la
  app de finanzas. Así no hay otro servicio expuesto en mi red.
- **Sin registro de usuarios y con la contraseña fuera del compose.** El
  registro está desactivado y la contraseña de administrador está en un
  archivo `.env` con permisos restringidos que no se sube a Git.
- **Retención de 14 días.** Loki borra los logs con más de 14 días. Sin
  ese límite, los logs crecerían hasta llenar el disco. Para que el
  borrado funcione hay que activar también el compactador, que es el
  proceso que elimina los datos vencidos.
- **Límites de memoria por contenedor.** Appserver tiene pocos recursos,
  y así evito que un contenedor descontrolado deje sin memoria al resto.
- **Volúmenes nombrados.** Los datos de Loki y de Grafana viven en
  volúmenes de Docker, que sobreviven a reinicios y a la recreación de
  los contenedores.

## Trabajo realizado

### Día 1: entender la pila

Estudié qué hace cada pieza y cómo se conectan: el recolector lee y
etiqueta, Loki almacena, Grafana consulta y muestra. Armé el diagrama
de flujo de la sección de arquitectura y detecté que Promtail estaba
discontinuado, así que ajusté el plan para usar Alloy.

### Día 2: Loki y Grafana en Docker

Creé una carpeta aparte con tres archivos: la configuración de Loki
(esquema de almacenamiento, retención y compactador), el `.env` con la
contraseña de Grafana y el `docker-compose.logging.yml` con los dos
servicios.

### Día 3: puesta en marcha

Levanté los contenedores y comprobé que Loki respondía como listo. Entré
a Grafana desde mi notebook con un túnel SSH. Además, al reiniciar la
máquina virtual, los dos contenedores volvieron a arrancar solos, porque
tienen configurada una política de reinicio automático.

### Día 4: conectar Loki como fuente de datos

En Grafana agregué Loki como fuente de datos, apuntando al nombre del
contenedor dentro de la red de Docker (no a localhost, que dentro del
contenedor de Grafana significaría Grafana misma). La prueba de
conexión fue exitosa.

Para comprobar el circuito completo, envié a Loki una línea de log de
prueba con una etiqueta propia y la busqué desde la sección Explore de
Grafana, donde apareció. Con eso verifiqué que Loki guarda lo que recibe
y que Grafana puede leerlo.

### Día 5: documentación

Este documento.

## Problemas que tuve

Antes de empezar la semana hice el mantenimiento de la infraestructura:

| Síntoma | Causa | Solución |
|---|---|---|
| Después de reiniciar gateway, Nginx figuraba como caído | Nginx arranca antes de que la interfaz de red reciba su IP, y su configuración escucha en esa IP | Activar `net.ipv4.ip_nonlocal_bind=1` en un archivo de `/etc/sysctl.d/`, que permite escuchar en una IP que todavía no está asignada |

Durante ese mantenimiento también actualicé Nginx a una versión con
correcciones de seguridad de Debian, instalé el kernel nuevo en las dos
VMs, actualicé Proxmox y subí la memoria de appserver. Antes de cada
paso tomé snapshots.

## Estado y próximos pasos

- Hecho: Loki y Grafana funcionando, conectados entre sí y accesibles
  por túnel SSH. Verificados con una línea de log de prueba.
- Pendiente (Semana 9): instalar Alloy en gateway y en appserver,
  abrir el puerto de Loki solo hacia la red interna y mandar los logs
  reales de SSH, fail2ban y Nginx.
- Pendiente (Semana 10): dashboards y consultas en LogQL.

## Bibliografía

- Grafana Labs, documentación de Loki: instalación con Docker y
  configuración de almacenamiento y retención.
  https://grafana.com/docs/loki/latest/setup/install/docker/
- Grafana Labs, documentación de Promtail (aviso de fin de vida y
  reemplazo por Grafana Alloy).
  https://grafana.com/docs/loki/latest/send-data/promtail/
- Debian Security Tracker, aviso DSA-6642-1 (actualización de seguridad
  de Nginx).
  https://security-tracker.debian.org/tracker/DSA-6642-1