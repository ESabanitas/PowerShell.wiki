# Sincronización de usuarios con MFA a grupo estático (Microsoft Entra ID)

Este script en **PowerShell** utiliza **Microsoft Graph** para identificar usuarios que tienen configurado **MFA o métodos de autenticación fuertes** y sincronizarlos en un **grupo estático** de Entra ID (Azure AD).

El objetivo principal es mantener un grupo **actualizado automáticamente** con usuarios que cumplen políticas de seguridad relacionadas con MFA.

---

## 🚀 Funcionalidad

El script realiza las siguientes acciones:

1. Se conecta a Microsoft Graph con los permisos necesarios.
2. Obtiene el reporte de métodos de autenticación de todos los usuarios.
3. Filtra usuarios que:
   - Tienen MFA registrado
   - Son capaces de MFA
   - Son capaces de autenticación sin contraseña
4. Limpia completamente un grupo estático definido.
5. Agrega únicamente los usuarios que cumplen con MFA al grupo.
6. Muestra un resumen final de la ejecución.

---

## 📋 Requisitos

### 🔐 Permisos de Microsoft Graph

El usuario que ejecute el script debe contar con los siguientes permisos:

- `Group.ReadWrite.All`
- `AuditLog.Read.All`

> ⚠️ Se recomienda ejecutar con una cuenta con rol **Global Reader** o **Security Reader**, y **consentimiento de administrador** para Graph.

---

### 🧩 Módulos de PowerShell

Instalar los módulos necesarios (solo la primera vez):

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

---

```powershell
# Importar modulos de Graph
Import-Module Microsoft.Graph.Authentication
Import-Module Microsoft.Graph.Groups
Import-Module Microsoft.Graph.Reports

# Conectar a Graph
Connect-MgGraph -Scopes "Group.ReadWrite.All","AuditLog.Read.All"

# Limpiar pantalla
cls

# ID del grupo estático donde se sincronizarán los usuarios con MFA
$groupId = "4d3b5c3c-8c6c-44df-ae8e-d8c3d549e2a0"

# 1. Obtener el detalle de registro de métodos de autenticación
$regs = Get-MgReportAuthenticationMethodUserRegistrationDetail -All

# 2. Filtrar usuarios con métodos de autenticación fuertes
$strongAuthRegs = $regs | Where-Object {
    $_.IsMfaRegistered -eq $true -or
    $_.IsMfaCapable -eq $true -or
    $_.IsPasswordlessCapable -eq $true
}

# 3. Obtener IDs únicos de usuarios con MFA
$strongAuthIds = $strongAuthRegs.Id | Select-Object -Unique

# 4. Mostrar total de usuarios con MFA
Write-Host "---------------------------------------------"
Write-Host "USUARIOS CON MFA (según reporte): $($strongAuthIds.Count)"

# 5. Miembros actuales del grupo
$currentMembers = Get-MgGroupMember -GroupId $groupId -All
Write-Host "MIEMBROS ACTUALES DEL GRUPO:      $($currentMembers.Count)"
Write-Host "---------------------------------------------"

# 6. Limpiar miembros actuales del grupo
$currentMembers | ForEach-Object {
    Remove-MgGroupMemberByRef -GroupId $groupId -DirectoryObjectId $_.Id
}

# 7. Agregar usuarios con MFA al grupo
$successCount = 0
$errorCount   = 0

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

# 8. Miembros finales del grupo
$finalMembers = Get-MgGroupMember -GroupId $groupId -All

# 9. Resumen final
Write-Host "---------------------------------------------"
Write-Host "RESUMEN DE EJECUCIÓN"
Write-Host "Objetivo (usuarios con MFA):      $($strongAuthIds.Count)"
Write-Host "Agregados correctamente:          $successCount"
Write-Host "Errores al agregar:               $errorCount"
Write-Host "Miembros finales en el grupo:     $($finalMembers.Count)"
Write-Host "---------------------------------------------"
```

## ⚙️ Parámetros configurables

| Parámetro | Descripción |
|---------|------------|
| `groupId` | ID del grupo estático donde se sincronizan los usuarios con MFA |

📌 **Nota:**  
El grupo será limpiado completamente antes de agregar los nuevos usuarios.

## ▶️ Ejecución del Script

Ejecutar desde PowerShell:

```powershell
.\Sync-MFAUsersToGroup.ps1
```