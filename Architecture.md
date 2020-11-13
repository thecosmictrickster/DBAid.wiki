[Home](./Home)

# Components

## Database
The `_dbaid` DBAid management database contains:

* Stored procedures used by other DBAid components.
* Stored procedures used by maintenance jobs (e.g. backups, integrity checks).
* Utility procedures (e.g. sp_whoisactive).
* Tables containing configuration and override data (e.g. monitoring warning/critical thresholds).

## Checkmk Plugin
This is a PowerShell script designed to work as a plugin to Mathias Kettner's [Checkmk.](https://mathias-kettner.com/)

On each monitored machine, a Checkmk agent is installed. Every minute (default, can be customised) a Nagios monitoring server or Nagios proxy server connects to the Checkmk agent on TCP 6556 (default) and runs the default Checkmk checks plus any plugins found. 

[[/images/checkmk-with-nagios.png|Checkmk On Site]]

[[/images/checkmk-with-nagios-proxy.png|Checkmk External Site]]

For further information regarding configuration of [Nagios](https://www.nagios.org/) or [Checkmk](https://mathias-kettner.com/), see their respective documentation.

The Checkmk PowerShell script `dbaid-checkmk.ps1` connects to the local DBAid management database and returns check information by executing stored procedures in the `checkmk` schema.

### Parameters for Monitoring
The Checkmk plugin gets its monitoring parameters from tables in the `checkmk` schema in the local DBAid management database. Column constraints provide default values.

These tables are checked by the related stored procedures called by the `dbaid-checkmk.ps1` script in order to determine alert states in output to Checkmk.

#### `checkmk.config_alwayson`
There is an entry in this table for each availability group on the server. This monitors the state of the group and any change in role (e.g. when failover occurs & primary becomes secondary and vice versa). 
The ag_role column tracks the role (primary, secondary) for each availability group on each server. This value is set manually. If AlwaysOn fails over, you will need to manually update the ag_role column to reflect the new roles on each server in the availability group (assuming you are not immediately failing back to original roles) in order to clear the alert in Nagios. This was done in order to bring attention to an AlwaysOn failover event occurring. There is an option to disable/enable monitoring for each monitored component.

#### `checkmk.config.database`
For each database there are thresholds set for capacity, backups, integrity checks (DBCC CHECKDB), log shipping, and mirroring. The alert criticality can be WARNING or CRITICAL (which can feed into auto-ticketing priority with Service Desk software. e.g. P3, P2 respectively). There is an option to disable/enable monitoring for each monitored component. 

#### `checkmk.config_agentjob`
There is an entry in this table for each SQL Server Agent job. There is a threshold for maximum execution time, alert state criticality (warning/critical), and an option to disable/enable monitoring of each monitored component for each job. You can also specify if a job is continuously running (to use on, for example, transactional replication log reader jobs).

#### `checkmk.config_perfcounter`
This table determines which performance monitor counters exposed by the `sys.dm_os_performance_counters` dynamic management view are monitored and have values passed to Nagios under the mssql_perfcounter_[SQL instance] monitor:

[[/images/checkmk-perfcounters-01.png|Checkmk Performance Counter List]]

Charts are available for each counter:

[[/images/checkmk-perfcounters-02.png|Checkmk Performance Counter Chart]]

## Collector
The DBAid collector gathers information to be [optionally] sent to a central server (e.g. failed job information, information from SQL Server ERROROLOG, instance configuration, capacity data). It consists of a PowerShell script `dbaid-collector.ps1` which connects to the DBAid management database `_dbaid` on one or more SQL Server instances [as specified in the related parameter] to generate/retrieve data by running stored procedure in the `collector` schema.

* Is for Windows only.
* Can output to XML file.
* Can output to one or more datamart databases (uses same `_dbaid` database schema).
* Can be configured to move XML files to a password-protected ZIP file.
* Can be configured to email password-protected ZIP file.
* Data can be sanitised to remove data such as server names, IP addresses.
* Can output to SQL Server ERRORLOG (NB - errors only, not general information).

This component is not required if you are only intending to monitor with Checkmk/Nagios.

### Deployment Options
The DBAid collector is deployed to client environments in one of two ways (or a combination of both, depending on environment/networking):

#### Distributed
In this configuration, each SQL Server runs a copy of the DBAid collector PowerShell script. If the option to email is enabled, each instance of the collector will need to be able to connect to a [secure] mail relay server. If logging to a central datamart, each instance of the collector will need to be able to connect to the SQL Server instance hosting the datamart database. The call to the PowerShell script will provide the host/instance names for one or more SQL Server instances running on the local machine.

[[/images/collector-distributed-email-10.png|Distributed Collector Diagram (Email)]]

[[/images/collector-distributed-datamart-10.png|Distributed Collector Diagram (Datamart)]]

#### Centralised
In this configuration, you run the DBAid collector PowerShell script from a single machine that has access to all the SQL Server instances to be monitored (via whatever port SQL Server is listening on). If the option to email is enabled, this central machine will need to be able to connect to a [secure] mail relay server. If logging to a central datamart, the server running the DBAid collector PowerShell script will need to be bale to connect to the SQL Server instance hosting the datamart database (or they could be on the same machine). The call to the PowerShell script will provide the host/instance names for the SQL Server instances running on remote machines.

[[/images/collector-centralised-email-10.png|Centralised Collector Diagram (Email)]]

[[/images/collector-centralised-datamart-10.png|Centralised Collector Diagram (Datamart)]]

## Config Genie
A documentation tool. Some of this overlaps with DBAId Collector but Config Genie is intended to be much more in depth. There is a replacement but a better open source option may be available to fork into this (or otherwise reference).

## Extractor
Was used to decrypt XML mail attachments sent to a central server/mailbox by the old version of Collector. To be replaced by _dbaid_warehouse & related SQL Agent job/PowerShell commands. Work in progress. 


[Home](./Home)