# Hoja de Ruta (Roadmap) de ShackLink

ShackLink es un proyecto vivo desarrollado desde **Casillas Radio Club (EA4RKC)** y mantenido por **EA2NN** con el objetivo de facilitar la operación remota a toda la comunidad de radioaficionados sin complicaciones técnicas.

---

## Versión actual: `v1.2.0` (Estable — Publicada)

### Novedades incorporadas en `v1.1.2` y `v1.2.0`
* **Instalador nativo para Windows (`ShackLink-Setup-windows-amd64.exe`):** asistente clásico (*Siguiente → Siguiente → Finalizar*) con elección de carpeta, accesos directos y actualizaciones limpias que conservan siempre tu bóveda y tus GB.
* **Interfaz gráfica rediseñada «en 2 tarjetas»:** separación clara entre *Mi cuarto de radio (Estación)* y *Conectarme desde fuera (Cliente)*, botones de lanzamiento en 1 clic (Escritorio Remoto, OpenWebRX+, copia de CAT) y consola técnica oculta bajo desplegable.
* **Interruptor de servicio 24/7 en 1 clic:** activa o desactiva el arranque desatendido en Windows (`S4U`) y Linux (`systemd`) desde la propia ventana sin abrir PowerShell ni terminal.
* **Ruta de datos única, importador 1 clic y soporte multiusuario:** carpeta estándar del sistema (`%LOCALAPPDATA%\ShackLink` / `~/.config/shacklink`), importador seguro desde carpetas antiguas y detección automática con modo monitor de solo lectura entre distintas cuentas de Windows.
* **Estabilidad en sesiones largas (SDR, SSTV, WEFAX, WSJT-X):** 3 túneles multipath simultáneos con conmutación automática y recuperación continua tras reinicios de nodos relé.
* **Blindaje de saldo:** liquidación frecuente y corte limpio automático al alcanzar `0.00 GB`.

### Base consolidada desde `v1.1.x`
* **Túneles P2P cifrados E2E** sobre la red descentralizada **NKN/TUNA** con flota propia de nodos relé de baja latencia.
* **Binarios nativos** para Windows 64-bit, Linux x86_64 y Raspberry Pi (ARM64 y ARMv7).
* **Perfiles listos para operar:** `shack` (RDP + Hamlib CAT + flrig/DXSpider), `sdr` (OpenWebRX+ / SpyServer), `packet` (LinBPQ AXUDP), `pistar` y `dvswitch`.
* **Activación y recargas sin criptomonedas:** 1 GB gratuito vía HamQTH/Winlink y bonos sin caducidad en [ea2nn.com/shacklink/](https://ea2nn.com/shacklink/).

---

## Próximas mejoras previstas

### Fase siguiente — Audio directo y telemetría visual (`v1.3.x`)
* **Audio bidireccional nativo integrado:** canal de audio Opus de baja latencia incorporado directamente en ShackLink para operar SSB/CW en remoto sin depender del audio de Escritorio Remoto ni cables virtuales.
* **Indicador visual de consumo en tiempo real:** contador de MB/hora y caudal en directo dentro de la interfaz gráfica.
* **Firma de código de instalador Windows:** eliminar el aviso inicial de Windows SmartScreen conforme crezca la adopción de la comunidad.

### Futuro — Movilidad y gestión de radioclubes (`v1.4.x`)
* **Cliente ligero para Android / tablet:** conexión rápida desde el móvil para escuchar tu OpenWebRX+ o controlar tu hotspot Pi-Star en portable o en coche.
* **Modo Multi-Operador para Radioclubes:** gestión de permisos temporales por indicativo para que un radioclub (`EA4RKC`, etc.) pueda ceder el uso de su estación remota a sus socios por franjas horarias.
* **Arquitectura de control federada y tolerante a desconexiones:** caché local firmada offline para que las estaciones sigan operando de forma autónoma incluso ante cortes de red hacia la API de activación.

---

¿Tienes alguna sugerencia o caso de uso en tu cuarto de radio que te gustaría ver en futuras versiones? Abre un aviso en [GitHub Issues](https://github.com/Ibantxu/shacklink/issues) o contacta vía radio / Winlink con **EA2NN**.
