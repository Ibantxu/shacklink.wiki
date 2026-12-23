# Cliente Android (`v1.5.0` · `arm64`)

ShackLink incluye una aplicación Android independiente (**`shacklink-android-arm64.apk`**) para teléfonos y tablets `arm64-v8a` (Android 8.0 / API 26 o superior), sin necesidad de Termux, root ni servidores externos.

## 1. Instalación
1. Descarga **`shacklink-android-arm64.apk`** desde [Releases de GitHub](https://github.com/Ibantxu/shacklink/releases/latest) y verifica su huella en `SHA256SUMS.txt`.
2. Al ser un APK distribuido fuera de Google Play y autofirmado, Chrome, Play Protect o el antivirus del móvil pueden mostrar un aviso de origen desconocido. Permite la instalación para continuar.
3. Al abrir **ShackLink**, concede el permiso de **notificaciones**: mantiene activo el `ForegroundService` con *wake-lock* parcial para que Android no corte el túnel ni el audio al apagar la pantalla.

## 2. Emparejamiento y escucha SDR (OpenWebRX+)
1. Genera un código en tu estación (`shacklink pair-code`) y pega la URI `shacklink://pair?...` en la app (o escanéala desde la estación).
2. Selecciona tu estación y el perfil **`Escuchar SDR: OpenWebRX+`**, pulsa **Conectar** y luego **Abrir OpenWebRX+ en navegador**.
3. OpenWebRX+ se abre dentro de la propia aplicación en `http://127.0.0.1:18073`. Pulsa el botón **Atrás** del móvil para regresar al panel de ShackLink sin desconectar el túnel.

## 3. Audio RX/TX Web (perfil `shack`)
* En salida de audio y micrófono, la app selecciona automáticamente **`Navegador (Web Audio · móvil / sin PulseAudio)`**.
* Para escuchar audio RX, pulsa **Activar altavoz** si el navegador bloqueó el autoreproducido inicial.
* Para transmitir (PTT), concede el permiso de **micrófono** cuando Android lo solicite (solo se autoriza al origen local `127.0.0.1`).

## 4. Cierre y persistencia de datos
* Para detener completamente el servicio en segundo plano y liberar el túnel, pulsa **Detener** en la notificación persistente **"ShackLink activo"**.
* La bóveda (`vault.enc`), la clave aleatoria (`vault.key` `0600`) y las estaciones emparejadas se guardan en el almacenamiento privado de la app y **se conservan al instalar futuras actualizaciones encima**.
