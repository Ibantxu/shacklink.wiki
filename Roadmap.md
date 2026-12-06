# Hoja de Ruta (Roadmap) de ShackLink

ShackLink es un proyecto vivo desarrollado desde **Casillas Radio Club (EA4RKC)** y mantenido por **EA2NN** con el objetivo de facilitar la operación remota a toda la comunidad de radioaficionados.

---

## Versión actual: `v1.1.1` (Estable — Publicada)
* **Túneles P2P cifrados E2E** sobre red NKN/TUNA con flota redundante de 7 nodos relé propios.
* **Aplicaciones gráficas (`GUI`) y de consola (`CLI`)** para Windows 64-bit, Linux x86_64 y Raspberry Pi (ARM64 y ARMv7).
* **Perfiles listos para operar:** `shack` (RDP + Hamlib CAT + flrig/DXSpider), `sdr` (OpenWebRX+ / SpyServer), `packet` (LinBPQ AXUDP), `pistar` y `dvswitch`.
* **Arranque desatendido 24/7:** soporte nativo para tareas S4U con bóveda DPAPI en Windows y servicios `systemd` en Linux/Raspberry Pi.
* **Sistema de activación y recargas sin criptomonedas:** 1 GB gratuito vía HamQTH/Winlink y recargas automáticas por indicativo sin caducidad.

---

## Próximas mejoras previstas

### Fase 2 — Experiencia de usuario y audio directo (`v1.2.x`)
* **Audio bidireccional nativo integrado:** canal de audio Opus de baja latencia incorporado directamente en ShackLink para operar SSB/CW en remoto sin depender del audio de Escritorio Remoto ni configurar cables virtuales complejos.
* **Selección automática del mejor relé:** prueba de latencia (`ping`) automática al arrancar para elegir siempre el nodo relé más rápido según la ubicación geográfica del operador.
* **Indicador visual de consumo en tiempo real:** barra de progreso y contador de MB/hora en directo dentro de la interfaz gráfica.

### Fase 3 — Movilidad y gestión de radioclubes (`v1.3.x`)
* **Cliente ligero para Android / tablet:** conexión rápida desde el móvil para escuchar tu OpenWebRX+ o controlar tu hotspot Pi-Star cuando vas en portable o en coche.
* **Modo Multi-Operador para Radioclubes:** gestión de permisos temporales por indicativo para que un radioclub (`EA4RKC`, etc.) pueda ceder el uso de su estación remota a sus socios por franjas horarias.
* **Instalador automático (`.msi` / `.deb`):** asistentes de instalación en un clic que registran el servicio 24/7 sin necesidad de abrir PowerShell ni terminal.

---

¿Tienes alguna sugerencia o caso de uso en tu cuarto de radio que te gustaría ver en futuras versiones? Abre un aviso en la pestaña **[Issues](../../issues)** del repositorio o contacta vía radio / Winlink con **EA2NN**.
