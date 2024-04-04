## Crear lista de distribución.

```powershell
#Conectarte a Exchange Online
Connect-ExchangeOnline


# Establecer la ruta al archivo CSV
$csvPath = "C:\O365App\altald\Alta LD.csv"

# Importar el archivo CSV
$csvData = Import-Csv -Path $csvPath

# Recorre cada fila del archivo CSV
foreach ($row in $csvData) {
    # Extraiga el nombre de la lista, el correo electrónico asignado y los miembros de cada fila
    $listName = $row."List Name"
    $assignedEmail = $row."Assigned Email"
    $members = $row."Members" -split ';'

    # Crear la lista de distribución
    New-DistributionGroup -Name $listName -Alias $listName -PrimarySmtpAddress $assignedEmail -Members $members
}

#Descontarte de Exchange Online
Disconnect-ExchangeOnline
```

Copia el siguiente ejemplo para que te puedas guiar sobre como crear el archivo CSV que tienes que subir siguiendo el formato.
```
List Name,Assigned Email,Members
List1,list1@M365B412894.onmicrosoft.com,migracion@M365B412894.onmicrosoft.com;jonatans@M365B412894.onmicrosoft.com;adelev@M365B412894.onmicrosoft.com
List2,list2@M365B412894.onmicrosoft.com,migracion@M365B412894.onmicrosoft.com;jonatans@M365B412894.onmicrosoft.com;adelev@M365B412894.onmicrosoft.com
List3,list3@M365B412894.onmicrosoft.com,migracion@M365B412894.onmicrosoft.com;jonatans@M365B412894.onmicrosoft.com;adelev@M365B412894.onmicrosoft.com
```