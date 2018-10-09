[Home](./Home)

# Prerequisites
* The DBAid collector and Config Genie applications require a minimum of .NET 2.0. 
* The DBAid database has been tested with SQL Server 2008 SP2+, 2008 R2, 2012, 2014, 2016.
* Monitored servers require access to an SMTP server if DBAid collector is configured to email generated files.
* A [central] database to store public/private key pairs for DBAid collector.
* Ability to generate and store public/private keys using the `generate_rsa_key()` function.

# Generate Key Pair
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

# Deploy DBAid Database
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

# Deploy Config Genie
1. Copy `dbaid.configg.exe` to the location set in your _dbaid deployment (default `C:\Datacom\dbaid.configg.exe`). You may need to grant the SQL Server Agent account modify rights to the folder.
2. Enable and run the SQL Agent job called `_dbaid_config_genie` and confirm markdown file is created and job succeeds.
3. Some clients may have a GitLab server configured to collect all Config-Genie output. If so, the SQL Agent job may be modified to send a copy of the output to that server. Add the following parameters to the job step:

   -EmailSmtp "[secure mail relay]" -EmailTo "config-genie@monitor" -EmailFrom "DBAidconfig@customer.email.domain" -EmailSubject "SQL DBAid Config-Genie"

# Deploy Collector
Collector can be run on each server or from a centralised [management] server. The latter is preferred as it is easier to manage, especially where servers with multiple SQL instances and/or clusters are concerned.
NB – the configuration file used by Collector is version-specific. You may not be able to use a configuration file from one version of the .exe with a different version of the .exe. Watch out when upgrading!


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

# Deploy Check_MK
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


[Home](./Home)
