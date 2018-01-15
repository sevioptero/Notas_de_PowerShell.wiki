* [Listar las características opcionales](#listar-las-características-opcionales)
* [Consultar el estado de las características opcionales](#consultar-el-estado-de-las-características-opcionales)
* [Consultar el estado de una característica en la instalación de Windows en ejecución](#consultar-el-estado-de-una-característica-en-la-instalación-de-windows-en-ejecución)
* [Añadir Windows Media Player](#añadir-windows-media-player)
* [Deshabilita Windows Media Player](#deshabilita-windows-media-player)
* [Muestra un listado de las características de Windows que están instaladas](#muestra-un-listado-de-las-características-de-windows-que-están-instaladas)
* [Instalar el framework .Net 3.5](#instalar-el-framework-net-35)
* [Eliminar el framework .Net 3.5](#eliminar-el-framework-net-35)
* [Eliminar un paquete de aplicación (.appx) de una imagen de Windows](#eliminar-un-paquete-de-aplicación-appx-de-una-imagen-de-windows)
* [Eliminar un paquete de aplicación (.appx) de Windows](#eliminar-un-paquete-de-aplicación-appx-de-windows)
* [Listar las aplicaciones .appx que están instaladas para el usuario actual](#listar-las-aplicaciones-appx-que-están-instaladas-para-el-usuario-actual)
* [Listar las aplicaciones .appx que están instaladas para el usuario actual, pero visualizándolas en modo tabla](#listar-las-aplicaciones-appx-que-están-instaladas-para-el-usuario-actual-pero-visualizándolas-en-modo-tabla)
* [Listar las aplicaciones .appx que están instaladas para el usuario indicado](#listar-las-aplicaciones-appx-que-están-instaladas-para-el-usuario-indicado)
* [Listar las aplicaciones .appx que están instaladas para cada usuario](#listar-las-aplicaciones-appx-que-están-instaladas-para-cada-usuario)
* [Comprueba si una aplicación .appx dada está instalada en la cuenta del usuario indicado](#comprueba-si-una-aplicación-appx-dada-está-instalada-en-la-cuenta-del-usuario-indicado)
* [Eliminar una aplicación .appx para un usuario](#eliminar-una-aplicación-appx-para-un-usuario)
* [Listar todas las aplicaciones UWP provisionadas en Windows 10](#listar-todas-las-aplicaciones-uwp-provisionadas-en-windows-10)
* [Mostrar la ruta de instalación de una aplicación .appx](#mostrar-la-ruta-de-instalación-de-una-aplicación-appx)
* [Listar todas las aplicaciones instaladas en Windows](#listar-todas-las-aplicaciones-instaladas-en-windows)
* [Listar las aplicaciones instaladas en Windows 10 (con cliente SCCM instalado)](#listar-las-aplicaciones-instaladas-en-windows-10-(con-cliente-sccm-instalado))
* [Listar las aplicaciones instaladas, según el registro de Windows, en un equipo remoto](#listar-las-aplicaciones-instaladas-según-el-registro-de-windows-en-un-equipo-remoto)
* [Listar las aplicaciones instaladas, según Windows Installer, en un equipo remoto](#listar-las-aplicaciones-instaladas-según-windows-installer-en-un-equipo-remoto)
* [Listar una aplicación en concreto](#listar-una-aplicación-en-concreto)
* [Referencia](#referencia)

***

# Features On Demand V2 (Capabilities)
## Listar las características opcionales.
Muestra un listado de las características opcionales que están disponibles en la instalación de Windows en ejecución, y lo hace en formato tabla.
```powershell
Get-WindowsOptionalFeature -Online | Format-Table
```
## Consultar el estado de las características opcionales.
Muestra el estado de las características opcionales disponibles en la instalación de Windows en ejecución, en formato tabla.
```powershell
Get-WindowsOptionalFeature -Online | Where-Object -FilterScript {$_.State -eq "Enabled"} | Format-Table
```
## Consultar el estado de una característica en la instalación de Windows en ejecución.
Muestra el estado de la característica opcional "SMB1Protocol".
```powershell
Get-WindowsOptionalFeature -Online | Where-Object -FilterScript {$_.FeatureName -eq "SMB1Protocol"}
```
## Añadir Windows Media Player.
Añade la característica opcional Windows Media Player al Windows en ejecución. Si esta característica precisa que esté habilitada una caractrerística previa, ésta se habilitará también.
```powershell
Enable-WindowsOptionalFeature -Online -All –FeatureName "WindowsMediaPlayer"
```
## Deshabilita Windows Media Player.
Deshabilita la característica opcional Windows Media Player del Windows en ejecución. 
Con el parámetro -remove elimina además todos sus archivos excepto el manifest.
```powershell
Disable-WindowsOptionalFeature -Online -FeatureName "WindowsMediaPlayer"
```
# Windows Capabilities
## Muestra un listado de las características de Windows que están instaladas
Muestra un listado de las "características" de Windows que están instaladas en la instalación de Windows en ejecución, en formato tabla.
```powershell
Get-WindowsCapability -Online | Where-Object -FilterScript { $_.State -eq "Installed" } | Format-Table
```
## Instalar el framework .Net 3.5
Instala el framework .Net 3.5 en la instalación actual de Windows, estando el origen de instalación (el medio de instalación de Windows) en D:.
```powershell
Add-WindowsCapability -Online -Name NetFx3~~~~ -Source D:\sources\sxs
```
D: es la unidad donde está el medio de instalación de Windows.
## Eliminar el framework .Net 3.5
Elimina el framework .Net 3.5 de la instalación actual de Windows
```powershell
Remove-WindowsCapability -Online -Name NetFx3~~~~
```
D: es la unidad donde está el medio de instalación de Windows.
# Aplicaciones .appx
## Eliminar un paquete de aplicación (.appx) de una imagen de Windows
Elimina la aplicación indicada de la imagen de Windows (WIM) que tengamos montada en c:\offline.
Esto elimina la aplicación para todos los usuarios.
```powershell
Remove-AppxProvisionedPackage -Path c:\offline -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
## Eliminar un paquete de aplicación (.appx) de Windows
Similar a lo anterior, pero el parámetro -online hace que el comando se refiera a la instalación de Windows en ejecución.
Esto elimina la aplicación para todos los usuarios.
```powershell
Remove-AppxProvisionedPackage -online -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
## Listar las aplicaciones .appx que están instaladas para el usuario actual
Muestra todas las aplicaciones que están instaladas enla cuenta del usuario actual.
```powershell
Get-AppxPackage
```
## Listar las aplicaciones .appx que están instaladas para el usuario actual, pero visualizándolas en modo tabla
Muestra un listado de las aplicaciones instaladas en la cuenta del usuario actual, pero las muestra en formato tabla y visualizando solo el nombre y la versión del paquete.
```powershell
Get-AppxPackage | Format-Table Name, Version
```
## Listar las aplicaciones .appx que están instaladas para el usuario indicado
Muestra un listado de las aplicaciones instaladas en la cuenta del usuario User01
```powershell
Get-AppxPackage -User User01
```
## Listar las aplicaciones .appx que están instaladas para cada usuario
Muestra un listado de las aplicaciones instaladas para cada cuenta de usuario
```powershell
Get-AppxPackage -AllUsers
```
## Comprueba si una aplicación .appx dada está instalada en la cuenta del usuario indicado
Comprueba si el paquete BingWeather está instalado en la cuenta del usuario User01.
```powershell
Get-AppxPackage -Name *BingWeather* -User User01
```
## Eliminar una aplicación .appx para un usuario
Elimina la aplicación Microsoft 3D Viewer para el usuario actual
```powershell
Get-AppxPackage -Name *3DViewer* | Remove-AppxPackage
```
## Listar todas las aplicaciones UWP provisionadas en Windows 10
Muestra un listado con las aplicaciones .appx que están aprovisionadas en el sistema y que serán instaladas a cada usuario cuando se cree su perfil.
```powershell
Get-AppxProvisionedPackage -Online | Format-Table DisplayName, Version
```
## Mostrar la ruta de instalación de una aplicación .appx
Muestra la ubición en la que está instalada la aplicación Microsoft.MSPaint
```powershell
Get-AppxProvisionedPackage -Online | Where-Object -FilterScript {$_.DisplayName -eq "Microsoft.MSPaint"} | Select-Object -Property InstallLocation
```
# Aplicaciones convencionales
## Listar todas las aplicaciones instaladas en Windows
Muestra un listado de las aplicaciones convencionales (las no UWP) instalas en Windows.
```powershell
Get-WmiObject -Class Win32_Product | Format-Table Name, Version
```
## Listar las aplicaciones instaladas en Windows 10 (con cliente SCCM instalado)
Muestra un listado de las aplicaciones instaladas en el sistema, mostrando para cada una el nombre y la versión. Es igual que el método anterior pero este es más rápido pero solo se puede usar si está instalado el cliente SMS/SCCM.
```powershell
Get-WmiObject -Class Win32Reg_AddRemovePrograms | Format-Table DisplayName, Version
```
## Listar las aplicaciones instaladas, según el registro de Windows, en un equipo remoto
Muestra un listado de las aplicaciones instaladas en el equipo remoto indicado, mostrando para cada una el nombre y la versión. Excluye las aplicaciones que sean de Microsoft.
Obtiene el listado consultando la clave HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\. No aparecerán las que al instalarse no se registraron ahí.
Debe estar habilitada en el Firewall de Windows la regla Instrumental de administración de Windows (WMI de entrada).
```powershell
Invoke-Command -ComputerName pc01 -ScriptBlock { Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* } | Where-Object -FilterScript { $_.Publisher -notlike "*Microsoft*" } | Format-Table -AutoSize -Property DisplayName, DisplayVersion
```
## Listar las aplicaciones instaladas, según Windows Installer, en un equipo remoto
Muestra un listado de las aplicaciones instaladas en el equipo remoto indicado, mostrando para cada una el nombre y la versión. 
Obtiene el listado consultando a Windows Installer. No aparecerán las que se instalaron sin hacer uso de Windows Installer.
Debe estar habilitada en el Firewall de Windows la regla Instrumental de administración de Windows (WMI de entrada).
```powershell
Invoke-Command -ComputerName pc01 -ScriptBlock { Get-WmiObject -Class Win32_Product } | Format-Table -AutoSize -Property Name, Version
```

## Listar una aplicación en concreto
Muestra las aplicaciones que en su nombre aparece la palabra Java, mostrando el nombre y la versión.
```powershell
Get-WmiObject -Class Win32_Product | Where-Object -FilterScript {$_.Name -like "*java*"} | Format-Table Name, Version
```


## Referencia
### Microsoft Docs:
* [Get-WindowsOptionalFeature](https://docs.microsoft.com/es-es/powershell/module/dism/get-windowsoptionalfeature)
* [Features On Demand V2 (Capabilities)](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/features-on-demand-v2--capabilities)
* [Enable-WindowsOptionalFeature](https://docs.microsoft.com/es-es/powershell/module/dism/enable-windowsoptionalfeature)
* [Disable-WindowsOptionalFeature](https://docs.microsoft.com/es-es/powershell/module/dism/disable-windowsoptionalfeature)
* [Get-WindowsCapability](https://docs.microsoft.com/es-es/powershell/module/dism/get-windowscapability)
* [Add-WindowsCapability](https://docs.microsoft.com/es-es/powershell/module/dism/add-windowscapability)
* [Remove-WindowsCapability](https://docs.microsoft.com/es-es/powershell/module/dism/remove-windowscapability)
* [Get-AppxPackage](https://docs.microsoft.com/es-es/powershell/module/appx/get-appxpackage)
* [Remove-AppxPackage](https://docs.microsoft.com/es-es/powershell/module/appx/remove-appxpackage)
* [Get-AppxProvisionedPackage](https://docs.microsoft.com/es-es/powershell/module/dism/get-appxprovisionedpackage)
* [Add-AppxProvisionedPackage](https://docs.microsoft.com/es-es/powershell/module/dism/add-appxprovisionedpackage)
* [Remove-AppxProvisionedPackage](https://docs.microsoft.com/es-es/powershell/module/dism/remove-appxprovisionedpackage)
* [Format-Table](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/format-table)
* [Get-WmiObject](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-wmiobject)
* [Get-ItemProperty](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-itemproperty)
* [Invoke-Command](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.core/invoke-command)