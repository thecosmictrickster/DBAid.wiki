[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)

# Contents
* [Windows Development Tools](#windows-development-tools)
* [General Tips](#general-tips)
* [Database Conventions](#database-conventions)


## Windows Development Tools
* https://git-for-windows.github.io/
* https://visualstudio.github.com/

## General Tips
**Desired Code Attributes:**
* Maintainability
* Dependability
* Efficiency
* Usability

**Preferred Programming Languages:**
* T-SQL
* C# .NET
* PowerShell

**Security Rules:**
* OLE Automation and XP_CMDSHELL must not be used by the database code.
* External applications and service accounts must not be granted system administrator permissions directly on either the OS or DBMS. If elevated permissions are required, then the code will elevate permission briefly to achieve the desired outcome.  
* Sensitive data must not be exported or exposed from SQL Server to external channels. An example of sensitive data includes (but not limited to), password hashes, or user database application data, etc. 

**Principle Behaviours**  
Unless an operator/installer has actively changed the configuration during install, these are the required principle behaviours:
* All checks must be configured to enabled.
* Sensitive data must be sanitized before being exposed to external channels, e.g. logs.
* Where historical records are stored in a database, a process must exist to delete aged records based on a default retention period.
* All database check configurations are to be stored in the solution database. Other configurations including RDBMS native configurations are to be ignored. This is to consolidate and simplify day-to-day management of configurations.   


## Database Conventions
**Code Commenting**
* Add code comments to describe business logic and reasoning to help future contributors. 
* Use slash star to open comments, and star slash to close "/\* \*/". Avoid using double dash in-line comments "--".
```SQL
/* This is my comment about logic and reasoning */
```


**Code Formatting Transact-SQL**
* Keywords are to be UPPER-CASE.
* User names and aliases are to be lower-case.
* Object references are to use two part naming, e.g. [schema].[object_name].
* SQL clause keywords are to start on newlines (except DISTINCT, TOP, and when part of conditional logic), e.g. 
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
* Commas are to start on newlines, with one tab indent on the parent keyword. e.g.  
```SQL
SELECT [col1] 
    ,[col2] 
FROM [schema].[table_name] 
ORDER BY [col1] 
    ,[col2];
```
* Object names (except functions and variables) are to be quoted with square brackets, e.g. 
```SQL
SELECT [col1]
   ,@DB_ID() AS [db_id] 
FROM [dbo].[table_name];
```
* Indent join conditions, e.g. 
```SQL
SELECT [a].[col1]
FROM [schema].[table_name1] AS [a]
    INNER JOIN [schema].[table_name2] AS [b]
        ON [a].[col1] = [b].[col1]
WHERE [b],[col1] = 1;
```
* Indent inside conditional and code blocks, e.g. 
```SQL
IF EXISTS (SELECT 1 FROM [schema].[table] WHERE [col1] = 1)
    PRINT N'Hello World!';
ELSE
BEGIN
    PRINT N'Hello World!';
END
```
* End statements with a semi-colon ";".
* Be as explicit when coding as possible, avoid short-cuts.


**Naming Convention**
* Schema names are to be lower-case single word names, e.g. [check], [chart], [maintenance], [health], etc.
* Table/view names are to be lower-case with underscores between words, e.g. [hello_world].  
* Procedure/function names are to be lower-case starting with a verb, and with underscores between words, e.g. [get_hello_world], [configure_hello_world], etc.
* External parameters are to be lower-case with underscores between words, e.g. [@hello_world]. 
* Output parameters are to be lower-case starting with "out", and with underscores between words, e.g. [@out_hello_world]. 
* Internal use only parameters are to be lower-case starting with an underscore, and with underscores between words, e.g. [@_hello_world]. 


**Adding New Check Procedures**


**Adding New Chart Procedures**


**Adding New Check/Chart Configurations**


**Adding New Fact Procedures**

[Home](https://github.com/thecosmictrickster/DBAid/wiki/Home)