[Home](./Home)

# Components

## Database
The DBAid database is created from the `_dbaid_database_Create.sql` T-SQL script. It has a default name of _dbaid but can be changed as required. The database contains all the management procedures, monitoring logic and configuration. If you are running the `_dbaid_database_Create.sql` script from SQL Server Management Studio, SQLCMD mode must be enabled.

## Collector
The DBAid collector gathers information to be sent to a central server. The executable connects to the DBAid management database for one or more SQL Server instances [as specified in the related .config file] to generate/retrieve data, compress and encrypt the data returned, then [optionally as of 6.1] email the files to a designated address.

### Deployment Options
The DBAid collector is deployed to client environments in one of two ways (or a combination of both, depending on environment/networking):

#### Distributed
In this configuration, each SQL Server runs a copy of the DBAid collector application. Each instance of the collector will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for one or more SQL Server instances running on the local machine.

[[/images/collector-distributed.png|Distributed Collector Diagram]]

#### Centralised
In this configuration, you run the DBAid collector application from a single machine that has access to all the SQL Server machines to be monitored (via whatever port SQL Server is listening on) and will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for all the SQL Server instances running on remote machines.

[[/images/collector-centralised.png|Centralised Collector Diagram]]

## Config Genie
The DBAid Config Genie application queries localhost wmi information and loads the data into the DBAid management database `[dbo].[service]` table. It also outputs a markdown config file into the directory Config Genie is called from. The executable takes command line arguments. e.g. `dbaid.configg.exe -server "localhost" -db "_dbaid"`. For more information about arguments, execute: `dbaid.configg.exe /?`. The list of valid swicthes is:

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

## Check_MK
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

## DBAid Extractor
This is a [centralised] utility that decrypts the encrypted files created by the DBAid collector. It relies on having a SQL Server database containing private keys to the public keys used to encrypt the files.

## Deprecated Components
The `deprecated` schema in the DBAid database contains objects for an older monitoring system, some components of which are called by the DBAid collector. Thresholds & exclusions are managed via the `deprecated.tbparameters` table. These can be ignored or excluded by editing values in the `[dbo].[procedure]` in the `_dbaid` database.

[Home](./Home)