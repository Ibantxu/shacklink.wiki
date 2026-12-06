# Arranque desatendido 24/7 en Windows (DPAPI + S4U)

La bóveda local `vault.enc` de ShackLink en Windows se cifra mediante **DPAPI** ligada al usuario que activó la estación. Para que la estación arranque automáticamente al encender el PC (incluso antes de iniciar sesión en Windows y tras cortes de luz), crea una tarea programada con tipo de inicio de sesión **S4U** bajo el mismo usuario que activó ShackLink.

1. Copia `shacklink-windows-amd64.exe` en `C:\ShackLink\` y activa tu indicativo desde una consola con tu usuario habitual:
   ```powershell
   C:\ShackLink\shacklink-windows-amd64.exe activate --callsign TU_INDICATIVO --data C:\ShackLink\data


Abre PowerShell como Administrador y registra la tarea desatendida sustituyendo TU_INDICATIVO y TU_USUARIO_WINDOWS:

PowerShell
$Callsign = "TU_INDICATIVO"
$User     = "TU_USUARIO_WINDOWS"

$Action    = New-ScheduledTaskAction -Execute "C:\ShackLink\shacklink-windows-amd64.exe" `
               -Argument "station --callsign $Callsign --data C:\ShackLink\data" `
               -WorkingDirectory "C:\ShackLink"
$Trigger   = New-ScheduledTaskTrigger -AtStartup$Principal = New-ScheduledTaskPrincipal -UserId $User -LogonType S4U -RunLevel Limited$Settings  = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
               -ExecutionTimeLimit (New-TimeSpan -Days 0) -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)

Register-ScheduledTask -TaskName "ShackLink-Station-$Callsign" `
  -Action $Action -Trigger$Trigger -Principal $Principal -Settings$Settings -Force
Start-ScheduledTask -TaskName "ShackLink-Station-$Callsign"


Reinicia el equipo y comprueba desde un PC remoto que RDP (13389) y CAT (14532) responden sin haber abierto sesión local en Windows.


**Verificación:** Al guardar la página, el enlace *Arranque desatendido 24/7 en Windows (DPAPI + S4U)* del `README.md` principal abrirá directamente esta guía.

<ElicitationsGroup message="Una vez guardada esa primera página de la Wiki, dime cómo continuamos:">
  <Elicitation label="Wiki guardada, voy a subir los 6 binarios" query="Ya guardé la página Windows-Servicio-24x7 en la Wiki y voy a publicar la Release v1.1.1 con los 6 binarios."/>
  <Elicitation label="Dame las otras 3 páginas de la Wiki" query="Redáctame también las otras 3 páginas de la Wiki (RaspberryPi-Linux-24x7, Perfiles-y-Puertos y FAQ)."/>
  <Elicitation label="Redactar Kit de lanzamiento (Fase 5)" query="Ya tengo la Release v1.1.1 publicada. Redáctame los textos de lanzamiento para Packet, Telegram y web."/>
</ElicitationsGroup>