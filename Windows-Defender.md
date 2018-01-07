Contenido:

* [Deshabilitar el escaneado en tiempo real](#deshabilitar-el-escaneado-entiempo-real)
* [Lanzar escaneo a una carpeta determinada](#lanzar-escaneo-a-una-carpeta-determinada)
* [Referencia](#referencia)

***

## Deshabilitar el escaneado en tiempo real
Deshabilitamos el escaneado de archivos en tiempo real.
```powershell
Set-MpPreference -DisableRealtimeMonitoring $true
```
## Lanzar escaneo a una carpeta determinada
Escanear la carpeta Descargas del usuario con escaneo de tipo rápido.
```powershell
Start-MpScan -ScanPath $HOME\Downloads -ScanType QuickScan
```
## Referencia
### Microsoft Docs:
*  [Set-MpPreference](https://docs.microsoft.com/es-es/powershell/module/defender/Set-MpPreference)
