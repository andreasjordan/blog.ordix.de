# How do I install the PowerShell module dbatools?

Author: Andreas Jordan (anj@ordix.de)

Published at: https://blog.ordix.de/how-do-i-install-the-powershell-module-dbatools

Published: April 2021, tested with Windows Server 2016 and Windows PowerShell 5.1 · Updated: September 2026



Questions are regularly asked in the "[#dbatools](https://sqlcommunity.slack.com/#dbatools)" channel of the "[SQL Server Community](https://sqlcommunity.slack.com/)" workspace on the [Slack](https://slack.com/) platform about the correct installation of the [dbatools](https://dbatools.io/) PowerShell module. There are several answers to this question, many of which are described in the [documentation](https://dbatools.io/download/). I would like to describe here how I perform the automated installation on our virtual training systems.

If you haven't heard of the Slack platform yet, or are disappointed that you always ended up on a login page when using the links from the first sentence, please just use the address [aka.ms/sqlslack](http://aka.ms/sqlslack) to automatically receive an invitation to the "[SQL Server Community](https://sqlcommunity.slack.com/)" workspace. The long invitation URL behind it is deliberately no longer given here: it contains an invitation token of the workspace that is changed from time to time — the address given in 2021 is no longer valid. The short URL always points to the current invitation link. There everyone can ask questions about the use of dbatools, there are always longtime users and also authors of the module present to give assistance. In addition, there are also channels there for general questions about SQL or PowerShell.



### My environment

For many training courses, we use virtual Windows servers from a cloud provider, in 2021 in version 2016. These are provided automatically by the provider, so they are installed with default operating system settings.

We have a proxy server in the environment through which participants can access the internet without authentication.

Configuration of all machines for a training course is done from a central server via administrative PowerShell version 5.1.



### My installation steps

Basically I recommend the installation via the [PowerShell Gallery](https://www.powershellgallery.com/packages/dbatools/) with the PowerShell command `Install-Module -Name dbatools`. This way the module can be easily updated later via `Update-Module -Name dbatools`. However, there may be some hurdles, which I will discuss below.

As of April 2020, connecting to the PowerShell Gallery is only possible with [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) 1.2 or later; here is the announcement from Microsoft: [PowerShell Gallery TLS Support](https://devblogs.microsoft.com/powershell/powershell-gallery-tls-support/). Please also pay attention to the comments there, because spread over the article and the comments you will find the different possibilities to solve the problem transitionally or permanently. This is mainly relevant on older systems such as the Windows Server 2016 machines described here; on current systems with .NET Framework 4.8, the default settings usually take care of this already.

I use this command on our systems:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Type DWord -Value 1
```

**Note (September 2026):** This command sets the value only in the 64-bit branch of the registry. If PowerShell is started as a 32-bit process (the `powershell.exe` below `SysWOW64`), the setting does not apply. Microsoft explicitly names both paths for `SchUseStrongCrypto` — with and without `Wow6432Node` — and recommends setting `SystemDefaultTlsVersions` to 1 at the same time, so that the operating system picks the protocol version. To be on the safe side, set four values:

```powershell
$paths = 'HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v4.0.30319'
foreach ($path in $paths) {
    Set-ItemProperty -Path $path -Name 'SchUseStrongCrypto' -Type DWord -Value 1
    Set-ItemProperty -Path $path -Name 'SystemDefaultTlsVersions' -Type DWord -Value 1
}
```

The first time `Install-Module` is used on a system, the following question is asked: "NuGet provider is required to continue. [...] Do you want PowerShellGet to install and import the NuGet provider now?". Therefore, to perform the installation without interaction, I use the following command:

```powershell
$null = Install-PackageProvider -Name Nuget -Proxy 'http://192.168.128.2:3128' -Force
```

The value for the parameter `-Proxy` must of course be adjusted, if no proxy is needed it can be omitted. The parameter `-Force` ensures here that there is no interaction. The specification `$null =` suppresses the output of the command, because I don't need it.

Even now, when using `Install-Module`, a query would come up: "You are installing the modules from an untrusted repository. [...] Are you sure you want to install the modules from 'PSGallery'?". Therefore, another requirement is to trust the PowerShell Gallery as an installation source. Although the command used offers a parameter for passing the proxy, that parameter has not worked on my systems so far, so I first specify the proxy with a separate command:

```powershell
[System.Net.WebRequest]::DefaultWebProxy = [System.Net.WebProxy]::new('http://192.168.128.2:3128')
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

Afterwards, the installation should run without prompting:

```powershell
Install-Module -Name dbatools
```

For easy copy-paste here again in one block:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Type DWord -Value 1
$null = Install-PackageProvider -Name Nuget -Proxy 'http://192.168.128.2:3128' -Force
[System.Net.WebRequest]::DefaultWebProxy = [System.Net.WebProxy]::new('http://192.168.128.2:3128')
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module -Name dbatools
```

**Note (September 2026):** As of PowerShell 7.4, the module Microsoft.PowerShell.PSResourceGet ships as a successor to PowerShellGet. There the commands are called `Install-PSResource` and `Update-PSResource`, the PowerShell Gallery is trusted with `Set-PSResourceRepository -Name PSGallery -Trusted` — and setting up the NuGet provider is no longer needed at all. The approach described here applies unchanged to Windows PowerShell 5.1, the environment of this article.

These are the commands that have worked reliably for us so far and are adapted to our environment. If your environment has different requirements, you will need to adjust the commands accordingly. If you have any further questions, please come to the channel "[#dbatools](https://sqlcommunity.slack.com/#dbatools)" on Slack, we will surely find a solution for your problem there.

For updating later, `Update-Module -Name dbatools` is all it takes. All previous versions, however, remain on the system. How to get the new version and remove all older ones in one go is something I have shown in the dbatools discussions on GitHub: [Update dbatools and keeping only the latest version](https://github.com/dataplat/dbatools/discussions/7841).

After the successful installation, I then recommend my article [dbatools: How do I get started?](2021_04_25_dbatools_-_How_do_I_get_started.md) with first examples on how to use dbatools.

[Link to german version](https://blog.ordix.de/installiere-powershell-modul-dbatools)
