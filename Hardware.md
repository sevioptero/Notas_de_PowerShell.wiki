Contenido:
* [Consultar la versión del firmware de un disco duro](#consultar-la-versión-del-firmware-de-un-disco-duro)
* [Consultar la versión de la BIOS de la placa base](#consultar-la-versi%C3%B3n-de-la-bios-de-la-placa-base)
* [Referencia](#referencia)

***

## Consultar la versión del firmware de un disco duro
Tenemos un único disco duro y queremos consultar la versión del firmware.
```powershell
(Get-Disk -Number 0).FirmwareVersion
```
Tenemos varios discos duros instalados y queremos consultar la versión del firmware de uno de la marca Samsung.
```powershell
(Get-Disk | Where-Object -FilterScript { $_.FriendlyName -like "*samsung*" }).FirmwareVersion
```
## Consultar la versión de la BIOS de la placa base
Podemos consultar la información completa de la BIOS de la placa base:
```powershell
Get-WmiObject Win32_bios
```
O podemos consultar solo la versión
```powershell
(Get-WmiObject Win32_bios).SMBIOSBIOSVersion
```


## Referencia
### Microsoft Docs
* [Get-Disk](https://docs.microsoft.com/es-es/powershell/module/storage/get-disk)
* [Get-WmiObject](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-wmiobject)