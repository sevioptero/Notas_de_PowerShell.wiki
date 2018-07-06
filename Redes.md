Contenido:
* [Mapear una unidad de red](#mapear-una-unidad-de-red)
* [Cambiar el tipo de localización de red](#cambiar-el-tipo-de-localización-de-red)
* [Crear conexión de red VPN](#crear-conexión-de-red-vpn)
* [Cambiar nombre de equipo](#cambiar-nombre-de-equipo)
* [Obtener la dirección IP de un adaptador de red](#obtener-la-dirección-ip-de-un-adaptador-de-red)
* [Obtener la dirección MAC de un adaptador de red](#obtener-la-dirección-mac-de-un-adaptador-de-red)
* [Obtener la dirección MAC de un adaptador de red de un equipo remoto](#obtener-la-dirección-mac-de-un-adaptador-de-red-de-un-equipo-remoto)
* [Consultar reglas del firewall de Windows](#consultar-reglas-del-firewall-de-windows)
* [Habilitar regla del firewall de Windows (WMI-WINMGMT-In-TCP)](#habilitar-regla-del-firewall-de-windows-wmi-winmgmt-in-tcp)
* [Crear regla del firewall de Windows (Respuesta a ping icmp v4)](#crear-regla-del-firewall-de-windows-respuesta-a-ping-icmp-v4)
* [Probar si un puerto está abierto](#probar-si-un-puerto-está-abierto)
* [Referencia](#referencia)

***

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
Obtener la dirección MAC de un adaptador de red Intel, pasar letras a minúsculas y separar los dígitos con :
```powershell
$((Get-NetAdapter -InterfaceDescription "Intel*").MacAddress).tolower().Replace("-",":")
```
Otra forma.
```powershell
Get-CimInstance win32_networkadapterconfiguration | Where-Object -FilterScript {$_.Description -Like "Intel*"} | ForEach-Object {$_.MACAddress}
```
## Obtener la dirección MAC de un adaptador de red de un equipo remoto
Obtener la dirección MAC de un adaptador de red Ethernet de un equipo remoto. En el equipo remoto se debe haber habilitado WinRM mediante Enable-PSRemoting.
```powershell
Invoke-Command -ComputerName PC01 -ScriptBlock { (Get-NetAdapter -Name Ethernet ).MacAddress }
```
## Consultar reglas del firewall de Windows
Consulta las reglas del firewall que estén relacionadas con WMI.
```powershell
Get-NetFirewallRule | Where-Object -FilterScript { $_.DisplayName -like "*wmi*" }
```
## Habilitar regla del firewall de Windows (WMI-WINMGMT-In-TCP)
Habilita una regla del firewall de Windows que ya existe pero está deshabilitada para el perfil Dominio.
La regla habilitada es WMI-WINMGMT-In-TCP (Instrumental de administración de Windows (WMI de entrada)). 
```powershell
Set-NetFirewallRule -Name WMI-WINMGMT-In-TCP -Profile Domain -Enabled true
```
## Crear regla del firewall de Windows (Respuesta a ping icmp v4)
Crea una regla del firewall de Windows para el perfil Dominio.
La regla creada es la respuesta al comando ping por icmp v4.
```powershell
New-NetFirewallRule -DisplayName "Respuesta Ping ICMPv4" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow
```
## Probar si un puerto está abierto
Comprueba si el puerto especificado de una máquina está abierto
```powershell
Test-NetConnection -ComputerName servidor -Port 80
```

## Referencia
### Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive)
* [Get-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/get-netconnectionprofile)
* [Set-NetConnectionProfile](https://docs.microsoft.com/es-es/powershell/module/netconnection/set-netconnectionprofile)
* [Add-VpnConnection](https://docs.microsoft.com/es-es/powershell/module/vpnclient/add-vpnconnection)
* [Rename-Computer](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Rename-Computer)
* [Get-NetIPAddress](https://docs.microsoft.com/es-es/powershell/module/nettcpip/get-netipaddress)
* [Get-NetFirewallRule](https://docs.microsoft.com/es-es/powershell/module/netsecurity/get-netfirewallrule)
* [Set-NetFirewallRule](https://docs.microsoft.com/es-es/powershell/module/netsecurity/set-netfirewallrule)
* [New-NetFirewallRule](https://docs.microsoft.com/es-es/powershell/module/netsecurity/new-netfirewallrule)
* [Test-NetConnection](https://docs.microsoft.com/es-es/powershell/module/nettcpip/test-netconnection)
* [Get-NetAdapter](https://docs.microsoft.com/es-es/powershell/module/netadapter/get-netadapter)
* [Invoke-Command](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command)