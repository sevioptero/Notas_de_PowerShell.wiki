# Instalar el framework .Net 3.5
```powershell
Add-WindowsCapability -Online -Name NetFx3~~~~ -Source D:\sources\sxs
```
D: es la unidad donde está el medio de instalación de Windows.

# Eliminar un paquete de aplicación (.appx) de una imagen de Windows
```powershell
Remove-AppxProvisionedPackage -Path c:\offline -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
# Eliminar un paquete de aplicación (.appx) de Windows
El parámetro -online hace que el comando se refiera a la instalación de Windows en ejecución.
```powershell
Remove-AppxProvisionedPackage -online -PackageName Microsoft.BingWeather_4.9.51.0_neutral_~_8wekyb3d8bbwe
```
