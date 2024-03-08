Descubre cómo simplificar la administración de usuarios en Office 365 con nuestros scripts. Estas herramientas te permiten gestionar fácilmente los usuarios dentro de tu tenant, agilizando tareas como la creación, modificación y eliminación de cuentas. Con nuestra colección de scripts, podrás optimizar tu flujo de trabajo y garantizar una gestión eficiente de usuarios en Office 365. Simplifica tu administración y maximiza la productividad de tu equipo con nuestras soluciones automatizadas.


## Alta de contactos
```powershell
#Importa el módulo de Exchange Online
Import-Module ExchangeOnlineManagement

#Conecta Exchange Online usando las credenciales del administrador
Connect-ExchangeOnline -Credential (Get-Credential)

#Define la ruta del archivo CSV que contiene los detalles de los contactos.
$filePath = "C:\O365App\altacontactos\contactos.csv"

#Se va a leer el archivo CSV y crea los contactos
$contacts = Import-Csv $filePath
foreach ($contact in $contacts) {
    New-MailContact -Name $contact.Name -ExternalEmailAddress $contact.Email
}

#Desconecta al usuario de Exchange Online
Disconnect-ExchangeOnline -Confirm:$false
```

Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que subir siguiendo el formato
```Name,Email,Company
Jorge Neponuceno,jnepomuceno@cws.com,Cloudworks
Mariana Millan,mmillan@cws.com,CloudWorks
```
Con ese script podrás poblar rápidamente tu tenant con los datos de los contactos que tu desees agregar.
