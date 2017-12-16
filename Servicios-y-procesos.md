Contenido:
* [Mostrar los servicios de Windows](#mostrar-los-servicios-de-windows)
* [Mostrar un servicio](#mostrar-un-servicio)
* [Iniciar un servicio](#iniciar-un-servicio)
* [Detener un servicio](#detener-un-servicio)
* [Suspender un servicio](#suspender-un-servicio)
* [Reiniciar un servicio](#reiniciar-un-servicio)
* [Filtrar servicios](#filtrar-servicios)
* [Iniciar un servicio de forma remota](#iniciar-un-servicio-de-forma-remota)
* [Detener todos los procesos de Internet Explorer](#detener-todos-los-procesos-de-internet-explorer)
* [Detener todos los procesos que no responden](#detener-todos-los-procesos-que-no-responden)
* [Referencia](#referencia)

***

## Mostrar los servicios de Windows
Muestra todos los servicios de Windows
```powershell
Get-Service
```
## Mostrar un servicio
Muestra el servicio de Windows Update
```powershell
Get-Service -Name wuauserv
```
## Iniciar un servicio 
Inicia el servicio de Windows Update
```powershell
Start-Service -Name wuauserv
```
## Detener un servicio 
Detiene el servicio de Windows Update
```powershell
Stop-Service -Name wuauserv
```
## Suspender un servicio 
Suspende el servicio de Windows Update
```powershell
Suspend-Service -Name wuauserv
```
No todos los servicios se pueden suspender
## Reiniciar un servicio 
Reinicia el servicio de Windows Update
```powershell
Restart-Service -Name wuauserv
```
## Filtrar servicios
Filtrar la lista de servicios para mostrar los relacionados con Hyper-V
```powershell
Get-Service | Where-Object -FilterScript {$_.DisplayName -like "*hyper-v*"}
```
## Iniciar un servicio de forma remota
Inicia el servicio bits del equipo RSLAPTOP01.
```powershell
Get-Service -Name bits -ComputerName RSLAPTOP01 | Set-Service -Status Running
```
## Detener todos los procesos de Internet Explorer
Detiene todos los procesos iniciados de Internet Explorer
```powershell
Get-Process | Where-Object -FilterScript { $_.Name -like "iexplore*" } | Stop-Process
```
## Detener todos los procesos que no responden
Detiene todos los procesos que no responden
```powershell
Get-Process | Where-Object -FilterScript {$_.Responding -eq $false} | Stop-Process
```
## Referencia
### Microsoft Docs:
* [Get-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-service)
* [Start-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/start-service)
* [Stop-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/stop-service)
* [Suspend-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/suspend-service)
* [Restart-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/restart-service)
* [Set-Service](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/set-service)
* [Get-Process](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/get-process)
* [Stop-Process](https://docs.microsoft.com/es-es/powershell/module/microsoft.powershell.management/stop-process)