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
## Referencia
### Microsoft Docs:
* [Get-Member](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Utility/Get-Member)
* [Get-Random](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.utility/get-random)
