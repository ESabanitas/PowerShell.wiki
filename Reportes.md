## Obtener reporte de Tamaño de los buzones.

```powershell
Param
(
    [Parameter(Mandatory = $false)]
    [switch]$MFA,
    [switch]$SharedMBOnly,
    [switch]$UserMBOnly,
    [string]$MBNamesFile,
    [string]$UserName,
    [string]$Password
)

#Función para obtener los tamaños de los buzones.
Function Get_MailboxSize
{
 $Stats=Get-MailboxStatistics -Identity $UPN
 $ItemCount=$Stats.ItemCount
 $TotalItemSize=$Stats.TotalItemSize
 $TotalItemSizeinBytes= $TotalItemSize –replace “(.*\()|,| [a-z]*\)”, “”
 $TotalSize=$stats.TotalItemSize.value -replace "\(.*",""
 $DeletedItemCount=$Stats.DeletedItemCount
 $TotalDeletedItemSize=$Stats.TotalDeletedItemSize

 #Exportar resultados a un archivo CSV
 $Result=@{'Display Name'=$DisplayName;'User Principal Name'=$upn;'Mailbox Type'=$MailboxType;'Primary SMTP Address'=$PrimarySMTPAddress;'Archive Status'=$Archivestatus;'Item Count'=$ItemCount;'Total Size'=$TotalSize;'Total Size (Bytes)'=$TotalItemSizeinBytes;'Deleted Item Count'=$DeletedItemCount;'Deleted Item Size'=$TotalDeletedItemSize;'Issue Warning Quota'=$IssueWarningQuota;'Prohibit Send Quota'=$ProhibitSendQuota;'Prohibit send Receive Quota'=$ProhibitSendReceiveQuota}
 $Results= New-Object PSObject -Property $Result  
 $Results | Select-Object 'Display Name','User Principal Name','Mailbox Type','Primary SMTP Address','Item Count','Total Size','Total Size (Bytes)','Archive Status','Deleted Item Count','Deleted Item Size','Issue Warning Quota','Prohibit Send Quota','Prohibit Send Receive Quota' | Export-Csv -Path $ExportCSV -Notype -Append 
}

Function main()
{
 #Check for EXO v2 module inatallation
 $Module = Get-Module ExchangeOnlineManagement -ListAvailable
 if($Module.count -eq 0) 
 { 
  Write-Host El módulo Exchange Online PowerShell V2 no está disponible  -ForegroundColor yellow  
  $Confirm= Read-Host ¿Estás seguro de que quieres instalar el módulo? [Y] Yes [N] No 
  if($Confirm -match "[yY]") 
  { 
   Write-host "Instalando modulo de PowerShell de Exchange Online"
   Install-Module ExchangeOnlineManagement -Repository PSGallery -AllowClobber -Force
  } 
  else 
  { 
   Write-Host Se requiere el módulo EXO V2 para conectar Exchange Online. Instale el módulo utilizando el cmdlet Install-Module ExchangeOnlineManagement. 
   Exit
  }
 } 

 #Conecte Exchange Online con MFA
 if($MFA.IsPresent)
 {
  Connect-ExchangeOnline
 }

 #Autenticación sin usar MFA
 else
 {
  #Almacenar la credencial en un script para fines del script / pasar la credencial como parámetro
  if(($UserName -ne "") -and ($Password -ne ""))
  {
   $SecuredPassword = ConvertTo-SecureString -AsPlainText $Password -Force
   $Credential  = New-Object System.Management.Automation.PSCredential $UserName,$SecuredPassword
  }
  else
  {
   $Credential=Get-Credential -Credential $null
  }
  Connect-ExchangeOnline -Credential $Credential
 }

 #Archivo de CSV de salida
 $ExportCSV=".\MailboxSizeReport_$((Get-Date -format yyyy-MMM-dd-ddd` hh-mm` tt).ToString()).csv" 

 $Result=""   
 $Results=@()  
 $MBCount=0
 $PrintedMBCount=0
 Write-Host Generando informe de tamaño del buzón...
 
 #Buscar archivo de entrada
 if([string]$MBNamesFile -ne "") 
 { 
  #Tenemos un archivo de entrada, léelo en la memoria.
  $Mailboxes=@()
  $Mailboxes=Import-Csv -Header "MBIdentity" $MBNamesFile
  foreach($item in $Mailboxes)
  {
   $MBDetails=Get-Mailbox -Identity $item.MBIdentity
   $UPN=$MBDetails.UserPrincipalName  
   $MailboxType=$MBDetails.RecipientTypeDetails
   $DisplayName=$MBDetails.DisplayName
   $PrimarySMTPAddress=$MBDetails.PrimarySMTPAddress
   $IssueWarningQuota=$MBDetails.IssueWarningQuota -replace "\(.*",""
   $ProhibitSendQuota=$MBDetails.ProhibitSendQuota -replace "\(.*",""
   $ProhibitSendReceiveQuota=$MBDetails.ProhibitSendReceiveQuota -replace "\(.*",""
   #Check for archive enabled mailbox
   if(($MBDetails.ArchiveDatabase -eq $null) -and ($MBDetails.ArchiveDatabaseGuid -eq $MBDetails.ArchiveGuid))
   {
    $ArchiveStatus = "Disabled"
   }
   else
   {
    $ArchiveStatus= "Active"
   }
   $MBCount++
   Write-Progress -Activity "`n     Recuento de buzones procesados: $MBCount "`n"  Actualmente procesando: $DisplayName"
   Get_MailboxSize
   $PrintedMBCount++
  }
 }

 #Obtenga todos los buzones de correo de Office 365
 else
 {
  Get-Mailbox -ResultSize Unlimited | foreach {
   $UPN=$_.UserPrincipalName
   $Mailboxtype=$_.RecipientTypeDetails
   $DisplayName=$_.DisplayName
   $PrimarySMTPAddress=$_.PrimarySMTPAddress
   $IssueWarningQuota=$_.IssueWarningQuota -replace "\(.*",""
   $ProhibitSendQuota=$_.ProhibitSendQuota -replace "\(.*",""
   $ProhibitSendReceiveQuota=$_.ProhibitSendReceiveQuota -replace "\(.*",""
   $MBCount++
   Write-Progress -Activity "`n     Recuento de buzones procesados: $MBCount "`n"  Actualmente procesando: $DisplayName"
   if($SharedMBOnly.IsPresent -and ($Mailboxtype -ne "SharedMailbox"))
   {
    return
   }
   if($UserMBOnly.IsPresent -and ($MailboxType -ne "UserMailbox"))
   {
    return
   }  
   #Verificar que el buzón tenga habilitado el archivado
   if(($_.ArchiveDatabase -eq $null) -and ($_.ArchiveDatabaseGuid -eq $_.ArchiveGuid))
   {
    $ArchiveStatus = "Disabled"
   }
   else
   {
    $ArchiveStatus= "Active"
   }
   Get_MailboxSize
   $PrintedMBCount++
  }
 }

 #Abrir archivo de salida después de la ejecución
 If($PrintedMBCount -eq 0)
 {
  Write-Host No se encontró ningún buzón
 }
 else
 {
  Write-Host `nEl archivo de salida contiene buzones de correo $PrintedMBCount.
  if((Test-Path -Path $ExportCSV) -eq "True") 
  {
   Write-Host `nEl archivo de salida disponible en $ExportCSV -ForegroundColor Green
   $Prompt = New-Object -ComObject wscript.shell   
  $UserInput = $Prompt.popup("¿Quieres abrir el archivo de salida?",`   
 0,"Open Output File",4)   
  If ($UserInput -eq 6)   
   {   
    Invoke-Item "$ExportCSV"   
   } 
  }
 }
 #Desconectar la sesión de Exchange Online
 Disconnect-ExchangeOnline -Confirm:$false | Out-Null
}
 . main
```

Ejemplo de información que va a regresar con el script.
```
"Display Name","User Principal Name","Mailbox Type","Primary SMTP Address","Item Count","Total Size","Total Size (Bytes)","Archive Status","Deleted Item Count","Deleted Item Size","Issue Warning Quota","Prohibit Send Quota","Prohibit send Receive Quota"
"Adele Vance","AdeleV@M365x33494672.OnMicrosoft.com","UserMailbox","AdeleV@M365x33494672.OnMicrosoft.com","70","3.938 MB ","4129412","Active","73","468.9 KB (480,126 bytes)","98 GB ","99 GB ","100 GB "
```

## Reporte de MFA

```powershell
# Instalar el módulo MSOnline si no está instalado
if (-not (Get-Module -Name MSOnline -ErrorAction SilentlyContinue)) {
    Install-Module -Name MSOnline -Force
}

# Conectar a MSOnline
Connect-MsolService

# Obtener la configuración de MFA para todos los usuarios
$users = Get-MsolUser -All
$report = @()

foreach ($user in $users) {
    $userPrincipalName = $user.UserPrincipalName

    # Obtener el estado de MFA
    $mfaStatus = if ($user.StrongAuthenticationRequirements.State -eq "Enabled") { "Enabled" } else { "Disabled" }

    # Obtener los métodos de MFA configurados
    $mfaMethods = $user.StrongAuthenticationMethods.MethodType

    # Crear un objeto personalizado para el usuario actual
    $userObject = [PSCustomObject] @{
        UserPrincipalName = $userPrincipalName
        MFAStatus = $mfaStatus
        MFAMethods = $mfaMethods -join ","
    }

    # Agregar el objeto del usuario al reporte
    $report += $userObject
}

# Exportar el reporte a un archivo CSV
$report | Export-Csv -Path "[RUTA DEL ARCHIVO CSV]" -NoTypeInformation
```
Ejemplo de la información que va a generar el script
```
"UserPrincipalName","MFAStatus","MFAMethods"
"Hood@M365x33494672.OnMicrosoft.com","Disabled",""
"Contoso@M365x33494672.onmicrosoft.com","Disabled",""
```