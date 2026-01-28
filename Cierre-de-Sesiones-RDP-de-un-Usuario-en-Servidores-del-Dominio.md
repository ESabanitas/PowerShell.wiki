# 🔌 Cierre de Sesiones RDP de un Usuario en Servidores del Dominio

Este script en PowerShell permite identificar y cerrar sesiones RDP activas de un usuario específico en todos los servidores del dominio, recopilando evidencia de las sesiones encontradas antes de cerrarlas.

Está pensado para operación administrativa, respuesta a incidentes, seguridad y soporte de segundo / tercer nivel.

***
## 🎯 Objetivo del Script

* Buscar sesiones activas de un usuario en servidores Windows
* Consultar todos los servidores del dominio
* Identificar sesiones RDP mediante query user
* Cerrar sesiones activas (logoff)
* Generar un resumen final de las sesiones cerradas

***
## 🛠️ Requisitos Previos

* Sistema operativo Windows
* PowerShell 5.1 o superior
* RSAT instalado
* Módulo ActiveDirectory
* Permisos de administrador local en los servidores
* PowerShell Remoting habilitado (WinRM)

***
### Validar módulo Active Directory:
```powershell
Get-Module -ListAvailable ActiveDirectory
```
### Validar WinRM en servidores:
```powershell
Test-WsMan servidor
```
## 📜 Script en PowerShell
```powershell
$user = "prov_vista_ggg"
$results = @()

# Obtener todos los servidores del dominio
$servers = Get-ADComputer -Filter {OperatingSystem -Like "*Server*"} -Property Name

foreach ($server in $servers) {
    try {
        $sessions = Invoke-Command -ComputerName $server.Name -ScriptBlock {
            param($u)
            query user | Select-String $u
        } -ArgumentList $user -ErrorAction Stop

        foreach ($session in $sessions) {
            $parts = ($session -split '\s+')
            $sessionId = $parts[2]
            $state = $parts[3]

            # Guardar evidencia
            $results += [PSCustomObject]@{
                Server    = $server.Name
                User      = $user
                SessionID = $sessionId
                State     = $state
            }

            # Cerrar sesión
            Invoke-Command -ComputerName $server.Name -ScriptBlock {
                param($id)
                logoff $id
            } -ArgumentList $sessionId

            Write-Host "✔ Sesión cerrada -> Usuario: $user | Servidor: $($server.Name) | SessionID: $sessionId | Estado: $state"
        }
    }
    catch {
        # Ignora servidores no accesibles
    }
}

# Mostrar resumen final
if ($results.Count -gt 0) {
    Write-Host "`nRESUMEN DE SESIONES CERRADAS:" -ForegroundColor Cyan
    $results | Format-Table -AutoSize
} else {
    Write-Host "No se encontraron sesiones RDP para el usuario $user" -ForegroundColor Yellow
}

```
### 🔍 Explicación del Funcionamiento
### 1️⃣ Obtención de servidores del dominio

Se consultan todos los equipos cuyo sistema operativo contiene la palabra Server, asumiendo que son servidores Windows.

### 2️⃣ Búsqueda de sesiones activas

En cada servidor se ejecuta el comando:
```powershell
query user
```
El resultado se filtra para encontrar coincidencias con el usuario objetivo.

### 3️⃣ Extracción de información de sesión

Del resultado se obtiene:

* SessionID → Identificador de la sesión
* State → Estado de la sesión (Active, Disc, etc.)

### 4️⃣ Registro de evidencia

Antes de cerrar la sesión, se guarda evidencia en un objeto con:

* Servidor
* Usuario
* SessionID
* Estado

### 5️⃣ Cierre de sesión

Se ejecuta el comando:
```powershell
logoff <SessionID>
```
cerrando la sesión del usuario de forma remota.

### 📂 Resultado Esperado

Mensajes en consola indicando cada sesión cerrada

Tabla resumen con:

> * Servidor
> * Usuario
> * SessionID
> * Estado

Mensaje informativo si no se encuentran sesiones


***


### 🚀 Casos de Uso Comunes

* Usuarios con sesiones RDP olvidadas
* Liberación de licencias RDS
* Respuesta a incidentes de seguridad
* Cierre masivo de sesiones
* Mantenimiento programado de servidores

***

### ⚠️ Consideraciones Importantes

* ⚠️ El script cierra sesiones activas, úsalo con precaución
* Puede afectar procesos en ejecución del usuario
* Requiere conectividad y permisos administrativos
* Ignora servidores no accesibles para evitar interrupciones