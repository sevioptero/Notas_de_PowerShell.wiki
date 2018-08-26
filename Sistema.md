Contenido:
* [Obtener la arquitectura del sistema](#obtener-la-arquitectura-del-sistema)
* [Consultar la versión de PowerShell instalada](#consultar-la-versión-de-powershell-instalada)
* [Obtener la versión de Windows](#obtener-la-versión-de-windows)
* [Recursos](#recursos)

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
## Obtener la versión de Windows
Para consultar la versión que tenemos instalada de Windows.
```powershell
(Get-CimInstance -ClassName Win32_OperatingSystem).Version
```
Otra forma:
```powershell
[System.Environment]::OSVersion.Version
```

## Recursos
### Microsoft Docs
* [Get-CimInstance](https://docs.microsoft.com/es-es/powershell/module/cimcmdlets/get-ciminstance)
### Microsoft MSDN
* [System.Environment](https://msdn.microsoft.com/es-es/library/system.environment(v=vs.110).aspx)
