<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí tienes un ejemplo de <strong>documentación en Markdown lista para pegar en tu Wiki de GitHub</strong> (como la pantalla que mostraste). Está pensada para que alguien de <strong>IT / Seguridad / Azure AD (Entra ID)</strong> entienda rápidamente qué hace el script, cómo usarlo y qué permisos necesita.</p><p>Puedes <strong>copiar y pegar directamente</strong> 👇</p><hr><h1>Exportar Usuarios en Riesgo – Microsoft Entra ID</h1><h2>Descripción</h2><p>Este script de <strong>PowerShell</strong> permite consultar en <strong>Microsoft Entra ID (Azure AD)</strong> los usuarios que actualmente presentan <strong>riesgos de seguridad detectados por Identity Protection</strong>.</p><p>El script obtiene los eventos de riesgo con estado <strong><code inline="">atRisk</code></strong>, muestra la información en pantalla y genera un <strong>reporte en formato CSV</strong> para su análisis o integración con otros procesos de seguridad.</p><p>Esta herramienta es útil para <strong>equipos de seguridad o administradores de identidad</strong> que necesitan identificar rápidamente cuentas comprometidas o comportamientos sospechosos.</p><hr><h1>Funcionalidad</h1><p>El script realiza las siguientes acciones:</p><ol><li><p>Se conecta a <strong>Microsoft Graph</strong>.</p></li><li><p>Consulta los <strong>eventos de riesgo detectados en usuarios</strong>.</p></li><li><p>Filtra únicamente los eventos con estado <strong><code inline="">atRisk</code></strong>.</p></li><li><p>Traduce el <strong>nivel de riesgo</strong> a español.</p></li><li><p>Muestra los resultados en pantalla.</p></li><li><p>Exporta la información a un archivo <strong>CSV</strong>.</p></li></ol><hr><h1>Información que se obtiene</h1><p>El reporte generado incluye los siguientes campos:</p>
Campo | Descripción
-- | --
Correo | UserPrincipalName del usuario detectado con riesgo
Fecha | Fecha en que se detectó el evento de riesgo
NivelRiesgo | Nivel de riesgo detectado (Bajo, Medio, Alto)
TipoRiesgo | Tipo de evento de riesgo detectado
Pais | País desde donde se detectó la actividad
IP | Dirección IP relacionada al evento

<hr><h1>Requisitos</h1><p>Antes de ejecutar el script es necesario:</p><h3>1. PowerShell 7 o superior (recomendado)</h3><p>Verificar versión:</p><pre><code class="language-powershell">$PSVersionTable
</code></pre><hr><h3>2. Instalar Microsoft Graph PowerShell SDK</h3><pre><code class="language-powershell">Install-Module Microsoft.Graph -Scope CurrentUser
</code></pre><hr><h3>3. Permisos necesarios en Entra ID</h3><p>El usuario que ejecuta el script debe tener permisos para leer información de riesgo.</p><p>Permisos requeridos en Microsoft Graph:</p><ul><li><p><code inline="">IdentityRiskyUser.Read.All</code></p></li><li><p><code inline="">IdentityRiskEvent.Read.All</code></p></li></ul><p>Roles recomendados:</p><ul><li><p><strong>Security Reader</strong></p></li><li><p><strong>Security Administrator</strong></p></li><li><p><strong>Global Administrator</strong></p></li></ul><hr><h1>Script</h1><pre><code class="language-powershell">#Importar módulo

Import-Module Microsoft.Graph.Identity.SignIns

#Conectar a Microsoft Graph
Connect-MgGraph -Scopes "IdentityRiskyUser.Read.All","IdentityRiskEvent.Read.All"

Write-Host "Obteniendo usuarios actualmente en riesgo..." -ForegroundColor Yellow

#Obtener solo eventos con estado "atRisk"
$riskDetections = Get-MgRiskDetection -Filter "riskState eq 'atRisk'" -All

#Función para traducir nivel de riesgo
function Convert-RiskLevel {
    param ($risk)
    switch ($risk) {
        "low" { "Bajo" }
        "medium" { "Medio" }
        "high" { "Alto" }
        default { $risk }
    }
}

#Crear reporte
$report = foreach ($risk in $riskDetections) {
    [PSCustomObject]@{
        Correo      = $risk.UserPrincipalName
        Fecha       = (Get-Date $risk.DetectedDateTime).ToString("MM/dd/yyyy")
        NivelRiesgo = Convert-RiskLevel $risk.RiskLevel
        TipoRiesgo  = $risk.RiskEventType
        Pais        = $risk.Location.CountryOrRegion
        IP          = $risk.IpAddress
    }
}

Write-Host ""
Write-Host "===== USUARIOS EN RIESGO =====" -ForegroundColor Red

$report | Format-Table -AutoSize

#Exportar a CSV
$path = "Usuarios_En_Riesgo_EntraID.csv"

$report | Export-Csv -Path $path -NoTypeInformation -Encoding UTF8

Write-Host ""
Write-Host "Reporte exportado en:" $path -ForegroundColor Green
</code></pre><hr><h1>Ejemplo de salida en pantalla</h1>
<pre><code>===== USUARIOS EN RIESGO =====
Correo                Fecha       NivelRiesgo TipoRiesgo           Pais    IP
-------------------------------------------------------------------------------------
usuario1@empresa.com  03/05/2026  Alto        anonymizedIPAddress  Russia  185.xxx.xxx
usuario2@empresa.com  03/06/2026  Medio       impossibleTravel     Brazil  201.xxx.xxx
</code></pre><hr><h1>Archivo generado</h1><p>El script genera el archivo:</p><pre><code>Usuarios_En_Riesgo_EntraID.csv
</code></pre><p>Este archivo puede utilizarse para:</p><ul><li><p>Análisis de incidentes</p></li><li><p>Reportes de seguridad</p></li><li><p>Integración con SIEM</p></li><li><p>Automatización de remediación</p></li></ul><hr><h1>Casos de uso</h1><p>Este script puede utilizarse para:</p><ul><li><p>Auditorías de seguridad</p></li><li><p>Identificación de cuentas comprometidas</p></li><li><p>Integración con procesos de respuesta a incidentes</p></li><li><p>Automatización de controles de seguridad</p></li><li><p>Reportes periódicos de riesgo en identidades</p></li></ul><hr><h1>Mejoras futuras</h1><p>Algunas mejoras que pueden agregarse al script:</p><ul><li><p>Revocar sesiones activas automáticamente</p></li><li><p>Forzar cambio de contraseña</p></li><li><p>Bloquear temporalmente usuarios en alto riesgo</p></li><li><p>Integración con <strong>Microsoft Sentinel</strong></p></li><li><p>Ejecución automatizada mediante <strong>Task Scheduler o Azure Automation</strong></p></li></ul><hr><p>Si quieres, también puedo ayudarte a agregar una sección muy útil para GitHub que casi todos los repos de scripts tienen:</p><ul><li><p><strong>Arquitectura del flujo del script</strong></p></li><li><p><strong>Diagrama de funcionamiento</strong></p></li><li><p><strong>Script para revocar sesiones automáticamente</strong></p></li></ul><p>Eso haría que tu repo se vea <strong>mucho más profesional</strong>.</p></body></html><!--EndFragment-->
</body>
</html>