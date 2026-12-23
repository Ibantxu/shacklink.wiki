# Audio Opus (RX/TX), Web Audio, Vúmetro, CAT y PTT Remoto (`v1.5.0`)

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

## 2. Vúmetro RX/TX y Lectura CAT en vivo (`v1.4.0`)
* **Vúmetros RX/TX (`/api/meters`):** 4 barras en la GUI (estación y cliente, RX y TX) con escala en dBFS, *peak-hold* y testigo `CLIP` para ajustar ganancias sin saturar.
* **Dial CAT (`/api/cat` y `/api/cat/config`):** muestra frecuencia en MHz, modo, ancho de banda (Hz) y estado `RX` / `PTT ON` usando `rigctld` (`127.0.0.1:4532` en estación / `:14532` por túnel) o `flrig` (`127.0.0.1:12345` en estación / `:22345` por túnel). Puede activarse o cambiarse en caliente.

## 3. Audio RX/TX en Navegador / Android (`v1.5.0`)
* La GUI añade el dispositivo virtual **`Navegador (Web Audio · móvil / sin PulseAudio)`** tanto para salida RX (`/api/ws/audio/rx`) como para micrófono TX (`/api/ws/audio/tx`).
* El backend Go mantiene la codificación/decodificación Opus hacia la estación y entrega PCM16 mono 48 kHz por WebSocket local al navegador o WebView Android, sin depender de PulseAudio ni ALSA.
