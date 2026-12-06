# Kurz und gut – Episode #25 PowerShell Remoting: Regionaleinstellungen richtig konfigurieren

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/kurz-und-gut-episode-25

Erschienen: Januar 2026, geprüft mit Windows PowerShell 5.1 · Aktualisiert: November 2026

Ich arbeite auf einem Windows-System mit deutschen Einstellungen, meine Laborsysteme nutzen vielfach englische Einstellungen. Das kann zu Problemen führen, die aber mit einem einzigen Befehl behoben werden können.

## Der Hintergrund

Beim Aufbau der Remoting-Session mit `New-PSSession` werden verschiedene Einstellungen des Quellsystems für die Verbindung übernommen, so auch die Regionaleinstellungen. Der Begriff „Region“ wird vor allem in der Benutzeroberfläche verwendet, technisch wird in den entsprechenden .NET-Klassen der Begriff „Kultur“ (also englisch „Culture“) verwendet.

Die hier relevante Einstellung ist:

`[System.Threading.Thread]::CurrentThread.CurrentUICulture`

Laut Dokumentation werden damit „kulturabhängige Ressourcen zur Laufzeit“ gesucht. Dabei geht es zum Beispiel um lokalisierte Informationen wie Benutzerausgaben bei PowerShell-Befehlen. Ist nun auf einem System, das nur die englischen Regionaleinstellungen („en-US“) kennt, diese Einstellung auf „deutsch“ („de-DE“) gesetzt, können die entsprechenden Ressourcen nicht gefunden werden.

## Mein Fall

In meinem konkreten Fall — eine Remoting-Session in die Windows PowerShell 5.1 des Zielsystems — war das PowerShell-Modul „Microsoft.PowerShell.Archive“ betroffen. Der in einem Skript enthaltene Befehl `Expand-Archive` brach mit folgender Meldung ab:

`The module 'Microsoft.PowerShell.Archive' could not be loaded`

Der Fehler trat nur bei der Nutzung von PowerShell Remoting auf und war auf dem System direkt (also per RDP angemeldet) nicht reproduzierbar.

Beim expliziten Import des Moduls innerhalb der PowerShell-Session war dann die Fehlermeldung aussagekräftiger:

`Import-LocalizedData: Cannot find the Windows PowerShell data file 'ArchiveResources.psd1' in directory 'C:\Windows\system32\WindowsPowerShell\v1.0\Modules\Microsoft.PowerShell.Archive\de-DE\'`

![Abbildung, die die Fehlermeldung zeigt](https://blog.ordix.de/images/easyblog_articles/1414/b2ap3_large_Abbildung-Mein-Fall-Fehlermeldung.jpg)

## Die Lösung

Ist man erstmal auf der richtigen Spur, dann hilft auch „das Internet“ weiter und so bin ich auf verschiedene Quellen mit weiteren Informationen und Lösungsvorschlägen gestoßen. Die [offizielle Dokumentation](https://learn.microsoft.com/de-de/dotnet/api/system.globalization.cultureinfo) lieferte zusätzliche Informationen.

In meinem konkreten Fall musste nur direkt nach dem Aufbau der Verbindung die bereits eingangs erwähnte Einstellung auf „en-US“ gesetzt werden:

`[System.Threading.Thread]::CurrentThread.CurrentUICulture = 'en-US'`

**Nachtrag von November 2026:** Diese Zuweisung gilt nur innerhalb des `Invoke-Command`-Aufrufs, in dem sie steht. Beim Start jeder Pipeline setzt der Runspace die Kultur aus der Sitzungskonfiguration neu — und zwar auch dann, wenn derselbe Thread wiederverwendet wird. Wer sie einmal direkt nach dem Verbindungsaufbau absetzt und die eigentliche Arbeit danach in weiteren Aufrufen erledigt, hat den Fehler beim nächsten Aufruf also wieder. Die Zuweisung gehört deshalb in jeden Scriptblock, in dem ein betroffenes Modul geladen wird, und dort vor das `Import-Module`.

## Der Weg über die Session-Optionen

Wer die Session ohnehin selbst aufbaut, kann die Kultur auch gleich beim Verbindungsaufbau festlegen, statt sie hinterher zu korrigieren. `New-PSSession` nimmt dafür ein Optionsobjekt entgegen:

`New-PSSession -ComputerName SRV1 -SessionOption (New-PSSessionOption -UICulture en-US)`

Der Parameter `-UICulture` steuert genau die oben beschriebene Einstellung, der ebenfalls vorhandene Parameter `-Culture` die Formatierung von Datums- und Zahlenwerten. Wird keiner von beiden angegeben, gilt in der Session die beim Verbindungsaufbau übernommene Kultur — und damit der eingangs beschriebene Fall.

Dieser Weg ist der robustere und inzwischen auch mein empfohlener. Die Einstellung gilt für alle Aufrufe gegen diese Session, muss also nicht in jedem Scriptblock wiederholt werden, und sie greift schon beim Verbindungsaufbau — der Remote-Code selbst bleibt unverändert. `-Culture` ist dafür übrigens kein Ersatz: Wird nur `-Culture en-US` gesetzt, bleibt die UI-Kultur die des Quellsystems und der Fehler tritt weiterhin auf.

Weitere kurze Beiträge aus dieser Reihe: [Fortschrittsanzeige in PowerShell](https://blog.ordix.de/kurz-und-gut-episode-22) und [Graceful Shutdown von PowerShell Containern](https://blog.ordix.de/kurz-und-gut-episode-23).
