# Arranque desatendido 24/7 en Windows (DPAPI + S4U)

La bóveda local `vault.enc` de ShackLink en Windows se cifra mediante **DPAPI** ligada al usuario que activó la estación. Para que la estación arranque automáticamente al encender el PC (incluso antes de iniciar sesión en Windows y tras cortes de luz), crea una tarea programada con tipo de inicio de sesión **S4U** bajo el mismo usuario que activó ShackLink.

### 1. Activar el indicativo con tu usuario habitual
Copia `shacklink-windows-amd64.exe` en `C:\ShackLink\` y activa tu indicativo desde una consola normal (sin elevar a Administrador):

    C:\ShackLink\shacklink-windows-amd64.exe activate --callsign TU_INDICATIVO --data C:\ShackLink\data

### 2. Registrar la tarea desatendida (S4U)
Abre **PowerShell como Administrador** y ejecuta el siguiente bloque sustituyendo `TU_INDICATIVO` y `TU_USUARIO_WINDOWS`:

    $Callsign = "TU_INDICATIVO"
    $User     = "TU_USUARIO_WINDOWS"

    $Action    = New-ScheduledTaskAction -Execute "C:\ShackLink\shacklink-windows-amd64.exe" `
                   -Argument "station --callsign $Callsign --data C:\ShackLink\data" `
                   -WorkingDirectory "C:\ShackLink"
    $Trigger   = New-ScheduledTaskTrigger -AtStartup
    $Principal = New-ScheduledTaskPrincipal -UserId $User -LogonType S4U -RunLevel Limited
    $Settings  = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
                   -ExecutionTimeLimit (New-TimeSpan -Days 0) -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)

    Register-ScheduledTask -TaskName "ShackLink-Station-$Callsign" `
      -Action $Action -Trigger $Trigger -Principal $Principal -Settings $Settings -Force
    Start-ScheduledTask -TaskName "ShackLink-Station-$Callsign"

### 3. Verificación
Reinicia el equipo y comprueba desde un PC remoto que Escritorio Remoto (`13389`) y Hamlib CAT (`14532`) responden sin haber abierto sesión local en Windows.
