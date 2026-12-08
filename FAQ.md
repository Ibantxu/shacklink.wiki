# Preguntas Frecuentes y Resolución de Problemas (FAQ)

### ¿Necesito abrir puertos en mi router o contratar una IP fija?
No. Tanto la estación como el cliente establecen conexiones salientes cifradas sobre la red descentralizada **NKN/TUNA** con 3 rutas simultáneas para evitar cortes en sesiones largas (SDR, SSTV, WEFAX, WSJT-X). Funciona detrás de routers domésticos con firewall estricto y sobre conexiones móviles 4G/5G con CGNAT.

### Windows muestra "Windows protegió su PC" (SmartScreen) al instalarlo
Es completamente normal en software independiente desarrollado por y para radioaficionados sin un certificado comercial de firma de código. Pulsa en **Más información** y luego en **Ejecutar de todas formas**. Siempre puedes verificar la integridad del instalador comparando su huella en el archivo `SHA256SUMS.txt` de cada Release oficial en GitHub.

### ¿Tengo que comprar o gestionar criptomonedas NKN?
No. Todo el enrutamiento y la contabilidad de tráfico de la red descentralizada los gestiona automáticamente nuestra infraestructura. Al verificar tu indicativo recibes **1 GB gratuito**, y si necesitas más datos puedes recargar bonos sin caducidad en euros desde [ea2nn.com/shacklink](https://ea2nn.com/shacklink/).

### ¿Qué tráfico consume mi saldo de GB y qué pasa si llega a 0?
El contador solo descuenta los datos enviados en sentido **Estación → Cliente** (imagen de Escritorio Remoto o audio/cascada de OpenWebRX+). Las órdenes de control CAT o PTT que envías desde tu cliente apenas consumen unos pocos kilobytes. Si el saldo se agota por completo, la estación realiza una parada limpia automática y muestra el aviso de recarga sin generar gastos inesperados.

### ¿Dónde se guardan mis datos? ¿Pierdo mis GB si actualizo o desinstalo?
No pierdes nada. Desde `v1.2.0` tanto la app gráfica como la consola usan una carpeta fija del sistema:
* **Windows:** `%LOCALAPPDATA%\ShackLink`
* **Linux (usuario):** `~/.config/shacklink` (o `/var/lib/shacklink` cuando corre como servicio `root`).

Ni las actualizaciones ni el desinstalador de Windows tocan esa carpeta. Si vienes de una instalación portátil antigua (`v1.1.x` en `C:\ShackLink\data`), usa el botón **Importar datos existentes** dentro de la app para traer tu bóveda en 1 clic.

### Al abrir ShackLink por Escritorio Remoto me aparece "Modo solo lectura" o un error de usuario DPAPI
Eso ocurre cuando la estación 24/7 está corriendo bajo un usuario de Windows distinto al que usas en tu sesión de Escritorio Remoto. Por seguridad, Windows cifra la bóveda `vault.enc` ligada al usuario propietario (DPAPI). En ese caso ShackLink entra en **modo monitor de solo lectura**: te muestra que tu estación está activa y tus GB reales, pero bloquea los controles para no duplicar la estación. Si necesitas administrarla o importarla, inicia sesión en Windows con el usuario propietario.

### Tengo dos estaciones (mi cuarto de radio y una Raspberry Pi SDR). ¿Cómo las gestiono?
Ambos equipos pueden activarse con tu mismo indicativo base (`EA2NN`). Al emparejar cada estación en tu PC cliente, asígnales un nombre claro (por ejemplo, *"Shack Casa"* y *"SDR Monte"*) y elige desde la ventana principal a cuál conectarte en cada momento.

### El cliente dice que el código de emparejamiento ha caducado
Por seguridad, cada código/QR de emparejamiento es de un solo uso y tiene validez temporal. Pulsa de nuevo en **Mostrar QR / Copiar código** en tu estación (o ejecuta `shacklink pair-code` en consola) para generar uno recién emitido.
