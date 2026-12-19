# Hoja de Ruta (Roadmap) de ShackLink

* **`v1.4.0` (Actual):** vúmetros RX/TX en vivo (dBFS, *peak-hold*, `CLIP`), dial CAT en tiempo real (`rigctld` y `flrig` XML-RPC en `:22345`), *keepalive*/*backoff* exponencial en `ncp-go`, timeouts en `ProxyTCP`, cierre ordenado en GUI y saldo mínimo alineado (`0.005` NKN).
* **`v1.3.1`:** apertura bajo demanda (*lazy open*) en PTT serie (`rts:` / `dtr:`) para convivencia con WSJT-X/Z.
* **`v1.3.0`:** audio bidireccional nativo en Opus (RX/TX), PTT (`flrig`, `hamlib`, serie), Watchdog/TOT, modo `strict` y binarios macOS.
* **`v1.2.0`:** instalador Windows, GUI en 2 tarjetas, interruptor 24/7 en 1 clic y túneles multipath.
* **Próximos hitos:** cliente Android (`arm64`, `v1.5.0`), telemetría adicional (S-Meter / SWR) y control de frecuencia desde la GUI.
