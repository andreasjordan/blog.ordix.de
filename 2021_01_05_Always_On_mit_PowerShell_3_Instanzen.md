# Microsoft SQL Server: Einrichten einer Always On Verfügbarkeitsgruppe mit PowerShell

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/microsoft-sql-server-einrichten-einer-always-on-verfuegbarkeitsgruppe-mit-powershell-teil-3

Erschienen: Januar 2021, geprüft mit SQL Server 2017 und dbatools 1.x · Aktualisiert: November 2026


## Teil 3: Die Microsoft SQL Server Instanzen

In dieser Artikelserie möchte ich zeigen, wie eine Always On Verfügbarkeitsgruppe mit PowerShell schnell und komfortabel aufgesetzt werden kann.  
Im [ersten Teil](2020_12_30_Always_On_mit_PowerShell_1_Umgebung.md) ging es zunächst um die Einrichtung einer entsprechenden Umgebung, im [zweiten Teil](2020_12_31_Always_On_mit_PowerShell_2_Failovercluster.md) haben wir das Windows Failovercluster eingerichtet, jetzt wollen wir die SQL Server Instanzen installieren.

Neben dem von Microsoft zur Verfügung gestellten PowerShell-Modul [SqlServer](https://learn.microsoft.com/de-de/powershell/sql-server/download-sql-server-ps-module) hat sich das von einer Vielzahl von Autoren entwickelte PowerShell-Modul [dbatools](https://dbatools.io/) etabliert - welches ich im Folgenden nutzen werde.

Wir arbeiten wieder in einer administrativen PowerShell auf dem Client WIN10, wie schon im letzten Teil angesprochen empfehle ich dazu die "Windows PowerShell ISE".  


### Einrichtung der PowerShell Session

Wie schon im letzten Teil werden wir zunächst eine Reihe von Variablen füllen. Neben der Konfiguration des Clusters aus dem vorherigen Teil legen wir nun auch die Namen und Passwörter der benötigten Accounts sowie verschiedene Pfade fest:

```powershell
$DomainName = 'COMPANY'
$DomainController = 'DOM1'
$ClusterNodes = 'SRV1', 'SRV2'
$SqlInstances = 'SRV1', 'SRV2'
$ClusterName = 'SQLCluster'
$ClusterIP = '192.168.3.70'
$SQLServerServiceAccount = 'SQLServer'
$Password = 'P@ssw0rd'
$SQLServerSourcesPath = '\\WIN10\SQLServerSources'
$SQLServerPatchesPath = '\\WIN10\SQLServerPatches'
$BackupPath = '\\WIN10\SQLServerBackups'
$DatabaseName = 'AdventureWorks'
```

Ein Hinweis zu den beiden Variablen $ClusterNodes und $SqlInstances, die sich in unserer Umgebung nicht unterscheiden: Die Unterscheidung soll hier vor allem deutlich machen, ob wir uns mit den Clusterknoten oder den darauf laufenden SQL Server Instanzen verbinden. Sollten Sie statt der Standardinstanzen benannte Instanzen installieren wollen, so müssen Sie $SqlInstances anpassen und die Form "SERVERNAME\INSTANZNAME" verwenden.

Des Weiteren benötigen wir zwei Credential-Objekte mit Anmeldeinformationen, also Benutzer-Passwort-Kombinationen. In unserer Demoumgebung ist das Passwort vorgegeben und nicht schützenswert, daher werden diese Objekte wie folgt aufgebaut:

```powershell
$AdministratorCredential = New-Object -TypeName PSCredential -ArgumentList "$DomainName\Administrator", (ConvertTo-SecureString -String $Password -AsPlainText -Force)
$SQLServerCredential = New-Object -TypeName PSCredential -ArgumentList "$DomainName\$SQLServerServiceAccount", (ConvertTo-SecureString -String $Password -AsPlainText -Force)
```

In einem produktiven Einsatz können diese Informationen zur Laufzeit vom Benutzer abgefragt werden, damit das Kennwort zu keiner Zeit in einer Datei gespeichert wird oder auf dem Bildschirm sichtbar ist:

```powershell
$AdministratorCredential = Get-Credential -UserName "$DomainName\Administrator" -Message 'Bitte Anmeldeinformationen des Domänenadministrators angeben'
$SQLServerCredential = Get-Credential -UserName "$DomainName\$SQLServerServiceAccount" -Message 'Bitte Anmeldeinformationen des SQL Server Dienstekontos angeben'
```


### Einrichtung des Active Directory

Die SQL Server Instanzen benötigen ein Domänenkonto für die Dienste, wir verwenden für beide Dienste das gleiche Konto und vergeben an dieser Stelle bereits die notwendigen Rechte auf die Backup-Freigabe:

```powershell
New-ADUser -Name $SQLServerServiceAccount -AccountPassword $SQLServerCredential.Password -PasswordNeverExpires:$true -Enabled:$true
Grant-SmbShareAccess -Name SQLServerBackups -AccountName "$DomainName\$SQLServerServiceAccount" -AccessRight Full -Force | Out-Null
```

**Nachtrag (November 2026):** Ein Benutzerkonto mit einem Kennwort, das nie abläuft, ist für eine Demoumgebung in Ordnung, für den produktiven Einsatz aber nicht mehr das Mittel der Wahl. Dort gehört heute ein gruppenverwaltetes Dienstkonto (gMSA) hin, dessen Kennwort das Active Directory selbst verwaltet und regelmäßig wechselt — wie das für den SQL Server eingerichtet wird, beschreibe ich im Artikel „[Nutzung von gruppenverwalteten Dienstkonten für Microsoft SQL Server](https://blog.ordix.de/nutzung-gruppenverwaltete-dienstkonten-microsoft-sql-server)“. Weil die Instanzen unter einem Domänenkonto laufen, lohnt sich zudem ein Blick auf die Service Principal Names, damit die Anmeldung per Kerberos funktioniert: „[SQL Server und Kerberos – Die Service Principal Names](https://blog.ordix.de/sql-server-und-kerberos)“.


### Installation des PowerShell-Moduls dbatools

Zunächst richten wir PowerShell so ein, dass die Installation von PowerShell-Modulen ohne Rückfrage erfolgen kann:

```powershell
Install-PackageProvider -Name Nuget -Force | Out-Null
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

Und installieren anschließend das Modul:

```powershell
Install-Module -Name dbatools
```

Die Entwickler empfehlen, das Modul vor der ersten Verwendung explizit zu laden. Das ist zwar in aktuellen PowerShell-Versionen nicht mehr notwendig, aber so können Probleme mit dem Modul bereits sehr früh erkannt werden:

```powershell
Import-Module -Name dbatools
```


### Konfiguration der Server für hohe Performance

Dieser Schritt ist nicht notwendig, sollte aber auf jedem System ausgeführt werden. Denn auch Windows Server Systeme laufen zunächst im Energiesparplan "Balanced" und sollten selbstverständlich auf "High Performance" gestellt werden. Auch dafür gibt es im Modul dbatools ein passendes Cmdlet (Für die PowerShell-Anfänger: So heißen die Befehle bei PowerShell):

```powershell
Set-DbaPowerPlan -ComputerName $ClusterNodes | Format-Table
```


### Installation und Konfiguration der SQL Server Instanzen

Für die Installation stellt das Modul dbatools das Cmdlet Install-DbaInstance zur Verfügung, mit dem wir auf beiden Knoten gleichzeitig und mit identischer Konfiguration eine SQL Server Instanz installieren können. Gegenüber anderen Skriptvarianten haben wir hier zudem den Vorteil, dass das Kennwort an dieser Stelle nicht im Klartext im Skript steht, sondern sicher im Credential-Objekt verpackt ist.

```powershell
$InstallResult = Install-DbaInstance -SqlInstance $ClusterNodes -Version 2017 -Feature Engine `
    -EngineCredential $SQLServerCredential -AgentCredential $SQLServerCredential -AdminAccount "$DomainName\Administrator" `
    -Path $SQLServerSourcesPath -UpdateSourcePath $SQLServerPatchesPath -Authentication Credssp -Credential $AdministratorCredential -Confirm:$false
$InstallResult | Format-Table
```

Die folgenden Nacharbeiten sind wieder nicht notwendig, aber ich möchte Ihnen doch gerne zeigen, wie Sie typische Einstellungen der Instanzen mit Hilfe von dbatools vornehmen können. Mehr Informationen zu den einzelnen Cmdlets finden Sie in der [Dokumentation](https://dbatools.io/commands/) von dbatools.

```powershell
Set-DbaPrivilege -ComputerName $ClusterNodes -Type IFI
Set-DbaMaxMemory -SqlInstance $SqlInstances -Max 2048 | Format-Table
Set-DbaMaxDop -SqlInstance $SqlInstances | Format-Table
Set-DbaSpConfigure -SqlInstance $SqlInstances -Name CostThresholdForParallelism -Value 50 | Format-Table
```


### Einrichtung der Beispieldatenbank

Damit wir eine Datenbank für unsere Verfügbarkeitsgruppe haben, stellen wir auf dem ersten Knoten die Datenbank AdventureWorks aus dem Backup wieder her. Zudem konfigurieren wir das Wiederherstellungsmodell, da nur Datenbanken im Wiederherstellungsmodell "Vollständig" in eine Verfügbarkeitsgruppe aufgenommen werden können.

```powershell
Restore-DbaDatabase -SqlInstance $SqlInstances[0] -Path "$BackupPath\AdventureWorks2017.bak" -DatabaseName $DatabaseName | Out-Null
$Database = Get-DbaDatabase -SqlInstance $SqlInstances[0] -Database $DatabaseName
$Database.RecoveryModel = 'Full'
$Database.Alter()
```

**Nachtrag (November 2026):** Das Wiederherstellungsmodell lässt sich mit dbatools auch in einem Befehl setzen: `Set-DbaDbRecoveryModel -SqlInstance $SqlInstances[0] -Database $DatabaseName -RecoveryModel Full -Confirm:$false`. Der hier gezeigte Weg über das SMO-Objekt hat den Vorteil, dass er zeigt, wie sich beliebige Eigenschaften einer Datenbank lesen und mit `.Alter()` zurückschreiben lassen.

Damit sind unsere SQL Server Instanzen auch schon einsatzbereit und es geht weiter mit dem [vierten Teil](2021_01_07_Always_On_mit_PowerShell_4_Verfügbarkeitsgruppe.md) und der Einrichtung der Verfügbarkeitsgruppe.

[Zur englischen Version](https://blog.ordix.de/microsoft-sql-server-setting-up-an-always-on-availability-group-with-powershell-part-3)
