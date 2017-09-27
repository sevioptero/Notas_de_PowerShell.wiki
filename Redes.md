# Conectar con una carpeta compartida
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root \\Servidor\Carpeta -Credential Dominio\Nombre.Usuario
```
Z es la unidad en la que se mapeará la carpeta compartida
# Referencia
Microsoft Docs:
* [New-PSDrive](https://docs.microsoft.com/es-es/powershell/module/Microsoft.PowerShell.Management/New-PSDrive?view=powershell-5.1)