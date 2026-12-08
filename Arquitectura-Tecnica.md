# Enciclopedia Técnica: Arquitectura Interna de ShackLink

Esta página documenta el funcionamiento interno de **ShackLink** (`v1.2.0`) para radioaficionados con perfil técnico, administradores de sistemas y desarrolladores interesados en la seguridad y el transporte de red.

---

## 1. Visión general de la arquitectura

ShackLink elimina la necesidad de direcciones IP públicas, apertura de puertos (NAT/UPnP) o servidores VPN centrales que vean el tráfico en claro mediante una arquitectura en tres capas:

1. **Plano de Transporte Descentralizado (NKN / TUNA):** enrutamiento P2P sobre claves públicas criptográficas (`Ed25519`) sin depender de direcciones IP.
2. **Malla Escalable de Nodos Relé de Baja Latencia:** nodos relé distribuidos en la red TUNA cuya capacidad crece dinámicamente con el número de usuarios, garantizando conectividad directa incluso bajo doble CGNAT móvil 4G/5G.
3. **Plano de Activación y Cuotas (API NOC):** servicio ligero de verificación de indicativos y auditoría de cuotas que nunca participa en el plano de datos ni puede inspeccionar el contenido cifrado de los túneles.

---

## 2. Túneles multipath y sesiones largas sin cortes

Cuando una **Estación** arranca (`shacklink station`):
1. Carga desde su bóveda cifrada (ubicada por defecto en `%LOCALAPPDATA%\ShackLink` en Windows, `~/.config/shacklink` en Linux de usuario o `/var/lib/shacklink` como servicio `root`) su par de claves criptográficas persistentes **Ed25519**.
2. Abre conexiones salientes TLS/WebSocket hacia la red NKN y levanta **3 túneles TUNA multipath simultáneos** hacia distintos nodos relé de baja latencia, sin abrir ningún puerto entrante en el router local.
3. Esta redundancia multipath permite mantener sesiones continuas de larga duración (SDR en OpenWebRX+, SSTV, WEFAX, WSJT-X o Escritorio Remoto) con conmutación transparente y recuperación automática ante el reinicio o mantenimiento de cualquiera de los relés.
4. Cuando el **Cliente** conecta (`shacklink client`), resuelve la clave pública de la estación emparejada, negocia el túnel cifrado de extremo a extremo y expone únicamente los puertos locales en la interfaz de bucle invertido (`127.0.0.1`).

### Transporte TCP y UDP nativo
* **Tráfico TCP** (RDP `3389`, Hamlib `4532`, OpenWebRX+ `8073`, SpyServer `5555`): cada conexión local en el cliente abre un flujo multiplexado independiente dentro del túnel cifrado hacia el puerto destino en la estación.
* **Tráfico UDP** (LinBPQ `AXUDP 10093`, audio `USRP` de DVSwitch `50001-50002`): ShackLink encapsula los datagramas UDP con preservación de fronteras de paquete y tabla de sesiones por puerto origen, permitiendo enlaces bidireccionales en tiempo real sin sobrecarga de retransmisión TCP.

---

## 3. Modelo de Seguridad Zero-Trust

ShackLink está diseñado desde su núcleo para impedir que pueda utilizarse como proxy abierto hacia Internet o como herramienta ajena a la radioafición:

### A) Validación obligatoria de licencia / indicativo
Antes de operar, cada estación debe demostrar la titularidad de un indicativo válido mediante desafío criptográfico temporal enviado al correo electrónico registrado en **HamQTH** o vía correo de radioafición **Winlink** (`INDICATIVO@winlink.org`).

### B) Emparejamiento mutuo y ACL local
* El comando `shacklink pair-code` (o el botón equivalente en la GUI) genera un token efímero de un solo uso que contiene la clave pública de la estación y un secreto de desafío.
* Al emparejarse, el cliente y la estación intercambian sus claves públicas. La estación registra la clave pública del cliente en su lista local de control de acceso (`authorized_clients`).
* Cualquier paquete entrante que no esté firmado por una clave pública presente en la ACL local de la estación es descartado silenciosamente antes de abrir ningún socket.

### C) Lista blanca estricta de puertos en `127.0.0.1`
La estación nunca enruta tráfico hacia la red LAN ni hacia Internet. Únicamente permite conexiones hacia `127.0.0.1` en los puertos explícitamente autorizados por los perfiles activos (`shack`, `sdr`, `packet`, `pistar`, `dvswitch`) o declarados mediante `--allow-ports`.

### D) Almacenamiento cifrado (`vault.enc`) y aislamiento multiusuario
Las claves privadas de identidad y los tokens de sesión nunca se guardan en texto plano:
* **Windows:** cifrado mediante la API nativa del sistema operativo **DPAPI** (`CryptProtectData`), vinculando la clave estrictamente al perfil del usuario de Windows y a la máquina física (nunca a nivel global de equipo).
* **Linux y Raspberry Pi:** cifrado autenticado **AES-256-GCM** con clave derivada (`PBKDF2-SHA256`) a partir del identificador único de hardware de la placa (`/etc/machine-id` y número de serie).
* **Detección entre sesiones sin exponer secretos:** al arrancar en modo estación, ShackLink publica un pequeño fichero de estado público de solo lectura (`C:\ProgramData\ShackLink\station-status.json` en Windows o `/run/shacklink-station.json` en Linux) que contiene únicamente PID, usuario propietario, indicativo, dirección pública y versión —nunca claves ni semillas—. Esto permite que la GUI abierta desde otra cuenta (por ejemplo, una sesión RDP distinta) detecte la estación activa, muestre el saldo en modo solo lectura y bloquee la creación de instancias duplicadas sin debilitar el cifrado DPAPI.

---

## 4. Control de caudal, contabilidad y watchdog de saldo

* **Limitador de ancho de banda (`3,5 Mbps` sostenidos):** cada túnel incorpora un regulador *Token Bucket* configurado a `3,5 Mbps`, suficiente para operar Escritorio Remoto fluido, cascadas SDR en OpenWebRX+ y enlaces digitales, evitando la saturación de enlaces 4G/5G o abusos de descarga masiva.
* **Medición unidireccional y liquidación frecuente:** la estación contabiliza exclusivamente los bytes leídos desde los servicios locales y enviados hacia el cliente (**Estación → Cliente**), con liquidaciones frecuentes de micropagos para evitar cortes en transferencias sostenidas. El tráfico de control ascendente (**Cliente → Estación**) no consume cuota.
* **Watchdog autónomo de saldo:** la estación verifica periódicamente su saldo disponible con tolerancia a fallos puntuales de consulta (*fail-open* ante microcortes de red) y realiza un cierre limpio automático si el saldo llega a `0.00 GB`.
* **Resiliencia ante cortes de red:** los túneles P2P se negocian directamente entre estación y cliente sobre NKN/TUNA. Si la API de control sufre una interrupción temporal, las sesiones activas y los emparejamientos ya autorizados continúan funcionando con normalidad.
