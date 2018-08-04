Contenido:
* [Consultar la versión del firmware de un disco duro](#consultar-la-versión-del-firmware-de-un-disco-duro)
* [Consultar la versión de la BIOS de la placa base](#consultar-la-versi%C3%B3n-de-la-bios-de-la-placa-base)
* [Consultar el número de serie del equipo](#consultar-el-número-de-serie-del-equipo)
* [Consultar la versión del controlador de la tarjeta de red](#consultar-la-versión-del-controlador-de-la-tarjeta-de-red)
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
## Consultar el número de serie del equipo
Podemos consultar el número de serie del equipo.
```powershell
(Get-WmiObject Win32_bios).SerialNumber
```
## Consultar la versión del controlador de la tarjeta de red
Consultar la versión del controlador de la tarjeta de red Ethernet.
```powershell
(Get-NetAdapter -Name "Ethernet").DriverVersion
```

## Referencia
### Microsoft Docs
* [Get-Disk](https://docs.microsoft.com/es-es/powershell/module/storage/get-disk)
* [Get-WmiObject](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-wmiobject)
* [Get-NetAdapter](https://docs.microsoft.com/es-es/powershell/module/netadapter/get-netadapter)