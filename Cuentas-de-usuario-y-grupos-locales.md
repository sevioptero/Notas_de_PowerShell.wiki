Contenido:
* [Crear una nueva cuenta de usuario local](#crear-una-nueva-cuenta-de-usuario-local)
* [Eliminar una cuenta de usuario local](#eliminar-una-cuenta-de-usuario-local)
* [Cambiar la contraseña y atributos de una cuenta de usuario local](#cambiar-la-contraseña-y-atributos-de-una-cuenta-de-usuario-local)
* [Habilitar una cuenta de usuario local](#habilitar-una-cuenta-de-usuario-local)
* [Crear un grupo local](#crear-un-grupo-local)
* [Elimina un grupo local](#elimina-un-grupo-local)
* [Añadir usuarios a un grupo local](#añadir-usuarios-a-un-grupo-local)
* [Elimina usuarios de un grupo local](#elimina-usuarios-de-un-grupo-local)
* [Obtener el SID de una cuenta de usuario local](#obtener-el-sid-de-una-cuenta-de-usuario-local)
* [Obtener el SID de una cuenta de usuario de Active Directory](#obtener-el-sid-de-una-cuenta-de-usuario-de-active-directory)
* [Referencia](#referencia)

***

## Crear una nueva cuenta de usuario local
Crea un nuevo usuario de nombre Usuario1, cuya contraseña no caduca nunca y no puede ser cambiada por el usuario.
El usuario se crea sin pertenecer a ningún grupo local.
```powershell
New-LocalUser -Name "Usuario1" -Description "Cuenta del usuario" -PasswordNeverExpires -UserMayNotChangePassword
```
## Eliminar una cuenta de usuario local
Elimina la cuenta de usuario de nombre Usuario1.
```powershell
Remove-LocalUser -Name Usuario1
```
## Cambiar la contraseña y atributos de una cuenta de usuario local
Cambia la contraseña y permite que el usuario pueda cambiar la contraseña de una cuenta de usuario local.
```powershell
$password = Read-Host -AsSecureString
Set-LocalUser -Name Usuario1 -Password $password -UserMayChangePassword $True
```
## Habilitar una cuenta de usuario local
Habilita una cuenta de usuario local que está deshabilitada.
```powershell
Enable-LocalUser -Name Usuario1
```
## Crear un grupo local
Crea un grupo de usuarios local
```powershell
New-LocalGroup -Name "GrupoSec1"
```
## Elimina un grupo local
Elimina un grupo de usuarios local
```powershell
Remove-LocalGroup -Name "GrupoSec1"
```
## Añadir usuarios a un grupo local
Añade dos usuarios al grupo local de Administradores
```powershell
Add-LocalGroupMember -Group "Administradores" -Member "Usuario1", "Usuario2"
```
## Elimina usuarios de un grupo local
Elimina un usuario del grupo local de Administradores
```powershell
Remove-LocalGroupMember -Group "Administradores" -Member "Usuario1"
```
## Obtener el SID de una cuenta de usuario local
Obtener el Security ID de una cuenta de usuario local.
```powershell
(Get-LocalUser -Name Administrador).SID.Value
```
## Obtener el SID de una cuenta de usuario de Active Directory
Obtener el Security ID de una cuenta de usuario de un dominio.
```powershell
(New-Object Security.Principal.NTAccount($Dominio, $Usuario)).Translate([Security.Principal.SecurityIdentifier]).Value
```
## Referencia
### Microsoft Docs:
* [New-LocalUser](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.LocalAccounts/New-LocalUser)
* [Remove-LocalUser](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/remove-localuser)
* [Set-LocalUser](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/set-localuser)
* [Enable-LocalUser](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/enable-localuser)
* [New-LocalGroup](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/new-localgroup)
* [Remove-LocalGroup](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/remove-localgroup)
* [Add-LocalGroupMember](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/add-localgroupmember)
* [Remove-LocalGroupMember](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/remove-localgroupmember)
* [Get-LocalUser](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.localaccounts/get-localuser)