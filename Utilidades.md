Contenido:
* [Consultar los miembros de un objeto](#consultar-los-miembros-de-un-objeto)
* [Consultar las propiedades de un objeto](#consultar-las-propiedades-de-un-objeto)
* [Obtener un número aleatorio](#obtener-un-número-aleatorio)
* [Calcular el hash de un archivo](#calcular-el-hash-de-un-archivo)
* [Visualizar datos en forma de tabla interactiva](#visualizar-datos-en-forma-de-tabla-interactiva)
* [Referencia](#referencia)

***

## Consultar los miembros de un objeto
Consulta los miembros (propiedades y métodos) de un objeto de tipo partición.
```powershell
Get-Partition | Get-Member
```
## Consultar las propiedades de un objeto
Consulta las propiedades de un objeto de tipo service.
```powershell
Get-Service | Get-Member -MemberType Properties
```
## Obtener un número aleatorio
Obtiene un número aleatorio entre 1 y 99
```powershell
Get-Random -Minimum 1 -Maximum 100
```
## Calcular el hash de un archivo
Calcula el hash usando el algoritmo SHA256 y lo compara con el correcto para ver si el archivo descargado es correcto.
```powershell
(Get-FileHash -Path .\ubuntu-17.10-desktop-amd64.iso -Algorithm SHA256).Hash -eq "aaf4ba1809e08f6108f1e410174ebcbd49af5cc4f6493ab3d98d0683289bbc6e"
```
## Visualizar datos en forma de tabla interactiva
Visualiza un conjunto de datos en forma de tabla interactiva donde podemos filtrar, ordenar, etc.
```powershell
Get-AppxPackage | Out-GridView
```
## Referencia
### Microsoft Docs:
* [Get-Member](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Utility/Get-Member)
* [Get-Random](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/get-random)
* [Get-FileHash](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/get-filehash)
* [Out-GridView](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/out-gridview)