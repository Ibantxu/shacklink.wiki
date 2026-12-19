# ShackLink Official Documentation (`v1.4.0`)

For the complete single-page manual with examples, see **[docs/MANUAL_EN.md](https://github.com/Ibantxu/shacklink/blob/main/docs/MANUAL_EN.md)**.

* **Binaries (`SHA256SUMS.txt`):** `ShackLink-Setup-windows-amd64.exe`, `shacklink-gui-linux-amd64`, `shacklink-linux-amd64`, `shacklink-rpi-arm64`, `shacklink-rpi-armv7`, `shacklink-darwin-arm64`, `shacklink-darwin-amd64`.
* **Windows Example (`COM2` RTS + WSJT-Z coexistence):**
  `shacklink-cli.exe station --callsign YOUR_CALLSIGN --audio-in "High Definition" --audio-out "Speakers (2- High Definition" --ptt "rts:COM2"`
* **Linux / RPi Example:**
  `sudo shacklink station --callsign YOUR_CALLSIGN --profiles sdr,packet --data /var/lib/shacklink`
* **New in `v1.4.0`:** Live RX/TX VU meters (dBFS, peak-hold, `CLIP`), live CAT dial (`rigctld` / `flrig`), TUNA/NCP backoff + keepalive, graceful GUI shutdown, and aligned `0.005` NKN minimum station balance.
* **Client Loopback (`127.0.0.1`):** RDP `:13389`, VNC `:15900`, Hamlib `:14532`, `flrig` XML-RPC `:22345`, `flrig`/DXSpider `:17300`, OpenWebRX+ `:18073`, SpyServer `:15555`, LinBPQ `:10094/udp` (`10093/udp`).
