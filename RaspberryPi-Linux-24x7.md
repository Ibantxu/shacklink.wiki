# Instalación 24/7 en Raspberry Pi, Linux y macOS (`v1.5.0`)

Rutas de datos: `~/.config/shacklink` (usuario normal) o `/var/lib/shacklink` (servicio `systemd` como `root`).

```bash
# Raspberry Pi / Linux sin pantalla (systemd)
chmod +x shacklink-rpi-arm64 && sudo mv shacklink-rpi-arm64 /usr/local/bin/shacklink
sudo shacklink activate --callsign EA2NN --channel hamqth --data /var/lib/shacklink

sudo tee /etc/systemd/system/shacklink.service >/dev/null <<'UNIT'
[Unit]
Description=ShackLink Station 24/7
After=network-online.target sound.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/shacklink station --callsign EA2NN --profiles sdr,packet --data /var/lib/shacklink
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload && sudo systemctl enable --now shacklink
```
