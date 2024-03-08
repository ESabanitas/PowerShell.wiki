Descubre cómo simplificar la administración de usuarios en Office 365 con nuestros scripts. Estas herramientas te permiten gestionar fácilmente los usuarios dentro de tu tenant, agilizando tareas como la creación, modificación y eliminación de cuentas. Con nuestra colección de scripts, podrás optimizar tu flujo de trabajo y garantizar una gestión eficiente de usuarios en Office 365. Simplifica tu administración y maximiza la productividad de tu equipo con nuestras soluciones automatizadas.


## Alta de contactos
`#Import Exchange Online module`
`Import-Module ExchangeOnlineManagement`

`#Connect to Exchange Online using admin credentials`
`Connect-ExchangeOnline -Credential (Get-Credential)`

`# Define the path of CSV file containing contact details`
`$filePath = "C:\O365App\altacontactos\contactos.csv"`

`# Import CSV file and create contacts`
`$contacts = Import-Csv $filePath`
`foreach ($contact in $contacts) {`
    `New-MailContact -Name $contact.Name -ExternalEmailAddress $contact.Email`
`}`

`# Disconnect from Exchange Online`
`Disconnect-ExchangeOnline -Confirm:$false`

