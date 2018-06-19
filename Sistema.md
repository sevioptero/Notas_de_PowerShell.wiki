Contenido:
* [Obtener la arquitectura del sistema](#obtener-la-arquitectura-del-sistema)
* [Consultar la versión de PowerShell instalada](#consultar-la-versión-de-powershell-instalada)
***

## Obtener la arquitectura del sistema
Para consultar si Windows es de 32 o 64 bits.
```powershell
(Get-CimInstance -ClassName Win32_OperatingSystem).OSArchitecture
```
## Consultar la versión de PowerShell instalada
Para consultar la versión que tenemos instalada de PowerShell. Nos fijaremos en el valor PSVersion.
```powershell
$PSVersionTable
```
## Recursos
### Microsoft Docs
* [Get-CimInstance](https://docs.microsoft.com/es-es/powershell/module/cimcmdlets/get-ciminstance)

