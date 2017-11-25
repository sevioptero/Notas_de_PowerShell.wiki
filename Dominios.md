Contenido:
* [Agregar un equipo al dominio](#agregar-un-equipo-al-dominio)
* [Saca un equipo del dominio](#saca-un-equipo-del-dominio)
* [Verificar relación de confianza](#verificar-relación-de-confianza)
* [Restaurar relación de confianza](#restaurar-relación-de-confianza)
* [Referencia](#referencia)

***

## Agregar un equipo al dominio
Agrega el equipo al dominio especificado y reinicia el equipo.
```powershell
Add-Computer -DomainName Domain -Credential Domain\Admin1 -Restart
```
## Saca un equipo del dominio
Elimina el equipo al dominio especificado y reinicia el equipo.
```powershell
Remove-Computer -DomainName Domain -UnjoinDomainCredential Domain\Admin1 -Restart
```
## Verificar relación de confianza
Verifica la relación de confianza entre un equipo cliente y el dominio.
Devuelve True si es correcta o False si hay algún problema.
```powershell
Test-ComputerSecureChannel
```
## Restaurar relación de confianza
Verifica la relación de confianza entre un equipo cliente y el dominio intenta repararla si hay algún problema.
Devuelve True si es correcta o False si hay algún problema.
```powershell
Test-ComputerSecureChannel -Repair -Credential Dominio\Usuario
```
## Referencia
### Microsoft Docs:
* [Add-Computer](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Add-Computer)
* [Remove-Computer](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/remove-computer)
* [Test-ComputerSecureChannel](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Test-ComputerSecureChannel)