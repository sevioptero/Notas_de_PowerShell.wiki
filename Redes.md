## Mapear una unidad de red
Mapea la unidad de red \\Servidor\Carpeta en la unidad local Z.
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\Servidor\Carpeta -Credential Dominio\Nombre.Usuario
```
## Cambiar el tipo de localización de red
Cambiar la localización de red (Dominio, Pública o Privada) de la conexión denominada Red para establecerla en privada.
```powershell
$nombre = Get-NetConnectionProfile | Where-Object -FilterScript { $_.Name -eq "Red"} | ForEach-Object {$_.name}
Set-NetConnectionProfile -Name $nombre -NetworkCategory Private
```
## Crear conexión de red VPN
Configura una nueva conexión de red VPN.
```powershell
Add-VpnConnection -Name Mi-VPN -ServerAddress vpn.domain.es -TunnelType IKEv2 -AllUserConnection -AuthenticationMethod EAP -EncryptionLevel Required -RememberCredential -PassThru
```
## Cambiar nombre de equipo
Cambiar el nombre de un equipo y reiniciarlo.
Si el equipo pertenece a un dominio hay que sacarlo del dominio antes.
```powershell
Rename-Computer -NewName NombreEquipo -Restart
```
## Obtener la dirección IP de un adaptador de red
Obtener la dirección IPv4 de un adaptador de red denominado Ethernet.
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object -FilterScript { $_.InterfaceAlias -like "*Ethernet*" } | ForEach-Object { $_.IPAddress }
```
## Obtener la dirección MAC de un adaptador de red
Obtener la dirección MAC de un adaptador de red Intel.
```powershell
Get-CimInstance win32_networkadapterconfiguration | Where-Object -FilterScript {$_.Description -Like "Intel*"} | ForEach-Object {$_.MACAddress}
```
## Referencia
### Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive)
* [Get-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/get-netconnectionprofile)
* [Set-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/set-netconnectionprofile)
* [Add-VpnConnection](https://docs.microsoft.com/es-es/powershell/module/vpnclient/add-vpnconnection)
* [Rename-Computer](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Rename-Computer)
* [Get-NetIPAddress](https://docs.microsoft.com/es-es/powershell/module/nettcpip/get-netipaddress)