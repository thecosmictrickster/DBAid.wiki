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
The Windows account for use by the DBAid Collector application, recommended to be a domain account, preferably different from the CheckServiceAccount. Required to be a domain account if using [centralised collector](https://github.com/thecosmictrickster/DBAid/wiki/Architecture#centralised) (i.e. running from a management server that connects to all managed SQL Servers).

`:setvar CheckServiceAccount "NT AUTHORITY\SYSTEM"`
Windows account for the Check_MK plugin, recommended to be a domain account, preferably different from the CollectorServiceAccount. This would have to be configured correctly so Windows monitoring is not affected. At time of writing, it is easier to leave it as "NT AUTHORITY\SYSTEM". If you do use a service account, it needs to be in the "Performance Monitor Users" local Windows group at a minimum.

`:setvar PublicKey "Generate public key using CLR project dbaid.keygen"`
This key is used by the DBAid collector application to encrypt the generated files. 

`:setvar ServiceLoadExe "C:\Datacom\dbaid.configg.exe"`
The location for the Config-Genie application (dbaid.configg.exe). This path is added to a SQL job "_dbaid_config_genie" which can be modified later if required. The default path is C:\Datacom\dbaid.configg.exe.

`:setvar Version "XXXXX"`
The version of DBAid being deployed. This variable should *not* be updated. It is logged to the database extended properties and the version table.

`:setvar DatabaseName "_dbaid"`
The name of the database created to hold the monitoring objects. This solution has not been thoroughly tested under a different database name.

# Deploy Config Genie

# Deploy Collector
## Parameters

[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)
