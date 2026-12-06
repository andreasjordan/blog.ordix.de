# Mit dem PowerShell Modul dbatools das SQL Server First Responder Kit nutzen

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/mit-dem-powershell-modul-dbatools-das-sql-server-first-responder-kit-nutzen

Erschienen: Dezember 2020, geprüft mit SQL Server 2016 und dbatools 1.x · Aktualisiert: November 2026


Das SQL Server First Responder Kit von Brent Ozar sollte den meisten Datenbank Administratoren bekannt sein, alle anderen schauen bitte [auf der Webseite von Brent Ozar](https://www.brentozar.com/first-aid/) oder [direkt im entsprechenden GitHub Repository](https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit) vorbei.

Das PowerShell Modul dbatools ist vielleicht noch nicht jedem bekannt, insbesondere wenn man bisher keine Berührungspunkte mit PowerShell hatte oder voll und ganz auf das SQL Server Management Studio setzt. Die [Webseite](https://dbatools.io/) war Ende 2020 gerade auf GitHub Pages umgezogen, daher konnte es an der einen oder anderen Stelle noch zu Problemen kommen. Die [Dokumentation](https://docs.dbatools.io/) funktionierte davon unabhängig. Bei allen Fragen rund um dbatools können Sie sich gerne an uns wenden, wir setzen das Modul inzwischen bei einigen Kunden erfolgreich ein.

Heute möchte ich zeigen, wie die Prozedur sp_Blitz aus dem SQL Server First Responder Kit mit dbatools ausgeführt werden kann und welche Vorteile die Verarbeitung der Ergebnisse mit PowerShell haben kann.

Starten wir mit dem Import des Moduls. Auch wenn in den aktuellen PowerShell Versionen alle benötigten Module bei der ersten Verwendung der entsprechenden Kommandos automatisch geladen werden, empfehle ich weiterhin das explizite Laden aller benötigten Module gleich zu Beginn des Skriptes. So steht schon früh fest, ob alle Module erfolgreich geladen werden konnten und es ist später sofort sichtbar, welche Module für den Einsatz des Skriptes benötigt werden.

Anschließend verbinden wir uns mit der zu analysierenden SQL Server Instanz und können die resultierende Verbindung ganz einfach für alle folgenden Aufrufe verwenden. Ich verwende hier die Windows Authentifizierung und gebe daher nur Server- und Instanzname an, aber selbstverständlich ist auch eine Anmeldung mit einem SQL Server Login möglich, zu Details schauen Sie bitte in die [Dokumentation](https://docs.dbatools.io/Connect-DbaInstance). 

```powershell
Import-Module -Name dbatools
$server = Connect-DbaInstance -SqlInstance SRV1\SQL2016
```

Falls Sie das SQL Server First Responder Kit noch nicht installiert haben oder aktualisieren wollen, geht das auch mit dem PowerShell Modul dbatools. Zu weiteren Optionen des Befehls verweise ich wieder auf die [Dokumentation](https://docs.dbatools.io/Install-DbaFirstResponderKit).

```powershell
Install-DbaFirstResponderKit -SqlInstance $server
```

Jetzt kann die Prozedur sp_Blitz ausgeführt werden. Dazu gibt es in dbatools den Befehl [Invoke-DbaQuery](https://docs.dbatools.io/Invoke-DbaQuery). Wir benötigen hier nur die beiden Parameter -SqlInstance und -Query. Was der Parameter -As an der Rückgabe ändert, beschreibe ich im Artikel „[DataRow, DataTable oder PSObject? – Was Invoke-DbaQuery mit dem Parameter -As zurückgibt](https://blog.ordix.de/datarow-datatable-oder-psobject)“. Die Ergebnisse möchte ich nicht einfach ausgeben lassen, sondern in einer Variablen speichern. Das empfehle ich in jedem Fall, denn zum einen sind die Ergebnisse teilweise sehr umfangreich und würden auf dem Bildschirm so nur schlecht dargestellt werden, zum anderen wollen wir die Datenbank nur ein einziges Mal abfragen und dann lokal mit den Ergebnissen weiterarbeiten.
 
```powershell
$spBlitz = Invoke-DbaQuery -SqlInstance $server -Query 'sp_Blitz'
```

Die Variable $spBlitz enthält ein Array von Datenzeilen (genauer: [System.Data.DataRow](https://learn.microsoft.com/de-de/dotnet/api/system.data.datarow)), dessen Inhalt wir uns sehr komfortabel mit [Out-GridView](https://learn.microsoft.com/de-de/powershell/module/microsoft.powershell.utility/out-gridview) ansehen können. Denn dazu wird ein separates Fenster geöffnet und wir können die Daten dort sortieren und filtern. Wer Out-GridView bisher noch nicht kennt, sollte sich den [Blogbeitrag von Frank Zöchling](https://www.frankysweb.de/powershell-out-gridview-fuer-die-darstellung-von-daten/) oder das [YouTube Video von TechSnips](https://www.youtube.com/watch?v=l7DDM4lPUQY&ab_channel=TechSnips) ansehen.

```powershell
$spBlitz | Out-GridView -Title sp_Blitz
```

**Nachtrag (November 2026):** `Out-GridView` gibt es nur unter Windows, und es braucht eine grafische Oberfläche — auf einem Server-Core- oder Nano-Server-System steht der Befehl nicht zur Verfügung. In PowerShell 6 fehlte er ganz, seit PowerShell 7 ist er für Windows wieder dabei. Wer plattformunabhängig oder auf einem Core-System arbeitet, nimmt `Out-ConsoleGridView` aus dem Modul `Microsoft.PowerShell.ConsoleGuiTools`, das dieselbe Tabelle im Terminal darstellt.

Natürlich können wir die Daten auch in eine Datei speichern, um sie für später zu archivieren oder an andere zur weiteren Analyse weiterzuleiten. Als Formate bieten sich CSV oder JSON an, wobei ich JSON empfehle und hier verwenden werde. Denn bei JSON wird unter anderem die Information gespeichert, ob es sich um eine Zahl oder eine Zeichenkette handelt, was zum Beispiel für die Sortierung mit Out-GridView entscheidend ist. Allerdings gilt es dabei zu beachten, dass die Daten aktuell als DataRow vorliegen und neben den eigentlichen Daten noch Metadaten enthalten. Da diese nicht mit im JSON Dokument gespeichert werden sollen, werden diese vor der Umwandlung in JSON entfernt. Dadurch können die Daten auch problemlos in einem Texteditor dargestellt werden.

```powershell
$spBlitz | Select-Object -Property * -ExcludeProperty ItemArray, Table, RowError, RowState, HasErrors | ConvertTo-Json | Set-Content -Path C:\Temp\spBlitz.json
```

Für all diejenigen, die keine langen Zeilen mögen, hier noch einmal etwas anders formatiert:

```powershell
$spBlitz |
    Select-Object -Property * -ExcludeProperty ItemArray, Table, RowError, RowState, HasErrors |
    ConvertTo-Json |
    Set-Content -Path C:\Temp\spBlitz.json
```

Diese Datei kann jetzt zum Beispiel an einen mit der Analyse beauftragten Dienstleister weitergeleitet werden, der diese Datei wieder einlesen kann. Der Parameter -Raw ist hier wichtig, damit die ganze Datei zunächst komplett eingelesen wird und erst dann von JSON in die PowerShell Objektstruktur konvertiert wird.

```powershell
$spBlitzAusDatei = Get-Content -Path C:\Temp\spBlitz.json -Raw | ConvertFrom-Json
$spBlitzAusDatei | Out-GridView -Title 'sp_Blitz (aus der Datei)'
```

Wie sich die Ergebnisse von sp_Blitz stattdessen im Markdown-Format ausgeben lassen — und warum das Vor- und Nachteile hat — beschreibe ich im Artikel „[Ergebnisse von sp_Blitz im Markdown Format](https://blog.ordix.de/ergebnisse-von-sp-blitz-im-markdown-format)“.

Wenn Sie die Befehle jetzt bei sich ausgeführt haben und tatsächlich Fragen zu den Ergebnissen von sp_Blitz haben, dann sprechen Sie uns an.

[Zur englischen Version](https://blog.ordix.de/sql-server-first-responder-kit-powershell-module-dbatools)
