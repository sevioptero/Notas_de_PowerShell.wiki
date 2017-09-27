# Conectar con una carpeta compartida
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\Servidor\Carpeta -Credential Dominio\Nombre.Usuario
```
Z es la unidad en la que se mapeará la carpeta compartida
# Referencia
# Cambiar el tipo de localización de red
Cambiar la localización de red (Dominio, Pública o Privada). Para establecer en privada la conexión de nombre Red
```powershell
$nombre = Get-NetConnectionProfile | Where-Object -FilterScript { $_.Name -like "*Red*"} | ForEach-Object {$_.name}
Set-NetConnectionProfile -Name $nombre -NetworkCategory Private
```
# Crear una conexión VPN
```powershell
Add-VpnConnection -Name My-VPN -ServerAddress vpn.domain.es -TunnelType IKEv2 -AllUserConnection -AuthenticationMethod EAP -EncryptionLevel Required -RememberCredential -PassThru
```
# Cambiar el nombre de equipo

Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive)
* [Get-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/get-netconnectionprofile)
* [Set-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/set-netconnectionprofile)
* [Add-VpnConnection](https://docs.microsoft.com/es-es/powershell/module/vpnclient/add-vpnconnection)