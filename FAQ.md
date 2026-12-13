# Preguntas Frecuentes (FAQ — `v1.3.1`)

* **¿Necesito abrir puertos en el router?** No; funciona tras NAT y CGNAT 4G/5G sobre NKN/TUNA.
* **WSJT-X / WSJT-Z indicaba puerto COM ocupado:** actualiza a **`v1.3.1`**. El modo *lazy open* deja el puerto libre en reposo y solo lo abre durante `PTT ON`.
* **Eco de altavoces al pulsar PTT en Linux:** elige tu micrófono físico en **Micrófono local (TX)** (no `Monitor of...`); desde `v1.3.0` el modo predeterminado omite `Monitor of...` automáticamente.
* **SmartScreen en Windows:** pulsa **Más información → Ejecutar de todas formas** y verifica `SHA256SUMS.txt`.
* **¿Pierdo mis datos al actualizar?** No; permanecen en `%LOCALAPPDATA%\ShackLink` o `~/.config/shacklink` (`/var/lib/shacklink`).
