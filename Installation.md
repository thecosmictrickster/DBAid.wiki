[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)

# Prerequisites
* The DBAid collector and Config Genie applications require a minimum of .NET 2.0. 
* The DBAid database has been tested with SQL Server 2008 SP2+, 2008 R2, 2012, 2014, 2016.
* Ability to deploy and generate Public/Private keys using "generate_rsa_key()" Project "server.dbaid.keygen"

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

## Other Considerations
* Ensure default paths have been set for database data & log file locations on the SQL Server to be monitored. If they are not set, this script will fail.
* Model database settings are used, check to ensure they are suitable for creating this database.
* Run DBCC CHECKDB on the newly created database.
* Backup the new database.

## New SQL Agent Jobs
If the script has completed successfully there will be new jobs created and disabled:
* SQL Maintenance jobs [(Ola hallengren solution)](https://ola.hallengren.com/), review documentation on site for configuration and parameters
   * _dbaid_backup_system_full
   * _dbaid_backup_user_full
   * _dbaid_backup_user_tran
   * _dbaid_index_optimise_system
   * _dbaid_index_optimise_user
   * _dbaid_integrity_check_system
   * _dbaid_integrity_check_user
   * _dbaid_maintenance_history (removes maintenance msdb and log history. This job should be enabled if any of the other _dbaid jobs are enabled.)
* Config-Genie (as-built documentation) creates a markdown formatted file on local file system.
   * _dbaid_config_genie
* Capacity Logging captures drive free space and database file space used.
   * _dbaid_log_capacity

If using Nagios solution for monitoring, and maintenance or full backups have not been done on any other databases, it may pay to disable monitoring of them until configuration can be completed. This can either be done by placing the server in downtime in Nagios or by adjusting parameter values in the `_dbaid..config_database` table.

# Deploy Config Genie
1. Copy "dbaid.configg.exe" to the location set in your _dbaid deployment (default C:\Datacom\dbaid.configg.exe). You may need to grant the SQL Server Agent account modify rights to the folder.
2. Enable and run the SQL Agent job called "_dbaid_config_genie" and confirm markdown file is created and job succeeds.
3. Some clients may have a GitLab server configured to collect all Config-Genie output. If so, the SQL Agent job may be modified to send a copy of the output to that server. Add the following parameters to the job step:

   -EmailSmtp "<secure mail relay>" -EmailTo "config-genie@monitor" -EmailFrom "DBAidconfig@customer.email.domain" -EmailSubject "SQL DBAid Config-Genie"

# Deploy Collector
## Parameters

[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)
