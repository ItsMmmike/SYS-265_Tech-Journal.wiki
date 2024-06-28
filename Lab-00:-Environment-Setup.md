## Summary
In this lab we set up our basic network environment in vSphere to be used for class this semester (Similar to SYS-255). Here we configure a firewall/router, a Windows AD Server + domain, Windows Management Server and Workstation Client.

***

## Useful Commands/Instructions

### Basic Overview of Network Config

![image](https://github.com/ItsMmmike/SYS-265_Tech-Journal/assets/113321364/c738dd4e-f9ad-4a5b-babf-ff484ed34036)

> Figure 1: Diagram of the class virtual network environment that I will be working on this semester. 

During this semester, I will be configuring systems within the Student - `10.0.17.0/24` network. Additionally, a `SYS-265 WAN IP` was given to me by the instructor which will provide internet access into my student network via my `fw01` pfSense firewall/router.


Hostname | IP Address
-- | --
fw01-michael | 10.0.5.2/24
ad01-michael | 10.0.5.5
mgmt01-michael | 10.0.5.10
wks01-michael | 10.0.5.100

> Figure 2: Table of the Hostnames and IP Addresses of the systems on my initial network environment.


### How to Configure AD on a Windows Core Server
Before installing the AD role onto AD01, we first must complete the basic config for Server Core via `sconfig` (Ex. User Account, Hostname, Networking, Date/Time, etc.). After the initial setup, we can then run the following commands in PowerShell to install the AD Role:
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName <Domain_Name_Here.local>` >> (**Be sure to enter a password for the "SafeModeAdministrator")

### How to Print your AD DNS Server Address and DNS Records

In order to print your DNS Server Address, we can use the `Get-DnsClientServerAddress` command in PowerShell (make sure you're on an AD Computer w/ the "DnsServer" PS Module installed).



Additionally, we can use the `Get-DnsServerResourceRecord` command to list the available DNS records for a specific zone.
* The Syntax works as follows: `Get-DnsServerResourceRecord` `-ZoneName` <Name_of_Zone> `-ComputerName` <Name_of_DNSServer> `-RRType` <Record_Type>

Link for More Info:
* [Link to Resource Here](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2022-ps)

***

## Useful Tech Terms

### What is the Safe Mode Administrator Password?
* To my understanding, the [Safe Mode Administrator Password](https://www.techtarget.com/searchwindowsserver/definition/Directory-Services-Restore-Mode-DSRM) is related to Windows Directory Services Restore Mode (DSRM) such that it is used to log in as the administrator when attempting to repair/recover/restore a Domain Controller's AD database. The DSRM password (Safe Mode Admin Password) is typically configured during the initial setup phase of a new Domain Controller. Following this, an admin could boot into DSRM and log in as the "administrator" account using the Safe Mode Admin Password in order to troubleshoot the any issues further.

### What is Docker?
* Based on my brief search, I found that [Docker](https://docs.docker.com/get-started/overview/) is a containerization platform that enables users to package and run applications in an isolated environment known as a "container". Docker is lightweight, fast, and scalable which makes it easy to test and develop applications to work in many different environments. An important distinction to make is that Docker/Containerization is not the same as virtualization (Hypervisors allow VMs to run on any hardware, whereas Docker enables users to run applications on any OS).

### What is a High Availability?
* [High Availability](https://www.techtarget.com/searchdatacenter/definition/high-availability) (HA) is a term that refers to a standard for IT systems that are able to continuously and reliably operate without failing for a given period of time (typically required to have an 99.999% uptime/availability. HA Systems are most used in industries where these systems are critically important and must remains operational for a prolonged period of time. In order to achieve this level or reliability, HA systems are most often designed with backups and redundancy in mind in order to ensure that services remain fully functioning and available.

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)