# Preguntas Frecuentes (FAQ — `v1.4.0`)

* **¿Necesito abrir puertos en el router?** No; funciona tras NAT y CGNAT 4G/5G sobre NKN/TUNA.
* **WSJT-X / WSJT-Z indicaba puerto COM ocupado:** actualiza a **`v1.3.1`**. El modo *lazy open* deja el puerto libre en reposo y solo lo abre durante `PTT ON`.
* **Eco de altavoces al pulsar PTT en Linux:** elige tu micrófono físico en **Micrófono local (TX)** (no `Monitor of...`); desde `v1.3.0` el modo predeterminado omite `Monitor of...` automáticamente.
* **SmartScreen en Windows:** pulsa **Más información → Ejecutar de todas formas** y verifica `SHA256SUMS.txt`.
* **¿Qué diferencia hay entre `:14532` (`rigctld`) y `:22345` (`flrig`) en el dial CAT?** Ambos funcionan dentro del perfil `shack`: `:14532` reenvía el puerto TCP `4532` de Hamlib `rigctld`, y `:22345` reenvía el puerto XML-RPC `12345` de `flrig` (añadido en `v1.4.0`).
* **El vúmetro enciende `CLIP` en rojo, ¿qué hago?** Baja ligeramente la ganancia de entrada de la tarjeta de sonido (en la estación para RX o el nivel del micrófono en el cliente para TX) hasta que los picos queden por debajo de `0 dBFS`.
* **¿Por qué el saldo mínimo de estación es `0.005` NKN?** En `v1.4.0`, `MinStationBalanceNKN` se alineó con `TunaMinBalance` (`TunaExit`) para avisar antes de abrir escucha en lugar de fallar después al crear la sesión TUNA. El bono gratuito de 1 GB cubre ampliamente ese margen.
* **Cerré la pestaña del navegador y la GUI sigue abierta en segundo plano:** por seguridad (evitar cortar una sesión o túnel al recargar con `F5`), cerrar la pestaña solo suelta el PTT. Para cerrar limpiamente el proceso, pulsa el botón **Salir** en la GUI (o envía `SIGINT`/`SIGTERM`).
* **¿Pierdo mis datos al actualizar?** No; permanecen en `%LOCALAPPDATA%\ShackLink` o `~/.config/shacklink` (`/var/lib/shacklink`).
