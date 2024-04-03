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