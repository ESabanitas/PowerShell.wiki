## Obtiene el total de tamaño de buzones de todos los usuarios

```
Get-Mailbox -ResultSize Unlimited | Get-MailboxStatistics | select DisplayName,TotalItemSize
```

***

## Obtiene el total de tamaño de buzones de un buzón en especifico

```
Get-ExoMailboxStatistics -Identity JonatanS@M365B412894.onmicrosoft.com|select DisplayName,TotalItemSize
```

***

## Obtener información de cuota de un buzón especifico 

```
Get-Mailbox -Identity JonatanS@M365B412894.onmicrosoft.com | select *quota*
```

***

## Identificar buzones inactivos: 

```
Get-Mailbox -ResultSize Unlimited |Foreach{
>> Get-MailboxStatistics -Identity $_.UserPrincipalName | Select DisplayName,LastLogonTime,LastUserActionTime}
```
***

## Obtener la lista de buzones ocultos (hidden):
```
Get-Mailbox | Where-Object { $_.HiddenFromAddressListsEnabled -eq $true }
```
***

## Obtener la lista de compartidos
```
Get-Mailbox -ResultSize Unlimited | Where {$_.RecipientTypeDetails -eq “SharedMailbox”} 
```
***

## Obtener los detalles del buzón en la vista de cuadrícula
```
Get-Mailbox –ResultSize Unlimited | Select DisplayName,PrimarysmtpAddress,RecipientTypeDetails,SKUAssigned,AuditEnabled,GrantSendOnBehalfTo | Out-GridView 
```
***

## Obtener los buzones que tienen forward
```
Get-Mailbox | Where-Object {$_.ForwardingSmtpAddress -ne $null} | Select-Object Name, ForwardingSmtpAddress
```
***

## Obtener los mensajes entregados a una cuenta
```
Get-MessageTrace -Status "Delivered" -RecipientAddress jonatans@M365B412894.onmicrosoft.com
```
***

## Obtener los mensajes entregados de un remitente externo
```
Get-MessageTrace -StartDate "12/05/2023" -EndDate "12/07/2023" -SenderAddress "jserafin@kio.tech"
```
***

## Obtener los buzones que no tienen activado el Hold-In place
```
Get-Mailbox -ResultSize Unlimited | Where-Object { $_.LitigationHoldEnabled -eq $false } | Select-Object DisplayName
```
***

## Obtener los resultados de un lote de migración
```
Get-MigrationUser -BatchId Lote 05Agosto23 | Get-MigrationUserStatistics
```
***
