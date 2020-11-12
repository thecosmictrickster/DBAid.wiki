[Home](./Home)

# Windows Development Tools
* https://git-for-windows.github.io/
* https://visualstudio.github.com/ (at time of writing, VS 2019 16.7.7 used)

# General Tips
**Desired Code Attributes:**
* Maintainability
* Dependability
* Efficiency
* Usability

**Preferred Programming Languages:**
* T-SQL
* PowerShell

**Security Rules:**
* OLE Automation and `xp_cmdshell` must not be used by the database code.
* External applications and service accounts must not be granted system administrator permissions directly on either the OS or DBMS. If elevated permissions are required, then the code will elevate permission briefly to achieve the desired outcome.  
* Sensitive data must not be exported or exposed from SQL Server to external channels. An example of sensitive data includes (but not limited to), password hashes, or user database application data, etc. 

**Principle Behaviours**  
Unless an operator/installer has actively changed the configuration during install, these are the required principle behaviours:
* All checks must be configured to enabled.
* Sensitive data must be sanitized before being exposed to external channels, e.g. logs.
* Where historical records are stored in a database, a process must exist to delete aged records based on a default retention period.
* All database check configurations are to be stored in the solution database. Other configurations including RDBMS native configurations are to be ignored. This is to consolidate and simplify day-to-day management of configurations.   


# Database Conventions
**Code Commenting**
* Add code comments to describe business logic and reasoning to help future contributors. 
* Use slash star `/*` to open comments, and star slash to close `*/`. Avoid using double dash in-line comments `--`. For example:
```SQL
/* This is my comment about logic and reasoning */
```


**Code Formatting Transact-SQL**
* Keywords are to be UPPER-CASE.
* User object names and aliases are to be lower-case.
* Object references are to use two part naming, e.g. `[schema].[object_name]`.
* SQL clause keywords are to start on newlines (except `DISTINCT`, `TOP`, and when part of conditional logic). For example: 
```SQL
SELECT DISTINCT TOP(10) [col1]
    ,[col2]
FROM [schema].[table_name]
WHERE [col1] = 1
GROUP BY [col2]
HAVING (SUM([col1) > 1)
ORDER BY [Col1]
    ,[col2];
```

* Commas are to start on newlines, with one tab indent on the parent keyword. For example:
```SQL
SELECT [col1] 
    ,[col2] 
FROM [schema].[table_name] 
ORDER BY [col1] 
    ,[col2];
```

* Object names (except functions and variables) are to be quoted with square brackets. For example: 
```SQL
SELECT [col1]
   ,@DB_ID() AS [db_id] 
FROM [dbo].[table_name];
```

* Indent join conditions. For example:
```SQL
SELECT [a].[col1]
FROM [schema].[table_name1] AS [a]
    INNER JOIN [schema].[table_name2] AS [b]
        ON [a].[col1] = [b].[col1]
WHERE [b],[col1] = 1;
```

* Indent inside conditional and code blocks. For example:
```SQL
IF EXISTS (SELECT 1 FROM [schema].[table] WHERE [col1] = 1)
    PRINT N'Hello World!';
ELSE
BEGIN
    PRINT N'Hello World!';
END
```

* End statements with a semi-colon `;`.
* Be as explicit when coding as possible, avoid short-cuts.


**Naming Convention**
* Schema names are to be lower-case single word names. E.g. `[checkmk]`, `[collector]`, `[health]`, `[system]`, etc.
* Table/view names are to be lower-case with underscores between words. E.g. `[hello_world]`.  
* Procedure/function names are to be lower-case starting with a verb, and with underscores between words, e.g. `[get_hello_world]`, `[configure_hello_world]`, etc.
* External parameters are to be lower-case with underscores between words. E.g. `[@hello_world]`. 
* Output parameters are to be lower-case starting with "out", and with underscores between words. E.g. `[@out_hello_world]`. 


**Adding New Check Procedures**
* Procedures are to be created in the `[checkmk]` schema.
* Procedure names are to be prefixed with "check_". E.g. `[checkmk].[check_databases]`
* Procedures should work for SQL on Windows or Linux. If they work on one but not the other, a test should be put in place to output a status of 'OK' with a message stating the monitor is not supported on platform [X].
* Basic output consists of two columns: 
  * `[state]` which has a value of `OK`, `NA`, `WARNING`, or `CRITICAL`
  * `[message]` which has monitor details. 
  
  These are used by the `dbaid-checkmk.ps1` script which outputs a string that Nagios can interpret. 
  
  NB - the state `NA` indicates a monitor is not applicable. This state is relayed as an `OK` status to Nagios (an alert condition should not be raised for monitors that are not applicable for a given SQL instance). E.g. if database mirroring is not configured, output is `NA` and `Mirroring is currently not configured`. 

**Adding New Chart Procedures**
* Procedures are to be created in the `[checkmk]` schema.
* Procedure names are to be prefixed with "chart_". E.g. `[checkmk].[chart_capacity_fg]`
* Output consists of four columns:
  * `[val]` which has the measured/current value.
  * `[warn]` which has a value for the warning threshold. Optional (if N/A, should be NULL).
  * `[crit]` which has a value for the critical threshold. Optional (if N/A, should be NULL).
  * `[pnp]` which has further detail that can be interpreted by Nagios as metrics.

  The data provided is used by the `dbaid-checkmk.ps1` script and output as the metrics section expected by Nagios. For more information on this in general, see the [Checkmk Local Checks](https://checkmk.com/cms_localchecks.html) page for the Checkmk agent, in particular the section on [Using Metrics](https://checkmk.com/cms_localchecks.html#perfdata).

[Home](./Home)