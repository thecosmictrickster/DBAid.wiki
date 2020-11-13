[Home](./Home)

# Prerequisites
* The DBAid PowerShell scripts require a minimum of PowerShell 5. This is provided via [Windows Management Framework 5.1](https://www.microsoft.com/en-us/download/details.aspx?id=54616) (which includes updates to PowerShell DSC, WinRM, and WMI).
* The DBAid PowerShell scripts require the [SqlServer PowerShell module](https://www.powershellgallery.com/packages/Sqlserver).
* The DBAid Collector PowerShell script requires the [Send-MailKitMessage PowerShell module](https://www.powershellgallery.com/packages/Send-MailKitMessage).
* DBAid 10.x.x has been tested with SQL Server 2012 and above. Earlier SQL Server versions are not supported.
* If DBAid Collector is configured to email generated files, access to an SMTP relay is required.
* If DBAid Collector is configured to log to a [central] datamart server, a copy of the `_dbaid` database schema is required as the datamart tables are part of the standard deployment (this database can be called something other than `_dbaid`).
* A [central] database to store secrets used by DBAid collector to protect files sent via email. Secrets are generated on each SQL instance when the DBAid management database is deployed.
* For Linux installations, the p7zip & p7zip-plugins packages are required to be installed.

# Deploy DBAid Database
After downloading the latest release, open the `_dbaid_Create.sql` file in SSMS and connect to the target server. Set the query window to SQLCMD mode.

## Parameters
The following parameters will need to be set.

`:setvar CollectorServiceAccount "NT AUTHORITY\SYSTEM"`
The Windows account for use by the DBAid Collector script, recommended to be a domain account, preferably different from the CheckServiceAccount. Required to be a domain account if using a [centralised collector](./Architecture#centralised) (i.e. running from a management server that connects to all managed SQL Servers) or running on a machine that has multiple SQL Server instances installed (assuming all are to have collector gathering information for them).

`:setvar CheckServiceAccount "NT AUTHORITY\SYSTEM"`
The Windows account for the Checkmk plugin, recommended to be `NT AUTHORITY\SYSTEM` as this is the default account for the Checkmk agent service. If the Checkmk agent is using an account other than `NT AUTHORITY\SYSTEM`, specify that here. Ensure the service account is in the "Performance Monitor Users" local Windows group at a minimum.

`:setvar Version "XXXXX"`
The version of DBAid being deployed. This variable should *not* be updated. It is logged to the database extended properties and the version table.

`:setvar DatabaseName "_dbaid"`
The name of the database created to hold the monitoring objects. This variable should *not* be updated.

## Other Considerations
* Ensure default paths have been set for database data & log file locations on the SQL Server to be monitored. If they are not set, this script could fail.
* Model database settings are used, check to ensure they are suitable for creating this database.
* Run DBCC CHECKDB on the newly created database.
* Backup the new database.

## New SQL Agent Jobs
If the script has completed successfully there will be new jobs created and in a disabled state:
* SQL Maintenance jobs [(Ola Hallengren solution)](https://ola.hallengren.com/), review documentation on site for configuration and parameters
   * _dbaid_backup_system_full
   * _dbaid_backup_user_diff
   * _dbaid_backup_user_full
   * _dbaid_backup_user_tran
   * _dbaid_checkmk_writelog
   * _dbaid_delete_system_history (removes maintenance msdb and log history. This job should be enabled if any of the other _dbaid jobs are enabled.)
   * _dbaid_index_optimise_system
   * _dbaid_index_optimise_user
   * _dbaid_integrity_check_system
   * _dbaid_integrity_check_user
   * _dbaid_set_ag_agent_job_state

If using Nagios/Checkmk for monitoring, and integrity checks and/or full backups have not been done on any other databases, it may pay to disable monitoring of them until configuration can be completed. This can either be done by placing the server in downtime in Nagios or by adjusting parameter values in the `_dbaid.checkmk.config_database` table.

# Deploy Checkmk
It is expected that the Checkmk agent service has been installed. 

For Windows, this consists of application files in the `C:\Program Files (x86)\Checkmk` folder, with the folder for plugins being `C:\Program Files (x86)\Checkmk\local`, and a Windows service `Checkmk_Agent`. 

For Linux, (CentOS), this consists of application files in the `/usr/bin` directory with the folder for plugins being `/usr/lib/checkmk_agent/plugins`.

It is recommended to have the server in downtime in Nagios to prevent unwanted alerts/tickets being generated while configuring monitoring.
It is assumed that the Checkmk agent installed is 1.2.6p 15 or higher.
See also [Testing Checkmk.](./Appendix#testing-checkmk)

## Install Checkmk Plugin

### Windows

1. Edit the `dbaid-checkmk.ps1` file. For each SQL Server instance to be monitored, add an entry in the SqlServer (array) parameter. 
2. Copy `dbaid-checkmk.ps1` to the `C:\Program Files (x86)\Checkmk\local` folder.

### Linux (CentOS)
1. Edit the `dbaid-checkmk.ps1` file. For each SQL Server instance to be monitored, add an entry in the SqlServer (array) parameter. 
2. Copy `dbaid-checkmk.ps1` to the `/usr/lib/checkmk_agent/plugins` directory.
3. Create `/usr/lib/checkmk_agent/plugins/dbaid-checkmk.sh` with the following contents:
   `pwsh -File /usr/lib/checkmk_agent/plugins/dbaid-checkmk.ps1`


## Update Nagios Configuration
Depending on your rights in Nagios, refresh the server configuration to activate the mssql_* objects. Use the steps below. 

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

5. You will see (possibly among other things) a list of mssql_* services listed as "Available (missing)". This means Nagios has detected services to be monitored (because we added the Checkmk plugin) but they still need to be activated for alerting etc. to start. Click on the "Activate missing" button. NB - you may want to resolve any issues detected before activating, to prevent alerts being generated.

   [[/images/checkmk-config-05.png|WATO Host Activate Missing]]
 
6. The changes will then need to be committed. Click on the orange "x Changes" button.

   [[/images/checkmk-config-06.png|WATO Host Pending Changes]]

7. Click on the `Activate Changes!` button. This will commit the changes to Nagios configuration and monitoring (including alerting!) of SQL Server objects will begin.
   NB – if there are other changes pending from other people, you may not be able to activate your changes; it depends if you have permissions to activate changes made by other people (and vice versa for other people – they may not be able to activate your changes). If you have issues, contact your Nagios administration team.

   [[/images/checkmk-config-07.png|WATO Host Activate Changes]]

8. Once the changes are activated, you should see the mssql_* objects in Thruk.

   [[/images/checkmk-config-08.png|Thruk New Objects]]

# Deploy Collector
This utility is for Windows only at this stage.

Collector can be run on each server or from a centralised [management] server. The latter is preferred as it is easier to manage, especially where servers with multiple SQL instances and/or clusters are concerned.
The parameter to connect to the SQL instances can use standard SqlConnection.ConnectionString properties. See https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection.connectionstring?view=netframework-4.8 for additional properties that can be set (e.g. Connect Timeout).

If you choose to use the option to zip the generated XML files, an encrypted ZIP archive will be created with the password coming from the [COLLECTOR_SECRET] value in the `[_dbaid].[system].[configuration]` table. This value will also need to exist in a table in the centralised `_dbaid_warehouse` database.

## Parameters
To be updated for PowerShell script

## Centralised Deployment
These steps cover deploying Collector to a central server. To deploy on each server, see [Distributed Deployment](#distributed_deployment) section below.

1. Create a dedicated AD account for the Collector application to use to connect to managed SQL Servers. This account is given a SQL login and granted rights on each SQL Server instance as part of the `_dbaid` database deployment.
2. Ensure the centralised server can connect to all SQL Servers to be managed on the TCP port the SQL Server is listening on.
3. First time installation only: copy `dbaid-collector.ps1` to its own folder (usually `C:\DBAid`).
4. Optionally create subdirectory in the same folder to store XML file output (this folder to be passed in to `dbaid-collector.ps1` as the `OutputXmlFilePath` parameter).
5. First time installation only: ensure AD account used by the collector application has modify rights to the folder(s) created above.
6. Create a task in Windows Task Scheduler to run the `dbaid-collector.ps1` script. 
    * Schedule for sometime between 6-7am (to capture any overnight issues logged to ERRORLOG for addressing first thing in the morning).
    * Configure the task to run under the AD account created for the DBAid collector application to use.
    * Supply values for the script parameters. NB - these can be set in the script itself as defaults if desired.
7. Run the scheduled task and confirm that XML files are generated and email arrives in the designated mailbox (if choosing the option to email).

## Distributed Deployment
These steps cover deploying DBAid collector to each SQL Server to be managed. To use a management server, see [Centralised Deployment](#centralised_deployment) section above.

1. Optionally create a dedicated AD account for DBAid collector to use to connect to managed SQL Servers. This account is given a SQL login and granted rights on each SQL Server instance as part of the `_dbaid` database deployment.
2. Copy `dbaid-collector.ps1` to its own folder (usually `C:\DBAid`).
3. Optionally create subdirectory in the same folder to store XML file output (this folder to be passed in to `dbaid-collector.ps1` as the `OutputXmlFilePath` parameter).
4. Ensure account used by the Collector application (SQL Server Agent if running as SQL Server Agent job) has modify rights to the folder(s) created above.
5. Create a scheduled task to run the `dbaid-collector.ps1` script. This could be a SQL Server Agent job (suitable for a single-instance server) or a Windows Task Scheduler task (better if there are multiple instances – also easily allows use of a dedicated service account so SQL Agent service account on one instance doesn’t require rights on other SQL Server instances).
      * Schedule for sometime between 6-7am (to capture any overnight issues logged to ERRORLOG for addressing first thing in the morning).
      * If using Windows Task Scheduler, configure the task to run as the AD account created for the DBAid collector application.
      * Supply values for the script parameters. NB - these can be set in the script itself as defaults if desired.
6. Run the scheduled task and confirm that XML files are generated and email arrives in the designated mailbox (if choosing the option to email). 



[Home](./Home)
