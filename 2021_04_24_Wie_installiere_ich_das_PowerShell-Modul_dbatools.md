# Wie installiere ich das PowerShell-Modul dbatools?

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/installiere-powershell-modul-dbatools

Erschienen: April 2021, geprüft mit Windows Server 2016 und Windows PowerShell 5.1 · Aktualisiert: September 2026


Regelmäßig werden im Kanal "[#dbatools](https://sqlcommunity.slack.com/#dbatools)" des Workspace "[SQL Server Community](https://sqlcommunity.slack.com/)" auf der Plattform [Slack](https://slack.com/intl/de-de/) Fragen nach der richtigen Installation des PowerShell-Moduls [dbatools](https://dbatools.io/) gestellt. Auf diese Frage gibt es verschiedene Antworten, viele davon sind in der [Dokumentation](https://dbatools.io/download/) beschrieben. Ich möchte hier beschreiben, wie ich die automatisierte Installation auf unseren virtuellen Schulungssystemen durchführe.

Wer bisher noch nichts von der Plattform Slack gehört hat oder enttäuscht ist, dass er bei der Verwendung der Links aus dem ersten Satz immer auf einer Anmeldeseite gelandet ist, der verwende bitte einfach die Adresse [aka.ms/sqlslack](http://aka.ms/sqlslack), um automatisch eine Einladung zum Workspace "[SQL Server Community](https://sqlcommunity.slack.com/)" zu erhalten. Die dahinterliegende lange Einladungs-URL nenne ich hier bewusst nicht mehr: Sie enthält einen Einladungstoken des Workspaces, der von Zeit zu Zeit gewechselt wird — die 2021 genannte Adresse ist inzwischen ungültig. Die Kurz-URL zeigt immer auf den aktuellen Einladungslink. Dort kann jeder Fragen zur Verwendung von dbatools stellen, es sind immer langjährige Nutzer und auch Autoren des Moduls anwesend, um Hilfestellung zu geben. Zudem gibt es dort auch Kanäle für allgemeine Fragen zu SQL oder PowerShell.



### Meine Rahmenbedingungen

Wir verwenden für viele Schulungen virtuelle Windows-Server bei einem Cloud-Anbieter, im Jahr 2021 in der Version 2016. Diese werden automatisiert durch den Anbieter zur Verfügung gestellt, sind also mit Standardeinstellungen des Betriebssystems installiert.

Wir haben in der Umgebung einen Proxyserver, über den die Teilnehmer ohne Authentifizierung auf das Internet zugreifen können.

Die Konfiguration aller Maschinen für eine Schulung erfolgt von einem zentralen Server aus per administrativer PowerShell in der Version 5.1.



### Meine Installationsschritte

Ganz grundsätzlich empfehle ich die Installation über die [PowerShell Gallery](https://www.powershellgallery.com/packages/dbatools/) mit dem PowerShell-Befehl `Install-Module -Name dbatools`. So kann das Modul später einfach über `Update-Module -Name dbatools` aktualisiert werden. Allerdings gibt es unter Umständen einige Hürden, auf die ich im Folgenden eingehen werde.

Seit April 2020 ist eine Verbindung zur PowerShell Gallery nur noch mit [TLS](https://de.wikipedia.org/wiki/Transport_Layer_Security) 1.2 oder aktueller möglich; hier die Ankündigung von Microsoft: [PowerShell Gallery TLS Support](https://devblogs.microsoft.com/powershell/powershell-gallery-tls-support/). Bitte dort auch die Kommentare beachten, denn über den Artikel und die Kommentare verteilt finden sich dort die verschiedenen Möglichkeiten, das Problem übergangsweise oder dauerhaft zu lösen. Relevant ist das vor allem auf älteren Systemen wie den hier beschriebenen Windows-Server-2016-Maschinen; auf aktuellen Systemen mit .NET Framework 4.8 erledigen das in der Regel bereits die Standardeinstellungen.

Ich verwende auf unseren Systemen diesen Befehl:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Type DWord -Value 1
```

**Nachtrag (September 2026):** Dieser Befehl setzt den Wert nur im 64-Bit-Zweig der Registrierung. Wird PowerShell als 32-Bit-Prozess gestartet (die `powershell.exe` unterhalb von `SysWOW64`), greift die Einstellung nicht. Microsoft nennt für `SchUseStrongCrypto` ausdrücklich beide Pfade — mit und ohne `Wow6432Node` — und empfiehlt, gleichzeitig `SystemDefaultTlsVersions` auf 1 zu setzen, damit das Betriebssystem die Protokollversion wählt. Wer auf Nummer sicher gehen will, setzt also vier Werte:

```powershell
$paths = 'HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v4.0.30319'
foreach ($path in $paths) {
    Set-ItemProperty -Path $path -Name 'SchUseStrongCrypto' -Type DWord -Value 1
    Set-ItemProperty -Path $path -Name 'SystemDefaultTlsVersions' -Type DWord -Value 1
}
```

Bei der ersten Verwendung von `Install-Module` auf einem System wird folgende Frage gestellt: "NuGet provider is required to continue. [...] Do you want PowerShellGet to install and import the NuGet provider now?". Um die Installation ohne Interaktion durchzuführen, verwende ich daher den folgenden Befehl:

```powershell
$null = Install-PackageProvider -Name Nuget -Proxy 'http://192.168.128.2:3128' -Force
```

Der Wert für den Parameter `-Proxy` muss natürlich angepasst werden, falls kein Proxy benötigt wird kann er entfallen. Der Parameter `-Force` sorgt hier dafür, dass es keine Rückfrage gibt. Die Angabe `$null =` unterdrückt die Ausgabe des Befehls, da ich diese nicht benötige.

Auch jetzt noch käme bei der Verwendung von `Install-Module` eine Rückfrage: "You are installing the modules from an untrusted repository. [...] Are you sure you want to install the modules from 'PSGallery'?". Eine weitere Voraussetzung ist es daher, der PowerShell Gallery als Installationsquelle zu vertrauen. Da der verwendete Befehl zwar einen Parameter zur Übergabe des Proxys anbietet, dieser aber auf meinen Systemen bisher nicht funktioniert, lege ich den Proxy zunächst mit einem eigenen Befehl fest:

```powershell
[System.Net.WebRequest]::DefaultWebProxy = [System.Net.WebProxy]::new('http://192.168.128.2:3128')
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

Anschließend sollte die Installation ohne Rückfrage ablaufen:

```powershell
Install-Module -Name dbatools
```

Für einfaches Copy-Paste hier noch mal in einem Block:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Type DWord -Value 1
$null = Install-PackageProvider -Name Nuget -Proxy 'http://192.168.128.2:3128' -Force
[System.Net.WebRequest]::DefaultWebProxy = [System.Net.WebProxy]::new('http://192.168.128.2:3128')
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module -Name dbatools
```

**Nachtrag (September 2026):** Ab PowerShell 7.4 liegt mit dem Modul Microsoft.PowerShell.PSResourceGet ein Nachfolger von PowerShellGet bei. Dort heißen die Befehle `Install-PSResource` und `Update-PSResource`, das Vertrauen zur PowerShell Gallery wird mit `Set-PSResourceRepository -Name PSGallery -Trusted` gesetzt — und die Einrichtung des NuGet-Providers entfällt ganz. Der hier beschriebene Weg gilt unverändert für Windows PowerShell 5.1, die Umgebung dieses Artikels.

Das sind die Befehle, die bei uns bisher zuverlässig funktionieren und an unsere Umgebung angepasst sind. Wenn Ihre Umgebung andere Voraussetzungen hat, müssen Sie die Befehle entsprechend anpassen. Bei weiteren Fragen kommen Sie doch in den Kanal "[#dbatools](https://sqlcommunity.slack.com/#dbatools)" auf Slack, dort finden wir bestimmt auch für Ihr Problem eine Lösung.

Für die spätere Aktualisierung genügt `Update-Module -Name dbatools`. Dabei bleiben allerdings alle bisherigen Versionen auf dem System liegen. Wie sich die neue Version holen und alle älteren in einem Zug entfernen lassen, habe ich in den dbatools-Discussions auf GitHub gezeigt: [Update dbatools and keeping only the latest version](https://github.com/dataplat/dbatools/discussions/7841).

Nach der erfolgreichen Installation empfehle ich Ihnen dann meinen Artikel [dbatools: Wie fange ich nur an?](2021_04_25_dbatools_-_Wie_fange_ich_nur_an.md) mit ersten Beispielen zur Verwendung von dbatools.

[Zur englischen Version](https://blog.ordix.de/how-do-i-install-the-powershell-module-dbatools)









