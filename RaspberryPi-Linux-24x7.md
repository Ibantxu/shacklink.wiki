# Instalación 24/7 en Raspberry Pi y Linux (systemd)

En sistemas Linux y Raspberry Pi (64-bit ARM64 o 32-bit ARMv7), la bóveda local `vault.enc` de ShackLink utiliza cifrado **AES-256-GCM** vinculado al hardware del dispositivo.

Desde **ShackLink v1.2.0**, el programa selecciona automáticamente la carpeta de datos estándar si no indicas `--data`:
* **Usuario normal (escritorio):** `~/.config/shacklink`
* **Servicio del sistema (`root` / `systemd`):** `/var/lib/shacklink`

---

## Opción A: Linux de escritorio con ventana (1 clic)

Si usas un PC con entorno gráfico (Linux Mint, Ubuntu, Debian, etc.), descarga `shacklink-gui-linux-amd64` y `shacklink-linux-amd64` en la misma carpeta, abre la interfaz gráfica, activa tu indicativo en **Mi cuarto de radio (Estación)** y pulsa el interruptor **Arrancar automáticamente 24/7** para que ShackLink configure el servicio `systemd` automáticamente.

---

## Opción B: Raspberry Pi o servidor Linux sin pantalla (manual)

Ideal para receptores **OpenWebRX+**, servidores **SpyServer** o nodos **LinBPQ** desatendidos 24/7.

### 1. Descargar el binario e instalarlo en el sistema
Descarga el binario correspondiente a tu arquitectura desde la [última Release](https://github.com/Ibantxu/shacklink/releases/latest) (por ejemplo `shacklink-rpi-arm64` para Raspberry Pi 3/4/5 de 64 bits o `shacklink-linux-amd64` para PC/Proxmox):

    sudo mkdir -p /opt/shacklink /var/lib/shacklink
    sudo cp shacklink-rpi-arm64 /opt/shacklink/shacklink
    sudo chmod +x /opt/shacklink/shacklink

### 2. Activar el indicativo de la estación
Ejecuta el proceso de verificación como `root` (usará `/var/lib/shacklink` por defecto, aunque puedes pasarlo explícitamente con `--data`):

    sudo /opt/shacklink/shacklink activate --callsign TU_INDICATIVO --channel hamqth --data /var/lib/shacklink

*(Si la estación es un receptor SDR o nodo remoto, puedes usar el mismo indicativo base y diferenciarla después al emparejarla con `--label "SDR-Monte"`).*

### 3. Crear el servicio systemd (arranque automático)
Crea el archivo `/etc/systemd/system/shacklink-station.service` con tu editor (`sudo nano /etc/systemd/system/shacklink-station.service`) sustituyendo `TU_INDICATIVO`:

    [Unit]
    Description=ShackLink Station (TU_INDICATIVO)
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=simple
    ExecStart=/opt/shacklink/shacklink station --callsign TU_INDICATIVO --data /var/lib/shacklink
    Restart=always
    RestartSec=10
    WorkingDirectory=/var/lib/shacklink

    [Install]
    WantedBy=multi-user.target

Activa y arranca el servicio:

    sudo systemctl daemon-reload
    sudo systemctl enable --now shacklink-station.service

### 4. Generar el código QR/URI de emparejamiento
Para autorizar tu portátil o PC remoto, genera un código de emparejamiento temporal de un solo uso sin detener el servicio:

    sudo /opt/shacklink/shacklink pair-code --data /var/lib/shacklink
