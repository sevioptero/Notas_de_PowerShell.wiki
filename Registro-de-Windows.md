Contenido:
* [Consultar el contenido de un valor del registro](#consultar-el-contenido-de-un-valor-del-registro)

***

## Consultar el contenido de un valor del registro
Para consultar el contenido del valor "Current Version" que es ta en la clave "HKLM\SOFTWARE\R-core\R".
```powershell
Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\R-core\R" -Name "Current Version"
```
## Recursos
### Microsoft Docs
* [Get-ItemPropertyValue](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-itempropertyvalue)