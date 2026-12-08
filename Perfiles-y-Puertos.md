# Perfiles de Radio, Packet AX.25, Pi-Star y DVSwitch

Por seguridad, ShackLink nunca expone toda la red local de tu cuarto de radio, sino únicamente los puertos locales (`127.0.0.1`) estrictamente necesarios para cada perfil operativo.

### Acceso directo en 1 clic desde la aplicación gráfica (v1.2.0)
Si utilizas la aplicación gráfica (**ShackLink**), al conectar en modo **Cliente** no necesitas recordar puertos:
* En el perfil **Cuarto de radio (`shack`)** dispones de los botones **Abrir Escritorio Remoto** y **Copiar dirección CAT (`127.0.0.1:14532`)**.
* En el perfil **Escuchar SDR (`sdr`)** dispones del botón **Abrir OpenWebRX+ en el navegador**.

---

### Tabla completa de perfiles preconfigurados

Al conectar desde la GUI o consola (`shacklink client --station INDICATIVO --profile NOMBRE`), los puertos remotos de la estación se mapean en tu equipo local (`127.0.0.1`):

* **`shack` (Cuarto de radio Windows/Linux):**
  * Escritorio Remoto (RDP): `127.0.0.1:13389` → Estación `3389/tcp`
  * Hamlib (`rigctld`): `127.0.0.1:14532` → Estación `4532/tcp`
  * flrig / WSJT-X / DXSpider: `127.0.0.1:17300` → Estación `7300/tcp`
* **`sdr` (Receptores SDR remotos tras CGNAT):**
  * OpenWebRX+: `127.0.0.1:18073` → Estación `8073/tcp` (abre `http://127.0.0.1:18073` en tu navegador)
  * SpyServer: `127.0.0.1:15555` → Estación `5555/tcp` (conecta SDR# a `127.0.0.1:15555`)
* **`packet` (Enlaces LinBPQ AXUDP):**
  * Puente AXUDP bidireccional: `127.0.0.1:10094` → Estación `10093/udp`
* **`pistar` (Hotspots digitales Pi-Star / WPSD):**
  * Panel web HTTP: `127.0.0.1:18080` → Estación `80/tcp`
  * Panel web HTTPS: `127.0.0.1:18443` → Estación `443/tcp`
* **`dvswitch` (Pasarelas DMR/YSF/AllStarLink):**
  * Paneles web: `127.0.0.1:18080` (`80/tcp`) y `127.0.0.1:18081` (`8080/tcp`)
  * Asterisk AMI: `127.0.0.1:15038` → Estación `5038/tcp`
  * Flujo audio/control USRP: `127.0.0.1:50001-50002` → Estación `50001-50002/udp`

### Habilitar perfiles adicionales o puertos personalizados en la Estación
Por defecto, la estación habilita los perfiles base (`shack`, `sdr`, `packet`). Si deseas permitir también `pistar`, `dvswitch` o algún puerto específico de radioafición dentro de la lista blanca (como VNC `5900` o `rtl_tcp` `1234`), arranca la estación añadiendo `--profiles` y `--allow-ports`:

    shacklink station --callsign TU_INDICATIVO --profiles shack,sdr,packet,pistar,dvswitch --allow-ports tcp:5900,tcp:1234
