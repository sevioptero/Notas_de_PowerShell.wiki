Contenido:
* [Consultar las actualizaciones que se han instalado en el equipo](#consultar-las-actualizaciones-que-se-han-instalado-en-el-equipo)
* [Módulo de Windows Update](#módulo-de-windows-update)
* [Referencia](#referencia)

***

## Consultar las actualizaciones que se han instalado en el equipo
```
Get-WmiObject -Class Win32_QuickfixEngineering
```
## Módulo de Windows Update
* Get-WUAVersion
* Get-WUIsPendingReboot
* Get-WULastInstallationDate
* Get-WULastScanSuccessDate
* Install-WUUpdates
* Start-WUScan




## Referencia
### Microsoft Docs:
* [Get-WmiObject](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-wmiobject)
* [Win32_QuickFixEngineering](https://docs.microsoft.com/es-es/windows/desktop/cimwin32prov/win32-quickfixengineering)
### Richard Siddaway's Blog:
* [Windows update module](https://richardspowershellblog.wordpress.com/2017/11/28/windows-update-module/)