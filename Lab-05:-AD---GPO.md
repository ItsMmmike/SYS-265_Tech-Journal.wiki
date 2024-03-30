## Summary

***

## Useful Commands/Instructions

> Be sure to run the following Powershell Commands on an AD or DC Server!

### PowerShell Command Used to Get Distinguished Name of AD Object
The following PowerShell command will locate and display the Name and Distinguished Name of the specified AD Object.

* `Get-ADObject -Filter 'Name -like "<Object-Name-Here>"' | Format-Table Name, DistinguishedName -A"`

### PowerShell Command to Create a New OU within an AD Domain
The following PowerShell command will create a new OU within the specified AD Domain

* `New-ADOrganizationalUnit -Name "<NewOU-Name>" -Path "<DC-Distinguished-Name - Ex:"DC=domain,DC=local">"`

### Using PowerShell to Move AD Objects to Specified OU
* `Move-ADObject -Identity "AD-Object-Distinguished-Name" -TargetPath "OU-Distinguished-Name"`





***

## Useful Tech Terms

### (Useful Tech Terms Here)

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)