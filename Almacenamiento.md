Contenido:
* [Formatear un pendrive para crear un medio booteable](#formatear-un-pendrive-para-crear-un-medio-booteable)

***

## Formatear un pendrive para crear un medio booteable
Podemos crear un pendrive que permita arrancar un sistema operativo Windows mediante el siguiente conjunto de comandos y, una vez formateado el pendrive, copiando la ISO de Windows a este.
```powershell
$Results = Get-Disk |
Where-Object BusType -eq USB |
Out-GridView -Title 'Select USB Drive to Format' -OutputMode Single |
Clear-Disk -RemoveData -RemoveOEM -Confirm:$false -PassThru |
New-Partition -UseMaximumSize -IsActive -AssignDriveLetter |
Format-Volume -FileSystem FAT32
```

## Recursos
### Mike F Robbins
* [Use PowerShell to create a bootable USB drive from a Windows 10 or Windows Server 2016 ISO](http://mikefrobbins.com/2018/01/18/use-powershell-to-create-a-bootable-usb-drive-from-a-windows-10-or-windows-server-2016-iso/)
### Microsoft Docs
