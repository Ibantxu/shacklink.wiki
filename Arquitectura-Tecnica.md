# Arquitectura Interna de ShackLink (`v1.4.0`)

* **Transporte P2P (NKN / TUNA):** claves públicas `Ed25519` sin IP pública ni apertura de puertos, compatible con CGNAT 4G/5G mediante 3 túneles multipath simultáneos.
* **Seguridad Zero-Trust:** identidad cifrada en `vault.enc` (DPAPI en Windows / AES-256-GCM en Linux/macOS), lista blanca `acl.json`, puertos expuestos solo en `127.0.0.1` y modo `strict` en `config.json`.
* **Audio Opus, Vúmetros y PTT (`v1.4.0`):** flujo bidireccional Opus (48 kHz mono, 20 ms), medidores RX/TX (`pkg/audio/meter.go` y `/api/meters` con dBFS, *peak-hold* y `CLIP`), mutex exclusivo en TX, Watchdog `500 ms`, TOT `180 s` y apertura bajo demanda (*lazy open*) en `rts:`/`dtr:`.
* **CAT y estabilidad de sesión (`v1.4.0`):** paquete `pkg/cat` (Hamlib `rigctld` TCP persistente y `flrig` XML-RPC), *keepalive* y *backoff* exponencial en `ncp-go`, timeouts en `ProxyTCP`, apagado ordenado (`SIGINT`/`SIGTERM` y `/api/quit`) y `MinStationBalanceNKN = 0.005` alineado con `TunaExit`.
