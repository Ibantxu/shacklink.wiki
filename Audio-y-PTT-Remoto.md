# Audio Bidireccional Opus (RX/TX) y PTT Remoto (`v1.3.1`)

ShackLink integra audio bidireccional nativo en códec **Opus** (48 kHz mono, 20 ms) con exclusividad de operador en transmisión.

## 1. Configurar la Estación
```bash
shacklink audio-devices
```
* **`--audio-in`:** entrada desde la emisora para Audio RX (`32 kbps` por defecto).
* **`--audio-out`:** salida hacia la emisora para Audio TX (`24 kbps`).
* **`--ptt`:** `none`, `flrig` (`127.0.0.1:12345`), `hamlib` (`127.0.0.1:4532`), `rts:COM2` o `dtr:COM2`.

### Convivencia con WSJT-X / WSJT-Z (*Lazy Open*, `v1.3.1`)
Desde **`v1.3.1`**, los modos `rts:` y `dtr:` **no bloquean el puerto COM/TTY en reposo**: solo lo abren al recibir `PTT ON` y lo cierran al soltar `PTT OFF`. Así WSJT-X, WSJT-Z o tu logger pueden leer la frecuencia por CAT mientras ShackLink corre 24/7.

### Ejemplos
```powershell
# Windows con microHAM / USB en COM2
& "C:\Program Files\ShackLink\shacklink-cli.exe" station --callsign EA2NN --audio-in "High Definition" --audio-out "Altavoces (2- High Definition" --ptt "rts:COM2"
```
```bash
# Cliente remoto
shacklink client --station MI_SHACK --profile shack --audio-rx --audio-tx
```
*Protecciones:* Watchdog (`500 ms`), TOT (`180 s`), corte por pérdida de foco y filtro automático de entradas `Monitor of...` en Linux.
