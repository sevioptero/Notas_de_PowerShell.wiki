## Crear rutas de directorios
Para concatenar varias variables y formar con estas la ruta a un directorio usaremos *Join-Path*.
Por ejemplo, tenemos las variables $vmDestPath y $vmClonedDir y queremos crear una ruta que sea la unión de estas dos:
```powershell
Join-Path -Path $vmDestPath -ChildPath $vmClonedDir
```
Podemos enlazar varios comandos canalizando las salidas de estos:
```powershell
Join-Path -Path $vmDestPath -ChildPath $vmClonedDir | Join-Path -ChildPath "$vmId\Virtual Machines\" | Join-Path -ChildPath "$vmId.xml"
```
## Copiar archivos de un ordenador a otro remoto
En el ordenador remoto (destino) se debe haber habilitado el PSRemoting.
```powershell
Enable-PSRemoting
```
En el ordenador local (fuente):
```powershell
$Session = New-PSSession -ComputerName "Server01" -Credential "Dominio\Usuario"
Copy-Item "D:\Folder001\test.log" -Destination "C:\Folder001_Copy\" -ToSession $Session
```
## Copiar archivos desde un ordenador remoto al ordenador local
En el ordenador remoto (origen) se debe haber habilitado el PSRemoting.
```powershell
Enable-PSRemoting
```
En el ordenador local (destino):
```powershell
$sesion = New-PSSession -ComputerName PC01 -Credential Dominio\Usuario
Copy-Item "C:\Carpeta\Remota\Archivo.txt" -Destination "C:\Carpeta\Local” -FromSession $sesion

```
## Referencia
### Microsoft Docs:
* [Join-Path](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Join-Path)
* [Enable-PSRemoting](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.core/enable-psremoting)
* [Copy-Item](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/copy-item)