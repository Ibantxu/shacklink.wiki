# Arquitectura Interna de ShackLink (`v1.3.1`)

* **Transporte P2P (NKN / TUNA):** claves públicas `Ed25519` sin IP pública ni apertura de puertos, compatible con CGNAT 4G/5G mediante 3 túneles multipath simultáneos.
* **Seguridad Zero-Trust:** identidad cifrada en `vault.enc` (DPAPI en Windows / AES-256-GCM en Linux/macOS), lista blanca `acl.json`, puertos expuestos solo en `127.0.0.1` y modo `strict` en `config.json`.
* **Audio Opus y PTT `v1.3.1`:** flujo bidireccional Opus (48 kHz mono, 20 ms), mutex exclusivo en TX, Watchdog `500 ms`, TOT `180 s` y apertura bajo demanda (*lazy open*) en `rts:`/`dtr:`.
