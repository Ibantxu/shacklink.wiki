# Instalación 24/7 en Raspberry Pi y Linux (systemd)

En sistemas Linux y Raspberry Pi (64-bit ARM64 o 32-bit ARMv7), la bóveda local `vault.enc` de ShackLink utiliza cifrado **AES-256-GCM** vinculado al hardware del dispositivo, permitiendo ejecutar la estación como un servicio desatendido del sistema (`systemd`) sin necesidad de interfaz gráfica.

### 1. Descargar el binario e instalarlo en el sistema
Descarga el binario correspondiente a tu arquitectura desde la [última Release](https://github.com/Ibantxu/shacklink/releases/latest) (por ejemplo `shacklink-rpi-arm64` para Raspberry Pi 3/4/5 de 64 bits o `shacklink-linux-amd64` para PC):

    sudo mkdir -p /opt/shacklink /var/lib/shacklink
    sudo cp shacklink-rpi-arm64 /opt/shacklink/shacklink
    sudo chmod +x /opt/shacklink/shacklink

### 2. Activar el indicativo de la estación
Ejecuta el proceso de verificación indicando el directorio persistente `/var/lib/shacklink`:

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
Para autorizar tu portátil o PC remoto, consulta el estado o genera un código de emparejamiento temporal de 5 minutos sin detener el servicio:

    sudo /opt/shacklink/shacklink pair-code --data /var/lib/shacklink
