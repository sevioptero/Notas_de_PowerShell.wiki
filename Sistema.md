Contenido:
* [Obtener la arquitectura del sistema](#obtener-la-arquitectura-del-sistema)

***

## Obtener la arquitectura del sistema
Para consultar si Windows es de 32 o 64 bits.
```powershell
(Get-CimInstance -ClassName Win32_OperatingSystem).OSArchitecture
```
## Recursos
### Microsoft Docs
* [Get-CimInstance](https://docs.microsoft.com/es-es/powershell/module/cimcmdlets/get-ciminstance)

