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

Three files are required for the extractor utility:
- dbaid.extractor.exe
- dbaid.extractor.exe.config
- move.config

They can be found in the `Server` subfolder. They can be placed in a folder of your choice but must be kept together.

### Detach Emails
The following PowerShell script is an example of scanning a Microsoft Exchange mailbox for unread items and saving the attachments for decrypting and processing. It can be run as a scheduled task in Windows Task Scheduler. See the related INI file below it. 

These are provided as-is with no support.

```
#########################################v1.1  
#ProcessSQLDBAGroupEmails_v1.1.ps1
#
#Author       : Jemuel Morrell
#Purpose      : Processing of SQL Daily and Monthly checks
#               *   Opens INI file at same location as this script, uses values from the INI file to determine:
#               *   i)   Subject pattern for searching the INBOX
#               *   ii)  The directory to save attachments to
#               *   iii) The sub-folder in the directory to save attachments to where the attachment name matches  - this is in format SubDir=[email_subject]#[SubfolderName] 
#               *   Once the INI file is processed:
#               *   i)   The inbox for xxxxxx mailbox is opened, for each email that is unread and the subject of the email matches the subject pattern retrived from the INI file
#               *        the attachments are retrieved from the email, and the attachment name is used to determine which sub-folder to save the attachment to
#               *   ii)  a log file is generated and saved to file
#Date         : 13 JAN 2012
#########################################SET ERROR ACTION
$ErrorActionPreference="continue"
#########################################OPEN INI FILE
$curpath=Split-Path -Path $MyInvocation.MyCommand.Path -Parent
$file = [system.io.file]::OpenText($curpath + "\ProcessSQLDBAGroupDailyEmails.ini")
$HashContents=""
#########################################LOOP THROUGH CONTENTS OF INI FILE DEFINING VARIABLES
While (!($file.EndOfStream)) { 
  #########################################READ CURRENT LINE AND ASSIGN TO VAR $CurrentLine
  $CurrentLine=$file.ReadLine() 
  #write-host "CurrentLine = $CurrentLine"
  #########################################PROFILENAME
  if ($CurrentLine.contains("Profile="))
  {$ProfileName=$CurrentLine.tostring()}
  #########################################SEARCHSTRING
  if ($CurrentLine.contains("SearchString="))
  {$SearchString=$CurrentLine.tostring()}
  #########################################SAVEDIR
  if ($CurrentLine.contains("SaveDir="))
  {$SaveDir=$CurrentLine.tostring()}
  #########################################SUBDIR - ANY NUMBER OF THESE - LOAD INTO ARRAY - ARRAY IN FORMAT OF "ATTACHMENT NAME PATTERN,SUB DIRECTORY"
  #$CurrentLine now looks like "SubDir=version#version" - need to strip out "SubDir=" leaving the two elements separated by a hash, then separate the two elements at the hash and store into a hash table
  if ($CurrentLine.contains("SubDir="))
  {$Temp=$CurrentLine.tostring()
  $Temp=$Temp -replace "SubDir=",""
  $Temp=$Temp -replace "#"," = " 
  $HashContents=$HashContents + " `n" + $Temp
  #write-host "HashContents = $HashContents"
  }
}
#########################################CLOSE THE FILE
$file.close
#strip SaveDir =  from $SaveDir
$SaveDir = $SaveDir -replace "SaveDir=",""
$SearchString=$SearchString -replace "SearchString=",""
#write-host "profile = $ProfileName, SearchString = $SearchString, SaveDir = $SaveDir"
#########################################CREATE HASH TABLE CONTAINING SUBDIR CONTENTS FORM INI FILE IN FORMAT KEY = EMAIL SUBJECT, VALUE=SUB DIRECTORY, NAME=EMAIL SUBJECT
$SubDirs=convertfrom-stringdata -stringdata $HashContents
#########################################END INI FILE PROCESSING

#########################################DECLARE MAILBOX, SUBJECT AND DOWNLOAD DIRECTORY VARIABLES
$MailboxName = "mymailbox@mydomain.co.nz"
#$MailboxSubjectFilter = "SQL Daily Checks for"
$MailboxSubjectFilter =$SearchString
#$downloadDirectory = "C:\Dailycheck\"
$downloadDirectory =$SaveDir
#########################################DECLARE AND LOAD EWS DLL
$dllpath = "C:\Program Files\Microsoft\Exchange\Web Services\2.2\Microsoft.Exchange.WebServices.dll"
[void][Reflection.Assembly]::LoadFile($dllpath)
#########################################INITIALISE THE SERVICE
$service = New-Object Microsoft.Exchange.WebServices.Data.ExchangeService([Microsoft.Exchange.WebServices.Data.ExchangeVersion]::Exchange2010_SP2)
$Service.UseDefaultCredentials = $true;
#work around the auto discover not working

$service.AutodiscoverUrl($MailBoxName, { Test-RedirectionUrlCallback })

#$proxy = new-object System.Net.WebProxy('http://myproxy:80')
#$proxy.UseDefaultCredentials = $true
#$service.url = "https://exchangeserver/EWS/Exchange.asmx"
#$service.WebProxy = $proxy
#[System.Net.ServicePointManager]::ServerCertificateValidationCallback = { $true };
#$service.AutodiscoverUrl($MailboxName, {$true});
#########################################OPEN THE INBOX FOR THE MAILBOX $MailboxName
$folderid = new-object  Microsoft.Exchange.WebServices.Data.FolderId([Microsoft.Exchange.WebServices.Data.WellKnownFolderName]::Inbox,$MailboxName)
$InboxFolder = [Microsoft.Exchange.WebServices.Data.Folder]::Bind($service,$folderid)

#########################################DECLARE FILTERS - RETRIEVE ONLY EMAILS THAT ARE UNREAD, WITH THE SUBJECT LIKE $Subject AND ADD TO THE COLLECTION $sfCollection
$Sfir = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+IsEqualTo([Microsoft.Exchange.WebServices.Data.EmailMessageSchema]::IsRead, $false)
$Sflt = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+ContainsSubstring ([Microsoft.Exchange.WebServices.Data.ItemSchema]::Subject, $MailboxSubjectFilter)
$sfCollection = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+SearchFilterCollection([Microsoft.Exchange.WebServices.Data.LogicalOperator]::And);
$sfCollection.add($Sfir)
$sfCollection.add($Sflt)

#########################################SET MAX NUMBER OF ITEMS TO BE RETURNED IN THE FILTER AND STORE IN VARIABLE $view
$view = new-object Microsoft.Exchange.WebServices.Data.ItemView(20000)
#########################################FIND THE FIRST $view MATCHES IN THE $InboxFolder ACCORDING THE THE COLLECTION $sfCollection AND STORE INTO INTO VARIABLE $frFolderResult AND ENUMERATE

#########################################INITIALISE OUTPUT LOG FILE COLUMN HEADERS - PIPE DELIMITED
$ColHeaders="DateTimeStamp | MailFrom | EmailSubject | NumberAttachmentsInEmail | NumberAttachmentsSavedToFilesystem | Comments"
$curpath
$LogFilePath=$curpath+ "\ProcessSQLDBAGroupDailyEmails.log"
$ColHeaders | out-file -filepath $LogFilePath -force

$frFolderResult = $InboxFolder.FindItems($sfCollection,$view)
[int]$iAttachmentCounter=0
[string]$sFrom=""
[string]$sSubject=""
[int]$iAttcahmentSavedSuccessful=0
[int]$iAttachmentNotSavedSuccessful=0


foreach ($miMailItems in $frFolderResult.Items){
    
	$miMailItems.Load()
    $sSubject=$miMailItems.Subject.tostring()
    $sFrom=$miMailItems.from.address 
    $iAttcahmentSavedSuccessful=0
    $iAttachmentCounter=0
    $SaveErrorFileCollection=""
	foreach($attach in $miMailItems.Attachments){
	$attach.Load()
        $AttachName=$attach.Name
        #write-host "AttachName = $AttachName"
        #search $SubDirs hash table where hash table KEY is in the attachment name, return the hash table VALUE ; this is the sub-folder
        foreach ($i in $SubDirs.keys)
            {
                if ($AttachName -like "*" + $i + "*")
                {
                #$i
                $SubFolder=$SubDirs[$i]
                }
            }
        #write-host "AttachName = $AttachName, SubFolder = $SubFolder"
        #write-host "$downloadDirectory + $SubFolder + ""\"" + $attach.Name.ToString())"
        #########################################SAVE THE ATTACHMENT TO THE DESTINATION FOLDER\SUBFOLDER LOCATION - NAME THE FILE SAME AS ATTACHMENT NAME
        $SavePathAndFileName=$downloadDirectory + $SubFolder + "\" + $attach.Name.ToString()
        try
        {
		$fiFile = new-object System.IO.FileStream(($SavePathAndFileName), [System.IO.FileMode]::Create)
		$fiFile.Write($attach.Content, 0, $attach.Content.Length)
		$fiFile.Close()
		write-host "Downloaded Attachment : " + ($SavePathAndFileName)
        }
        catch
        {
            $SaveErrorFileCollection=$SaveErrorFileCollection + ", " + $SavePathAndFileName
            $SaveError="Error saving $SaveErrorFileCollection, check that the path exists on the filesystem and there is a matching 'SubDir=[email_subject]#[SubfolderName]' for the attachment in the INI file"
            write-error "error"
        }
        #########################################TEST THAT FILE HAS BEEN SAVED SUCCESSFULLY - IF SO INCREMENT $iAttcahmentSavedSuccessful OTHERWISE INCREMENT $iAttachmentNotSavedSuccessful
        if (test-path -path $SavePathAndFileName){$iAttcahmentSavedSuccessful=$iAttcahmentSavedSuccessful+1}
        $iAttachmentCounter=$iAttachmentCounter+1
	}
    #########################################SET EMAIL ITEM AS READ
	$miMailItems.isread = $true
	$miMailItems.Update([Microsoft.Exchange.WebServices.Data.ConflictResolutionMode]::AlwaysOverwrite)
    #########################################WRITE TO OUT LOG
    $sComment=""
    if ($iAttcahmentSavedSuccessful -ne $iAttachmentCounter){$sComment="Attachment(s) not saved. " + $SaveError}
    $DT=get-date -format yyyyMMddhhmmss
    "$DT|$sFrom|$sSubject|$iAttachmentCounter|$iAttcahmentSavedSuccessful|$sComment" | out-file -filepath $LogFilePath -Append
}
```

Required INI file:
```
Profile=sqldbagroup
SearchString=Checks for
[Subdir format String # subdirrectory]
SaveDir=E:\DBAid\Staging\DailyCheck\
SubDir=backup#Backup
SubDir=errorlog#Errorlog
SubDir=events#Events
SubDir=file_stats#Filestats
SubDir=job_history#Job
SubDir=maintplan#Maintenanceplan
SubDir=version#version
SubDir=_db_#databases
SubDir=drive#drives
SubDir=perf#perfdata
```

### Decrypt Attachments
Once the attachments have been pulled from the emails, they can be decrypted. This can be done by running the DBAid extractor utility as a Windows scheduled task. 

Adjust the configuration file parameters as required. 

## Deprecated Components
The `deprecated` schema in the DBAid database contains objects for an older monitoring system, some components of which are called by the DBAid collector. Thresholds & exclusions are managed via the `deprecated.tbparameters` table. These can be ignored or excluded by editing values in the `[dbo].[procedure]` in the `_dbaid` database.

[Home](./Home)