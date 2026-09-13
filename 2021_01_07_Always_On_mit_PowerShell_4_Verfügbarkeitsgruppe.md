# Microsoft SQL Server: Einrichten einer Always On Verfügbarkeitsgruppe mit PowerShell

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/microsoft-sql-server-einrichten-einer-always-on-verfuegbarkeitsgruppe-mit-powershell-teil-4

Erschienen: Januar 2021, geprüft mit SQL Server 2017 und dbatools 1.x · Aktualisiert: September 2026


## Teil 4: Die Always On Verfügbarkeitsgruppe

In dieser Artikelserie möchte ich zeigen, wie eine Always On Verfügbarkeitsgruppe mit PowerShell schnell und komfortabel aufgesetzt werden kann.  
Im [ersten Teil](2020_12_30_Always_On_mit_PowerShell_1_Umgebung.md) ging es zunächst um die Einrichtung einer entsprechenden Umgebung, im [zweiten Teil](2020_12_31_Always_On_mit_PowerShell_2_Failovercluster.md) haben wir das Windows Failovercluster eingerichtet, im [dritten Teil](2021_01_05_Always_On_mit_PowerShell_3_Instanzen.md) die SQL Server Instanzen und die Beispieldatenbank, jetzt wollen wir endlich die Verfügbarkeitsgruppe einrichten.

Wir arbeiten wieder in einer administrativen PowerShell auf dem Client WIN10, wie schon im letzten Teil angesprochen empfehle ich dazu die "Windows PowerShell ISE". 


### Einrichtung der PowerShell Session

Wie schon in den vorherigen Teilen werden wir zunächst eine Reihe von Variablen füllen. Es kommen jetzt noch der Name der Verfügbarkeitsgruppe sowie die IP des Listeners hinzu:

```powershell
$DomainName = 'COMPANY'
$DomainController = 'DOM1'
$ClusterNodes = 'SRV1', 'SRV2'
$SqlInstances = 'SRV1', 'SRV2'
$SQLServerServiceAccount = 'SQLServer'
$Password = 'P@ssw0rd'
$BackupPath = '\\WIN10\SQLServerBackups'
$DatabaseName = 'AdventureWorks'
$AvailabilityGroupName = 'AdventureSQL'
$AvailabilityGroupIP = '192.168.3.71'
```


### Einrichtung der Dienste

Zunächst müssen die beiden SQL Server Instanzen bzw. die Dienste der Instanzen für die Nutzung von Always On konfiguriert werden. Das kann entweder über die GUI des SQL Server Configuration Managers erfolgen, oder per PowerShell mit dem Modul dbatools, das wir bereits zur Installation und Konfiguration der Instanzen genutzt haben: 

```powershell
Import-Module -Name dbatools
Enable-DbaAgHadr -SqlInstance $SqlInstances -Force | Format-Table
```

Die Instanzen müssen zur Umsetzung der Änderung neu gestartet werden, das PowerShell-Cmdlet übernimmt dies automatisch.


### Einrichtung der Extended Event Sessions

Zur Überwachung von Always On ist im SQL Server bereits eine entsprechende Extended Event Session eingerichtet. Diese muss nur noch für den automatischen Start konfiguriert und gestartet werden:

```powershell
Get-DbaXESession -SqlInstance $SqlInstances -Session AlwaysOn_health | ForEach-Object -Process { $_.AutoStart = $true ; $_.Alter() ; $_ | Start-DbaXESession } | Format-Table
```

Der Assistent zum Erstellen von Verfügbarkeitsgruppen konfiguriert die Session entsprechend. Vielleicht wird dies in Zukunft auch vom Cmdlet New-DbaAvailabilityGroup erledigt, welches wir später zur Erstellung der Verfügbarkeitsgruppe nutzen. Einen entsprechenden [Feature Request](https://github.com/dataplat/dbatools/issues/6603) habe ich bereits gestellt.

**Nachtrag (September 2026):** Der Feature Request ist umgesetzt. Seit dem 22. Mai 2021 kennen `New-DbaAvailabilityGroup` und `Add-DbaAgReplica` den Schalter `-ConfigureXESession`, der die Session `AlwaysOn_health` auf allen Replikaten einschaltet und startet. Er ist nicht voreingestellt: Wer ihn beim Anlegen der Verfügbarkeitsgruppe angibt, kann diesen Abschnitt überspringen, ohne ihn bleibt der hier gezeigte Weg notwendig.


### Einrichtung der Endpunkte

Zur Kommunikation zwischen den beiden Instanzen, also vor allem zur Übertragung aller Änderungen von der primären auf die sekundäre Datenbank, wird auf beiden Instanzen ein Endpunkt eingerichtet und das Dienstekonto darauf berechtigt:

```powershell
New-DbaEndpoint -SqlInstance $SqlInstances -Name hadr_endpoint -Port 5022 | Start-DbaEndpoint | Format-Table
New-DbaLogin -SqlInstance $SqlInstances -Login "$DomainName\$SQLServerServiceAccount" | Format-Table
Invoke-DbaQuery -SqlInstance $SqlInstances -Query "GRANT CONNECT ON ENDPOINT::hadr_endpoint TO [$DomainName\$SQLServerServiceAccount]"
```

Diese Schritte müssen nur ausgeführt werden, wenn später nicht mit dem Cmdlet New-DbaAvailabilityGroup gearbeitet wird, denn dieses legt einen fehlenden Endpunkt selbst an. Sie werden allerdings auch dann gebraucht, wenn der Endpunkt auf einem anderen Port als 5022 angelegt werden soll. Dies kann zum Beispiel notwendig sein, wenn es auf dem Server mehrere Instanzen gibt, in denen Always On verwendet werden soll. Ich führe sie hier trotzdem aus, damit zu sehen ist, was das Cmdlet sonst selbst erledigt.


### Übertragung der Datenbank auf den zweiten Knoten

Ich trenne gerne die Übertragung der Datenbank vom primären auf den sekundären Server von der Erstellung der Verfügbarkeitsgruppe, da der erste Teil je nach Größe der Datenbank länger dauern kann oder sogar in mehreren Schritten erfolgt. Bei unserer Beispieldatenbank reicht die Erstellung und Wiederherstellung einer vollständigen Sicherung sowie einer Transaktionsprotokollsicherung:  

```powershell
$Database = Get-DbaDatabase -SqlInstance $SqlInstances[0] -Database $DatabaseName
$Database | Backup-DbaDatabase -Path $BackupPath -Type Database | Restore-DbaDatabase -SqlInstance $SqlInstances[1] -NoRecovery | Out-Null
$Database | Backup-DbaDatabase -Path $BackupPath -Type Log | Restore-DbaDatabase -SqlInstance $SqlInstances[1] -Continue -NoRecovery | Out-Null
```


### Verfügbarkeitsgruppe erstellen

Die Datenbank auf dem sekundären Knoten befindet sich jetzt im Status "Restoring" und ist fast so aktuell wie die Datenbank auf dem primären Knoten. In diesem Zustand kann jetzt die Verfügbarkeitsgruppe erstellt und die Datenbank darin aufgenommen werden. Ich verwende hier das [automatische Seeding](https://learn.microsoft.com/de-de/sql/database-engine/availability-groups/windows/automatic-seeding-secondary-replicas), da ich die Datenbank bereits im vorherigen Schritt auf den zweiten Knoten übertragen habe. Verwende ich diesen Modus ohne die Datenbank zuvor übertragen zu haben, erfolgt die Übertragung automatisch bei der Erstellung der Verfügbarkeitsgruppe. Wird der Parameter SeedingMode nicht angegeben, wird der manuelle Modus genutzt. Es ist dann die Angabe eines gemeinsamen Pfades erforderlich, über den die Datenbank per Backup und Restore übertragen wird. Im Prinzip führt das Cmdlet dann genau die Schritte aus, die ich im vorherigen Kapitel genannt habe.

Durch die Angabe der IP-Adresse wird auch gleich ein Listener für die Verfügbarkeitsgruppe angelegt.

Mit Get-DbaAgReplica und Get-DbaAgDatabase können Sie sich anschließend den Zustand der Verfügbarkeitsgruppe und der Datenbank ansehen, um sicherzugehen, dass alles in Ordnung ist.

```powershell
$AvailabilityGroup = New-DbaAvailabilityGroup `
    -Name $AvailabilityGroupName `
    -Database $DatabaseName `
    -ClusterType Wsfc `
    -Primary $SqlInstances[0] `
    -Secondary $SqlInstances[1] `
    -SeedingMode Automatic `
    -IPAddress $AvailabilityGroupIP `
    -Confirm:$false
$AvailabilityGroup | Format-List

Get-DbaAgReplica -SqlInstance $SqlInstances[0] -AvailabilityGroup $AvailabilityGroupName | Format-Table
Get-DbaAgDatabase -SqlInstance $SqlInstances -AvailabilityGroup $AvailabilityGroupName -Database $DatabaseName | Format-Table
```


Über das Cmdlet New-DbaAvailabilityGroup können einige weitere Optionen eingestellt werden, ich belasse es hier aber bei den Voreinstellungen. So wird als [Verfügbarkeitsmodus](https://learn.microsoft.com/de-de/sql/database-engine/availability-groups/windows/availability-modes-always-on-availability-groups) der synchrone Modus gewählt, damit ein automatisches [Failover](https://learn.microsoft.com/de-de/sql/database-engine/availability-groups/windows/failover-and-failover-modes-always-on-availability-groups) möglich ist.

Damit ist die Verfügbarkeitsgruppe eingerichtet und das (vorläufige) Ende dieser Artikelserie erreicht.

[Zur englischen Version](https://blog.ordix.de/microsoft-sql-server-setting-up-an-always-on-availability-group-with-powershell-part-4)
