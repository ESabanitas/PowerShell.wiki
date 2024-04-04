```powershell
#Conectarte a Exchange Online
Connect-ExchangeOnline


# Set the path to the CSV file
$csvPath = "C:\O365App\altald\Alta LD.csv"

# Import the CSV file
$csvData = Import-Csv -Path $csvPath

# Loop through each row in the CSV file
foreach ($row in $csvData) {
    # Extract the list name, assigned email, and members from each row
    $listName = $row."List Name"
    $assignedEmail = $row."Assigned Email"
    $members = $row."Members" -split ';'

    # Create the distribution list
    New-DistributionGroup -Name $listName -Alias $listName -PrimarySmtpAddress $assignedEmail -Members $members
}


Disconnect-ExchangeOnline
```