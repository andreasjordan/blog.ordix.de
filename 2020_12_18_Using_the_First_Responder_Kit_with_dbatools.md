# Using the SQL Server First Responder Kit with the PowerShell module dbatools

Author: Andreas Jordan (anj@ordix.de)

Published at: https://blog.ordix.de/sql-server-first-responder-kit-powershell-module-dbatools

Published: December 2020, tested with SQL Server 2016 and dbatools 1.x · Updated: November 2026


The SQL Server First Responder Kit by Brent Ozar should be familiar to most database administrators, all others please have a look [at Brent Ozar's website](https://www.brentozar.com/first-aid/) or [directly at the corresponding GitHub repository](https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit).

The PowerShell module dbatools may not be known to everyone yet, especially if you haven't had any contact with PowerShell before or fully rely on SQL Server Management Studio. At the end of 2020 the [website](https://dbatools.io/) had just moved to GitHub Pages, so there could still be issues in one place or another. The [documentation](https://docs.dbatools.io/) worked independently of that. If you have any questions about dbatools, please feel free to contact us, we are using the module successfully with some customers in the meantime.

Today I would like to show how the procedure sp_Blitz from the SQL Server First Responder Kit can be executed with dbatools and what advantages processing the results with PowerShell can have.

Let's start with the import of the module. Even though in the current PowerShell versions all required modules are loaded automatically the first time the corresponding commands are used, I still recommend explicitly loading all required modules right at the beginning of the script. This way it is clear at an early stage whether all modules could be loaded successfully and it is immediately visible later which modules are needed for the use of the script.

Then we connect to the SQL Server instance to be analyzed and can easily use the resulting connection for all subsequent calls. I use Windows authentication here and therefore only specify server and instance name, but of course logging in with a SQL Server login is also possible, for details please see the [documentation](https://docs.dbatools.io/Connect-DbaInstance). 

```powershell
Import-Module -Name dbatools
$server = Connect-DbaInstance -SqlInstance SRV1\SQL2016
```

If you have not yet installed the SQL Server First Responder Kit or want to update it, you can also do this with the PowerShell module dbatools. For further options of the command I refer again to the [documentation](https://docs.dbatools.io/Install-DbaFirstResponderKit).

```powershell
Install-DbaFirstResponderKit -SqlInstance $server
```

Now the procedure sp_Blitz can be executed. For this purpose there is the command [Invoke-DbaQuery](https://docs.dbatools.io/Invoke-DbaQuery) in dbatools. We only need the two parameters -SqlInstance and -Query. What the -As parameter changes about the result is described in my article "[DataRow, DataTable or PSObject? – What Invoke-DbaQuery returns with the -As parameter](https://blog.ordix.de/datarow-datatable-or-psobject-eng)". I don't want to simply output the results, but store them in a variable. I recommend this in any case, because on the one hand the results are sometimes very extensive and would be displayed poorly on the screen, on the other hand we want to query the database only once and then continue working locally with the results.

```powershell
$spBlitz = Invoke-DbaQuery -SqlInstance $server -Query 'sp_Blitz'
```

The $spBlitz variable contains an array of data rows (more precisely: [System.Data.DataRow](https://learn.microsoft.com/en-us/dotnet/api/system.data.datarow)), the content of which we can view very comfortably with [Out-GridView](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/out-gridview). Because for this purpose a separate window is opened and we can sort and filter the data there. If you don't know Out-GridView yet, you should have a look at the [blog post by Frank Zöchling](https://www.frankysweb.de/powershell-out-gridview-fuer-die-darstellung-von-daten/) or the [YouTube video by TechSnips](https://www.youtube.com/watch?v=l7DDM4lPUQY&ab_channel=TechSnips).

```powershell
$spBlitz | Out-GridView -Title sp_Blitz
```

**Note (November 2026):** `Out-GridView` is available on Windows only, and it needs a graphical user interface — on a Server Core or Nano Server installation the command does not exist. It was missing entirely from PowerShell 6; as of PowerShell 7 it is back for Windows. If you work cross-platform or on a Core system, use `Out-ConsoleGridView` from the `Microsoft.PowerShell.ConsoleGuiTools` module, which renders the same table in the terminal.

Of course, we can also save the data to a file to archive it for later or forward it to others for further analysis. CSV and JSON are the obvious formats; I recommend JSON and will use it here. Because with JSON, among other things, the information is stored whether it is a number or a string, which is crucial for sorting with Out-GridView, for example. However, it is important to note that the data is currently available as DataRow and contains metadata in addition to the actual data. Since these are not to be stored in the JSON document, they are removed before conversion to JSON. This allows the data to be displayed in a text editor without any problems.

```powershell
$spBlitz | Select-Object -Property * -ExcludeProperty ItemArray, Table, RowError, RowState, HasErrors | ConvertTo-Json | Set-Content -Path C:\Temp\spBlitz.json
```

For all those who don't like long lines here again in a slightly different format:

```powershell
$spBlitz |
    Select-Object -Property * -ExcludeProperty ItemArray, Table, RowError, RowState, HasErrors |
    ConvertTo-Json |
    Set-Content -Path C:\Temp\spBlitz.json
```

This file can now be forwarded, for example, to a service provider commissioned with the analysis, who can read it in again. The -Raw parameter is important here so that the entire file is first read in completely and only then converted from JSON to the PowerShell object structure.

```powershell
$spBlitzFromFile = Get-Content -Path C:\Temp\spBlitz.json -Raw | ConvertFrom-Json
$spBlitzFromFile | Out-GridView -Title 'sp_Blitz (from a file)'
```

How to output the results of sp_Blitz in Markdown format instead — and what speaks for and against it — is described in my article “[Output results of sp_Blitz in markdown format](https://blog.ordix.de/output-results-of-sp-blitz-in-markdown-format)”.

If you have now run the commands on your end and actually have questions about the results of sp_Blitz, please contact us.

[Link to german version](https://blog.ordix.de/mit-dem-powershell-modul-dbatools-das-sql-server-first-responder-kit-nutzen)
