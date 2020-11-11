[Home](./Home)

# DBAid 6.x.x Components

## DBAid 6.x.x Database
The DBAid database is created from the `_dbaid_database_Create.sql` T-SQL script. It has a default name of _dbaid but can be changed as required. The database contains all the management procedures, monitoring logic and configuration. If you are running the `_dbaid_database_Create.sql` script from SQL Server Management Studio, SQLCMD mode must be enabled.

## DBAid 6.x.x Collector
The DBAid collector gathers information to be sent to a central server. The executable connects to the DBAid management database for one or more SQL Server instances [as specified in the related .config file] to generate/retrieve data, compress and encrypt the data returned, then [optionally as of 6.1] email the files to a designated address.

### Deployment Options
The DBAid collector is deployed to client environments in one of two ways (or a combination of both, depending on environment/networking):

#### Distributed
In this configuration, each SQL Server runs a copy of the DBAid collector application. Each instance of the collector will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for one or more SQL Server instances running on the local machine.

[[/images/collector-distributed.png|Distributed Collector Diagram]]

#### Centralised
In this configuration, you run the DBAid collector application from a single machine that has access to all the SQL Server machines to be monitored (via whatever port SQL Server is listening on) and will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for all the SQL Server instances running on remote machines.

[[/images/collector-centralised.png|Centralised Collector Diagram]]

## DBAid 6.x.x Config Genie
The DBAid Config Genie application queries localhost wmi information and loads the data into the DBAid management database `[dbo].[service]` table. It also outputs a markdown config file into the directory Config Genie is called from. The executable takes command line arguments. e.g. `dbaid.configg.exe -server "localhost" -db "_dbaid"`. For more information about arguments, execute: `dbaid.configg.exe /?`. The list of valid switches is:

```
-server = "SQL Instance Name"
-db = "_dbaid"
-disablewmi = "false"
-disablemd = "false"
-logverbose = "false"
-emailsmtp = "smtp server"
-emailto= "recipient address"
-emailfrom = "from address"
-emailsubject = "subject details"
-emailbytelimit = 10000000
-emailattlimit = 15
-emailssl = "false"
-emailignoresslerror = "false"
-emailanonymous = "true"
-connectionTimeout = 60
-commandTimeout = 30
```

To generate files only:
```
"C:\Datacom\dbaid.configg.exe" -server "SQLInstance" -db "_dbaid"
```

To generate files and email them:
```
"C:\Datacom\dbaid.configg.exe" -server "MonitoredSQLInstance" -db "_dbaid" -EmailSmtp "mailhost.yourdomain.co.nz" -EmailTo "config@yourdomain.co.nz" -EmailFrom "monitoredserver@yourdomain.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

As a SQL Agent job step:
```
"C:\Datacom\dbaid.configg.exe" -server "$(ESCAPE_SQUOTE(SRVR))" -db "_dbaid" -EmailSmtp "mailhost.yourdomain.co.nz" -EmailTo "config@yourdomain.co.nz" -EmailFrom "monitoredserver@yourdomain.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

## DBAid 6.x.x Check_MK
This is a plugin designed to work with Mathias Kettner's [Check_MK](https://mathias-kettner.com/)

The Check_MK plug-in connects to the DBAid management database and returns check information from stored procedures in the check and chart schemas. You can disable check or chart procedures in the dbo.procedure table. 

### Parameters for Monitoring
The Check_MK plugin gets its monitoring parameters from tables in the _dbaid database.

#### `dbo.config_alwayson`
There is an entry in this table for each availability group on the server. This monitors the state of the group and any change in role (e.g. when failover occurs & primary becomes secondary and vice versa). 
The ag_role column tracks the role (primary, secondary) for each availability group on each server. This value is set manually. If AlwaysOn fails over, you will need to manually update the ag_role column to reflect the new roles on each server in the availability group (assuming you are not immediately failing back to original roles) in order to clear the alert in Nagios. This was done in order to bring attention to an AlwaysOn failover event.

#### `dbo.config.database`
For each database there are thresholds to be set for capacity, backups, and checkdb (DBCC integrity checks). The alert criticality can be warning or critical (which can feed into auto-ticketing priority with Service Desk software. e.g. P2, P1 respectively). There is an option to disable/enable monitoring for each database. There are defaults for all values. 

To skip a backup or checkdb check, set the value to 0 (zero).

#### `dbo.config_job`
There is an entry in this table for each SQL Server Agent job. There is a threshold for maximum execution time, alert state criticality (warning/critical), and an option to disable/enable monitoring for each job. There are defaults for all values. 

To skip a long-running job check, set the value to 0 (zero).

#### `dbo.config_perfcounter`
This table determines which performance monitor counters have data captured and passed to Nagios under the mssql_perfcounter_[SQL instance] monitor:

[[/images/checkmk-perfcounters-01.png|Check_MK Performance Counter List]]

Charts are available for each counter:

[[/images/checkmk-perfcounters-02.png|Check_MK Performance Counter Chart]]

## DBAid 6.x.x Extractor
This is a [centralised] utility that decrypts the encrypted files created by the DBAid collector. It relies on having a SQL Server database containing private keys to the public keys used to encrypt the files. 

Three files are required for the extractor utility:
- dbaid.extractor.exe
- dbaid.extractor.exe.config
- move.config

They can be found in the `Server` subfolder. They can be placed in a folder of your choice but must be kept together.

### Decrypt Attachments
Once the attachments have been pulled from the emails, they can be decrypted. This can be done by running the DBAid extractor utility as a Windows scheduled task. 

Adjust the configuration file parameters as required. 

## DBAid 6.x.x Deprecated Components
The `deprecated` schema in the DBAid database contains objects for an older monitoring system, some components of which are called by the DBAid collector. Thresholds & exclusions are managed via the `deprecated.tbparameters` table. These can be ignored or excluded by editing values in the `[dbo].[procedure]` in the `_dbaid` database.

# DBAid 6.x.x Installation

# DBAid 6.x.x Prerequisites
* The DBAid collector and Config Genie applications require a minimum of .NET 2.0. 
* The DBAid database has been tested with SQL Server 2008 SP2+, 2008 R2, 2012, 2014, 2016.
* Monitored servers require access to an SMTP server if DBAid collector is configured to email generated files.
* A [central] database to store public/private key pairs for DBAid collector.
* Ability to generate and store public/private keys using the `generate_rsa_key()` function.

# DBAid 6.x.x Generate Key Pair
You will need a SQL Server to generate the private/public key pair used for encrypting DBAid collector files. This would usually be the centralised repository for files sent by the DBAid collector, optionally to be loaded into a database for reporting purposes. Even if the files aren't loaded into a database, you will need a database to store the key pairs for the DBAid extractor to access in order to decrypt the files sent by DBAid collector.

Ensure the SQL Server service account can access the `DBAId-build_6.1.0\Server\dbaid.keygen.dll` file. 

Create a database and table therein to store the key pairs. You will also need a procedure for the DBAid extractor program to retrieve the private key needed to decrypt files sent through.

The example below creates a database called Collector and has a table to hold client information and a table to hold server information. Keys are stored in the client table. Each client can have multiple servers associated with them,

```
USE [master];
GO

CREATE DATABASE [Collector];
GO

USE [Collector];
GO

SET ANSI_NULLS ON;
GO
SET QUOTED_IDENTIFIER ON;
GO

CREATE TABLE [dbo].[Client]
(
  [Client_ID] [int] IDENTITY(1,1) NOT NULL,
  [ClientName] [varchar](128) NULL,
  [Domain] [varchar](128) NULL,
  [Checker] [varchar](50) NULL,
  [Support] [bit] NULL,
  [PrimaryDBA] [varchar](50) NULL,
  [private_key] [nvarchar](4000) NULL,
  [public_key] [nvarchar](4000) NULL,
  CONSTRAINT [PK_Client] PRIMARY KEY CLUSTERED ([Client_ID] ASC) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY];
GO

ALTER TABLE [dbo].[Client]  WITH NOCHECK ADD  CONSTRAINT [CK_RSA_Key] CHECK  (([public_key]<>[private_key]));
GO

ALTER TABLE [dbo].[Client] CHECK CONSTRAINT [CK_RSA_Key];
GO

CREATE TABLE [dbo].[Server]
(
  [Server_ID] [int] IDENTITY(1,1) NOT NULL,
  [ServerName] [nvarchar](100) NULL,
  [Client_ID] [int] NULL,
  [decommission_date] [date] NULL,
  [Location] [nvarchar](50) NULL,
  [Comments] [nvarchar](512) NULL,
  [AsBuildAuditDate] [date] NOT NULL,
  [SPStatusComments] [nvarchar](512) NULL,
  [SPExemptionReason] [bit] NULL,
  [guid] [uniqueidentifier] NULL,
  CONSTRAINT [PK_Server_ID] PRIMARY KEY CLUSTERED ([Server_ID] ASC) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = OFF, FILLFACTOR = 80) ON [PRIMARY]
) ON [PRIMARY];
GO

ALTER TABLE [dbo].[Server] ADD  CONSTRAINT [DF_Server_AsBuildAuditDate]  DEFAULT ('1900-01-01') FOR [AsBuildAuditDate];
GO

ALTER TABLE [dbo].[Server]  WITH NOCHECK ADD  CONSTRAINT [FK_Server_Client_ID] FOREIGN KEY([Client_ID]) REFERENCES [dbo].[Client] ([Client_ID]);
GO

ALTER TABLE [dbo].[Server] CHECK CONSTRAINT [FK_Server_Client_ID];
GO


USE [Collector];
GO

SET ANSI_NULLS ON;
GO

SET QUOTED_IDENTIFIER ON;
GO

CREATE PROCEDURE [dbo].[usp_crypto_privatekey]
  @server_name NVARCHAR(128)
AS
BEGIN
  SET NOCOUNT ON;
  SELECT [private_key] 
  FROM [dbo].[Keys]
  WHERE REPLACE(REPLACE([ServerName], '\', '@'), '#', '@') = REPLACE(REPLACE(@server_name, '\', '@'), '#', '@');
END
GO
```

Connect to the SQL Server instance and open the `create_rsa_function.sql` script. Change the database names used as required. You will also need to set the path for the `dbaid.keygen.dll` file (NB - remove the "server." from the file name)

In order to create a key pair, you may need to temporarily enable CLR functions:

```
EXEC sp_configure 'clr_enabled', 1;
RECONFIGURE;
GO
SELECT * FROM generate_rsa_key();
GO
EXEC sp_configure 'clr_enabled', 0;
RECONFIGURE;
```

This will generate a private & public key pair. Store these in the table created above. You will need the public key value for the DBAid installation on one or more client servers (depending if you are reusing the key).

# DBAid 6.x.x Deploy DBAid Database
After downloading the latest release, open the `dbaid_release_Create.sql` file in SSMS and connect to the target server. Set the query window to SQLCMD mode.

## Parameters
The following parameters will need to be set.

`:setvar ClientDomain "@datacom.co.nz"`
Set this to the Windows domain or workgroup the SQL Server resides in. 

`:setvar CollectorServiceAccount "NT AUTHORITY\SYSTEM"`
The Windows account for use by the DBAid Collector application, recommended to be a domain account, preferably different from the CheckServiceAccount. Required to be a domain account if using a [centralised collector](./Architecture#centralised) (i.e. running from a management server that connects to all managed SQL Servers) or running on a machine that has multiple SQL Server instances installed (assuming all are to have collector gathering information for them).

`:setvar CheckServiceAccount "NT AUTHORITY\SYSTEM"`
The Windows account for the Check_MK plugin, recommended to be a domain account, preferably different from the CollectorServiceAccount. If Check_MK is already installed, use the service account for the Check_MK_Agent service. If you change the service account for the Check_MK_Agent service, it will have to be configured correctly so Windows monitoring is not affected. The service is often configured to use "NT AUTHORITY\SYSTEM" and is usually easier to leave it as such. If you do use a service account, it needs to be in the "Performance Monitor Users" local Windows group at a minimum.

`:setvar PublicKey "Generate public key using CLR project dbaid.keygen"`
This key is used by the DBAid collector application to encrypt the generated files. 

`:setvar ServiceLoadExe "C:\Datacom\dbaid.configg.exe"`
The location for the Config-Genie application (`dbaid.configg.exe`). This path is added to a SQL job `_dbaid_config_genie` which can be modified later if required. The default path is `C:\Datacom\dbaid.configg.exe`.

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

# DBAid 6.x.x Deploy Config Genie
1. Copy `dbaid.configg.exe` to the location set in your _dbaid deployment (default `C:\Datacom\dbaid.configg.exe`). You may need to grant the SQL Server Agent account modify rights to the folder.
2. Enable and run the SQL Agent job called `_dbaid_config_genie` and confirm markdown file is created and job succeeds.
3. Some clients may have a GitLab server configured to collect all Config-Genie output. If so, the SQL Agent job may be modified to send a copy of the output to that server. Add the following parameters to the job step:

   -EmailSmtp "[secure mail relay]" -EmailTo "config-genie@monitor" -EmailFrom "DBAidconfig@customer.email.domain" -EmailSubject "SQL DBAid Config-Genie"

# DBAid 6.x.x Deploy Collector
Collector can be run on each server or from a centralised [management] server. The latter is preferred as it is easier to manage, especially where servers with multiple SQL instances and/or clusters are concerned.
Connection strings use standard SqlConnection.ConnectionString properties. See https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection.connectionstring?view=netframework-4.8 for additional properties that can be set (e.g. Connect Timeout).

**NB** – the configuration file used by Collector is version-specific. You may not be able to use a configuration file from one version of the .exe with a different version of the .exe. Watch out when upgrading!

**NB** - in order for some data to be successfully generated/exported by Collector (e.g. capacity), you must run dbaid.configg.exe first (preferably scheduled to run daily or weekly). This populates the dbo.service table with information from WMI that is queried by some Collector procedures.

## Parameters
The following parameters are held in the `dbaid.collector.config` file (among others - these are of particular note). This file needs to be in the same folder as `dbaid.collector.exe` (default `C:\DBAid`).

`<add key="WorkingDirectory" value="C:\DBAid\DBAid-Collection" />` This is the [default] folder used for creating files from collected/extracted data. If DBAid collector is not stored in the default `C:\DBAid` folder, update this value accordingly.

`<add key="ProcessedFileRetentionDays" value="5"/>` The number of days to retain "processed" files (i.e. generated files that have been emailed). If using a [centralised server](./Architecture#centralised), ensure there is enough disk space to cater for the number of servers to be managed.

`<add key="EmailEnable" value="true" />` Set this value to "false" if you want DBAid collector to generate files but not email them anywhere.

`<add key="EmailSmtp" value="smtp.domain.co.nz" />` This value should be set to the server used to send email.

`<add key="EmailTo" value="email.address@domain.co.nz" />` The email address to send DBAid collector files to.

`<add key="EmailFrom" value="email.address@domain.co.nz" />` If spoofing address is disallowed, this will need to be the service account mailbox address.

`<add key="EmailAttachmentByteLimit" value="10000000" />` The maximum combined size of attachments allowed. This should be the same or less than what is allowed by the mail server.

`<add key="EmailAttachmentCountLimit" value="15" />` If using a [centralised server](./Architecture#centralised), this value may need to be increased.

`<add key="EmailEnableSsl" value="false" />` If SSL is enabled then the address will need to match the certificate host name, or you can Ignore SSL failures.

`<add key="EmailIgnoreSslError" value="false" />` Ignore any SSL errors encountered (if SSL is enabled).

## Centralised Deployment
These steps cover deploying Collector to a central server. To deploy on each server, see [Distributed Deployment](#distributed_deployment) section below.

1. Create a dedicated AD account for the Collector application to use to connect to managed SQL Servers. This account is given a SQL login and granted rights on each SQL Server instance as part of the _dbaid database deployment.
2. Ensure the centralised server can connect to all SQL Servers to be managed on the TCP port the SQL Server is listening on.
3. First time installation only: copy `dbaid.collector.exe` and `dbaid.collector.exe.config` to their own folder (default `C:\DBAid`).
4. First time installation only: create subdirectory `DBAid-Collection` in the same folder. This should be the same as what is specified in the `dbaid.collector.exe.config` file.
5. First time installation only: ensure AD account used by the collector application has modify rights to the folders created above.
6. Edit the `dbaid.collector.exe.config` file. For each SQL Server instance to be managed, add a connection string. If SQL Browser is not running, you may have to use the port option if SQL Server is not listening on the default port. Example:
```
   <connectionStrings>
     <clear />
     <add name="Hostname1@instance" connectionString="Server=Hostname1\Instance;Database=_dbaid;Trusted_Connection=True;Application Name=DBAid Collector;" />
     <add name="Hostname1" connectionString="Server=Hostname1;Database=_dbaid;Trusted_Connection=True;Application Name=DBAid Collector;" />
     <add name="Hostname2" connectionString="Server=Hostname2,49999;Database=_dbaid;Trusted_Connection=True;Application Name=DBAid Collector;" />
   </connectionStrings>
```
7. Edit the `dbaid.collector.exe.config` file. Set the EmailFrom address to the name of the management server the configuration will be coming from. I.e. servername@client.domain.
```
    <add key="EmailFrom" value="email.address@domain.co.nz" />
```
8. Create a task in Windows Task Scheduler to run the `dbaid.collector.exe` application. 
    * Schedule for sometime between 6-7am.
    * Configure the task to run under the AD account created for the DBAid collector application to use.
9. Run the scheduled task and confirm that email arrives in the designated mailbox. NB – if adding a new server to a large list, it may pay to wait until the regular scheduled run or back up the existing config file and create a temporary one containing just the new server(s) for testing purposes.

## Distributed Deployment
These steps cover deploying DBAid collector to each SQL Server to be managed. To use a management server, see [Centralised Deployment](#centralised_deployment) section above.

1. Optionally create a dedicated AD account for DBAid collector to use to connect to managed SQL Servers. This account is given a SQL login and granted rights on each SQL Server instance as part of the _dbaid database deployment.
2. Copy `dbaid.collector.exe` and `dbaid.collector.exe.config` to their own folder (default `C:\DBAid`).
3. Create subdirectory `DBAid-Collection` in the same folder.
4. Ensure account used by the Collector application (SQL Server Agent if running as SQL Server Agent job) has modify rights to the folders created above.
5. Edit the “dbaid.collector.exe.config” file. For each SQL Server instance to be managed, add a connection string. For example:
```
    <connectionStrings>
      <clear />
      <add name="Hostname@instance" connectionString="Server=Hostname\Instance;Database=_dbaid;Trusted_Connection=True;Application Name=DBAid Collector;" />
      <add name="Hostname" connectionString="Server=Hostname;Database=_dbaid;Trusted_Connection=True;Application Name=DBAid Collector;" />
    </connectionStrings>
```
6. Edit the `dbaid.collector.exe.config` file. Set the EmailFrom address to the name of the server the configuration will be coming from. Usually servername@client.domain.
```
    <add key="EmailFrom" value="email.address@domain.co.nz" />
```
7. Create a scheduled task to run the `dbaid.collector.exe` application. This could be a SQL Server Agent job (suitable for a single-instance server) or a Windows Task Scheduler task (better if there are multiple instances – also easily allows use of a dedicated service account so SQL Agent service account on one instance doesn’t require rights on other SQL Server instances).
      * Schedule for sometime between 6-7am.
      * If using Windows Task Scheduler, configure the task to run as the AD account created for the DBAid collector application.
8. Run the scheduled task and confirm that email arrives in the designated mailbox. 

# DBAid 6.x.x Deploy Check_MK
It is expected that the base Check_MK service has been installed. This consists of application files in the `C:\Program Files (x86)\check_mk` folder and a Windows service `Check_MK_Agent`.
It is recommended to have the server in downtime in Nagios to prevent unwanted alerts/tickets being generated while configuring monitoring.
It is assumed that the Check_MK agent installed is 1.2.6p 15 or higher.
See also [Testing Check_MK](./Appendix#testing-check_mk)

## Install Check_MK Plugin
1. Edit the `dbaid.checkmk.exe.config` file. For each SQL Server instance to be monitored, add a connection string. For a default instance, the name is MSSQLSERVER. For a named instance, use the instance name. You may also need to specify a port number if the SQL Browser service is not running. For example:
```
  <connectionStrings>
    <clear />
    <add name="MSSQLSERVER" connectionString="Server=Hostname;Database=_dbaid;Trusted_Connection=True;Application Name=Check_MK;" />
    <add name="INST1" connectionString="Server=Hostname\INST1;Database=_dbaid;Trusted_Connection=True;Application Name=Check_MK;" />
    <add name="INST2" connectionString="Server=Hostname\INST2,49999;Database=_dbaid;Trusted_Connection=True;Application Name=Check_MK;" />
  </connectionStrings>
```
2. Copy `dbaid.checkmk.exe` and `dbaid.checkmk.exe.config` to the `C:\Program Files (x86)\check_mk\local` folder.
3. Restart the Check_MK_Agent service (optional - should not be required).

## Update Nagios Configuration
Depending on your rights in Nagios, it is possible to refresh the server configuration yourself to activate the mssql_* objects (). Use the steps below. 

NB – some screens may not be exactly the same but should be similar enough.

Failing that, ask your friendly Nagios administration team to do it for you.

Assuming you are using Thruk and WATO:

1. From the Thruk site for the client, open Configurator (link usually top left of page).

   [[/images/checkmk-config-01.png|Thruk Menu]]

2. Click on Hosts.

   [[/images/checkmk-config-02.png|WATO Menu]]

3. Find the folder the host is in or use the search function.

   [[/images/checkmk-config-03.png|WATO Hosts]]

4. Once you've found the host, click on the edit button.

   [[/images/checkmk-config-04.png|WATO Host Edit]]

5. You will see (possibly among other things) a list of mssql_* services listed as "Available (missing)". This means Nagios has detected services to be monitored (because we added the Check_MK plugin) but they still need to be activated for alerting etc. to start. Click on the "Activate missing" button. NB - you may want to resolve any issues detected before activating, to prevent alerts being generated.

   [[/images/checkmk-config-05.png|WATO Host Activate Missing]]
 
6. The changes will then need to be committed. Click on the orange "x Changes" button.

   [[/images/checkmk-config-06.png|WATO Host Pending Changes]]

7. Click on the `Activate Changes!` button. This will commit the changes to Nagios configuration and monitoring (including alerting!) of SQL Server objects will begin.
   NB – if there are other changes pending from other people, you may not be able to activate your changes; it depends if you have permissions to activate other peoples changes (and vice versa for other people – they may not be able to activate your changes). If you have issues, contact your Nagios administration team.

   [[/images/checkmk-config-07.png|WATO Host Activate Changes]]

8. Once the changes are activated, you should see the mssql_* objects in Thruk.

   [[/images/checkmk-config-08.png|Thruk New Objects]]


# DBAid 6.x.x Testing Check_MK
You can test the Check_MK plugin by manually running the `dbaid.checkmk.exe` program in a Command Prompt window. It should return text output without error messages.

Alternatively, you can test all Check_MK output by running `check_mk_agent.exe test` in a Command Prompt window.

The Check_MK service in Nagios collects all information from the Windows server and distributes it out to the other configured checks. If active checks for the Check_MK service are disabled (i.e. set to passive), the mssql_* checks (among others) will not receive updates. The mssql_* checks are set to be passive (as they receive information from Check_MK, not gathering it directly themselves), and any attempt to change them to active will result in an error and being automatically reset to passive.

This:

[[/images/checkmk-testing-01.png|Check_MK in Thruk]]

Should be configured like:

[[/images/checkmk-testing-01.png|Check_MK in Thruk]]



# DBAid 6.x.x Altering Default Parameters
The default parameters for monitoring are in the `[dbo].[static_parameters]` in the `_dbaid` database. If you wish new all new jobs and databases to inherit custom default settings, you can change the following items:

| name | value | description |
| ---- | ----- | ----------- |
| DEFAULT_CAP_WARN_PERCENT | 20 | Default capacity warning percentage threshold. This is used when a new database has been setup.|
| DEFAULT_CAP_CRIT_PERCENT | 10 | Default capacity critical percentage threshold. This is used when a new database has been setup.|
| DEFAULT_JOB_MAX_MIN | 120 | Default job execution warning time threshold. This is used when a new job has been setup.|
| DEFAULT_JOB_STATE | WARNING | Default monitoring job state change alert|
| DEFAULT_JOB_ENABLED | 1 | Default monitoring job alert enabled|
| DEFAULT_DB_STATE | CRITICAL | Default monitoring database state change alert|
| DEFAULT_ALWAYSON_STATE | CRITICAL | Default alwayson availablility group state change alert|
| DEFAULT_ALWAYSON_ROLE | CRITICAL | Default alwayson availablility group role change alert|
| DEFAULT_BACKUP_FREQ | 26 | Default backup frequency in hours.|
| DEFAULT_CHECKDB_FREQ | 170 | Default checkdb frequency in hours.|
| DEFAULT_CHECKDB_STATE | WARNING | Default monitoring checkdb state change alert|
| DEFAULT_BACKUP_STATE | WARNING | Default monitoring backup state change alert|

In order to change these items, database triggers will need to be disabled first. Once changes are made, the triggers should be enabled again.

```
USE [_dbaid];
GO

DISABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
DISABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];

UPDATE [_dbaid].[dbo].[static_parameters]
SET [value] = 0
WHERE name = 'DEFAULT_JOB_ENABLED';

ENABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
ENABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
```

# DBAid 6.x.x DBAid Version Information
To find the versions of DBAid that have been installed, you can query the `[dbo].[version]` table in the `_dbaid` database. It will show the version, the login name used to deploy it, and the date it was deployed.

# DBAid 6.x.x Ad Hoc Backups
You can use the command in the default DBAid backup job to perform ad hoc backups. By default, it will backup all databases, so if you only want one database backed up, change "USER_DATABASES" to the database(s) you want to backup.

By default the backup jobs backup to the folder that is configured for the SQL Server instance. If you want to backup to a different folder, use the @Directory parameter.

Also consider:
- use of the @CopyOnly parameter
- available disk space and the impact on regular backups (i.e. will the next scheudled full backup fail because your ad hoc backup has consumed the expected available space?)
- purging of old backups: the backup command will [only] purge files from the folder specified in the @Directory parameter (instance default folder if not explicitly specified).

For more information on parameters, see [(Ola hallengren solution)](https://ola.hallengren.com/)

[Home](./Home)