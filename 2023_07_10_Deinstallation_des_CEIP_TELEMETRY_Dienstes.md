# Der SQL Server darf nicht mehr nach Hause telefonieren – Deinstallation des CEIP/TELEMETRY Dienstes

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/sql-server-deinstallation-des-ceip-telemetry-dienstes

Zuletzt geändert: 15.11.2026 · Aktualisiert: November 2026

---

## Welche Dienste sind bei der Installation erstellt worden?

Nach der Installation einer SQL Server-Instanz schaue ich mit dem Kunden oder den Schulungsteilnehmern typischerweise auf die installierten Dienste.

Bei der Installation wird dazu der „SQL Server Configuration Manager“ eingerichtet und im Windows-Startmenü verknüpft.

![Die Ansicht der SQL-Server-Dienste im SQL Server Configuration Manager](https://blog.ordix.de/images/easyblog_articles/1100/b2ap3_large_SQLServerConfigurationManager.png)

Vorteil dieser Oberfläche ist, dass nur die für den SQL Server relevanten Dienste angezeigt werden. Zudem stehen in den Eigenschaften weitere Konfigurationsmöglichkeiten zur Verfügung, die die klassische Verwaltungsansicht der Dienste nicht bietet.

Aber werden wirklich alle bei der Installation eingerichteten Dienste angezeigt? Nein, zwei Dienste fehlen: „SQL Server CEIP service“ und „SQL Server VSS Writer“.

![Die Ansicht der SQL-Server-Dienste in der klassischen Verwaltungssicht](https://blog.ordix.de/images/easyblog_articles/1100/b2ap3_large_SQLServerVSSWriter.png)

## Welche Aufgaben haben die zwei zusätzlichen Dienste?

Der VSS Writer ist für die Koordinierung von Snapshot Backups zuständig und soll hier nicht weiter betrachtet werden.

Die Aufgabe des CEIP-Dienstes erschließt sich erst, wenn die Abkürzung CEIP aufgelöst wird: Customer Experience Improvement Program. Auch der Name des Dienstes (SQLTELEMETRY) weist auf den Zweck hin. Es geht darum, Informationen über die Verwendung des SQL Servers zu sammeln und an Microsoft zu übermitteln. In der [Dokumentation](https://learn.microsoft.com/de-de/sql/sql-server/usage-and-diagnostic-data-configuration-for-sql-server) spricht Microsoft von „der Sammlung von Nutzungs- und Diagnosedaten“. Dieser Dienst „telefoniert nach Hause“, zumindest wenn das Netzwerk diese Verbindung zulässt.

## Wie kann die Sammlung unterbunden werden?

Microsoft unterstützt die Konfiguration mithilfe der Anwendung „Fehler- und Verwendungsberichterstellung" oder direkt per Änderung an der Windows Registry. Die Dokumentation sagt: „Das Entfernen oder Deaktivieren des CEIP-Diensts für SQL wird nicht unterstützt."

Es gibt allerdings einige Blog-Artikel, die verschiedene Methoden vorstellen, um den Dienst an seiner Arbeit zu hindern. Dabei wird der Dienst lediglich umkonfiguriert, ist aber weiterhin im System vorhanden. Wer einen Schritt weiter gehen möchte, kann den Dienst auch komplett deinstallieren. Dann gibt es allerdings keinen Weg zurück, dieser Schritt sollte also gut überlegt und vor allem in der eigenen Umgebung getestet sein. Im Falle einer Supportanfrage bei Microsoft stehen dann evtl. notwendige Informationen nicht zur Verfügung und Microsoft lehnt die Bearbeitung ab.

## Wie kann der Dienst deinstalliert werden?

Wenn Sie den Dienst komplett deinstallieren möchten, um zum Beispiel eine versehentliche Aktivierung zu verhindern, dann kommt PowerShell ins Spiel. Es gibt zwar keinen direkten Befehl zur Entfernung eines Dienstes, aber die entsprechende CIM-Klasse stellt die Methode „Delete“ zur Verfügung. Beide folgenden Varianten setzen eine PowerShell-Sitzung mit administrativen Rechten voraus.

Zur Entfernung der Telemetry-Dienste können Sie diesen Code verwenden:

```powershell
$telemetryService = Get-CimInstance -ClassName Win32_Service -Filter "Name like 'SQLTELEMETRY%'"

$null = $telemetryService | Invoke-CimMethod -MethodName StopService

$null = $telemetryService | Invoke-CimMethod -MethodName Delete
```

Wenn Sie mit den entsprechenden WMI-Befehlen arbeiten möchten, sieht der Code so aus:

```powershell
$telemetryService = Get-WmiObject -Class Win32_Service -Filter "Name like 'SQLTELEMETRY%'"

$null = $telemetryService | ForEach-Object StopService

$null = $telemetryService | ForEach-Object Delete
```

Beachten Sie dabei: `Get-WmiObject` gibt es nur in der Windows PowerShell 5.1. In PowerShell 7 wurde das Cmdlet entfernt, dort steht ausschließlich der oben gezeigte Weg über die CIM-Befehle zur Verfügung.

Wenn Sie mehr zu den Unterschieden zwischen den CIM- und den WMI-Befehlen erfahren möchten, empfehle ich den Artikel „[Get-CIMInstance Vs Get-WMIObject: What's The Difference?](https://www.commandline.ninja/get-ciminstance-vs-get-wmiobject/)“ von Mike Kanakos.

Sowohl Get-CimInstance als auch Get-WmiObject haben einen Parameter ComputerName, mit dem Sie die Dienste auf anderen Rechnern abrufen können. Damit müssen Sie den PowerShell Code nicht unbedingt auf dem SQL Server selbst ausführen.
