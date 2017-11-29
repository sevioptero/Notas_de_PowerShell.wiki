Contenido:
* [Consultar la versión del firmware de un disco duro](#consultar-la-versión-del-firmware-de-un-disco-duro)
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

## Referencia
### Microsoft Docs
* [Referencia](https://docs.microsoft.com/es-es/powershell/module/storage/get-disk)