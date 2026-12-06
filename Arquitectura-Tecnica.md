# Enciclopedia Técnica: Arquitectura Interna de ShackLink

Esta página documenta el funcionamiento interno de **ShackLink** para radioaficionados con perfil técnico, administradores de sistemas y desarrolladores interesados en la seguridad y el transporte de red.

---

## 1. Visión general de la arquitectura

ShackLink elimina la necesidad de direcciones IP públicas, apertura de puertos (NAT/UPnP) o servidores VPN centrales que vean el tráfico en claro mediante una arquitectura en tres capas:

1. **Plano de Transporte Descentralizado (NKN / TUNA):** enrutamiento P2P sobre claves públicas criptográficas (`Ed25519`) sin depender de direcciones IP.
2. **Malla Escalable de Nodos Relé de Baja Latencia:** nodos relé distribuidos en la red TUNA cuya capacidad crece dinámicamente con el número de usuarios, garantizando conectividad directa incluso bajo doble CGNAT móvil 4G/5G.
3. **Plano de Activación y Cuotas (API NOC):** servicio ligero de verificación de indicativos y auditoría de cuotas que nunca participa en el plano de datos ni puede inspeccionar el contenido cifrado de los túneles.

---

## 2. Cómo se establece un túnel sin abrir puertos

Cuando una **Estación** arranca (`shacklink station`):
1. Genera (o carga desde su bóveda cifrada) un par de claves criptográficas persistentes **Ed25519**. Su dirección en la red descentralizada se deriva directamente de su clave pública.
2. Abre conexiones salientes TLS/WebSocket hacia varios nodos semilla de la red NKN y hacia los relés TUNA activos, manteniendo un canal de escucha permanente sin ningún puerto entrante abierto en el router local.
3. Cuando el **Cliente** desea conectar (`shacklink client`), resuelve la clave pública de la estación emparejada, negocia un túnel **TUNA** cifrado de extremo a extremo a través del relé con menor latencia y abre los sockets locales en la interfaz de bucle invertido (`127.0.0.1`) del cliente.

### Transporte TCP y UDP nativo
* **Tráfico TCP** (RDP `3389`, Hamlib `4532`, OpenWebRX+ `8073`, SpyServer `5555`): cada conexión local en el cliente abre un flujo multiplexado independiente dentro del túnel cifrado hacia el puerto destino en la estación.
* **Tráfico UDP** (LinBPQ `AXUDP 10093`, audio `USRP` de DVSwitch `50001-50002`): ShackLink encapsula los datagramas UDP con preservación de fronteras de paquete y tabla de sesiones por puerto origen, permitiendo enlaces bidireccionales en tiempo real sin sobrecarga de retransmisión TCP.

---

## 3. Modelo de Seguridad Zero-Trust

ShackLink está diseñado desde su núcleo para impedir que pueda utilizarse como proxy abierto hacia Internet o como herramienta ajena a la radioafición:

### A) Validación obligatoria de licencia / indicativo
Antes de operar, cada estación debe demostrar la titularidad de un indicativo válido mediante desafío criptográfico temporal enviado al correo electrónico registrado en **HamQTH** o vía correo de radioafición **Winlink** (`INDICATIVO@winlink.org`).

### B) Emparejamiento mutuo y ACL local
* El comando `shacklink pair-code` (o el botón equivalente en la GUI) genera un token efímero de un solo uso con validez de **24 horas**, que contiene la clave pública de la estación y un secreto de desafío.
* Al emparejarse, el cliente y la estación intercambian sus claves públicas. La estación registra la clave pública del cliente en su lista local de control de acceso (`authorized_clients`).
* Cualquier paquete entrante que no esté firmado por una clave pública presente en la ACL local de la estación es descartado silenciosamente antes de abrir ningún socket.

### C) Lista blanca estricta de puertos en `127.0.0.1`
La estación nunca enruta tráfico hacia la red LAN ni hacia Internet. Únicamente permite conexiones hacia `127.0.0.1` en los puertos explícitamente autorizados por los perfiles activos (`shack`, `sdr`, `packet`, `pistar`, `dvswitch`) o declarados mediante `--allow-ports`.

### D) Almacenamiento cifrado de claves en reposo (`vault.enc`)
Las claves privadas de identidad y los tokens de sesión nunca se guardan en texto plano:
* **Windows:** cifrado mediante la API nativa del sistema operativo **DPAPI** (`CryptProtectData`), vinculando la clave al perfil del usuario y a la máquina física.
* **Linux y Raspberry Pi:** cifrado autenticado **AES-256-GCM** con clave derivada (`PBKDF2-SHA256`) a partir del identificador único de hardware de la placa (`/etc/machine-id` y número de serie).

---

## 4. Control de caudal y contabilidad de datos

* **Limitador de ancho de banda (`3,5 Mbps` sostenidos):** cada túnel incorpora un regulador *Token Bucket* configurado a `3,5 Mbps`, suficiente para operar Escritorio Remoto fluido, cascadas SDR en OpenWebRX+ y enlaces digitales, evitando la saturación de enlaces 4G/5G o abusos de descarga masiva.
* **Medición unidireccional:** la estación contabiliza exclusivamente los bytes leídos desde los servicios locales y enviados hacia el cliente (**Estación → Cliente**). El tráfico de control ascendiente (**Cliente → Estación**) no consume cuota.
* **Resiliencia ante cortes de red:** los túneles P2P se negocian directamente entre estación y cliente sobre NKN/TUNA. Si la API de control sufre una interrupción temporal, las sesiones activas y los emparejamientos ya autorizados continúan funcionando con normalidad.
