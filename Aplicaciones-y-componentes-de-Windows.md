# Instalar el framework .Net 3.5
```powershell
Add-WindowsCapability -Online -Name NetFx3~~~~ -Source D:\sources\sxs
```
D: es la unidad donde está el medio de instalación de Windows.

# Eliminar un paquete de aplicación (.appx) de una imagen de Windows
Elimina la aplicación indicada de la imagen de Windows (WIM) que tengamos montada en c:\offline.
```powershell
Remove-AppxProvisionedPackage -Path c:\offline -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
# Eliminar un paquete de aplicación (.appx) de Windows
Similar a lo anterior, pero el parámetro -online hace que el comando se refiera a la instalación de Windows en ejecución.
```powershell
Remove-AppxProvisionedPackage -online -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
# Referencia
### Microsoft Docs:
* [Add-WindowsCapability](https://docs.microsoft.com/en-us/powershell/module/dism/add-windowscapability)
* [Remove-AppxProvisionedPackage](https://docs.microsoft.com/es-es/powershell/module/dism/remove-appxprovisionedpackage)
