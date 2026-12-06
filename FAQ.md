# Preguntas Frecuentes y Resolución de Problemas (FAQ)

### ¿Necesito abrir puertos en mi router o contratar una IP fija?
No. Tanto la estación como el cliente establecen conexiones salientes cifradas sobre la red NKN/TUNA hacia nuestra flota de 7 nodos relé. Funciona detrás de routers domésticos con firewall estricto y sobre conexiones móviles 4G/5G con CGNAT.

### ¿Tengo que comprar o gestionar criptomonedas NKN?
No. Todo el enrutamiento y micropagos internos de la red NKN los gestiona automáticamente nuestra infraestructura. Al verificar tu indicativo recibes **1 GB gratuito**, y si necesitas más datos puedes recargar bonos sin caducidad en euros desde [ea2nn.com/shacklink](https://ea2nn.com/shacklink/).

### ¿Qué tráfico consume mi saldo de GB?
El contador solo descuenta los datos enviados en sentido **Estación → Cliente** (por ejemplo, la imagen de Escritorio Remoto o el audio/cascada de OpenWebRX+). Las órdenes de control CAT o PTT que envías desde tu cliente apenas consumen unos pocos kilobytes. Puedes comprobar tu saldo en cualquier momento ejecutando:

    shacklink status

### Tengo dos estaciones (mi cuarto de radio y una Raspberry Pi SDR). ¿Cómo las gestiono?
Ambos equipos pueden activarse con tu mismo indicativo base (`EA2NN`). Al emparejar cada estación en tu PC cliente, asígnales una etiqueta distinta (`--label "Shack-Casa"` y `--label "SDR-Monte"`), consulta la lista con `shacklink stations` y conéctate a la que necesites en cada momento.

### El cliente dice que el código de emparejamiento ha caducado
Por seguridad, cada URI/QR generado con `shacklink pair-code` es de un solo uso y caduca a los **5 minutos**. Ejecuta `shacklink pair-code` de nuevo en la estación para obtener uno recién emitido.
