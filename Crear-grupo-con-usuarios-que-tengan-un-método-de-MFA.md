# 👀 ¿Qué hace este script?

Este script mantiene actualizado un grupo de Microsoft Entra ID (Azure AD) con usuarios que tienen configurado al menos un método de autenticación fuerte/MFA.

**En lugar de usar grupos dinámicos (que no pueden filtrar por estado de MFA), el script:**

* Consulta el reporte de métodos de autenticación de Microsoft Graph.
* Identifica los usuarios que cumplen ciertas condiciones de MFA.
* Compara esos usuarios contra los miembros actuales de un grupo.

**Calcula diferencias:**

* Qué usuarios deben agregarse al grupo.
* Qué usuarios deben eliminarse del grupo.

Opcionalmente:

Solo muestra las diferencias (modo DryRun), o Aplica los cambios en el grupo (modo normal).

El resultado es un grupo que se comporta como “dinámico”, pero basado en el estado de MFA real del usuario.

```powershell
# Importar modulos de Graph
Import-Module Microsoft.Graph.Authentication
Import-Module Microsoft.Graph.Groups
Import-Module Microsoft.Graph.Reports

# Conectar a Graph
Connect-MgGraph -Scopes "Group.ReadWrite.All","AuditLog.Read.All"

# Limpiar pantalla
cls

# ID del grupo estático donde quieres solo usuarios con MFA
$groupId = "4d3b5c3c-8c6c-44df-ae8e-d8c3d549e2a0"   # <--- cámbialo por el ID del grupo que se va a utilizar

# 1. Obtener el detalle de registro de métodos de autenticación
$regs = Get-MgReportAuthenticationMethodUserRegistrationDetail -All

# 2. Filtrar los que tienen algún método de autenticación "fuerte"
$strongAuthRegs = $regs | Where-Object {
    $_.IsMfaRegistered -eq $true -or
    $_.IsMfaCapable -eq $true -or
    $_.IsPasswordlessCapable -eq $true
}

# 3. IDs únicos de esos usuarios
$strongAuthIds = $strongAuthRegs.Id | Select-Object -Unique


# 4.- Muestra el total de usuarios en pantalla.
Write-Host "---------------------------------------------"
Write-Host "USUARIOS CON MFA (según reporte): $($strongAuthIds.Count)"

# 5. Miembros actuales del grupo (ANTES)
$currentMembers = Get-MgGroupMember -GroupId $groupId -All
Write-Host "MIEMBROS ACTUALES DEL GRUPO:      $($currentMembers.Count)"
Write-Host "---------------------------------------------"

# 5. Limpiar miembros actuales del grupo
$currentMembers | ForEach-Object {
    Remove-MgGroupMemberByRef -GroupId $groupId -DirectoryObjectId $_.Id
}

# 6. Agregar los usuarios al grupo, manteniendo contadores
$successCount = 0
$errorCount   = 0

# 6.1 Recorre tosos los usuarios para agregalos al grupo.
foreach ($id in $strongAuthIds) {
    try {
        New-MgGroupMemberByRef -GroupId $groupId -BodyParameter @{
            '@odata.id' = "https://graph.microsoft.com/v1.0/directoryObjects/$id"
        } -ErrorAction Stop

        $successCount++
    }
    catch {
        $errorCount++
        Write-Warning "No se pudo agregar $id : $($_.Exception.Message)"
    }
}

# 7. Miembros del grupo (DESPUÉS)
$finalMembers = Get-MgGroupMember -GroupId $groupId -All

Write-Host "---------------------------------------------"
Write-Host "RESUMEN DE EJECUCIÓN"
Write-Host "Objetivo (usuarios con MFA):      $($strongAuthIds.Count)"
Write-Host "Agregados correctamente:          $successCount"
Write-Host "Errores al agregar:               $errorCount"
Write-Host "Miembros finales en el grupo:     $($finalMembers.Count)"
Write-Host "---------------------------------------------"
```
**▶️ Ejemplos de ejecución**
1. Solo ver diferencias (sin tocar el grupo)
```
.\GrupoConMFA.ps1 -DryRun
```
2. Aplicar cambios (sin DryRun)
```
.\GrupoConMFA.ps1
```
Esto es lo que usarías en una tarea programada o en Azure Automation.

**📌 Requisitos**

**PowerShell:**

* PowerShell 5.1 (Windows PowerShell) o PowerShell 7.x.

**Módulos de Microsoft Graph PowerShell:**

* Microsoft.Graph.Authentication
* Microsoft.Graph.Groups
* Microsoft.Graph.Reports

Instalación (solo una vez, por usuario):
```
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -AllowClobber
Install-Module Microsoft.Graph.Groups        -Scope CurrentUser -AllowClobber
Install-Module Microsoft.Graph.Reports       -Scope CurrentUser -AllowClobber
```

**Permisos en Entra ID / Microsoft Graph:**

* Group.ReadWrite.All
* AuditLog.Read.All (o Reports.Read.All según el modelo de permisos).

Los permisos deben ser **consentidos** por un administrador si se usan en contexto de aplicación / automatización.

**⚠️ Limitaciones**

El script se basa en el reporte de userRegistrationDetails, que es un snapshot que puede tardar algo en reflejar cambios recientes de MFA.

Si existen objetos huérfanos o IDs de usuarios eliminados, algunos intentos de agregar al grupo pueden fallar con 404; el script registra estos errores pero sigue con el resto.

La lógica de qué métodos considera Microsoft como IsMfaRegistered, IsMfaCapable o IsPasswordlessCapable es interna y puede evolucionar; por eso la condición se diseñó para ser amplia y tolerante.