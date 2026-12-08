# Arranque desatendido 24/7 en Windows

Desde **ShackLink v1.2.0** ya no necesitas abrir PowerShell ni crear tareas programadas a mano para que tu cuarto de radio arranque automáticamente tras un reinicio o un corte de luz.

La bóveda local `vault.enc` en Windows se cifra mediante **DPAPI** ligada al usuario de Windows que activó la estación, y los datos se almacenan siempre en la ruta fija **`%LOCALAPPDATA%\ShackLink`**.

---

## Método recomendado: Interruptor 24/7 en 1 clic (sin consola)

1. **Instala ShackLink:** descarga y ejecuta **`ShackLink-Setup-windows-amd64.exe`** (*Siguiente → Siguiente → Finalizar*). El instalador coloca juntos `ShackLink.exe` (interfaz gráfica) y `shacklink-cli.exe` (motor 24/7) en la carpeta que elijas.
2. **Abre ShackLink con el usuario habitual del PC** (el mismo que quieres que ejecute la estación) y entra en **Mi cuarto de radio (Estación)**:
   * Si es tu primera vez, activa tu indicativo mediante HamQTH o Winlink.
   * Si vienes de una versión anterior (`v1.1.x`) con una carpeta manual como `C:\ShackLink\data`, pulsa en **Importar datos existentes** para migrar tu bóveda y tu saldo en GB en 1 clic sin borrar la copia original.
3. **Activa el interruptor 24/7:** dentro de la tarjeta de tu estación, activa **Arrancar automáticamente 24/7 con Windows**.
4. **Acepta el aviso de Windows (UAC):** ShackLink registra automáticamente la tarea programada **`ShackLink-Station`** con tipo de inicio de sesión **`S4U`** bajo tu usuario actual (limpiando tareas antiguas como `ShackLink-Station-INDICATIVO` si existían) y cambia la ventana a **modo monitor** para no duplicar procesos.
5. **Verificación:** reinicia el PC y, sin iniciar sesión en Windows, conéctate desde tu portátil remoto y abre Escritorio Remoto o CAT.

> **Al actualizar o desinstalar:** el instalador detiene temporalmente la estación para sustituir los ejecutables sin errores de archivo bloqueado, y **nunca borra `%LOCALAPPDATA%\ShackLink`**, por lo que tu indicativo y tus GB comprados se conservan siempre intactos.

---

## Entornos multiusuario en Windows (RDP con otra cuenta)

Es habitual que la estación 24/7 corra bajo una cuenta de Windows (por ejemplo, `ea2nn`) mientras que para conectarte por Escritorio Remoto inicies sesión con una cuenta distinta (por ejemplo, `shackrdp`).

* **Aislamiento de seguridad (DPAPI):** Windows impide que la cuenta B descifre el archivo `vault.enc` creado por la cuenta A. Si intentas importar esa bóveda desde otra cuenta, ShackLink bloquea la operación con un aviso claro sin tocar tus datos.
* **Modo monitor de solo lectura:** cuando abres ShackLink desde una segunda cuenta de Windows mientras la estación ya corre 24/7 en otra sesión, ShackLink lo detecta mediante el fichero de estado público sin secretos (`C:\ProgramData\ShackLink\station-status.json`), muestra el estado activo y tu saldo real en GB, y bloquea el arranque manual para evitar instancias duplicadas.
* **Para administrar la estación** (activar/desactivar el servicio 24/7 o migrar una bóveda antigua), inicia sesión en Windows con el usuario propietario de la estación.

---

## Método avanzado (manual por PowerShell para servidores Windows)

Si prefieres desplegar la versión portátil de consola sin el instalador ni la interfaz gráfica:

1. Activa tu indicativo con tu usuario habitual (sin elevar a Administrador):

    C:\ShackLink\shacklink-cli.exe activate --callsign TU_INDICATIVO

2. Abre **PowerShell como Administrador** y registra la tarea `S4U` bajo ese mismo usuario (nunca como `SYSTEM`):

    $User    = "TU_USUARIO_WINDOWS"
    $DataDir = "C:\Users\$User\AppData\Local\ShackLink"

    $Action    = New-ScheduledTaskAction -Execute "C:\ShackLink\shacklink-cli.exe" `
                   -Argument "station --data `"$DataDir`"" `
                   -WorkingDirectory "C:\ShackLink"
    $Trigger   = New-ScheduledTaskTrigger -AtStartup
    $Principal = New-ScheduledTaskPrincipal -UserId $User -LogonType S4U -RunLevel Limited
    $Settings  = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
                   -ExecutionTimeLimit (New-TimeSpan -Days 0) -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)

    Register-ScheduledTask -TaskName "ShackLink-Station" `
      -Action $Action -Trigger $Trigger -Principal $Principal -Settings $Settings -Force
    Start-ScheduledTask -TaskName "ShackLink-Station"
