# PowerShell Skripte als SYSTEM ausführen

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/powershell-skripte-als-system-ausfuehren

Erschienen: August 2023, geprüft mit Windows PowerShell 5.1 · Aktualisiert: November 2026

Es gibt immer wieder Situationen, in denen PowerShell-Skripte als lokales System (NT AUTHORITY\SYSTEM) ausgeführt werden müssen. Bei einem unserer Kunden wollten wir auf diese Weise ein Kennwort von Export-Clixml mit dem Schlüssel des lokalen Systems verschlüsselt speichern lassen, damit ein anderer Prozess dieses mit Import-Clixml wieder entschlüsseln und nutzen kann.

## Welche Möglichkeiten gibt es?

Im Internet gibt es dazu einige Quellen, die grundsätzlich zwei Möglichkeiten beschreiben: Zum einen das Programm [PsExec.exe](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec), zum anderen die Windows-Aufgabenplanung. Bei letzterer wird allerdings nur die Nutzung der grafischen Oberfläche gezeigt. Dabei kann auch PowerShell genutzt werden, um eine Aufgabe anzulegen und auszuführen.

## Welchen Code wollen wir ausführen?

Hier zunächst der PowerShell-Code, der als lokales System ausgeführt werden soll:

```powershell
[CmdletBinding()]
Param(
    [Parameter(Mandatory = $true)][string]$UserName,
    [Parameter(Mandatory = $true)][string]$PasswordFile,
    [string]$Path = "$env:LOCALAPPDATA\Credential.xml"
)
try {
    $password = [System.IO.File]::ReadAllText($PasswordFile, [System.Text.Encoding]::UTF8)
    $secureString = ConvertTo-SecureString -String $password -AsPlainText -Force
    $credential = [PSCredential]::new($UserName, $secureString)
    $credential | Export-Clixml -Path $Path
} finally {
    if (Test-Path -Path $PasswordFile) {
        $length = (Get-Item -Path $PasswordFile).Length
        [System.IO.File]::WriteAllBytes($PasswordFile, (New-Object byte[] $length))
        Remove-Item -Path $PasswordFile -Force
    }
}
```

Das Skript übernimmt den Benutzernamen im Klartext, das Kennwort dagegen nicht: Es bekommt nur den Pfad zu einer Datei, aus der es das Kennwort liest. Warum das wichtig ist, steht weiter unten im Abschnitt „Warum der Umweg über die Datei?“. Der „finally“-Block überschreibt diese Datei anschließend mit Nullbytes und löscht sie – auch dann, wenn der Export dazwischen fehlschlägt. Optional kann der Speicherort für die zu erstellende Datei angegeben werden. Ich verwende dafür meist die Umgebungsvariable LOCALAPPDATA, die für das lokale System auf „C:\Windows\system32\config\systemprofile\AppData\Local“ gesetzt ist.

Das Skript ist bei mir als „C:\tmp\ExportCredential.ps1“ gespeichert, dieser Pfad wird im folgenden Code benötigt.

## Wie erstellen wir mit PowerShell eine Aufgabe?

Der folgende Code muss nicht unbedingt als Skript gespeichert werden und kann einfach über die PowerShell ISE angepasst und ausgeführt werden. Wichtig ist lediglich, dass es sich um eine administrative PowerShell-Sitzung handelt.

Zunächst der fachliche Teil, der vom Benutzer das zu verschlüsselnde Kennwort abfragt, es in eine Datei mit eingeschränkten Zugriffsrechten schreibt und die Argumente für die Ausführung von PowerShell zusammensetzt:

```powershell
$scriptFile = 'C:\tmp\ExportCredential.ps1'
$credential = Get-Credential -Message 'Enter credential to be exported as SYSTEM'

# Kennwortdatei: erst leer anlegen, Zugriff auf SYSTEM und Administratoren beschränken, dann füllen
$passwordFile = Join-Path $env:ProgramData ("ExportCredential_{0}.tmp" -f [guid]::NewGuid())
New-Item -ItemType File -Path $passwordFile -Force | Out-Null
$acl = Get-Acl -Path $passwordFile
$acl.SetAccessRuleProtection($true, $false)
foreach ($ace in @($acl.Access)) { $null = $acl.RemoveAccessRule($ace) }
$acl.AddAccessRule((New-Object System.Security.AccessControl.FileSystemAccessRule("NT AUTHORITY\SYSTEM", "FullControl", "Allow")))
$acl.AddAccessRule((New-Object System.Security.AccessControl.FileSystemAccessRule("BUILTIN\Administrators", "FullControl", "Allow")))
Set-Acl -Path $passwordFile -AclObject $acl
[System.IO.File]::WriteAllText($passwordFile, $credential.GetNetworkCredential().Password, (New-Object System.Text.UTF8Encoding($false)))

# Die Aufgabe bekommt nur den Pfad, nie das Kennwort
$actionArgument = "-NoProfile -ExecutionPolicy Bypass -File `"$scriptFile`" -UserName `"$($credential.UserName)`" -PasswordFile `"$passwordFile`""
```

Die Reihenfolge ist hier wichtig: Die Datei wird erst leer angelegt und mit den Zugriffsrechten versehen, bevor das Kennwort hineingeschrieben wird. Wer zuerst schreibt und danach die Rechte setzt, hat die Datei für einen Moment mit den geerbten Rechten des Ordners liegen.

Anschließend kann die Aufgabe erstellt und ausgeführt werden:

```powershell
$action = New-ScheduledTaskAction -Execute powershell -Argument $actionArgument
$principal = New-ScheduledTaskPrincipal -UserId SYSTEM
$task = New-ScheduledTask -Action $action -Principal $principal
$regTask = $task | Register-ScheduledTask ExportCredential

$startTime = [datetime]::Now.AddSeconds(-1)
$regTask | Start-ScheduledTask
do {
    Start-Sleep -Milliseconds 200
    $info = Get-ScheduledTaskInfo -TaskName ExportCredential
} while ((Get-ScheduledTask -TaskName ExportCredential).State -ne 'Ready' -or $info.LastRunTime -lt $startTime)
if ($info.LastTaskResult -ne 0) { Write-Warning "Aufgabe endete mit $($info.LastTaskResult)" }
$regTask | Unregister-ScheduledTask -Confirm:$false
```

Da die Aufgabe im Anschluss direkt wieder gelöscht wird, ist sie nur sehr kurz auf dem System vorhanden. Damit ist diese Variante auch aus Sicherheitsgründen der Nutzung der grafischen Oberfläche vorzuziehen.

## Warum der Umweg über die Datei?

Bis November 2026 stand an dieser Stelle ein Codebeispiel, das das Kennwort direkt als Kommandozeilenargument an die Aufgabe übergeben hat. Das hat zwei Probleme, die beide erst im Betrieb auffallen.

Erstens steht das Kennwort damit in der Kommandozeile des gestarteten PowerShell-Prozesses. Ist auf dem System die Gruppenrichtlinie „Befehlszeile in Ereignisse der Prozesserstellung einbeziehen“ aktiv – in vielen Unternehmen ist sie das –, dann landet es im Klartext im Sicherheitsprotokoll (Ereignis 4688) und damit häufig auch in der zentralen Protokollsammlung. Microsoft weist in der Dokumentation zu dieser Richtlinie ausdrücklich darauf hin. Ein Kennwort, das eigentlich nur das lokale System lesen können soll, liegt dann monatelang an einer Stelle, die deutlich mehr Leute lesen dürfen. Mit dem Weg über die Datei steht in Ereignis 4688 nur noch der Pfad.

Zweitens trennt PowerShell die Argumente an Leerzeichen. Bei der alten Fassung kam ein Kennwort mit einem Leerzeichen nur bis zum ersten Leerzeichen als „-Password“ im Skript an, der Rest rutschte auf den positionsgebundenen Parameter „-Path“: Das Skript legte die Datei also mit falschem Kennwort an falscher Stelle an, ohne einen Fehler zu melden. Bei zwei Leerzeichen entstand gar keine Datei mehr – und weil die Aufgabe sofort wieder gelöscht wurde, hat das niemand gesehen. Anführungszeichen allein lösen das nicht, denn ein Kennwort, das selbst ein Anführungszeichen enthält, bricht auch daraus wieder aus. Über die Datei kommen alle Sonderzeichen unverändert an.

Die Kennwortdatei existiert dabei nur ein bis drei Sekunden, sie ist auf SYSTEM und Administratoren beschränkt, und das als lokales System laufende Skript überschreibt sie vor dem Löschen. Wenn die Aufgabe gar nicht erst startet, bleibt sie allerdings liegen – für den produktiven Einsatz gehört deshalb ein „try“/„finally“ um den ganzen Block, das die Datei auf jeden Fall wieder entfernt. Ganz ohne Datei geht es über eine Named Pipe, über die der Aufrufer das Kennwort an die Aufgabe übergibt: mehr Code und ein zusätzlicher Timeout-Pfad, dafür berührt das Kennwort nie den Datenträger.

## Warum der Code auf das Ende der Aufgabe wartet

`Start-ScheduledTask` kehrt sofort zurück und wartet nicht auf das Ende der Aufgabe. Die alte Fassung hat direkt danach `Unregister-ScheduledTask` aufgerufen – auf einem schnellen System geht das gut, auf einem ausgelasteten Server nicht unbedingt. Vor allem aber sah niemand, ob das Skript überhaupt erfolgreich war.

Die Schleife prüft deshalb zwei Dinge: dass der Status wieder auf „Ready“ steht und dass „LastRunTime“ hinter dem Startzeitpunkt liegt. Das zweite ist nötig, weil eine noch nie ausgeführte Aufgabe ein „LastTaskResult“ von 267011 und eine „LastRunTime“ aus dem Jahr 1999 meldet. Danach enthält „LastTaskResult“ den Rückgabewert des Skripts – bei einem Fehler also einen Wert ungleich null, den der Code als Warnung ausgibt.

## Bonus: Wie sind die Umgebungsvariablen des lokalen Systems gesetzt?

Wollen Sie nur sehr wenig PowerShell-Code ausführen, also zum Beispiel nur die Werte aller Umgebungsvariablen des lokalen Systems in eine Datei exportieren, dann setzen Sie den Wert der Variablen $actionArgument doch so und erstellen damit die Aufgabe:

`$actionArgument = '-Command "& { gci Env: | tee C:\tmp\env_system.txt }"'`

## Fazit

Mit wenigen Zeilen PowerShell kann der Windows-Aufgabenplaner so gesteuert werden, dass kurzfristig eine Aufgabe angelegt und ausgeführt wird. Damit lassen sich Skripte ganz unkompliziert als lokales System ausführen.

Wenn es Ihnen darum geht, ein Dienstkonto ganz ohne verwaltetes Kennwort zu betreiben, führt ein anderer Weg schneller zum Ziel: „[Ich will das Kennwort gar nicht wissen – Nutzung von gruppenverwalteten Dienstkonten für Microsoft SQL Server](https://blog.ordix.de/nutzung-gruppenverwaltete-dienstkonten-microsoft-sql-server)“.
