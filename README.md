# HOMELAB

Servidor multimedia doméstico **100 % automático**, montado con Docker Compose en un **portátil antiguo con Ubuntu**.

Funciona como un "Netflix casero": pides una película o una serie desde el móvil y el sistema la busca, la descarga **siempre a través de una VPN**, la ordena, le añade subtítulos y la deja lista en Jellyfin. Puedes verla en la tele de casa o desde fuera gracias a Tailscale, sin abrir puertos en el router.

## Índice

- [Arquitectura](#arquitectura)
- [Qué es y cómo funciona](#qué-es-y-cómo-funciona)
- [Los servicios uno a uno](#los-servicios-uno-a-uno)
- [Decisiones de diseño](#decisiones-de-diseño)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Preparar el portátil](#preparar-el-portátil)
- [Puesta en marcha](#puesta-en-marcha)
- [Conectar los servicios entre sí](#conectar-los-servicios-entre-sí)
- [Acceso remoto con Tailscale](#acceso-remoto-con-tailscale)
- [Mantenimiento](#mantenimiento)
- [Solución de problemas](#solución-de-problemas)

---

## Arquitectura

![Arquitectura del HomeLab: portátil con Ubuntu, stacks arr-stack y tools, Gluetun con ProtonVPN y disco local](docs/arquitectura/arquitectura.png)

Cómo leer el diagrama:

- **Marco negro**: el portátil servidor. Todo lo de dentro corre en él.
- **Recuadros punteados**: los dos stacks, `tools.yml` arriba y `arr-stack.yml` en el centro.
- **Recuadro azul**: la zona de Gluetun. Lo que hay dentro solo sale a Internet por el túnel de ProtonVPN.
- **Flechas**: quién inicia cada conexión. La azul gruesa es el túnel cifrado de la VPN.
- **Abajo**: el disco del portátil, donde qBittorrent y Radarr/Sonarr escriben y Jellyfin solo lee.

> La versión interactiva del diagrama, con el recorrido paso a paso y la tabla de puertos, está en [`docs/arquitectura/index.html`](docs/arquitectura/index.html). Ábrela con el navegador.

---

## Qué es y cómo funciona

Todo corre en **un único portátil** que hace de servidor y está siempre encendido. En él viven a la vez los contenedores, su configuración y la biblioteca de pelis y series, guardada en su propio disco.

Los servicios se reparten en **dos stacks independientes**, que se pueden levantar, parar o actualizar por separado:

| Stack | Fichero | Qué contiene |
|---|---|---|
| **arr-stack** | `arr-stack.yml` | Todo lo multimedia: Jellyfin, peticiones, búsqueda, descargas y subtítulos. |
| **tools** | `tools.yml` | Herramientas generales del servidor: el panel de inicio (Homepage) y el acceso remoto (Tailscale). |

**Portainer** está instalado aparte, fuera de los dos stacks, y desde él se pueden ver y gestionar ambos.

Dentro del **arr-stack** hay dos zonas:

- **Detrás de la VPN**: todo lo que busca o descarga en Internet (Radarr, Sonarr, Prowlarr, FlareSolverr y qBittorrent). Comparten la red de **Gluetun**, así que **solo pueden salir a Internet por el túnel de ProtonVPN**. Si la VPN cae, se quedan sin conexión y tu IP real nunca queda expuesta (kill-switch).
- **Fuera de la VPN**: lo que solo habla con servicios de casa (Jellyfin, Jellyseerr, Bazarr y Profilarr).

### Recorrido de una petición

1. **Pides** una película en **Jellyseerr**.
2. Jellyseerr se la pasa a **Radarr** (o a **Sonarr** si es una serie).
3. Radarr busca en los indexers que le da **Prowlarr**, que a su vez usa **FlareSolverr** para las webs protegidas por Cloudflare. Elige la mejor versión según los perfiles de calidad de **Profilarr**.
4. Envía el torrent a **qBittorrent**, que lo descarga en `data/torrents` **a través de Gluetun y ProtonVPN**.
5. Al terminar, Radarr lo coloca en `data/media` con un **hardlink**: es instantáneo y no ocupa el doble de espacio. Después **Bazarr** le busca subtítulos.
6. **Jellyfin** detecta el nuevo fichero y ya puedes verlo.

---

## Los servicios uno a uno

### arr-stack · detrás de la VPN

| | Servicio | Puerto | Qué hace |
|---|---|---|---|
| <img src="docs/arquitectura/icons/gluetun.png" width="28"> | [**Gluetun**](https://github.com/qdm12/gluetun) | — | El cliente VPN. Conecta con **ProtonVPN por WireGuard** y hace de "puerta" de red para los servicios de esta zona, con kill-switch. Los puertos de toda la zona se publican en este contenedor. |
| <img src="docs/arquitectura/icons/radarr.png" width="28"> | [**Radarr**](https://radarr.video) | `7878` | Gestor de **películas**: las busca, elige la mejor versión, las manda descargar, las renombra y las coloca en `data/media/movies`. |
| <img src="docs/arquitectura/icons/sonarr.png" width="28"> | [**Sonarr**](https://sonarr.tv) | `8989` | Lo mismo que Radarr, pero para **series**: sigue cada temporada y baja los episodios nuevos según salen. |
| <img src="docs/arquitectura/icons/prowlarr.png" width="28"> | [**Prowlarr**](https://prowlarr.com) | `9696` | Gestor de **indexers** (las webs donde se buscan torrents). Los configuras una vez aquí y él los sincroniza con Radarr y Sonarr. |
| <img src="docs/arquitectura/icons/flaresolverr.png" width="28"> | [**FlareSolverr**](https://github.com/FlareSolverr/FlareSolverr) | `8191` | Resuelve los retos anti-bot de Cloudflare que ponen algunos indexers. Prowlarr lo usa como proxy. Se usa el fork `nodriver`. |
| <img src="docs/arquitectura/icons/qbittorrent.png" width="28"> | [**qBittorrent**](https://www.qbittorrent.org) | `8080` | El cliente **torrent** que hace las descargas, en `data/torrents`. Todo su tráfico sale por la VPN. |

### arr-stack · fuera de la VPN

| | Servicio | Puerto | Qué hace |
|---|---|---|---|
| <img src="docs/arquitectura/icons/jellyfin.png" width="28"> | [**Jellyfin**](https://jellyfin.org) | `8096` | El servidor multimedia: tu "Netflix". Organiza pelis y series con portadas y sinopsis, y las reproduce en la tele, el móvil o el navegador. Solo **lee** la biblioteca, nunca la modifica. |
| <img src="docs/arquitectura/icons/jellyseerr.png" width="28"> | [**Jellyseerr**](https://github.com/fallenbagel/jellyseerr) | `5055` | El portal de peticiones. Buscas un título, pulsas "Solicitar" y él avisa a Radarr o Sonarr. También te dice qué está ya disponible. |
| <img src="docs/arquitectura/icons/bazarr.png" width="28"> | [**Bazarr**](https://www.bazarr.media) | `6767` | Descarga automáticamente los **subtítulos** en los idiomas que elijas para todo lo que entra en la biblioteca. |
| <img src="docs/arquitectura/icons/profilarr.png" width="28"> | [**Profilarr**](https://github.com/Dictionarry-Hub/profilarr) | `6868` | Sincroniza en Radarr y Sonarr **perfiles de calidad** ya preparados (basados en TRaSH Guides): qué resolución, qué códec, qué idioma preferir. |

### tools

| | Servicio | Puerto | Qué hace |
|---|---|---|---|
| <img src="docs/arquitectura/icons/homepage.png" width="28"> | [**Homepage**](https://gethomepage.dev) | `3000` | Página de inicio con un acceso a cada servicio y widgets de estado. Es lo que conviene tener como favorito. |
| <img src="docs/arquitectura/icons/tailscale.png" width="28"> | [**Tailscale**](https://tailscale.com) | — (red del host) | Una VPN privada entre tus dispositivos. El portátil aparece en tu "tailnet" y llegas a todos sus servicios desde cualquier sitio, sin abrir puertos en el router. |

### Instalado aparte

| | Servicio | Puerto | Qué hace |
|---|---|---|---|
| <img src="docs/arquitectura/icons/portainer.png" width="28"> | [**Portainer CE**](https://www.portainer.io) | `9443` (HTTPS) | Gestiona Docker desde el navegador: arrancar, parar, ver logs o actualizar contenedores de los dos stacks sin usar la terminal. No forma parte de este repositorio. |



---

## Estructura del repositorio

```
HOMELAB/
├── arr-stack.yml             # Stack multimedia (Jellyfin, *arr, descargas por VPN)
├── tools.yml                 # Herramientas generales (Homepage, Tailscale)
├── .env.example              # Plantilla de variables → copiar a .env (la usan los dos stacks)
├── .gitignore                # Ignora .env y datos
├── docs/
│   └── arquitectura/
│       ├── index.html        # Diagrama interactivo (abrir en el navegador)
│       ├── arquitectura.png  # Imagen del diagrama usada en este README
│       └── icons/            # Logos de los servicios
└── README.md
```

Carpetas en el portátil (las rutas se cambian en `.env`):

```
${CONFIG_DIR}/        # p.ej. /opt/homelab/config  → una subcarpeta por servicio
${DATA_DIR}/          # p.ej. /srv/data            → /data dentro de los contenedores
├── torrents/         # descargas de qBittorrent
│   ├── movies/
│   └── tv/
└── media/            # biblioteca que ve Jellyfin
    ├── movies/
    └── tv/
```

> **Importante:** `torrents/` y `media/` tienen que estar **en el mismo disco**. Si no, los hardlinks no funcionan y cada película ocuparía el doble. Si más adelante añades un disco externo, mueve **toda** la carpeta `DATA_DIR` a él y cambia solo esa variable.

---

## Requisitos

- **Portátil con Ubuntu**, conectado al router **por cable** (más estable y rápido que el WiFi para mover vídeo).
- **Docker Engine** y el plugin **Docker Compose v2.20+**, necesario para `depends_on.restart`.
- Módulo `tun` disponible (`/dev/net/tun`) para Gluetun y Tailscale. Ubuntu lo trae de serie.
- Espacio en disco para la biblioteca.
- Cuenta de **ProtonVPN** con un plan que permita **P2P**. El plan gratuito no lo permite.
- Cuenta de **Tailscale** (gratuita).

---

## Preparar el portátil

### 1. Conectarse por SSH

En el portátil:

```bash
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable --now ssh
hostname -I            # apunta la IP (p.ej. 192.168.1.50)
```

Desde tu PC (Windows, macOS o Linux):

```bash
ssh tu_usuario@192.168.1.50
```

Recomendado:
- Crea en el router una **reserva DHCP** para que la IP del portátil no cambie.
- Usa una **clave SSH** en lugar de contraseña (`ssh-keygen -t ed25519` y copia la clave pública a `~/.ssh/authorized_keys` del portátil).

### 2. Que no se suspenda

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Para poder cerrar la tapa, edita `/etc/systemd/logind.conf` con `sudo nano /etc/systemd/logind.conf`. Quita el `#` de estas líneas y deja `ignore` en las tres:

```
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

Guarda con `Ctrl+O`, `Enter` y sal con `Ctrl+X`. Después reinicia con `sudo reboot`.

> Al ser un portátil, la batería hace de pequeño SAI: si se va la luz un momento, el servidor sigue encendido.

### 3. Instalar Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER     # para usar docker sin sudo (cierra sesión y vuelve a entrar)
docker compose version            # debe ser v2.20 o superior
```

---

## Puesta en marcha

```bash
# 1. Clonar el repo
git clone https://github.com/alvarorh-00/HOMELAB.git && cd HOMELAB

# 2. Variables de entorno
cp .env.example .env
nano .env      # rellena WIREGUARD_PRIVATE_KEY, TS_AUTHKEY, LAN_SUBNET, rutas...

# 3. Carpetas (con las rutas por defecto de .env.example)
sudo mkdir -p /opt/homelab/config
sudo mkdir -p /srv/data/{torrents,media}/{movies,tv}
sudo chown -R $USER:$USER /opt/homelab /srv/data

# 4. Levantar los dos stacks
docker compose -f tools.yml up -d
docker compose -f arr-stack.yml up -d

# 5. Comprobar que la VPN funciona (debe mostrar una IP de ProtonVPN, no la tuya)
docker exec gluetun wget -qO- https://ipinfo.io/ip
```

Las dos variables de red del `.env` que debes revisar:
- `LAN_SUBNET`: el rango de tu red de casa. Lo ves en el portátil con `ip route` (por ejemplo `192.168.1.0/24`).
- `HOMEPAGE_ALLOWED_HOSTS`: pon la IP real del portátil.

---

## Conectar los servicios entre sí

Regla de oro dentro del **arr-stack**:

- Entre servicios **dentro de Gluetun** → `localhost:<puerto>`
- Desde fuera de Gluetun hacia un servicio **dentro de Gluetun** → `gluetun:<puerto>`
- Hacia el resto de servicios del arr-stack → `<nombre_contenedor>:<puerto>`

| Desde | Hacia | URL |
|---|---|---|
| Prowlarr | Radarr / Sonarr | `http://localhost:7878` / `http://localhost:8989` |
| Prowlarr | FlareSolverr (indexer proxy) | `http://localhost:8191` |
| Radarr / Sonarr | qBittorrent | `localhost:8080` |
| Radarr / Sonarr | Jellyfin (Connect → refrescar biblioteca) | `http://jellyfin:8096` |
| Bazarr / Profilarr | Radarr / Sonarr | `http://gluetun:7878` / `http://gluetun:8989` |
| Jellyseerr | Jellyfin | `http://jellyfin:8096` |
| Jellyseerr | Radarr / Sonarr | `gluetun`, puertos `7878` / `8989` |

**Homepage está en el otro stack**, en otra red, así que no ve los nombres de los contenedores del arr-stack. En sus widgets usa la **IP del portátil**, por ejemplo `http://192.168.1.50:7878`.

### Configuración recomendada

- **qBittorrent**: la contraseña inicial aparece en `docker logs qbittorrent`. Ruta por defecto `/data/torrents`, con las categorías `movies` y `tv`.
- **Radarr / Sonarr**: root folders `/data/media/movies` y `/data/media/tv`. Activa *Use Hardlinks instead of Copy*.
- **Jellyfin**: bibliotecas en `/data/media/movies` y `/data/media/tv`.
- **Homepage**: edita `${CONFIG_DIR}/homepage/services.yaml` y añade la IP:puerto de cada servicio.

---

## Acceso remoto con Tailscale

1. Crea una auth key en <https://login.tailscale.com/admin/settings/keys> y ponla en `TS_AUTHKEY`.
2. Tras levantar `tools.yml`, el portátil aparece en el tailnet como `homelab` (`TS_HOSTNAME`).
3. Instala Tailscale en tu móvil o portátil y entra a `http://homelab:8096` (Jellyfin), `http://homelab:5055` (Jellyseerr), etc.
4. *(Opcional)* Para acceder también al resto de tu LAN, aprueba en la consola de Tailscale la ruta de `LAN_SUBNET`.

No hace falta abrir ningún puerto en el router.

---

## Mantenimiento

```bash
# Actualizar un stack (descarga imágenes nuevas y recrea los contenedores)
docker compose -f arr-stack.yml pull && docker compose -f arr-stack.yml up -d
docker compose -f tools.yml pull && docker compose -f tools.yml up -d

# Actuar sobre un solo servicio
docker compose -f arr-stack.yml restart gluetun
docker compose -f arr-stack.yml logs -f radarr

# Parar un stack entero
docker compose -f arr-stack.yml down

# Limpiar imágenes antiguas
docker image prune -f

# Ver cuánto espacio queda
df -h /srv/data
```

**Backup:** basta con copiar `${CONFIG_DIR}` y guardar tu `.env` en un sitio seguro. La biblioteca (`DATA_DIR`) es lo que más ocupa: decide si te merece la pena copiarla o si la puedes volver a descargar.

---

## Solución de problemas

| Síntoma | Causa probable / solución |
|---|---|
| Radarr, Sonarr o qBittorrent no cargan | Gluetun no está sano: revisa `docker logs gluetun` (clave WireGuard incorrecta, país sin servidores...). |
| Radarr o Sonarr no pueden avisar a Jellyfin | Comprueba que `ARR_SUBNET` y `LAN_SUBNET` están bien en `.env`: los usa `FIREWALL_OUTBOUND_SUBNETS` de Gluetun. |
| Las importaciones copian en vez de hacer hardlink | `torrents/` y `media/` no están en el mismo disco, o las rutas no cuelgan del mismo `/data`. |
| Permisos denegados en `/data` | `PUID`/`PGID` del `.env` no coinciden con el dueño de las carpetas (compruébalo con `id $USER`). |
| Homepage muestra "Host validation failed" | Añade la dirección que usas a `HOMEPAGE_ALLOWED_HOSTS`. |
| Los widgets de Homepage no cargan datos | Usa la IP del portátil en las URLs, no el nombre del contenedor (están en stacks distintos). |
| El servidor deja de responder al rato | Se está suspendiendo: revisa [Que no se suspenda](#2-que-no-se-suspenda). |
| El disco se llena | Borra en qBittorrent los torrents ya terminados (el fichero sigue en `media/` gracias al hardlink) y revisa con `df -h`. |
