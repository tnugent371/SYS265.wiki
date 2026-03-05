# Corrections and Notes

None.  Lab not wildly difficult.  One small inconsistency in that my Application Management Group Policy Event Logs it doesn't explicitly mention PuTTY as the lab doc notes.

# Terms

1. New-ADOrganizationalUnit: Powershell command to create a new OU.
2. Remove-ADOrganizationalUnit: Powershell command to remove OU.  If you recieve an error, it might be because you have accidental deletion protection.  You can disable this with the command at the bottom of this page.
3. Move-ADObject: Powershell command to move an OU child/ object (User, computer, etc.) to a new location.  Can also be done via GUI drag & drop.
4. Get-WinEvent: Powershell command to get an event from the event logs.

Set-ADOrganizationalUnit -Identity "OU=deleteThisOU,DC=deleteThisDomain,DC=local" -ProtectedFromAccidentalDeletion $false