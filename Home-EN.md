# ShackLink Official Documentation (`v1.3.1`)

For the complete single-page manual with examples, see **[docs/MANUAL_EN.md](https://github.com/Ibantxu/shacklink/blob/main/docs/MANUAL_EN.md)**.

* **Binaries (`SHA256SUMS.txt`):** `ShackLink-Setup-windows-amd64.exe`, `shacklink-gui-linux-amd64`, `shacklink-linux-amd64`, `shacklink-rpi-arm64`, `shacklink-rpi-armv7`, `shacklink-darwin-arm64`, `shacklink-darwin-amd64`.
* **Windows Example (`COM2` RTS + WSJT-Z coexistence):**
  `shacklink-cli.exe station --callsign YOUR_CALLSIGN --audio-in "High Definition" --audio-out "Speakers (2- High Definition" --ptt "rts:COM2"`
* **Linux / RPi Example:**
  `sudo shacklink station --callsign YOUR_CALLSIGN --profiles sdr,packet --data /var/lib/shacklink`
* **Client Loopback (`127.0.0.1`):** RDP `:13389`, VNC `:15900`, Hamlib `:14532`, `flrig` `:17300`, OpenWebRX+ `:18073`, SpyServer `:15555`, LinBPQ `:10093/udp`.
