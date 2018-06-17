Contenido:
* [Comprobar que existe un valor del registro](#comprobar-que-existe-un-valor-del-registro)
* [Consultar el contenido de un valor del registro](#consultar-el-contenido-de-un-valor-del-registro)

***

## Comprobar que existe un valor del registro
Para consultar si existe el valor "Current Version" en la clave "HKLM\SOFTWARE\R-core\R".
```powershell
(Get-ItemProperty -Path "HKLM:\Software\R-core\R" -Name "Current Version") -ne $null
```
## Consultar el contenido de un valor del registro
Para consultar el contenido del valor "Current Version" que está en la clave "HKLM\SOFTWARE\R-core\R".
```powershell
Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\R-core\R" -Name "Current Version"
```
## Recursos
### Microsoft Docs
* [Get-ItemPropertyValue](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-itempropertyvalue)
* [Get-ItemProperty](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-itemproperty)
