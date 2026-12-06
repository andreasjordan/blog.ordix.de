# Und plötzlich startet der SQL Server nicht mehr – Was beim Einsatz von Zertifikaten zu beachten ist

Autor: Andreas Jordan (anj@ordix.de)

Veröffentlicht unter: https://blog.ordix.de/was-beim-einsatz-von-zertifikaten-zu-beachten-ist-sql-server

Erschienen: Februar 2026, geprüft mit SQL Server 2025 und Windows PowerShell 5.1 · Aktualisiert: November 2026

Ein Neustart des SQL Servers – und plötzlich startet der Dienst nicht mehr. Der Grund ist oft unscheinbar, aber folgenschwer: Das konfigurierte Zertifikat wurde entfernt.

Gerade in Umgebungen, in denen Zertifikate zentral durch das Infrastruktur‑Team erneuert werden, kann der SQL Server sein Zertifikat „verlieren“ – und fällt dann beim nächsten Neustart aus.

In diesem Beitrag zeige ich, warum das passiert, wie der SQL Server Zertifikate beim Start prüft und wie ihr mit PowerShell sicherstellt, dass eure Instanzen immer korrekt konfiguriert bleiben.

## Die Grundlagen: Transportverschlüsselung

Die Transportverschlüsselung schützt alle zwischen SQL Server und Client übertragenen Daten vor Mitlesen und Manipulation. Der Microsoft SQL Server nutzt dafür TLS (Transport Layer Security).

TLS erfordert ein digitales Zertifikat auf dem SQL Server. Dieses dient sowohl zur Verschlüsselung als auch zur Serverauthentifizierung gegenüber dem Client. Damit der SQL Server direkt nach der Installation betriebsbereit ist, erzeugt er beim Start automatisch ein selbstsigniertes Zertifikat.

Nachteil dieses Zertifikats: Die Authentizität des Servers kann nicht überprüft werden, Man-in-the-Middle-Angriffe sind damit möglich. Um deutlicher vor dieser Situation zu warnen, hat Microsoft den Standard in seinen Client-Bibliotheken verändert: Seit dem OLE DB Driver 19 und Microsoft.Data.SqlClient 4.0 ist die Verbindungsoption „Encrypt“ standardmäßig aktiviert. Seitdem muss nun bei der Verbindung zu einem solchen Server immer die Option „TrustServerCertificate“ gesetzt werden, im SQL Server Management Studio das Häkchen bei „Serverzertifikat vertrauen“.

## Best Practice: Einrichtung eines offiziellen Zertifikates

Für produktive Umgebungen sollten CA‑signierte Zertifikate verwendet werden, die von einer Unternehmens-PKI (Public Key Infrastructure) oder einer öffentlichen CA (Certificate Authority) ausgestellt wurden. Warum das inzwischen mehr als eine Empfehlung ist, habe ich im Artikel [Version 2.1.0 der dbatools](https://blog.ordix.de/version-2-1-0-der-dbatools-ein-update-mit-hindernissen) beschrieben: Die Client-Bibliotheken von Microsoft verlangen seit ihrer Version 19 standardmäßig eine verschlüsselte Verbindung und ein Zertifikat aus vertrauenswürdiger Quelle.

Wie genau diese Zertifikate beantragt und eingerichtet werden, darauf gehe ich in einem zukünftigen Beitrag ein. Hier will ich nur die Situation beim Kunden beschreiben, die bei euch vielleicht ganz ähnlich ist. Es gibt ein Infrastruktur-Team, das sich um die Windows Server und auch die Zertifikate kümmert. Dieses aktualisiert die Zertifikate regelmäßig auf allen Servern.

Und genau hier lag beim Kunden das (Kommunikations-)Problem: Dem Infrastruktur-Team war nicht bewusst, dass das Zertifikat auch vom SQL Server verwendet wird. Denn das Zertifikat liegt immer im Zertifikatsspeicher des Computers und wird in der Konfiguration des SQL Server nur über den Fingerabdruck (englisch „thumbprint“) referenziert. Dies ist ein kryptografischer Hash, der über den gesamten Inhalt des Zertifikats berechnet wird. Er wird meist als 40 Zeichen lange Zeichenkette dargestellt.

## Auf der Suche nach dem Zertifikat

Beim Start schaut der SQL Server in die Eigenschaft „Certificate“ des folgenden Registrierungsschlüssels:

HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\<Instanz-ID, beispielsweise „MSSQL17.MSSQLSERVER“>\MSSQLServer\SuperSocketNetLib

Ist die Eigenschaft gefüllt, so interpretiert er die Zeichenkette als Fingerabdruck und sucht das entsprechende Zertifikat. Ist die Eigenschaft leer, greift eine Rangfolge: Der SQL Server sucht sich dann selbst ein passendes Zertifikat im Speicher des Computers – Antragsteller passend zum vollqualifizierten Namen des Rechners, Serverauthentifizierung als Verwendungszweck, privater Schlüssel für das Dienstkonto lesbar – und erstellt nur dann ein selbstsigniertes, wenn er keines findet. Ein leerer Registrierungswert bedeutet also nicht „es ist kein Zertifikat im Einsatz“, sondern „der SQL Server sucht sich selbst eines aus“. Laut Dokumentation gilt das auch dann, wenn das Zertifikat im Konfigurations-Manager gar nicht ausgewählt ist.

Wird das Zertifikat nicht gefunden, so wird der Start abgebrochen und die folgende Fehlermeldung in die Datei ERRORLOG geschrieben:

```
Error: 33555, Severity: 16, State: 1.
Unable to find the user-specified certificate [Cert Hash(sha1) "5BEE839A431C00DC46C6CEDB05CCECEFDDD85D55"] in the certificate store of the local computer. Please verify that certificate exists.
Error: 26014, Severity: 16, State: 1.
Unable to load user-specified certificate [Cert Hash(sha1) "5BEE839A431C00DC46C6CEDB05CCECEFDDD85D55"]. The server will not accept a connection. You should verify that the certificate is correctly installed. See "Configuring Certificate for Use by SSL" in Books Online.
Error: 17182, Severity: 16, State: 1.
TDSSNIClient initialization failed with error 0x80092004, status code 0x80. Reason: Unable to initialize SSL support. Cannot find object or property. . For more information, see https://go.microsoft.com/fwlink/?linkid=2322222.
Error: 17182, Severity: 16, State: 1.
TDSSNIClient initialization failed with error 0x80092004, status code 0x1. Reason: Initialization failed with an infrastructure error. Check for previous errors. Cannot find object or property. . For more information, see https://go.microsoft.com/fwlink/?linkid=2322222.
Error: 17826, Severity: 18, State: 3.
Could not start the network library because of an internal error in the network library. To determine the cause, review the errors immediately preceding this one in the error log. For more information, see https://go.microsoft.com/fwlink/?linkid=2322072.
Error: 17120, Severity: 16, State: 1.
SQL Server could not spawn FRunCommunicationsManager thread. Check the SQL Server error log and the operating system error log for information about possible related problems. For more information, see https://go.microsoft.com/fwlink/?linkid=2322142.
```

Findet der SQL Server das Zertifikat, darf das Dienstkonto aber den privaten Schlüssel nicht lesen, lautet nur die erste Meldung anders:

```
Error: 33565, Severity: 16, State: 1.
Found the certificate [Cert Hash(sha1) "…"] in the local computer store but the SQL Server service account does not have access to it.
```

Alles danach ist identisch, auch der Code 0x80092004. Die Ursache steht also nur in dieser ersten Zeile. Ein abgelaufenes Zertifikat hält den Start dagegen nicht auf: Der SQL Server lädt es ohne Warnung, und erst ein Client, der das Zertifikat prüft, lehnt die Verbindung ab („The received certificate has expired.“).

Diese Prüfungen werden nur beim Start vorgenommen, daher läuft der SQL Server auch nach der Entfernung des Zertifikates weiter. Die Falle schnappt also erst beim Neustart zu.

## Regelmäßige Kontrolle: Ist alles korrekt konfiguriert?

Um sicherzugehen, dass alle SQL Server korrekt konfiguriert sind, haben wir beim Kunden ein PowerShell-Skript implementiert, das regelmäßig ausgeführt wird und den aktuellen Status zentral ablegt.

Für diesen Beitrag habe ich den Code auf das Notwendigste gekürzt:

```powershell
function Get-PrivateKeyFile {
    Param([Parameter(Mandatory = $true)]$Certificate)
    $rsa = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($Certificate)
    if (-not $rsa) { return }
    $uniqueName = if ($rsa -is [System.Security.Cryptography.RSACng]) { $rsa.Key.UniqueName } else { $rsa.CspKeyContainerInfo.UniqueKeyContainerName }
    foreach ($folder in "$env:ProgramData\Microsoft\Crypto\Keys", "$env:ProgramData\Microsoft\Crypto\RSA\MachineKeys") {
        $file = Join-Path -Path $folder -ChildPath $uniqueName
        if (Test-Path -Path $file) { return $file }
    }
}

$registryKey = @(Get-Item -Path "HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\MSSQL??.MSSQLSERVER\MSSQLServer\SuperSocketNetLib")
if ($registryKey.Count -ne 1) { throw "Es wurde nicht genau eine Standardinstanz gefunden, sondern $($registryKey.Count)." }
$currentThumbprint = (Get-ItemProperty -LiteralPath $registryKey[0].PSPath -Name Certificate).Certificate
$currentCertificate = if ($currentThumbprint) { Get-ChildItem -Path "Cert:\LocalMachine\My\$currentThumbprint" -ErrorAction SilentlyContinue }
$currentKeyFile = if ($currentCertificate) { Get-PrivateKeyFile -Certificate $currentCertificate }
$currentServiceAccess = if ($currentKeyFile) { (Get-Acl -Path $currentKeyFile).Access | Where-Object { $_.IdentityReference -eq 'NT SERVICE\MSSQLSERVER' } }

[PSCustomObject]@{
    IsCertificateConfigured = if ($currentThumbprint) { $true } else { $false }
    IsCertificatePresent    = if ($currentCertificate) { $true } else { $false }
    IsCertificateValid      = if ($currentCertificate.NotAfter -gt (Get-Date)) { $true } else { $false }
    IsCertificateAccessible = if ($currentServiceAccess) { $true } else { $false }
    CertificateValidDays    = if ($currentCertificate.NotAfter -gt (Get-Date)) { ($currentCertificate.NotAfter - (Get-Date)).days } else { $null }
    Thumbprint              = $currentThumbprint
    Certificate             = $currentCertificate
}
```

Die Funktion `Get-PrivateKeyFile` steht am Anfang, weil der Weg über `$certificate.PrivateKey.CspKeyContainerInfo` nicht mehr trägt: Bei Zertifikaten mit einem CNG-Schlüssel – und so stellt eine moderne Unternehmens-PKI sie in der Regel aus – liefert `PrivateKey` unter Windows PowerShell 5.1 schlicht `$null`, obwohl der Schlüssel vorhanden ist. Der Zugriff darauf läuft dann still ins Leere und meldet „kein Zugriff“, wo in Wirklichkeit alles korrekt ist. Unter PowerShell 7 gilt das sogar für jedes Zertifikat, weil dort auch CSP-Schlüssel als `RSACng` zurückkommen. `GetRSAPrivateKey` funktioniert dagegen in beiden Editionen und für beide Schlüsselarten. Auch der Ablageort unterscheidet sich: CNG-Schlüssel liegen unter „%ProgramData%\Microsoft\Crypto\Keys“, die klassischen CSP-Schlüssel unter „%ProgramData%\Microsoft\Crypto\RSA\MachineKeys“ – deshalb prüft die Funktion beide Ordner.

Ihr könnt den Code gerne bei euch verwenden, vor einem regelmäßigen produktiven Einsatz solltet ihr ihn aber an eure Umgebung anpassen bzw. erweitern.

## Regelmäßige Aktualisierung: Einrichtung eines neuen Zertifikates

Hat das Infrastruktur-Team ein neues Zertifikat eingerichtet, so sind folgende Schritte auszuführen:

- Ermittlung des neuen Zertifikates
- Evtl.: Prüfung, ob das Zertifikat geeignet ist
- Einrichtung von Leserechten auf den privaten Schlüssel
- Einrichtung des Zertifikates in der Registrierung des SQL Servers

Auf die Details des zweiten Schrittes werde ich in einem zukünftigen Beitrag eingehen. Wie beim Kunden gehen wir hier davon aus, dass das Infrastruktur-Team korrekt arbeitet und immer genau ein geeignetes Zertifikat einrichtet.

Die benötigten Leserechte können sowohl an das zum Start des Dienstes verwendete Konto als auch an das virtuelle Konto des Dienstes selbst vergeben werden. Wie auch beim Thema „Instant File Initialization“ ([siehe hier](https://blog.ordix.de/instant-file-initialization-microsoft-sql-server-einrichten-und-pruefen)) empfehlen wir, immer das virtuelle Konto des Dienstes selbst zu berechtigen. Damit bleiben die Rechte auch dann erhalten, wenn der SQL Server später beispielsweise mit einem gruppenverwalteten Dienstkonto ([siehe hier](https://blog.ordix.de/nutzung-gruppenverwaltete-dienstkonten-microsoft-sql-server)) genutzt wird.

Auch hier habe ich für diesen Beitrag den Code auf das Notwendigste gekürzt:

```powershell
function Get-PrivateKeyFile {
    Param([Parameter(Mandatory = $true)]$Certificate)
    $rsa = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($Certificate)
    if (-not $rsa) { return }
    $uniqueName = if ($rsa -is [System.Security.Cryptography.RSACng]) { $rsa.Key.UniqueName } else { $rsa.CspKeyContainerInfo.UniqueKeyContainerName }
    foreach ($folder in "$env:ProgramData\Microsoft\Crypto\Keys", "$env:ProgramData\Microsoft\Crypto\RSA\MachineKeys") {
        $file = Join-Path -Path $folder -ChildPath $uniqueName
        if (Test-Path -Path $file) { return $file }
    }
}

$registryKey = @(Get-Item -Path "HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\MSSQL??.MSSQLSERVER\MSSQLServer\SuperSocketNetLib")
if ($registryKey.Count -ne 1) { throw "Es wurde nicht genau eine Standardinstanz gefunden, sondern $($registryKey.Count)." }
$registryPath = $registryKey[0].PSPath
$currentThumbprint = (Get-ItemProperty -LiteralPath $registryPath -Name Certificate).Certificate
$currentCertificate = if ($currentThumbprint) { Get-ChildItem -Path "Cert:\LocalMachine\My\$currentThumbprint" -ErrorAction SilentlyContinue }
$currentKeyFile = if ($currentCertificate) { Get-PrivateKeyFile -Certificate $currentCertificate }
$currentServiceAccess = if ($currentKeyFile) { (Get-Acl -Path $currentKeyFile).Access | Where-Object { $_.IdentityReference -eq 'NT SERVICE\MSSQLSERVER' } }
if ($currentServiceAccess) {
    [PSCustomObject]@{
        IsCertificateConfigured = if ($currentThumbprint) { $true } else { $false }
        IsCertificatePresent    = if ($currentCertificate) { $true } else { $false }
        IsCertificateValid      = if ($currentCertificate.NotAfter -gt (Get-Date)) { $true } else { $false }
        IsCertificateAccessible = if ($currentServiceAccess) { $true } else { $false }
        CertificateValidDays    = if ($currentCertificate.NotAfter -gt (Get-Date)) { ($currentCertificate.NotAfter - (Get-Date)).Days } else { $null }
        Thumbprint              = $currentThumbprint
        Certificate             = $currentCertificate
        Changed                 = $false
        Failed                  = $false
        Message                 = $null
    }
} else {
    $message = $null
    $newCertificate = Get-ChildItem -Path Cert:\LocalMachine\My\ | Where-Object { $_.Subject -like "CN=$(hostname).*" -and $_.NotAfter -gt (Get-Date).AddDays(30) }
    if (-not $newCertificate) {
        $message = "No suitable certificate found"
    } elseif ($newCertificate.Count -gt 1) {
        $message = "More than one suitable certificate found"
    } elseif (-not $newCertificate.HasPrivateKey) {
        $message = "Certificate has no private key"
    } else {
        try {
            $newCertificateAclPath = Get-PrivateKeyFile -Certificate $newCertificate
            if (-not $newCertificateAclPath) { throw "Private key file not found" }
            $newCertificateAcl = Get-Acl -Path $newCertificateAclPath
            $currentServiceAccess = $newCertificateAcl.Access | Where-Object { $_.IdentityReference -eq 'NT SERVICE\MSSQLSERVER' }
            if (-not $currentServiceAccess) {
                $accessRule = [System.Security.AccessControl.FileSystemAccessRule]::new('NT SERVICE\MSSQLSERVER', 'Read', 'Allow')
                $newCertificateAcl.AddAccessRule($accessRule)
                Set-Acl -Path $newCertificateAclPath -AclObject $newCertificateAcl
            }
            $newThumbprint = $newCertificate.Thumbprint.ToLowerInvariant()
            Set-ItemProperty -LiteralPath $registryPath -Name Certificate -Value $newThumbprint
        } catch {
            $message = "Failure: $_"
        }
    }
    if ($message) {
        [PSCustomObject]@{
            IsCertificateConfigured = if ($currentThumbprint) { $true } else { $false }
            IsCertificatePresent    = if ($currentCertificate) { $true } else { $false }
            IsCertificateValid      = if ($currentCertificate.NotAfter -gt (Get-Date)) { $true } else { $false }
            IsCertificateAccessible = if ($currentServiceAccess) { $true } else { $false }
            CertificateValidDays    = if ($currentCertificate.NotAfter -gt (Get-Date)) { ($currentCertificate.NotAfter - (Get-Date)).Days } else { $null }
            Thumbprint              = $currentThumbprint
            Certificate             = $currentCertificate
            Changed                 = $false
            Failed                  = $true
            Message                 = $message
        }
    } else {
        [PSCustomObject]@{
            IsCertificateConfigured = $true
            IsCertificatePresent    = $true
            IsCertificateValid      = $true
            IsCertificateAccessible = $true
            CertificateValidDays    = ($newCertificate.NotAfter - (Get-Date)).Days
            Thumbprint              = $newThumbprint
            Certificate             = $newCertificate
            Changed                 = $true
            Failed                  = $false
            Message                 = $null
        }
    }
}
```

Zwei Details in diesem Code sind leicht zu übersehen. Zum einen wird der Registrierungspfad einmal mit `Get-Item` aufgelöst und danach nur noch mit `-LiteralPath` verwendet: `Set-ItemProperty -Path` würde den Platzhalter `MSSQL??` erneut auflösen und im Zweifel in **alle** Treffer schreiben – beim Lesen ist der Platzhalter bequem, beim Schreiben nicht. Zum anderen wird der Fingerabdruck mit `ToLowerInvariant` in Kleinbuchstaben umgewandelt. Der Dienst startet zwar in beiden Schreibweisen, aber vor SQL Server 2022 CU22 und SQL Server 2025 zeigt der Konfigurations-Manager ein über die Registrierung eingetragenes Zertifikat nur dann an, wenn die Groß- und Kleinschreibung exakt übereinstimmt – und der Konfigurations-Manager selbst schreibt Kleinbuchstaben.

Beachtet beim Einsatz dieses Codes in eurer Umgebung bitte, dass hier nicht alle Fälle abgedeckt sind. So sind beispielsweise benannte Instanzen und Failover-Cluster-Instanzen nicht berücksichtigt. Das Muster „MSSQL??.MSSQLSERVER“ trifft ausschließlich die Standardinstanz und übergeht benannte Instanzen stillschweigend – wer die mitnehmen will, liest die Instanz-IDs besser aus „HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\SQL“ und arbeitet dann je Instanz mit dem konkreten Pfad. Auch die Suche nach dem neuen Zertifikat setzt voraus, dass dessen Antragsteller mit dem Hostnamen beginnt und einen Domänennamen enthält – bei abweichender Benennung müsst ihr das Muster anpassen. Auch empfehle ich für den produktiven Einsatz die Erweiterung um Protokollierung und Fehlerbehandlung. An „Changed“ und „Failed“ könnt ihr aber bereits erkennen, dass der Code mit ein paar Anpassungen auch für die Ausführung mit Ansible geeignet wäre.

## Fazit: Behaltet eure Zertifikate im Blick – mit PowerShell

Mit nur wenigen Zeilen PowerShell könnt ihr euch einen Überblick über die Konfiguration der von den SQL Servern genutzten Zertifikate verschaffen.

Und mit ein paar weiteren Zeilen PowerShell könnt ihr die korrekte Konfiguration automatisiert sicherstellen.

Wenn ihr Unterstützung bei der Automatisierung oder Zertifikatsverwaltung eurer SQL Server benötigt, stehen wir euch gerne zur Verfügung.
