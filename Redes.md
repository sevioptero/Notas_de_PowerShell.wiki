# Conectar con una carpeta compartida
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\Servidor\Carpeta -Credential Dominio\Nombre.Usuario
```
# Referencia
Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive?view=powershell-5.1)