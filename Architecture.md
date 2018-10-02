[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)

# Components

## Database
The DBAid database is created from the `_dbaid_database_Create.sql` T-SQL script. It has a default name of _dbaid but can be changed as required. The database contains all the management procedures, monitoring logic and configuration. If you are running this script from SQL Server Management Studio, SQLCMD mode must be enabled.

## Collector
The DBAid collector gathers information to be sent to a central server. The executable connects to the DBAid management database [as specified in the related .config file] to generate/retrieve data, compresses and encrypts the data returned, then [optionally as of 6.1] emails the files to a designated address.

### Deployment Options
The DBAid collector is deployed to client environments in one of two ways (or both, depending on environment/networking):

#### Distributed
In this configuration, each SQL Server runs a copy of the DBAid collector application. Each instance of the collector will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for one or more SQL Server instances running on the local machine.

[[/images/collector-distributed.png|Distributed Collector Diagram]]

#### Centralised
In this configuration, you run the DBAid collector application from a single machine that has access to all the SQL Server machines to be monitored (via whatever port SQL Server is listening on) and will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for all the SQL Server instances running on remote machines.

[[/images/collector-centralised.png|Distributed Collector Diagram]]

## Config Genie
The Config Genie plug-in queries localhost wmi information and loads the data into the DBAid management database `[dbo].[service]` table. It also outputs a markdown config file into the directory Config Genie is called from. The executable takes command line arguments. e.g. `dbaid.configg.exe -server "localhost" -db "_dbaid"`. For more information about arguments, execute: `dbaid.configg.exe /?`

## Check_MK
This is a plugin designed to work with Mathias Kettner's [Check_MK](https://mathias-kettner.com/)

The Check_MK plug-in connects to the DBAid management database and returns check information from stored procedures in the check and chart schemas. You can disable check or chart procedures in the dbo.procedure table. 

### Parameters for Monitoring

## Deprecated Components
The `deprecated` schema in the DBAid database contains objects for an older monitoring system, some components of which are used by the DBAid collector.

[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)