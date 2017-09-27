# Conectar con una carpeta compartida
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\Servidor\Carpeta -Credential Dominio\Nombre.Usuario
```
Z es la unidad en la que se mapeará la carpeta compartida
# Referencia
# Cambiar el tipo de localización de red
Cambiar la localización de red (Dominio, Pública o Privada). Para establecer en privada la conexión de nombre Red
```powershell
$nombre = Get-NetConnectionProfile | Where-Object -FilterScript { $_.Name -like "*Red*"} | ForEach-Object {$_.name}
Set-NetConnectionProfile -Name $nombre -NetworkCategory Private
```
Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive?view=powershell-5.1)