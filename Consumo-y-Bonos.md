# Guía de Consumo: ¿Cuántas horas dura cada bono?

En ShackLink **solo se contabilizan los datos que bajan desde tu estación hacia tu portátil o PC remoto** (imagen de pantalla o audio SDR). Mover el dial, cambiar de banda o enviar texto/PTT apenas consume unos pocos kilobytes y no gasta tu saldo.

Además, **los bonos no caducan nunca**: si compras 50 GB hoy, puedes gastarlos a lo largo de varios meses o años, y puedes recargar en cualquier momento desde **[ea2nn.com/shacklink/](https://ea2nn.com/shacklink/)**.

### Tabla orientativa de horas de uso por actividad

| Actividad habitual | Consumo medio | 1 GB Gratis (Bienvenida) | Bono QRP (50 GB · 5 €) | Bono Base (150 GB · 12 €) | Bono Radioclub (400 GB · 25 €) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Solo control CAT (`rigctld`), Packet AX.25 o Voz Digital** | ~10 MB / hora | **~100 horas** | **~5.000 horas** | **~15.000 horas** | **~40.000 horas** |
| **Escritorio Remoto (RDP) operando FT8 / FT4 / CW / Logbook** | ~80 MB / hora | **~12 horas** | **~625 horas** | **~1.875 horas** | **~5.000 horas** |
| **Escucha SDR remota en OpenWebRX+ (audio + cascada)** | ~220 MB / hora | **~4,5 horas** | **~225 horas** | **~680 horas** | **~1.800 horas** |
| **Escritorio Remoto intensivo con cascada SDR a pantalla completa** | ~450 MB / hora | **~2 horas** | **~110 horas** | **~330 horas** | **~880 horas** |

### ¿Qué bono te conviene elegir?

* **1 GB gratuito (al activar tu indicativo):** suficiente para probar el sistema durante todo un fin de semana haciendo FT8 en remoto o varias tardes de escucha en OpenWebRX+.
* **Bono QRP (50 GB — 5 €):** ideal si sales de viaje o vacaciones unos días al mes y quieres operar tu estación en FT8/CW o revisar tu receptor SDR a ratos.
* **Bono Estación Base (150 GB — 12 €):** pensado para operadores que se conectan casi a diario desde el trabajo, segunda residencia o portátil.
* **Bono Radioclub / BBS (400 GB — 25 €):** diseñado para estaciones colectivas compartidas entre varios socios, nodos Packet 24/7 o receptores SDR comunitarios con uso intensivo.

### Control automático al agotar el saldo
Si tu estación llega a **`0.00 GB`**, el supervisor integrado realiza un **cierre limpio automático** y muestra el aviso de recarga en pantalla para evitar consumos no deseados o bloqueos. En cuanto recargues tu indicativo en [ea2nn.com/shacklink/](https://ea2nn.com/shacklink/), puedes volver a operar al instante.

### Consejos para ahorrar datos en Escritorio Remoto (Windows)
1. **Reduce la profundidad de color:** antes de pulsar *Conectar* en Escritorio Remoto de Windows, pulsa en *Mostrar opciones → Pantalla* y cambia el color de *32 bits* a **16 bits**. La imagen se ve igual de nítida para operar radio y ahorra casi un 40 % de datos.
2. **Desactiva el fondo de pantalla:** en la pestaña *Experiencia* de Escritorio Remoto, desmarca *Fondo de escritorio*.
3. **Consulta tu saldo cuando quieras:** en la ventana principal de ShackLink (incluso en modo solo lectura desde otra sesión RDP) o ejecutando `shacklink status` verás siempre los GB exactos disponibles.
