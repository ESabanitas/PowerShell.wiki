# 🔐 Conteo de Bloqueos de Cuenta (Evento 4740) en Active Directory

Este script en PowerShell permite contabilizar y analizar los bloqueos de una cuenta de Active Directory (evento 4740 – Account Locked Out) dentro de un rango de fechas configurable, consultando todos los Controladores de Dominio del entorno y priorizando el PDC Emulator.

Está orientado a análisis forense, soporte de segundo y tercer nivel y auditoría de seguridad.

***

### 🎯 Objetivo del Script

* Contar bloqueos de cuenta (evento 4740) para un usuario específico
* Buscar por samAccountName o UPN
* Consultar múltiples DCs (PDC primero)
* Filtrar resultados por rango de fechas
* Identificar el equipo origen del bloqueo
* Mostrar totales, desglose por día y detalle
* Exportar resultados a CSV (opcional)

***

### 🛠️ Requisitos Previos

* Sistema operativo Windows
* PowerShell 5.1 o superior
* RSAT instalado
* Módulo ActiveDirectory
* Permisos para leer el Security Event Log en los DCs

***

### 📜 Script en PowerShell

```powershell
<#
.SYNOPSIS
  Cuenta bloqueos (evento 4740) de un usuario de AD dentro de un rango de fechas.
#>

param(
    [string]$UserInput,
    [datetime]$StartTime = (Get-Date).AddMonths(-6),
    [datetime]$EndTime   = (Get-Date),
    [string]$OutCsv
)

try { Import-Module ActiveDirectory -ErrorAction Stop }
catch { Write-Error ("No se pudo cargar ActiveDirectory: {0}" -f $_.Exception.Message); exit 1 }

if (-not $UserInput) { $UserInput = Read-Host "Ingresa la cuenta (samAccountName o UPN)" }

$userName = $UserInput
$samGuess = ($userName -split '@')[0]
$resolvedUser = $null

try { $pdc = (Get-ADDomain).PDCEmulator } catch { $pdc = $null }

if ($pdc) {
    $resolvedUser = Get-ADUser -Server $pdc -Filter "samAccountName -eq '$samGuess' -or userPrincipalName -eq '$userName'" `
        -Properties SID,SamAccountName,UserPrincipalName -ErrorAction SilentlyContinue
}

if (-not $resolvedUser) {
    $gc = (Get-ADForest).GlobalCatalogs[0]
    $resolvedUser = Get-ADUser -Server $gc -Filter "samAccountName -eq '$samGuess' -or userPrincipalName -eq '$userName'" `
        -Properties SID,SamAccountName,UserPrincipalName -ErrorAction SilentlyContinue
}

if (-not $resolvedUser) { throw "No se encontró el usuario '$UserInput' en el bosque AD." }

$sid = $resolvedUser.SID.Value
$acct = if ($resolvedUser.UserPrincipalName) { $resolvedUser.UserPrincipalName } else { $resolvedUser.SamAccountName }

$DCs = @()
if ($pdc) { $DCs += $pdc }
$DCs += (Get-ADDomainController -Filter * | Select-Object -ExpandProperty HostName | Where-Object { $_ -ne $pdc })
$DCs = $DCs | Select-Object -Unique

Write-Host ("Objetivo: {0}  SID: {1}" -f $acct, $sid)
Write-Host ("Rango: {0} a {1}" -f $StartTime, $EndTime)
Write-Host ("DCs (PDC primero): {0}" -f ($DCs -join ', '))
Write-Host ""

$EventId = 4740

function Get-LockoutsFromDC {
    param(
        [string]$DC,
        [datetime]$StartTime,
        [datetime]$EndTime,
        [int]$EventId,
        [string]$Sid
    )

    $filter = @{ LogName='Security'; Id=$EventId; StartTime=$StartTime; EndTime=$EndTime }
    $out = @()

    try {
        $evts = Get-WinEvent -ComputerName $DC -FilterHashtable $filter -ErrorAction Stop
        foreach ($evt in $evts) {
            $xml = [xml]$evt.ToXml()
            $map = @{}
            foreach ($d in $xml.Event.EventData.Data) {
                if ($d.Name) { $map[$d.Name] = $d.'#text' }
            }

            if ($map['TargetSid'] -eq $Sid) {
                $out += [PSCustomObject]@{
                    FechaHora          = $evt.TimeCreated
                    DC                 = $evt.MachineName
                    EventoId           = $evt.Id
                    Accion             = "Cuenta BLOQUEADA"
                    UsuarioObjetivo    = $map['TargetUserName']
                    OrigenEquipo       = $map['CallerComputerName']
                    IniciadoPorUsuario = $map['SubjectUserName']
                    IniciadoPorDominio = $map['SubjectDomainName']
                }
            }
        }
    } catch {
        Write-Host ("Info: No se pudo consultar {0}: {1}" -f $DC, $_.Exception.Message)
    }

    return $out
}

$results = @()
foreach ($dc in $DCs) {
    Write-Host ("Buscando 4740 @ {0} ..." -f $dc)
    $results += Get-LockoutsFromDC -DC $dc -StartTime $StartTime -EndTime $EndTime -EventId $EventId -Sid $sid
}

if (-not $results -or $results.Count -eq 0) {
    Write-Warning "No se encontraron bloqueos (evento 4740) para la cuenta en el rango indicado."
    return
}

$ordered = $results | Sort-Object FechaHora
$total = $ordered.Count

$porDia = $ordered |
    Group-Object { $_.FechaHora.Date } |
    Select-Object @{n='Fecha';e={$_.Name}}, @{n='Bloqueos';e={$_.Count}} |
    Sort-Object Fecha

Write-Host ""
Write-Host ("TOTAL de bloqueos encontrados: {0}" -f $total)
Write-Host ""
Write-Host "Desglose por día:"
$porDia | Format-Table -AutoSize
Write-Host ""
Write-Host "Detalle:"
$ordered | Select-Object FechaHora, DC, UsuarioObjetivo, OrigenEquipo, IniciadoPorUsuario, IniciadoPorDominio |
    Format-Table -AutoSize

if ($OutCsv) {
    try {
        $ordered | Export-Csv -NoTypeInformation -Encoding UTF8 -Path $OutCsv
        Write-Host ("CSV exportado a: {0}" -f $OutCsv)
    } catch {
        Write-Warning ("No se pudo exportar CSV: {0}" -f $_.Exception.Message)
    }
}
```

***
### 📂 Resultado Esperado

* Total de bloqueos encontrados
* Desglose por día
* Detalle completo por evento (DC, usuario, equipo origen)

### 🚀 Casos de Uso Comunes

* Investigación de bloqueos recurrentes
* Identificación de servicios con credenciales antiguas
* Análisis forense de autenticación
* Soporte avanzado L2 / L3
* Auditoría de seguridad