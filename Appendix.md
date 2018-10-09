[Home](./Home)

# Testing Check_MK
You can test the Check_MK plugin by manually running the `dbaid.checkmk.exe` program in a Command Prompt window. It should return text output without error messages.

Alternatively, you can test all Check_MK output by running `check_mk_agent.exe test` in a Command Prompt window.

The Check_MK service in Nagios collects all information from the Windows server and distributes it out to the other configured checks. If active checks for the Check_MK service are disabled (i.e. set to passive), the mssql_* checks (among others) will not receive updates. The mssql_* checks are set to be passive (as they receive information from Check_MK, not gathering it directly themselves), and any attempt to change them to active will result in an error and being automatically reset to passive.

This:

[[/images/checkmk-testing-01.png|Check_MK in Thruk]]

Should be configured like:

[[/images/checkmk-testing-01.png|Check_MK in Thruk]]



# Altering Default Parameters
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

# DBAid Version Information
To find the versions of DBAid that have been installed, you can query the `[dbo].[version]` table in the `_dbaid` database. It will show the version, the login name used to deploy it, and the date it was deployed.

# Ad Hoc Backups
You can use the command in the default DBAid backup job to perform ad hoc backups. By default, it will backup all databases, so if you only want one database backed up, change "USER_DATABASES" to the database(s) you want to backup.

By default the backup jobs backup to the folder that is configured for the SQL Server instance. If you want to backup to a different folder, use the @Directory parameter.

Also consider:
- use of the @CopyOnly parameter
- available disk space and the impact on regular backups (i.e. will the next scheudled full backup fail because your ad hoc backup has consumed the expected available space?)
- purging of old backups: the backup command will [only] purge files from the folder specified in the @Directory parameter (instance default folder if not explicitly specified).

For more information on parameters, see [(Ola hallengren solution)](https://ola.hallengren.com/)

[Home](./Home)