# Hoja de Ruta (Roadmap) de ShackLink

* **`v1.5.0` (Actual):** cliente Android `arm64` independiente (APK con `ForegroundService` + `WebView`, sin NDK ni Termux), Audio RX/TX web por WebSocket + Web Audio API, blindaje HTTP local (`Host`/`Origin`, cookie `HttpOnly; SameSite=Strict`, `X-ShackLink-Token`), clave de bóveda aleatoria `vault.key` (`0600`), respaldo DNS en Go puro y modo espera/autorecuperación de saldo en estación.
* **`v1.4.0`:** vúmetros RX/TX en vivo (dBFS, *peak-hold*, `CLIP`), dial CAT en tiempo real (`rigctld` y `flrig` XML-RPC en `:22345`), *keepalive*/*backoff* exponencial en `ncp-go`, timeouts en `ProxyTCP`, cierre ordenado en GUI y saldo mínimo alineado (`0.005` NKN).
* **`v1.3.1`:** apertura bajo demanda (*lazy open*) en PTT serie (`rts:` / `dtr:`) para convivencia con WSJT-X/Z.
* **`v1.3.0`:** audio bidireccional nativo en Opus (RX/TX), PTT (`flrig`, `hamlib`, serie), Watchdog/TOT, modo `strict` y binarios macOS.
* **`v1.2.0`:** instalador Windows, GUI en 2 tarjetas, interruptor 24/7 en 1 clic y túneles multipath.
* **Próximos hitos:** telemetría adicional (S-Meter / SWR), control de frecuencia y modo desde la GUI, y cliente iOS / mejoras de interfaz móvil.
