# Crear rutas de directorios
Para concatenar varias variables y formar con estas la ruta a un directorio usaremos *Join-Path*.
Por ejemplo, tenemos las variables $vmDestPath y $vmClonedDir y queremos crear una ruta que sea la unión de estas dos:
```powershell
Join-Path -Path $vmDestPath -ChildPath $vmClonedDir
```
Podemos enlazar varios comandos canalizando las salidas de estos:
```powershell
Join-Path -Path $vmDestPath -ChildPath $vmClonedDir | Join-Path -ChildPath "$vmId\Virtual Machines\" | Join-Path -ChildPath "$vmId.xml"
```
## Referencia
Microsoft Docs [Join-Path](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Join-Path?view=powershell-5.1)