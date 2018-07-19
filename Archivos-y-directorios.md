Contenido:
* [Crear rutas de directorios](#crear-rutas-de-directorios)
* [Copiar archivos del ordenador local a otro remoto](#copiar-archivos-del-ordenador-local-a-otro-remoto)
* [Copiar archivos desde un ordenador remoto al ordenador local](#copiar-archivos-desde-un-ordenador-remoto-al-ordenador-local)
* [Contar número de archivos o directorios en una carpeta](#contar-número-de-archivos-o-directorios-en-una-carpeta)
* [Contar número de archivos, directorios y subdirectorios en una carpeta](#contar-número-de-archivos-directorios-y-subdirectorios-en-una-carpeta)
* [Contar tipos de archivos específicos](#contar-tipos-de-archivos-específicos)
* [Averiguar longitud del nombre completo de archivos y directorios](#averiguar-longitud-del-nombre-completo-de-archivos-y-directorios)
* [Listar archivos cuya ruta es superior a una longitud dada](#listar-archivos-cuya-ruta-es-superior-a-una-longitud-dada)
* [Listar archivos cuya ruta es superior a una longitud dada usando where](#listar-archivos-cuya-ruta-es-superior-a-una-longitud-dada-usando-where)
* [Obtener la ruta desde la que se ejecuta el script](#obtener-la-ruta-desde-la-que-se-ejecuta-el-script)
* [Modificar fecha de creación de un archivo](#modificar-fecha-de-creación-de-un-archivo)
* [Actualizar fecha de modificación de un archivo](#actualizar-fecha-de-modificación-de-un-archivo)
* [Buscar archivos que contienen un texto en su interior](#buscar-archivos-que-contienen-un-texto-en-su-interior)
* [Obtener la ruta de la carpeta Mis imágenes del usuario](#obtener-la-ruta-de-la-carpeta-mis-imágenes-del-usuario)
* [Obtener un listado de todas las Common System Paths](#obtener-un-listado-de-todas-las-common-system-paths)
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
Split-Path -Path $PSCommandPath -Parent
```
Y otra forma es:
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
## Actualizar fecha de modificación de un archivo
Para modificar la fecha/hora de modificación de un archivo sin editarlo, a la fecha/hora actual.
```powershell
(Get-ChildItem -Path ".\Archivo.txt").LastWriteTime = Get-Date
```
## Buscar archivos que contienen un texto en su interior
Queremos averiguar qué archivos .cmd contienen el texto "advfirewall firewall", buscando recursivamente.
```powershell
Get-ChildItem -Path "F:\*.cmd" -Recurse | Select-String -Pattern "advfirewall firewall"
```
## Obtener la ruta de la carpeta Mis imágenes del usuario
Queremos obtener la ruta de la carpeta de imágenes del usuario.
```powershell
[Environment]::GetFolderPath('MyPictures')
```
## Obtener un listado de todas las Common System Paths
Para listar todas las rutas comunes del sistema:
```powershell
[Enum]::GetValues([Environment+SpecialFolder])
```
Listado de valores de _Common System Paths_

| Valor | Ruta |
| ----- | ---- |
| Desktop | C:\Users\Usuario\Desktop |
| Programs | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Start Menu\Programs |
| MyDocuments | C:\Users\Usuario\Documents |
| Favorites | C:\Users\Usuario\Favorites |
| Startup | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup |
| Recent | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Recent |
| SendTo | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\SendTo |
| StartMenu | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Start Menu |
| MyMusic | C:\Users\Usuario\Music |
| MyVideos | C:\Users\Usuario\Videos |
| DesktopDirectory | C:\Users\Usuario\Desktop |
| MyComputer | . |
| NetworkShortcuts | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Network Shortcuts |
| Fonts | C:\Windows\Fonts |
| Templates | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Templates |
| CommonStartMenu | C:\ProgramData\Microsoft\Windows\Start Menu |
| CommonPrograms | C:\ProgramData\Microsoft\Windows\Start Menu\Programs |
| CommonStartup | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup |
| CommonDesktopDirectory | C:\Users\Public\Desktop |
| ApplicationData | C:\Users\Usuario\AppData\Roaming |
| PrinterShortcuts | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Printer Shortcuts |
| LocalApplicationData | C:\Users\Usuario\AppData\Local |
| InternetCache | C:\Users\Usuario\AppData\Local\Microsoft\Windows\INetCache |
| Cookies | C:\Users\Usuario\AppData\Local\Microsoft\Windows\INetCookies |
| History | C:\Users\Usuario\AppData\Local\Microsoft\Windows\History |
| CommonApplicationData | C:\ProgramData |
| Windows | C:\Windows |
| System | C:\Windows\system32 |
| ProgramFiles | C:\Program Files |
| MyPictures | C:\Users\Usuario\Pictures |
| UserProfile | C:\Users\Usuario |
| SystemX86 | C:\Windows\SysWOW64 |
| ProgramFilesX86 | C:\Program Files (x86) |
| CommonProgramFiles | C:\Program Files\Common Files |
| CommonProgramFilesX86 | C:\Program Files (x86)\Common Files |
| CommonTemplates | C:\ProgramData\Microsoft\Windows\Templates |
| CommonDocuments | C:\Users\Public\Documents |
| CommonAdminTools | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Administrative Tools |
| AdminTools | C:\Users\Usuario\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Administrative Tools |
| CommonMusic | C:\Users\Public\Music |
| CommonPictures | C:\Users\Public\Pictures |
| CommonVideos | C:\Users\Public\Videos |
| Resources | C:\Windows\resources |
| LocalizedResources | . |
| CommonOemLinks | . |
| CDBurning | C:\Users\Usuario\AppData\Local\Microsoft\Windows\Burn\Burn |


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