## Summary
In this lab we research how to manage AD Users and Computers using PowerShell as well as learn how to configure a GPO to Install Software on an AD Domain using a Network Share.

***

## Useful Commands/Instructions

> Be sure to run the following Powershell Commands on an AD or DC Server!

### PowerShell Command Used to Get Distinguished Name of AD Object
The following PowerShell command will locate and display the Name and Distinguished Name of the specified AD Object.

* `Get-ADObject -Filter 'Name -like "<Object-Name-Here>"' | Format-Table Name, DistinguishedName -A"`

### PowerShell Command to Create a New OU within an AD Domain
The following PowerShell command will create a new OU within the specified AD Domain

* `New-ADOrganizationalUnit -Name "<NewOU-Name>" -Path "<DC-Distinguished-Name> - Ex:"DC=domain,DC=local">"`

### Using PowerShell to Move AD Objects to Specified OU
* `Move-ADObject -Identity "<AD-Object-Distinguished-Name>" -TargetPath "<OU-Distinguished-Name>"`

### Using PowerShell to Remove a Specified OU from the AD Domain
In order to remove an OU from our AD Domain, we must ensure that the specified OU has "Accidental Deletion" disabled before proceeding to actually deleting the OU.
* `Set-ADOrganizationalUnit -Identity "<AD-Object-Distinguished-Name>" -ProtectedFromAccidentalDeletion $false`

From here we can use the following command to delete the selected OU from our AD Domain:
* `Remove-ADOrganizationalUnit -Name "<AD-Object-Distinguished-Name>"` --> Then Press "Y" to confirm

> Additional information on using PowerShell to manage your AD Environment can be found here --> [Active Directory PS Module Docs](https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps)




***

## Useful Tech Terms

### (Useful Tech Terms Here)

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)