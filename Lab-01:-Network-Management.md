## Summary
In this lab we configure SNMP services onto our fw01, web01, and ad01 VMs in order to learn more about how to implement Network Management on our student network environment.

***

## Useful Commands/Instructions

### How to configure and test a SNMP Client (Nmon01)
On a CentOS 7 VM (Nmon01) you can install an SNMP Client using the following command:
* `sudo yum install net-snmp-utils`

Following this, you can test the SNMP Client by running the command:
* `snmpwalk -Os -c <Community_String_Here> -v2c <Target-System_Hostname> system`
> This command is used to display some SNMP values/information from the target system

### Configuring SNMP Service on PfSense Firewall/Router (Fw01)


### Installing and Configuring SNMP Server using SNMPD on CentOS 7 (Web01)


### Installing and Configuring the SNMP Service on Windows Server 2019 (AD01)



***

## Useful Tech Terms

### (Useful Tech Terms Here)

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)