Contenido:
* [Comprobar si nos encontramos en una sesión de PowerShell con privilegios de administrador](#comprobar-si-nos-encontramos-en-una-sesión-de-powershell-con-privilegios-de-administrador)
* [Ejecutar PowerShell como administrador](#ejecutar-powershell-como-administrador)
* [Consultar el estado del cifrado de datos en el servidor](#consultar-el-estado-del-cifrado-de-datos-en-el-servidor)
* [Consultar el estado del cifrado de datos en el cliente](#consultar-el-estado-del-cifrado-de-datos-en-el-cliente)
* [Otra forma para consultar el estado del cifrado de datos](#otra-forma-para-consultar-el-estado-del-cifrado-de-datos)
* [Habilitar el tráfico sin cifrado en el servidor](#habilitar-el-tráfico-sin-cifrado-en-el-servidor)
* [Habilitar el tráfico sin cifrado en el cliente](#habilitar-el-tráfico-sin-cifrado-en-el-cliente)
* [Otra forma de habilitar el tráfico sin cifrado en el servidor](#otra-forma-de-habilitar-el-tráfico-sin-cifrado-en-el-servidor)
* [Otra forma de habilitar el tráfico sin cifrado en el cliente](#otra-forma-de-habilitar-el-tráfico-sin-cifrado-en-el-cliente)
* [Comprobar si la batería del equipo se está cargando](#comprobar-si-la-batería-del-equipo-se-está-cargando)
* [Cerrar sesión en equipo remoto](#cerrar-sesión-en-equipo-remoto)
* [Imprimir números con ceros a la izquierda](#imprimir-números-con-ceros-a-la-izquierda)
* [Leer valores del teclado directamente a un array](#leer-valores-del-teclado-directamente-a-un-array)
* [Mostrar un cuadro de diálogo](#mostrar-un-cuadro-de-diálogo)
* [Generar una lista de nombres de equipo numerados por orden](#generar-una-lista-de-nombres-de-equipo-numerados-por-orden)
* [Referencia](#referencia)

***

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
## Otra forma para consultar el estado del cifrado de datos
```powershell
winrm get winrm/config
```
## Habilitar el tráfico sin cifrado en el servidor
Deshabilita el cifrado de datos entre equipos en el servidor
```powershell
Set-Item WSMan:\localhost\Service\AllowUnencrypted $true
```
## Habilitar el tráfico sin cifrado en el cliente
Deshabilita el cifrado de datos entre equipos en el cliente
```powershell
Set-Item WSMan:\localhost\Client\AllowUnencrypted $true
```
## Otra forma de habilitar el tráfico sin cifrado en el servidor
Deshabilita el cifrado de datos entre equipos en el servidor
```powershell
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
```
## Otra forma de habilitar el tráfico sin cifrado en el cliente
Deshabilita el cifrado de datos entre equipos en el cliente
```powershell
winrm set winrm/config/client '@{AllowUnencrypted="true"}'
```
## Comprobar si la batería del equipo se está cargando
Solo funciona en equipos portátiles con batería.
```powershell
Get-WmiObject -Class batterystatus -Namespace root\wmi | ForEach-Object { $_.Discharging }
```
## Cerrar sesión en equipo remoto
Cierra la sesión en un equipo remoto.
Es preciso que la regla WMI-WINMGMT-In-TCP (Instrumental de administración de Windows (WMI de entrada)) del firewall está habilitada.

| Valor | Resultado |
| ----- | --------- |
| 0     | Cerrar sesión |
| 4     | Cerrar sesión forzoso |
| 1     | Apagar equipo |
| 5     | Apagado forzoso |
| 2     | Reinicio |
| 6     | Reinicio forzoso |
| 8     | Apaga el equipo y desconecta la corriente (si es soportado por el hardware) |
| 12    | Apaga el equipo de forma forzosa y desconecta la corriente (si es soportado por el hardware) |

El cierre de sesión o apagado forzoso no espera a que las aplicaciones en ejecución finalicen.
```powershell
(Get-WmiObject -Class Win32_OperatingSystem -ComputerName pc01).Win32Shutdown(0)
```
## Imprimir números con ceros a la izquierda
Tenemos una variable que contiene un número y queremos que se imprima con ceros por la izquierda.
```powershell
$dni = 5765432
Write-Host "DNI:" $dni.toString("00000000")
```
Otra forma:
```powershell
$dni = 5765432
"DNI: {0:d8}" -f $dni
```
## Leer valores del teclado directamente a un array
Almacena cada uno de los valores leído en una posición del array
```powershell
[Array]$ImagesToRemove = (Read-Host "Introduce números de imagen a eliminar (separados por comas)").Split(",") | ForEach-Object {$_.Trim()}
```

## Mostrar un cuadro de diálogo
Muestra un cuadro de diálogo por pantalla
```powershell
Add-Type -AssemblyName System.Windows.Forms
[System.Windows.Forms.MessageBox]::Show("Hola mundo")
```
# Generar una lista de nombres de equipo numerados por orden
Para generar una lista de nombres de equipo que sigan el patrón aulXX-00-abc-de, entre 01 y 40.
```powershell
1..40 | Write-Output -InputObject { " aul{0:d2}-00-abc-de " -f $_}
```

## Referencia
### Microsoft Docs:
* [whoami](https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/whoami)
* [Select-String](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/select-string)
* [Start-Process](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Start-Process)
* [Enable-PSRemoting](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Core/Enable-PSRemoting)
* [Get-ChildItem](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Get-ChildItem)
* [Set-Item](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Set-Item)
* [Get-WmiObject](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-wmiobject)
* [Write-Output](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/write-output)
* [Aplicar formato a tipos de .NET](https://docs.microsoft.com/es-es/dotnet/standard/base-types/formatting-types)
### Microsoft MSDN:
* [Win32Shutdown method of the Win32_OperatingSystem class](https://msdn.microsoft.com/es-es/library/aa394058(v=vs.85).aspx)
### Microsoft TechNet:
* [PowerShell: Using the -F format Operator](https://social.technet.microsoft.com/wiki/contents/articles/7855.powershell-using-the-f-format-operator.aspx)
### ss64-com
* [-f Format operator](https://ss64.com/ps/syntax-f-operator.html)
