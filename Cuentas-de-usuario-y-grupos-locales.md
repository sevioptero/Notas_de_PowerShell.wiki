## Crear una nueva cuenta de usuario local
Verifica la relación de confianza entre un equipo cliente y el dominio intenta repararla si hay algún problema.
Devuelve True si es correcta o False si hay algún problema.
```powershell
Test-ComputerSecureChannel -Repair -Credential Dominio\Usuario
```
## Referencia
### Microsoft Docs:
* [New-LocalUser](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.LocalAccounts/New-LocalUser)
* [New-LocalGroup](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/new-localgroup)
* [Test-ComputerSecureChannel](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/Test-ComputerSecureChannel)