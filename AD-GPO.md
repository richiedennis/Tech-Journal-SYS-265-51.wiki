* Creating an OU via powershell

`New-ADOrganizational Unit -Name "Software Deploy" -Path "DC=richard,DC=local"`
* Deleting an OU via powershell (and any issues)

`Remove-ADOrganizationalUnit -Identity "OU=Software Deploy,DC=richard,DC=local" -Recursive`
* Moving Items to a new OU (via powershell or gui)

`Get-ADUser richard.dennis | Move-ADObject -TargetPath "OU=Software Deploy,DC=richard,DC=local`

`Get-ADComputer WSK01-RICHARD | Move-ADObject -TargetPath "OU=Software Deploy,DC=richard,DC=local`