[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)

# Prerequisites
The DBAid collector and Config Genie applications require a minimum of .NET 2.0. 

# Deploy DBAid Database
After downloading the latest release, open the `dbaid_release_Create.sql` file in SSMS and connect to the target server. Set the query window to SQLCMD mode.

## Parameters
The following parameters will need to be set.

`:setvar ClientDomain "@datacom.co.nz"`
Set this to the Windows domain or workgroup the SQL Server resides in. 

`:setvar CollectorServiceAccount "NT AUTHORITY\SYSTEM"`
The Windows account for use by the DBAid Collector application, recommended to be a domain account, preferably different from the CheckServiceAccount. Required to be a domain account if using [centralised collector](https://github.com/thecosmictrickster/DBAid/wiki/Architecture#Collector) (i.e. running from a management server that connects to all managed SQL Servers).


# Deploy Config Genie

# Deploy Collector
## Parameters

[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)
