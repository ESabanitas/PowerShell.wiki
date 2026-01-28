# 🔐 Análisis de Bloqueo de Cuenta en Active Directory

Este documento describe un script en **PowerShell** que permite **analizar y diagnosticar bloqueos de cuentas de usuario en Active Directory**, consultando directamente los **eventos de seguridad** registrados en el **PDC Emulator** del dominio.

El script recopila información clave relacionada con:
- Bloqueos de cuenta
- Intentos de inicio de sesión fallidos
- Errores de autenticación Kerberos

---

## 🎯 Objetivo del Script

El objetivo principal del script es:

- Identificar **cuándo y por qué** una cuenta fue bloqueada
- Centralizar la consulta de eventos en el **PDC Emulator**
- Facilitar el **diagnóstico de credenciales incorrectas**
- Reducir el tiempo de análisis durante incidentes de bloqueo

---

## 🛠️ Requisitos Previos

Antes de ejecutar el script, asegúrate de cumplir con los siguientes requisitos:

- Sistema operativo **Windows**
- **PowerShell 5.1** o superior
- Controlador de Dominio accesible
- Permisos para leer el **Security Event Log** del DC
- Módulo **ActiveDirectory**

### Validar módulo Active Directory

```powershell
Get-Module -ListAvailable ActiveDirectory
```
### Script
```powershell
$user = "eespinosa"
$domain = "CINEPOLIS"
$pdc = (Get-ADDomain).PDCEmulator

Write-Host "Analizando bloqueos para el usuario $user en el PDC: $pdc" -ForegroundColor Cyan
Write-Host "------------------------------------------------------------"

# 1️⃣ Account Lockout (4740)
Write-Host "`n[4740] Account Lockout:" -ForegroundColor Yellow
Get-WinEvent -ComputerName $pdc -FilterHashtable @{
    LogName = "Security"
    Id = 4740
} | Where-Object { $_.Message -match $user } |
Select TimeCreated, Message

# 2️⃣ Login fallido (4625)
Write-Host "`n[4625] Logon Failure:" -ForegroundColor Yellow
Get-WinEvent -ComputerName $pdc -FilterHashtable @{
    LogName = "Security"
    Id = 4625
} | Where-Object { $_.Message -match $user } |
Select TimeCreated, Message

# 3️⃣ Kerberos pre-auth failed (4771)
Write-Host "`n[4771] Kerberos Pre-Authentication Failed:" -ForegroundColor Yellow
Get-WinEvent -ComputerName $pdc -FilterHashtable @{
    LogName = "Security"
    Id = 4771
} | Where-Object { $_.Message -match $user } |
Select TimeCreated, Message
```

## 🔍 Explicación Detallada

### 1️⃣ Definición de variables
```powershell
$user = "eespinosa"
$domain = "CINEPOLIS"
$pdc = (Get-ADDomain).PDCEmulator
```

### 2️⃣ Mensajes informativos
```powershell
Write-Host "Analizando bloqueos para el usuario $user en el PDC: $pdc"
```

### 3️⃣ Evento 4740 – Account Lockout
```powershell
Id = 4740
```

Este evento indica que la cuenta del usuario fue bloqueada.
Características principales:
* Se genera cuando se alcanza el umbral de intentos fallidos
* Normalmente incluye el origen del bloqueo (equipo o servicio)

### 4️⃣ Evento 4625 – Logon Failure
```powershell
Id = 4625
```
Corresponde a intentos **fallidos de inicio de sesión.**

Comúnmente está relacionado con:
* Contraseñas incorrectas
* Servicios con credenciales antiguas
* Tareas programadas mal configuradas
* Aplicaciones que almacenan contraseñas en caché

### 5️⃣ Evento 4771 – Kerberos Pre-Authentication Failed
```powershell
Id = 4771
```
Indica fallos en la **pre-autenticación Kerberos.**

Suele presentarse cuando:
* Existen contraseñas antiguas almacenadas
* Hay problemas de sincronización de hora (NTP)
* Equipos fuera de dominio o desfasados

### 📂 Resultado Esperado

El script mostrará en la consola información como:
* Fecha y hora del evento
* ID del evento (4740, 4625, 4771)
* Mensaje completo del evento de seguridad

Esto permite identificar rápidamente la causa raíz del bloqueo del usuario.