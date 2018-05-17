Contenido:
* [Crear rutas de directorios](#crear-rutas-de-directorios)
* [Copiar archivos del ordenador local a otro remoto](#copiar-archivos-del-ordenador-local-a-otro-remoto)
* [Copiar archivos desde un ordenador remoto al ordenador local](#copiar-archivos-desde-un-ordenador-remoto-al-ordenador-local)
* [Contar número de archivos o directorios en una carpeta](#contar-número-de-archivos-o-directorios-en-una-carpeta)
* [Contar número de archivos, directorios y subdirectorios en una carpeta](#contar-número-de-archivos,-directorios-y-subdirectorios-en-una-carpeta)
* [Contar tipos de archivos específicos](#contar-tipos-de-archivos-específicos)
* [Averiguar longitud del nombre completo de archivos y directorios](#averiguar-longitud-del-nombre-completo-de-archivos-y-directorios)
* [Listar archivos cuya ruta es superior a una longitud dada](#listar-archivos-cuya-ruta-es-superior-a-una-longitud-dada)
* [Listar archivos cuya ruta es superior a una longitud dada usando where](#listar-archivos-cuya-ruta-es-superior-a-una-longitud-dada-usando-where)
* [Obtener la ruta desde la que se ejecuta el script](#obtener-la-ruta-desde-la-que-se-ejecuta-el-script)
* [Modificar fecha de creación de un archivo](#modificar-fecha-de-creación-de-un-archivo)
* [Buscar archivos que contienen un texto en su interior](#buscar-archivos-que-contienen-un-texto-en-su-interior)
* [Referencia](#referencia)

***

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
## Copiar archivos del ordenador local a otro remoto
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
## Contar número de archivos o directorios en una carpeta
Cuenta el número de archivos y directorios dentro de C:\Windows (sin recursividad).
```powershell
(Get-ChildItem -Path c:\windows | Measure-Object).Count
```
## Contar número de archivos, directorios y subdirectorios en una carpeta
Cuenta el número de archivos y directorios dentro de C:\Windows (con recursividad).
```powershell
(Get-ChildItem -Path c:\windows -Recurse | Measure-Object).Count
```
## Contar tipos de archivos específicos
Cuenta archivos TXT y LOG que hay dentro de la carpeta de instalación de Windows, de forma recursiva hasta dos niveles, ignorando errores.
```powershell
Get-ChildItem -Path $env:windir -Force -Recurse -Include *.log, *.txt -ErrorAction SilentlyContinue -Depth 2 | Measure-Object | Select-Object -ExpandProperty Count
```
## Averiguar longitud del nombre completo de archivos y directorios
Queremos averiguar la longitud del path o nombre completo de todos los archivos del perfil del usuario actual. La salida la mostramos en formato tabla.
```powershell
Get-ChildItem -Path $env:USERPROFILE -Recurse | Format-Table @{Label="FullNameLength"; Expression={$_.FullName | ForEach-Object -MemberName Length}}, FullName-MemberName Length}}
```
## Listar archivos cuya ruta es superior a una longitud dada
Queremos mostrar los archivos cuya ruta o nombre completo tiene una longitud mayor o igual a la indicada (en este caso 200).
```powershell
Get-ChildItem -Path $env:USERPROFILE -Recurse | ForEach-Object -Process { if ($_.FullName.Length -ge 200 ) {Write-Host $_.FullName.Length $_.FullName -ForegroundColor Green } }
```
## Listar archivos cuya ruta es superior a una longitud dada usando where
Queremos mostrar los archivos cuya ruta o nombre completo tiene una longitud mayor o igual a la indicada (en este caso 200). Otra forma usando método where de la colección.
```powershell
(Get-ChildItem -Path $env:USERPROFILE -Recurse ).where({$_.FullName.Length -ge 200})
```
## Obtener la ruta desde la que se ejecuta el script
Para obtener la ruta desde la que se ha lanzado el script.
```powershell
$ScriptDir = Split-Path $script:MyInvocation.MyCommand.Path
Write-Host "Current script directory is $ScriptDir"
```
## Modificar fecha de creación de un archivo
Para modificar las propiedades de un archivo, por ejemplo la fecha de creación.
Modificamos la fecha de creación a las 0:21 horas del 31/12/2017.
```powershell
Get-ChildItem | ForEach-Object { $_.CreationTime = [System.DateTime]::new(2017, 12, 31, 12, 00, 21) }
```
## Buscar archivos que contienen un texto en su interior
Queremos averiguar qué archivos .cmd contienen el texto "advfirewall firewall", buscando recursivamente.
```powershell
Get-ChildItem -Path "F:\*.cmd" -Recurse | Select-String -Pattern "advfirewall firewall"
```
## Referencia
### Microsoft Docs:
* [Join-Path](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Join-Path)
* [Enable-PSRemoting](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.core/enable-psremoting)
* [Copy-Item](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/copy-item)
* [Get-ChildItem](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Get-ChildItem)
* [Measure-Object](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Utility/Measure-Object)
* [Select-Object](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/select-object)
* [ForEach-Object](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.core/foreach-object)
* [Split-Path](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/split-path)
* [Select-String](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/select-string)