# ShackLink Official Documentation (`v1.5.0`)

For the complete single-page manual with examples, see **[docs/MANUAL_EN.md](https://github.com/Ibantxu/shacklink/blob/main/docs/MANUAL_EN.md)**.

* **Binaries (`SHA256SUMS.txt`):** `ShackLink-Setup-windows-amd64.exe`, `shacklink-gui-linux-amd64`, `shacklink-linux-amd64`, `shacklink-rpi-arm64`, `shacklink-rpi-armv7`, `shacklink-darwin-arm64`, `shacklink-darwin-amd64`, `shacklink-android-arm64.apk`.
* **Windows Example (`COM2` RTS + WSJT-Z coexistence):**
  `shacklink-cli.exe station --callsign YOUR_CALLSIGN --audio-in "High Definition" --audio-out "Speakers (2- High Definition" --ptt "rts:COM2"`
* **Linux / RPi Example:**
  `sudo shacklink station --callsign YOUR_CALLSIGN --profiles sdr,packet --data /var/lib/shacklink`
* **New in `v1.5.0`:** Standalone **Android arm64 APK** (`ForegroundService` + `WebView` + static Go backend on `127.0.0.1:18081`), **Web Audio RX/TX** over WebSockets (no PulseAudio required), strict local HTTP hardening (`Host`/`Origin`, `HttpOnly; SameSite=Strict` cookie, `X-ShackLink-Token`), random `vault.key` (`0600`), pure-Go DNS fallback, and station balance standby/auto-recovery.
* **Client Loopback (`127.0.0.1`):** RDP `:13389`, VNC `:15900`, Hamlib `:14532`, `flrig` XML-RPC `:22345`, `flrig`/DXSpider `:17300`, OpenWebRX+ `:18073`, SpyServer `:15555`, LinBPQ `:10094/udp` (`10093/udp`).
