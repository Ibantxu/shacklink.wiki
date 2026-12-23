# Preguntas Frecuentes (FAQ — `v1.5.0`)

* **¿Necesito abrir puertos en el router?** No; funciona tras NAT y CGNAT 4G/5G sobre NKN/TUNA.
* **Chrome, Google Play Protect o el antivirus de Android avisan al instalar el APK:** es normal en cualquier aplicación distribuida fuera de Google Play con firma propia. Verifica siempre la suma en `SHA256SUMS.txt` antes de instalar.
* **¿Por qué el APK me pide volver a emparejar aunque ya usaba Termux o el PC?** Cada instalación tiene su propia bóveda aislada y clave pública única para la ACL. Emparejas una sola vez y futuras actualizaciones del APK conservan tus estaciones guardadas.
* **WSJT-X / WSJT-Z indicaba puerto COM ocupado:** actualiza a **`v1.3.1` o superior**. El modo *lazy open* deja el puerto libre en reposo y solo lo abre durante `PTT ON`.
* **Eco de altavoces al pulsar PTT en Linux:** elige tu micrófono físico en **Micrófono local (TX)** (no `Monitor of...`); el modo predeterminado omite `Monitor of...` automáticamente.
* **SmartScreen en Windows:** pulsa **Más información → Ejecutar de todas formas** y verifica `SHA256SUMS.txt`.
* **¿Qué diferencia hay entre `:14532` (`rigctld`) y `:22345` (`flrig`) en el dial CAT?** Ambos funcionan dentro del perfil `shack`: `:14532` reenvía el puerto TCP `4532` de Hamlib `rigctld`, y `:22345` reenvía el puerto XML-RPC `12345` de `flrig`.
* **El vúmetro enciende `CLIP` en rojo, ¿qué hago?** Baja ligeramente la ganancia de entrada de la tarjeta de sonido (en la estación para RX o el nivel del micrófono en el cliente para TX) hasta que los picos queden por debajo de `0 dBFS`.
* **¿Por qué el saldo mínimo de estación es `0.005` NKN?** Está alineado con `TunaMinBalance` (`TunaExit`). Si baja de ese umbral, desde `v1.5.0` la estación entra en modo espera sin cerrar el proceso y se reconecta sola al recibir recarga.
* **Cerré la pestaña del navegador y la GUI sigue abierta en segundo plano:** por seguridad (evitar cortar una sesión o túnel al recargar con `F5`), cerrar la pestaña solo suelta el PTT. Para cerrar limpiamente el proceso, pulsa **Salir** en la GUI (o **Detener** en la notificación de Android).
* **¿Pierdo mis datos al actualizar?** No; permanecen en `%LOCALAPPDATA%\ShackLink`, `~/.config/shacklink` (`/var/lib/shacklink`) o en el almacenamiento interno de la app Android.
