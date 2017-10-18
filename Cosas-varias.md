## Comprobar si nos encontramos en una sesión de PowerShell con privilegios de administrador
Devuelve True si la sesión tiene privilegios de administrador, False si no los tiene.
```powershell
(whoami /all | Select-String -Pattern S-1-16-12288) -ne $null
```
## Ejecutar PowerShell como administrador
Ejecuta un nuevo proceso de PowerShell con privilegios de Administrador.
```powershell
Start-Process -FilePath "powershell.exe" -Verb runAs
```
## Consultar el estado del cifrado de datos en el servidor
Si no lo está ya, el servicio WinRM debe haberse inciado con la siguiente orden:
```powershell
Enable-PSRemoting
```
Consultamos el estado del cifrado de datos en el equipo al que nos conectamos.
```powershell
Get-ChildItem WSMan:\localhost\Service\AllowUnencrypted
```

## Consultar el estado del cifrado de datos en el cliente
Si no lo está ya, el servicio WinRM debe haberse inciado con la siguiente orden:
```powershell
Enable-PSRemoting
```
Consultamos el estado del cifrado de datos en el equipo desde el que nos conectamos.
```powershell
Get-ChildItem WSMan:\localhost\Client\AllowUnencrypted
```
## Habilitar el tráfico sin crifado
Deshabilita el cifrado de datos entre equipos
```powershell
Set-Item WSMan:\localhost\Client\AllowUnencrypted $true
```
## Referencia
### Microsoft Docs:
* [whoami](https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/whoami)
* [Select-String](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/select-string)
* [Start-Process](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Start-Process)
