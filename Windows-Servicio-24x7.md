# Arranque desatendido 24/7 en Windows (`v1.4.0`)

La bóveda local `vault.enc` se cifra con **DPAPI** ligada al usuario de Windows y los datos se guardan en **`%LOCALAPPDATA%\ShackLink`** (conservándose intactos al actualizar o desinstalar).

1. Instala **`ShackLink-Setup-windows-amd64.exe`** (v1.4.0, incluye vúmetros RX/TX, dial CAT y cierre ordenado).
2. Abre **ShackLink**, activa tu indicativo (o pulsa **Importar datos existentes**), configura Audio RX/TX y PTT, y activa **Arrancar automáticamente 24/7 con Windows** (crea la tarea `ShackLink-Station` en modo `S4U`).
3. Con `--ptt "rts:COM2"`, el modo *lazy open* de `v1.3.1` mantiene `COM2` libre en reposo para WSJT-X/Z.
