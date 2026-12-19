# Perfiles de Radio, Packet AX.25, Pi-Star y DVSwitch (`v1.4.0`)

Al conectar el cliente, ShackLink mapea únicamente los puertos locales necesarios en `127.0.0.1`:

* **`shack`:** RDP `127.0.0.1:13389` (`3389/tcp`), VNC `:15900` (`5900/tcp`), Hamlib `:14532` (`4532/tcp`), `flrig` XML-RPC `:22345` (`12345/tcp`), `flrig`/DXSpider `:17300` (`7300/tcp`) + Audio Opus RX/TX, vúmetro, CAT y PTT.
* **`sdr`:** OpenWebRX+ `127.0.0.1:18073` (`8073/tcp`), SpyServer `:15555` (`5555/tcp`).
* **`packet`:** LinBPQ AXUDP `127.0.0.1:10093` (`10093/udp`).
* **`pistar` / `dvswitch`:** Panel `:18080` (`80/tcp`), SSH `:12222` (`22/tcp`), USRP `:34001` y `:32001` (`udp`).
* **`custom`:** `--profile custom --proto tcp --local-port 18080 --remote-port 8080`.

### Modo `strict` (`config.json`)
```json
{
  "callsign": "EA2NN",
  "security_mode": "strict",
  "allow_ports": ["tcp:3389", "tcp:12345", "tcp:8073", "udp:10093"]
}
```
