## Summary
In this lab we set up our basic network environment in vSphere to be used for class this semester (Similar to SYS-255). Here we configure a firewall/router, a Windows AD Server + domain, Windows Management Server and Workstation Client.

***

## Useful Commands/Instructions

### Basic Overview of Network Config

Hostname | IP Address
-- | --
fw01-michael | 10.0.5.2/24
ad01-michael | 10.0.5.5
mgmt01-michael | 10.0.5.10
wks01-michael | 10.0.5.100


### How to Configure AD on a Windows Core Server


### How to Print your AD DNS Server Address and DNS Records

In order to print your DNS Server Address, we can use the `Get-DnsClientServerAddress` command in PowerShell (make sure you're on an AD Computer w/ the "DnsServer" PS Module installed).



Additionally, we can use the `Get-DnsServerResourceRecord` command to list the available DNS records for a specific zone.
* The Syntax works as follows: `Get-DnsServerResourceRecord` `-ZoneName` <Name_of_Zone> `-ComputerName` <Name_of_DNSServer> `-RRType` <Record_Type>

Link for More Info:
* [Link to Resource Here](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2022-ps)

***

## Useful Tech Terms

### What is Docker and what are Containers used for?
Based on my brief search, I found that [Docker](https://docs.docker.com/get-started/overview/) is a containerization platform that enables users to run applications on "containers". Docker is lightweight, fast, and easily scalable which makes it easy to test and develop applications to work in many different environments.

### What is a High Availability Server?


###

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)