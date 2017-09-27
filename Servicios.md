# Mostrar los servicios de Windows
Muestra todos los servivios de Windows
```powershell
Get-Service
```
# Mostrar un servicio
Muestra el servicio de Windows Update
```powershell
Get-Service -Name wuauserv
```
# Iniciar un servicio 
Inicia el servicio de Windows Update
```powershell
Start-Service -Name wuauserv
```
# Detener un servicio 
Detiene el servicio de Windows Update
```powershell
Stop-Service -Name wuauserv
```
# Suspender un servicio 
Suspende el servicio de Windows Update
```powershell
Suspend-Service -Name wuauserv
```
