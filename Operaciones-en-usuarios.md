Descubre cómo simplificar la administración de usuarios en Office 365 con nuestros scripts. Estas herramientas te permiten gestionar fácilmente los usuarios dentro de tu tenant, agilizando tareas como la creación, modificación y eliminación de cuentas. Con nuestra colección de scripts, podrás optimizar tu flujo de trabajo y garantizar una gestión eficiente de usuarios en Office 365. Simplifica tu administración y maximiza la productividad de tu equipo con nuestras soluciones automatizadas.
***
## Alta de Usuarios
```powershell
#Instalación del módulo de AzureAD
Install-Module -Name AzureAD

#Importar el módulo de AzureAD
Import-Module  AzureAD

#Importar el módulo de AzureAD
Connect-MSolService

#Ruta de los archivos para importar y para exportar
Import-Csv -Path [RUTA DONDE SE ENCUENTRA EL ARCHIVO] | foreach {New-MsolUser -DisplayName $_.DisplayName -FirstName $_.FirstName -LastName $_.LastName -UserPrincipalName $_.UserPrincipalName -UsageLocation $_.UsageLocation -LicenseAssignment $_.AccountSkuId -Password "[CONTRASEÑA]" -ForceChangePassword $false} | Export-Csv -Path [RUTA DONDE SE EXPORTARA EL ARCHIVO]

#Desconectarte de la sesión.
Disconnect-AzureAD
```
Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que subir siguiendo el formato.
```
UserPrincipalName,FirstName,LastName,DisplayName,UsageLocation,AccountSkuId
EdgarS@M365B412894.onmicrosoft.com,Edgar,Sabanero,Edgar Sabanero,US,M365B412894:SPB
```
***
## Cambiar Contraseña a los Usuarios
```powershell
#Instalación del módulo de AzureAD
Install-Module -Name AzureAD

#Importar el módulo de AzureAD
Import-Module  AzureAD

#Ruta de los archivos para importar y para exportar
Import-Csv -Path [RUTA DONDE SE ENCUENTRA EL ARCHIVO] | foreach {New-MsolUser -DisplayName $_.DisplayName -FirstName $_.FirstName -LastName $_.LastName -UserPrincipalName $_.UserPrincipalName -UsageLocation $_.UsageLocation -LicenseAssignment $_.AccountSkuId } | Export-Csv -Path [RUTA DONDE SE EXPORTARA EL ARCHIVO]
```
## FALTA EJEMPLO DE ARCHIVO QUE SE VA A IMPORTAR.

***
## Eliminación de usuarios
```powershell
# Conectar al Azure AD
Connect-MsolService

# Ruta del archivo CSV que contiene los usuarios a eliminar.
$csvPath = "C:\O365App\eliminacionusuarios\usuariosaeliminar.csv"

# Leer los UserPrincipalNames del archivo CSV
$users = Import-Csv -Path $csvPath | Select-Object -ExpandProperty UserPrincipalName

# Eliminar cada usuario de Office 365
foreach ($user in $users) {
    Remove-MsolUser -UserPrincipalName $user
}

# Desconectarse del Azure AD
Disconnect-MsolService
```
Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que importar, siguiendo el formato
```
UserPrincipalName
IrvinS@M365B412894.OnMicrosoft.com
HenriettaM@M365B412894.OnMicrosoft.com
IsaiahL@M365B412894.OnMicrosoft.com
```
Con ese script podrás eliminar a los usuarios rápidamente tu tenant.

***

## Alta de contactos
```powershell
#Importa el módulo de Exchange Online
Import-Module ExchangeOnlineManagement

#Conecta Exchange Online usando las credenciales del administrador
Connect-ExchangeOnline -Credential (Get-Credential)

#Define la ruta del archivo CSV que contiene los detalles de los contactos.
$filePath = [RUTA DONDE SE ENCUENTRA EL ARCHIVO] #Debe de ir entre comillas

#Se va a leer el archivo CSV y crea los contactos
$contacts = Import-Csv $filePath
foreach ($contact in $contacts) {
    New-MailContact -Name $contact.Name -ExternalEmailAddress $contact.Email
}

#Desconecta al usuario de Exchange Online
Disconnect-ExchangeOnline -Confirm:$false
```

Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que subir siguiendo el formato
```
Name,Email,Company
Jorge Neponuceno,jnepomuceno@cws.com,Cloudworks
Mariana Millan,mmillan@cws.com,CloudWorks
```
Con ese script podrás poblar rápidamente tu tenant con los datos de los contactos que tu desees agregar.

***

## Eliminación de contactos.
```powershell
# Importar el modulo de Exchange Online
Import-Module ExchangeOnlineManagement

# Conectarse a Exchange Online
Connect-ExchangeOnline

# Especificar tu ruta en donde se encuentra el archivo CSV con los contactos.
$csvPath = "C:\O365App\eliminacioncontactos\contactos.csv"

# Importar el archivo CSV
$contacts = Import-Csv -Path $csvPath

# Recorre los contactos que se encuentran en el archivo CSV
foreach ($contact in $contacts) {
    $emailAddress = $contact.EmailAddresses

    # Compruebe si la dirección de correo electrónico no está vacía
    if (![string]::IsNullOrWhiteSpace($emailAddress)) {
        # Eliminar el contacto de correo
        Remove-MailContact -Identity $emailAddress -Confirm:$false

        Write-Host "El contacto con la dirección de correo electrónico $emailAddress ha sido eliminado."
    }
}

# Desconectar de Exchange Online
Disconnect-ExchangeOnline
```

Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que subir siguiendo el formato
```
EmailAddresses
esantillan@cws.com
```
Con ese script podrás eliminar rápidamente tu tenant los contactos que ya no se requieran para tus usuarios.