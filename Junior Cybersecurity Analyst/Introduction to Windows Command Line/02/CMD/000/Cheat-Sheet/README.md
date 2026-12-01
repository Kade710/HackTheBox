---

---

# Introduction to Windows Command Line — Cheat Sheet

## Overview

This cheat sheet provides a consolidated reference for Windows Command Prompt (CMD) and PowerShell commands covered throughout the Introduction to Windows Command Line module.

## Table of Contents

- [Administrative Commands](#administrative-commands)
- [General Commands](#general-commands)
- [Terminal History](#terminal-history)
- [File and Directory Commands](#file-and-directory-commands)
- [Input and Output Operators](#input-and-output-operators)
- [Finding and Filtering Content](#finding-and-filtering-content)
- [User and Group Commands](#user-and-group-commands)
- [Networking Commands](#networking-commands)
- [Environment Variables](#environment-variables)
- [Services](#services)
- [Scheduled Tasks](#scheduled-tasks)
- [Interacting With the Web](#interacting-with-the-web)
- [Windows Event Logs](#windows-event-logs)
- [Windows Registry](#windows-registry)
- [PowerShell Scripting](#powershell-scripting)
- [Common Command Conflicts](#common-command-conflicts)

---

## Administrative Commands

| Command | Description |
| --- | --- |
| `xfreerdp /v:<TARGET_IP> /u:<USER>` | Initiates an RDP connection |
| `ssh <USER>@<TARGET_IP>` | Establishes an SSH connection |
| `ssh -p <PORT> <USER>@<TARGET_IP>` | Establishes an SSH connection using a specified port |
| `exit` | Exits the current terminal or remote session |

> **Note:** Values enclosed in angle brackets are placeholders and must be replaced with actual values.

> **Security Note:** Avoid supplying plaintext passwords directly through command-line arguments when interactive authentication is available.

---

## General Commands

### CMD

| Command | Description |
| --- | --- |
| `help` | Displays available CMD commands |
| `help <COMMAND>` | Displays help for a specific CMD command |
| `<COMMAND> /?` | Displays command-specific usage information |
| `systeminfo` | Displays operating system and system configuration information |
| `hostname` | Displays the computer name |
| `ver` | Displays the Windows version |
| `cls` | Clears the terminal |
| `Ctrl+C` | Interrupts the current operation |

### PowerShell

| Command | Description |
| --- | --- |
| `Get-Help <CMDLET>` | Displays help for a PowerShell cmdlet |
| `Get-Help <CMDLET> -Examples` | Displays command usage examples |
| `Update-Help` | Downloads updated PowerShell help files |
| `Get-Module` | Displays currently loaded modules |
| `Get-Module -ListAvailable` | Displays available modules |
| `Import-Module <MODULE>` | Imports a PowerShell module |
| `Get-Command` | Displays available commands, functions, cmdlets, and aliases |
| `Set-Location <PATH>` | Changes the current filesystem location |
| `Get-Content <FILE>` | Displays file contents |
| `Clear-Host` | Clears the terminal |

---

## Terminal History

### CMD History Commands and Keyboard Shortcuts

| Command / Key | Description |
| --- | --- |
| `doskey /history` | Displays the current session's command history |
| `doskey /history > history.txt` | Exports command history to a file |
| `Page Up` | Retrieves the first command in history |
| `Page Down` | Retrieves the last command in history |
| `Up Arrow` | Navigates backward through command history |
| `Down Arrow` | Navigates forward through command history |
| `Right Arrow` | Retrieves characters from the previous command |
| `F3` | Retrieves the previous command |
| `F5` | Cycles backward through command history |
| `F7` | Displays an interactive command history list |
| `F9` | Retrieves a command using its history number |

### PowerShell History

| Command | Description |
| --- | --- |
| `Get-History` | Displays current session command history |
| `Invoke-History <ID>` | Executes a command from session history |
| `Clear-History` | Clears PowerShell session history |

> **Note:** PowerShell session history and persistent PSReadLine history are separate mechanisms.

---

## File and Directory Commands

### CMD — Navigation

| Command | Description |
| --- | --- |
| `dir` | Lists directory contents |
| `dir /A:<ATTRIBUTES>` | Lists entries matching specified attributes |
| `dir /A:H` | Lists hidden entries |
| `dir /A:R` | Lists read-only entries |
| `dir /A:D` | Lists directories |
| `dir /S` | Recursively lists directory contents |
| `cd` | Displays the current working directory |
| `chdir` | Alternative to `cd` |
| `cd <PATH>` | Changes the current directory |
| `cd ..` | Moves to the parent directory |
| `cd \` | Moves to the root of the current drive |
| `cd /d <PATH>` | Changes the current drive and directory |
| `tree <PATH>` | Displays the directory structure |
| `tree /F <PATH>` | Displays the directory structure and files |
| `tree /A` | Displays the directory tree using ASCII characters |
| `cls` | Clears the terminal |

### CMD — Creating and Removing Directories

| Command | Description |
| --- | --- |
| `mkdir <DIRECTORY>` | Creates a directory |
| `md <DIRECTORY>` | Alternative to `mkdir` |
| `rmdir <DIRECTORY>` | Removes an empty directory |
| `rd <DIRECTORY>` | Alternative to `rmdir` |
| `rmdir /S <DIRECTORY>` | Recursively removes a directory and its contents |
| `rmdir /S /Q <DIRECTORY>` | Recursively removes a directory without confirmation |

### CMD — Copying and Moving Files

| Command | Description |
| --- | --- |
| `move <SOURCE> <DESTINATION>` | Moves files or directories |
| `copy <SOURCE> <DESTINATION>` | Copies files |
| `copy <SOURCE> <DESTINATION> /V` | Verifies that files are written correctly |
| `xcopy <SOURCE> <DESTINATION>` | Copies files and directories |
| `xcopy /E <SOURCE> <DESTINATION>` | Copies subdirectories, including empty directories |
| `xcopy /K <SOURCE> <DESTINATION>` | Retains read-only attributes |
| `robocopy <SOURCE> <DESTINATION>` | Performs advanced file copying |
| `robocopy <SOURCE> <DESTINATION> /E` | Copies all subdirectories, including empty directories |
| `robocopy <SOURCE> <DESTINATION> /MIR` | Mirrors the source directory to the destination |
| `robocopy <SOURCE> <DESTINATION> /MIR /L` | Previews a mirror operation without copying or deleting files |
| `robocopy <SOURCE> <DESTINATION> /E /MIR /A-:SH` | Mirrors directories and removes system and hidden attributes from copied files |

> **Warning:** The `/MIR` parameter may delete destination files that do not exist in the source directory. Review the operation before executing it.

### CMD — File Management

| Command | Description |
| --- | --- |
| `type <FILE>` | Displays file contents |
| `more <FILE>` | Displays file contents one screen at a time |
| `more /S <FILE>` | Compresses consecutive blank lines |
| `<COMMAND> \| more` | Displays command output one screen at a time |
| `fsutil file createnew <FILE> <LENGTH>` | Creates a file of a specified size in bytes |
| `echo Example > <FILE>` | Creates or overwrites a file |
| `echo Example >> <FILE>` | Appends text to a file |
| `ren <OLD_NAME> <NEW_NAME>` | Renames a file or directory |
| `rename <OLD_NAME> <NEW_NAME>` | Alternative to `ren` |
| `del <FILE>` | Deletes a file |
| `del /A:R <FILE>` | Targets files with the read-only attribute |
| `del /A:H <FILE>` | Targets files with the hidden attribute |
| `erase <FILE>` | Alternative to `del` |
| `openfiles /query` | Queries open file information |

> **Note:** Deleting read-only files may additionally require the `/F` parameter.

### PowerShell — File and Directory Management

| Command | Common Alias | Description |
| --- | --- | --- |
| `Get-Item` | `gi` | Retrieves a specified object |
| `Get-ChildItem` | `ls`, `dir`, `gci` | Lists child objects |
| `Get-Location` | `pwd`, `gl` | Displays the current location |
| `Set-Location` | `cd`, `sl` | Changes the current location |
| `New-Item` | `ni` | Creates a new object |
| `Set-Item` | `si` | Changes an item's value |
| `Copy-Item` | `copy`, `cp`, `ci` | Copies an object |
| `Move-Item` | `move`, `mv`, `mi` | Moves an object |
| `Rename-Item` | `ren`, `rni` | Renames an object |
| `Remove-Item` | `rm`, `del`, `ri` | Removes an object |
| `Get-Content` | `cat`, `type`, `gc` | Displays file contents |
| `Add-Content` | `ac` | Appends content |
| `Set-Content` | `sc` | Replaces file contents |
| `Clear-Content` | `clc` | Clears file contents without deleting the file |
| `Compare-Object` | `diff`, `compare` | Compares two sets of objects |

Alias availability may vary by PowerShell version and operating system.

### PowerShell Examples

```powershell
New-Item -Name "Example" -ItemType Directory
```

```powershell
New-Item -Name "example.txt" -ItemType File
```

```powershell
Rename-Item .\Object-1.md -NewName Object-2.md
```

```powershell
Add-Content -Path example.txt -Value "Additional content"
```

---

## Input and Output Operators

### CMD Operators

| Operator | Description |
| --- | --- |
| `>` | Redirects output to a file and overwrites existing content |
| `>>` | Appends output to a file |
| `<` | Redirects file contents into a command's standard input |
| `\|` | Passes command output into another command |
| `&` | Executes commands sequentially regardless of success |
| `&&` | Executes the next command only if the previous command succeeds |
| `\|\|` | Executes the next command only if the previous command fails |
| `2>` | Redirects standard error |
| `2>>` | Appends standard error to a file |
| `2>&1` | Redirects standard error into standard output |

### Operator Examples

```cmd
systeminfo > system-information.txt
```

```cmd
hostname >> system-information.txt
```

```cmd
find "Example" < example.txt
```

```cmd
ipconfig /all | find /I "IPv4"
```

```cmd
hostname & ver
```

```cmd
mkdir Example && cd Example
```

```cmd
type missing.txt || echo File not found
```

### Standard Input and Output Streams

| Stream | Identifier | Purpose |
| --- | --- | --- |
| Standard Input | `0` | Receives input |
| Standard Output | `1` | Displays normal output |
| Standard Error | `2` | Displays error output |

> **Note:** PowerShell handles some operators differently from CMD. Pipeline chain operators `&&` and `||` require PowerShell 7 or later.

---

## Finding and Filtering Content

### CMD

| Command | Description |
| --- | --- |
| `where <FILE>` | Searches the current directory and PATH |
| `where /R <DIRECTORY> <FILE>` | Recursively searches a specified directory |
| `find "STRING" <FILE>` | Searches file contents for a specified string |
| `find /I "STRING" <FILE>` | Performs a case-insensitive search |
| `find /N "STRING" <FILE>` | Displays matching lines with line numbers |
| `find /V "STRING" <FILE>` | Displays lines that do not contain the specified string |
| `find /C "STRING" <FILE>` | Counts matching lines |
| `findstr` | Searches for text patterns |
| `findstr /I "STRING" <FILE>` | Performs a case-insensitive pattern search |
| `findstr /S "STRING" *.txt` | Recursively searches matching files |
| `findstr /N "STRING" <FILE>` | Displays matching line numbers |
| `comp <FILE1> <FILE2>` | Compares files byte-by-byte |
| `comp <FILE1> <FILE2> /A` | Displays differences using ASCII characters |
| `fc <FILE1> <FILE2>` | Compares files and displays differences |
| `fc <FILE1> <FILE2> /N` | Displays differences with line numbers |
| `sort <FILE>` | Sorts file contents |
| `sort <FILE> /UNIQUE` | Sorts content and removes duplicate lines |
| `sort <FILE> /O <OUTPUT>` | Writes sorted results to a file |

### PowerShell — Object Inspection

| Command | Description |
| --- | --- |
| `Get-Member` | Displays object properties and methods |
| `Select-Object` | Selects objects or specific properties |
| `Where-Object` | Filters objects based on conditions |
| `Sort-Object` | Sorts objects |
| `Group-Object` | Groups objects by specified properties |
| `Select-String` | Searches text for specified patterns |

### PowerShell Examples

Display object properties and methods:

```powershell
Get-Item <ITEM> | Get-Member
```

Display all property values:

```powershell
Get-Item <ITEM> | Select-Object -Property *
```

Display selected properties:

```powershell
Get-Item * | Select-Object -Property Name
```

Sort and group objects:

```powershell
Get-Service |
    Sort-Object -Property Name |
    Group-Object -Property Status
```

Recursively enumerate files:

```powershell
Get-ChildItem -Path C:\Example\ -File -Recurse
```

Search for text files:

```powershell
Get-ChildItem -Path C:\Example\ -File -Recurse |
    Where-Object {$_.Name -like "*.txt"}
```

Search for multiple file extensions:

```powershell
Get-ChildItem -Path C:\Example\ -File -Recurse |
    Where-Object {
        $_.Extension -in ".txt", ".py", ".ps1", ".md", ".csv"
    }
```

Search file contents:

```powershell
Get-ChildItem -Path C:\Example\ -Filter "*.txt" -Recurse -File |
    Select-String "Example", "Error", "Warning"
```

---

## User and Group Commands

### CMD

| Command | Description |
| --- | --- |
| `whoami` | Displays the current user security context |
| `whoami /user` | Displays the current username and SID |
| `whoami /priv` | Displays current user privileges |
| `whoami /groups` | Displays current group memberships |
| `whoami /all` | Displays comprehensive user security information |
| `net user` | Lists local user accounts |
| `net user <USERNAME>` | Displays information about a local user |
| `net localgroup` | Lists local groups |
| `net localgroup <GROUP>` | Displays local group membership |
| `net group /domain` | Lists domain groups when domain connectivity is available |
| `net user /domain` | Lists domain user accounts when authorized and available |

### PowerShell — Local Accounts

| Command | Description |
| --- | --- |
| `Get-LocalGroup` | Lists local groups |
| `Get-LocalUser` | Lists local user accounts |
| `Get-LocalUser -Name <USERNAME>` | Displays a specific local account |
| `Get-LocalGroupMember -Name <GROUP>` | Displays local group membership |
| `New-LocalUser` | Creates an authorized local user |
| `Set-LocalUser` | Modifies local user settings |
| `Add-LocalGroupMember` | Adds an authorized account to a local group |

### Authorized Local Account Administration

```powershell
$Password = Read-Host "Enter Password" -AsSecureString
```

```powershell
New-LocalUser -Name "ExampleUser" -Password $Password
```

```powershell
Set-LocalUser -Name "ExampleUser" -Description "Example lab account"
```

```powershell
Add-LocalGroupMember -Group "Users" -Member "ExampleUser"
```

### Active Directory Administration

| Command | Description |
| --- | --- |
| `Get-Module -Name ActiveDirectory -ListAvailable` | Locates the Active Directory module |
| `Import-Module ActiveDirectory` | Imports the Active Directory module |
| `Get-ADUser -Filter *` | Enumerates domain user accounts |
| `Get-ADUser -Identity <USERNAME>` | Retrieves a specified domain user |
| `Get-ADGroup -Filter *` | Enumerates domain groups |
| `Get-ADGroupMember -Identity <GROUP>` | Displays domain group membership |
| `New-ADUser` | Creates an authorized domain user |
| `Set-ADUser` | Modifies an existing domain user |

### Active Directory Examples

```powershell
Get-ADUser -Filter {EmailAddress -like '*example.com'}
```

```powershell
Set-ADUser -Identity ExampleUser -Description "Example account"
```

### Remote Server Administration Tools (RSAT)

Check available RSAT capabilities:

```powershell
Get-WindowsCapability -Name RSAT* -Online
```

Install the Active Directory management tools:

```powershell
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

> **Note:** Active Directory cmdlets require the appropriate module, connectivity, and permissions.

---

## Networking Commands

### CMD

| Command | Description |
| --- | --- |
| `ipconfig` | Displays basic IP configuration |
| `ipconfig /?` | Displays IPCONFIG help |
| `ipconfig /all` | Displays detailed network configuration |
| `net` | Displays available NET utility commands |
| `net share` | Displays local shared resources |
| `net view` | Displays available network resources |
| `arp` | Displays ARP utility help |
| `arp /a` | Displays the ARP cache |
| `netstat -an` | Displays connections and listening ports numerically |
| `netstat -ano` | Displays connections, listening ports, and process IDs |
| `nslookup <QUERY>` | Performs a DNS query |
| `ping <HOST>` | Tests basic network reachability |
| `tracert <HOST>` | Displays network route information |
| `route print` | Displays the local routing table |

### PowerShell

| Command | Description |
| --- | --- |
| `Get-NetAdapter` | Displays network adapters |
| `Get-NetIPInterface` | Displays IP interface information |
| `Get-NetIPInterface -InterfaceIndex <INDEX>` | Displays a specified IP interface |
| `Get-NetIPAddress` | Displays configured IP addresses |
| `Get-NetIPConfiguration` | Displays network configuration |
| `Get-NetNeighbor` | Displays network neighbor cache entries |
| `Get-NetRoute` | Displays the routing table |
| `Get-NetTCPConnection` | Displays TCP connection information |
| `Set-NetAdapter` | Modifies authorized adapter properties |
| `Set-NetIPInterface` | Modifies IP interface settings |
| `Set-NetIPAddress` | Modifies IP address settings |
| `Disable-NetAdapter` | Disables an authorized network adapter |
| `Enable-NetAdapter` | Enables a network adapter |
| `Restart-NetAdapter` | Restarts a network adapter |
| `Test-NetConnection` | Performs network connectivity diagnostics |
| `Resolve-DnsName` | Performs DNS resolution |

### Network Diagnostics

```powershell
Test-NetConnection -ComputerName example.com
```

```powershell
Test-NetConnection -ComputerName example.com -Port 443
```

> **Warning:** Modifying or disabling network adapters during remote administration may disconnect the active session.

### OpenSSH

Display available OpenSSH capabilities:

```powershell
Get-WindowsCapability -Online |
    Where-Object Name -like 'OpenSSH*'
```

Install the OpenSSH client:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

Connect to an authorized remote host:

```powershell
ssh <USERNAME>@<TARGET_IP>
```

Generate an SSH key pair:

```powershell
ssh-keygen
```

Generating a key pair does not automatically authorize remote login. The corresponding public key must be configured on the remote system.

### Windows Remote Management (WinRM)

| Command | Description |
| --- | --- |
| `winrm quickconfig` | Configures Windows Remote Management |
| `Test-WSMan -ComputerName <HOST>` | Tests WS-Management availability |
| `Enter-PSSession` | Establishes an authorized remote PowerShell session |
| `Exit-PSSession` | Exits a remote PowerShell session |
| `Invoke-Command` | Executes commands through authorized PowerShell remoting |

WinRM configuration may change service, listener, and firewall settings.

---

## Environment Variables

### CMD

| Command | Description |
| --- | --- |
| `%VARIABLE_NAME%` | Expands an environment variable |
| `set` | Displays the current process environment |
| `set VARIABLE_NAME` | Displays matching environment variables |
| `echo %VARIABLE_NAME%` | Displays an environment variable's expanded value |
| `set "VARIABLE_NAME=VALUE"` | Creates or modifies a process environment variable |
| `setx VARIABLE_NAME VALUE` | Creates or modifies a persistent user environment variable |
| `setx VARIABLE_NAME VALUE /M` | Creates or modifies a persistent machine environment variable |
| `set "VARIABLE_NAME="` | Removes a variable from the current process environment |

### Common Environment Variables

| Variable | Description |
| --- | --- |
| `%PATH%` | Executable search directories |
| `%OS%` | Operating system identifier |
| `%SYSTEMROOT%` | Windows installation directory |
| `%WINDIR%` | Windows directory |
| `%LOGONSERVER%` | Server associated with the current logon |
| `%USERPROFILE%` | Current user's profile directory |
| `%USERNAME%` | Current username |
| `%COMPUTERNAME%` | Computer name |
| `%ProgramFiles%` | Program Files directory |
| `%ProgramFiles(x86)%` | 32-bit Program Files directory, when applicable |
| `%TEMP%` | Temporary file directory |
| `%APPDATA%` | Roaming application data directory |
| `%LOCALAPPDATA%` | Local application data directory |
| `%PUBLIC%` | Public user directory |

### PowerShell

| Command | Description |
| --- | --- |
| `Get-ChildItem Env:` | Lists environment variables |
| `$env:PATH` | Displays the PATH variable |
| `$env:USERNAME` | Displays the current username variable |
| `$env:EXAMPLE = "Value"` | Creates or modifies a process variable |
| `Remove-Item Env:EXAMPLE` | Removes a process variable |

### Environment Variable Scope

| Scope | Persistence |
| --- | --- |
| Process | Exists within the current process environment |
| User | Persists for the configured user |
| Machine | Persists at the system level |

> **Note:** SETX changes generally become available to newly launched processes. Setting a persistent variable to an empty string is not necessarily equivalent to deleting its registry entry.

---

## Services

### CMD

| Command | Description |
| --- | --- |
| `sc` | Displays Service Controller help |
| `sc query` | Enumerates active services by default |
| `sc query type= service` | Enumerates active Windows services |
| `sc query type= service state= all` | Enumerates active and inactive services |
| `sc query <NAME>` | Queries a specific service |
| `sc queryex <NAME>` | Displays extended service information |
| `sc qc <NAME>` | Displays service configuration |
| `sc start <NAME>` | Starts an authorized service |
| `sc stop <NAME>` | Stops an authorized service |
| `sc pause <NAME>` | Pauses a supported service |
| `sc continue <NAME>` | Resumes a paused service |
| `sc config <NAME> start= demand` | Configures an authorized service for manual startup |
| `sc enumdepend <NAME>` | Displays dependent services |
| `tasklist /svc` | Displays processes and associated services |
| `net start` | Lists started services |
| `wmic service list brief` | Displays structured service information using legacy WMIC |
| `services.msc` | Opens the Windows Services console |

### Service States

| Code | State |
| --- | --- |
| `1` | STOPPED |
| `2` | START_PENDING |
| `3` | STOP_PENDING |
| `4` | RUNNING |
| `5` | CONTINUE_PENDING |
| `6` | PAUSE_PENDING |
| `7` | PAUSED |

### Service Startup Types

| Startup Type | Description |
| --- | --- |
| `boot` | Driver startup during system boot |
| `system` | Driver startup during system initialization |
| `auto` | Automatic startup |
| `delayed-auto` | Delayed automatic startup |
| `demand` | Manual or triggered startup |
| `disabled` | Service cannot start until reconfigured |

### PowerShell

| Command | Description |
| --- | --- |
| `Get-Service` | Lists services |
| `Get-Service -Name <NAME>` | Queries a specific service |
| `Start-Service -Name <NAME>` | Starts an authorized service |
| `Stop-Service -Name <NAME>` | Stops an authorized service |
| `Restart-Service -Name <NAME>` | Restarts an authorized service |
| `Set-Service` | Modifies service configuration |
| `Get-CimInstance -ClassName Win32_Service` | Retrieves detailed service information |

Display selected service properties:

```powershell
Get-Service | Format-Table DisplayName, Status
```

Filter services by display name:

```powershell
Get-Service |
    Where-Object DisplayName -like '*Example*' |
    Format-Table DisplayName, Name, Status
```

Display running services:

```powershell
Get-Service |
    Where-Object {$_.Status -eq "Running"}
```

Modern WMIC alternative:

```powershell
Get-CimInstance -ClassName Win32_Service |
    Select-Object Name, ProcessId, StartMode, State, Status
```

> **Note:** WMIC is deprecated and may be unavailable on modern Windows installations.

---

## Scheduled Tasks

### CMD

| Command | Description |
| --- | --- |
| `schtasks` | Displays registered scheduled tasks |
| `schtasks /query` | Queries registered scheduled tasks |
| `schtasks /query /V /FO LIST` | Displays verbose task information |
| `schtasks /query /FO CSV` | Displays task information in CSV format |
| `schtasks /query /tn "<NAME>"` | Queries a specified task |
| `schtasks /query /tn "<NAME>" /xml` | Displays a task definition in XML |
| `schtasks /create /?` | Displays task creation help |
| `schtasks /change /?` | Displays task modification help |
| `schtasks /change /tn "<NAME>" /ENABLE` | Enables an authorized task |
| `schtasks /change /tn "<NAME>" /DISABLE` | Disables an authorized task |
| `schtasks /run /tn "<NAME>"` | Requests immediate task execution |
| `schtasks /end /tn "<NAME>"` | Requests termination of a running task |
| `schtasks /delete /tn "<NAME>"` | Removes a registered task |
| `schtasks /delete /tn "<NAME>" /F` | Removes a task without confirmation |
| `taskschd.msc` | Opens Task Scheduler |

### Scheduled Task Parameters

| Parameter | Description |
| --- | --- |
| `/sc` | Specifies the schedule type |
| `/tn` | Specifies the task name |
| `/tr` | Specifies the action to execute |
| `/st` | Specifies the start time |
| `/mo` | Specifies a schedule modifier |
| `/ru` | Specifies the task execution account |
| `/rp` | Specifies the task execution account password |
| `/rl` | Specifies the requested run level |
| `/fo` | Specifies the output format |
| `/v` | Enables verbose output |
| `/nh` | Removes supported output column headers |
| `/f` | Suppresses applicable confirmation prompts |

### Schedule Types

| Schedule | Description |
| --- | --- |
| `MINUTE` | Minute-based schedule |
| `HOURLY` | Hourly schedule |
| `DAILY` | Daily schedule |
| `WEEKLY` | Weekly schedule |
| `MONTHLY` | Monthly schedule |
| `ONCE` | Single scheduled execution |
| `ONSTART` | System startup |
| `ONLOGON` | User logon |
| `ONIDLE` | System idle conditions |
| `ONEVENT` | Specified system event |

### Authorized Task Creation Example

```cmd
schtasks /create /sc DAILY /st 09:00 /tn "Example Lab Task" /tr "C:\Windows\System32\notepad.exe"
```

### PowerShell

| Command | Description |
| --- | --- |
| `Get-ScheduledTask` | Lists registered tasks |
| `Get-ScheduledTaskInfo` | Retrieves task execution information |
| `Register-ScheduledTask` | Registers an authorized task |
| `Set-ScheduledTask` | Modifies an existing task |
| `Start-ScheduledTask` | Requests task execution |
| `Stop-ScheduledTask` | Stops a running task |
| `Enable-ScheduledTask` | Enables a task |
| `Disable-ScheduledTask` | Disables a task |
| `Unregister-ScheduledTask` | Removes a registered task |

---

## Interacting With the Web

### PowerShell

| Command | Description |
| --- | --- |
| `Invoke-WebRequest` | Sends HTTP or HTTPS requests |
| `Invoke-RestMethod` | Interacts with web services and APIs |
| `-Uri` | Specifies the requested URL |
| `-Method GET` | Performs an HTTP GET request |
| `-OutFile` | Writes downloaded content to a file |

### HTTP GET Request

```powershell
Invoke-WebRequest -Uri "https://example.com" -Method GET
```

### Display Image Information

```powershell
Invoke-WebRequest -Uri "https://example.com" -Method GET |
    Format-List Images
```

### Download a File

```powershell
Invoke-WebRequest `
    -Uri "https://example.com/example.txt" `
    -OutFile ".\example.txt"
```

### Legacy .NET WebClient

```powershell
(New-Object Net.WebClient).DownloadFile(
    "https://example.com/example.zip",
    "$PWD\example.zip"
)
```

> **Note:** WebClient is a legacy .NET networking API. Modern applications should generally use newer HTTP APIs.

> **Security Note:** Verify the source, integrity, and contents of downloaded files before executing them.

---

## Windows Event Logs

### CMD — WEVTUTIL

| Command | Description |
| --- | --- |
| `wevtutil el` | Enumerates available event logs |
| `wevtutil gl "<LOG_NAME>"` | Displays event log configuration |
| `wevtutil qe "<LOG_NAME>"` | Queries events from a specified log |
| `wevtutil qe "<LOG_NAME>" /c:5 /rd:true /f:text` | Displays five recent events in text format |
| `wevtutil epl "<LOG_NAME>" <OUTPUT.evtx>` | Exports an event log |
| `eventvwr.msc` | Opens Event Viewer |

### WEVTUTIL Parameters

| Parameter | Description |
| --- | --- |
| `el` | Enumerates logs |
| `gl` | Retrieves log configuration |
| `qe` | Queries events |
| `epl` | Exports an event log |
| `/c:` | Specifies the maximum number of events |
| `/rd:true` | Displays events in reverse chronological order |
| `/f:text` | Formats output as text |

### Query Recent System Events

```cmd
wevtutil qe System /c:5 /rd:true /f:text
```

### Export the System Log

```cmd
wevtutil epl System system_export.evtx
```

### PowerShell

| Command | Description |
| --- | --- |
| `Get-WinEvent -ListLog *` | Lists available event logs |
| `Get-WinEvent -LogName <NAME>` | Queries a specified event log |
| `Get-WinEvent -LogName <NAME> -MaxEvents 5` | Retrieves five recent events |
| `Get-WinEvent -FilterHashtable` | Filters events using specified criteria |

### Display Event Messages

```powershell
Get-WinEvent -LogName "System" -MaxEvents 5 |
    Select-Object -ExpandProperty Message
```

### Query a Specific Event ID

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID = 4625
}
```

### Common Security Event IDs

| Event ID | Description |
| --- | --- |
| `4624` | Successful logon |
| `4625` | Failed logon |
| `4634` | Account logged off |
| `4648` | Logon attempted using explicit credentials |
| `4672` | Special privileges assigned to a new logon |
| `4688` | New process created |
| `4697` | Service installed |
| `4698` | Scheduled task created |
| `4699` | Scheduled task deleted |
| `4700` | Scheduled task enabled |
| `4701` | Scheduled task disabled |
| `4702` | Scheduled task updated |
| `4720` | User account created |
| `4726` | User account deleted |
| `4740` | User account locked out |

### Common System Event IDs

| Event ID | Description |
| --- | --- |
| `7000` | Service failed to start |
| `7001` | Service dependency failure |
| `7031` | Service terminated unexpectedly |
| `7036` | Service entered a new operational state |
| `7040` | Service startup type changed |
| `7045` | New service installed |

Event availability depends on Windows auditing policies and logging configuration.

---

## Windows Registry

The Windows Registry is a hierarchical database containing operating system, application, hardware, and user configuration information.

### Registry Hives

| Registry Hive | Abbreviation | Description |
| --- | --- | --- |
| `HKEY_LOCAL_MACHINE` | `HKLM` | Machine-wide hardware, operating system, and software configuration |
| `HKEY_CURRENT_CONFIG` | `HKCC` | Current hardware profile information |
| `HKEY_CLASSES_ROOT` | `HKCR` | File associations and COM registration information |
| `HKEY_CURRENT_USER` | `HKCU` | Current user's configuration |
| `HKEY_USERS` | `HKU` | Loaded user profile configurations |

### CMD — REG.EXE

| Command | Description |
| --- | --- |
| `reg query <KEY>` | Queries a registry key |
| `reg query <KEY> /S` | Recursively queries subkeys |
| `reg query <KEY> /V <VALUE>` | Queries a specific registry value |
| `reg query <KEY> /F <STRING>` | Searches for specified registry information |
| `reg add` | Creates or modifies authorized registry keys and values |
| `reg delete` | Removes authorized registry keys or values |
| `reg export <KEY> <FILE>` | Exports registry information |
| `reg import <FILE>` | Imports registry information |
| `regedit` | Opens Registry Editor |

### Registry Query Example

```cmd
reg query "HKCU\Environment"
```

### Query a Specific Registry Value

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v ProductName
```

### Registry Search Parameters

| Parameter | Description |
| --- | --- |
| `/S` | Searches subkeys recursively |
| `/F` | Specifies a search string |
| `/T` | Specifies a registry value type |
| `/K` | Searches key names |
| `/D` | Searches registry value data |
| `/V` | Specifies a registry value name |

### Common Registry Data Types

| Type | Description |
| --- | --- |
| `REG_SZ` | String |
| `REG_EXPAND_SZ` | Expandable string |
| `REG_MULTI_SZ` | Multiple strings |
| `REG_DWORD` | 32-bit integer |
| `REG_QWORD` | 64-bit integer |
| `REG_BINARY` | Binary data |

### PowerShell — Registry Management

| Command | Description |
| --- | --- |
| `Get-Item` | Retrieves a registry key |
| `Get-ChildItem` | Enumerates registry subkeys |
| `Get-ItemProperty` | Retrieves registry values |
| `New-Item` | Creates an authorized registry key |
| `New-ItemProperty` | Creates an authorized registry value |
| `Set-ItemProperty` | Modifies a registry value |
| `Remove-ItemProperty` | Removes a registry value |
| `Remove-Item` | Removes a registry key |

### Display Registry Properties

```powershell
Get-ItemProperty -Path "HKCU:\Environment"
```

### Enumerate Registry Subkeys

```powershell
Get-ChildItem -Path "HKCU:\Software"
```

### Authorized Registry Modification Example

Create a harmless lab configuration key:

```powershell
New-Item -Path "HKCU:\Software" -Name "ExampleLab"
```

Create a registry value:

```powershell
New-ItemProperty `
    -Path "HKCU:\Software\ExampleLab" `
    -Name "ExampleValue" `
    -PropertyType String `
    -Value "Example"
```

Verify the value:

```powershell
Get-ItemProperty -Path "HKCU:\Software\ExampleLab"
```

Remove the example value:

```powershell
Remove-ItemProperty `
    -Path "HKCU:\Software\ExampleLab" `
    -Name "ExampleValue"
```

> **Warning:** Unauthorized or incorrect registry modifications may affect system stability, security, and application functionality.

---

## PowerShell Scripting

### PowerShell File Extensions

| Extension | Description |
| --- | --- |
| `.ps1` | PowerShell script |
| `.psm1` | PowerShell script module |
| `.psd1` | PowerShell data file or module manifest |

### Module Development Commands

| Command | Description |
| --- | --- |
| `New-ModuleManifest` | Creates a PowerShell module manifest |
| `New-Item` | Creates a module or script file |
| `Import-Module` | Imports a module |
| `Get-Module` | Displays loaded modules |
| `Remove-Module` | Removes a module from the current session |
| `Export-ModuleMember` | Defines exported module members |

### Variables

```powershell
$Example = "Example Value"
```

Display the variable:

```powershell
$Example
```

### Functions

```powershell
function Get-Example {
    Write-Output "Example function"
}
```

Execute the function:

```powershell
Get-Example
```

### Single-Line Comments

```powershell
# This is a single-line comment.
```

### Multi-Line Comments

```powershell
<#
This is a multi-line comment.
Additional information can be placed here.
#>
```

### Create a Module File

```powershell
New-Item -Name "ExampleModule.psm1" -ItemType File
```

### Create a Module Manifest

```powershell
New-ModuleManifest -Path ".\ExampleModule.psd1"
```

### Export Module Members

```powershell
Export-ModuleMember -Function Get-Example -Variable Example
```

### Import a Local Module

```powershell
Import-Module ".\ExampleModule.psm1"
```

### Basic Module Structure

```text
ExampleModule/
│
├── ExampleModule.psm1
├── ExampleModule.psd1
└── README.md
```

---

## Common Command Conflicts

Some Windows executable names conflict with PowerShell aliases.

| CMD Command | Possible PowerShell Interpretation | Explicit Executable |
| --- | --- | --- |
| `where` | `Where-Object` | `where.exe` |
| `sc` | `Set-Content` | `sc.exe` |
| `fc` | `Format-Custom` | `fc.exe` |
| `sort` | `Sort-Object` | `sort.exe` |
| `type` | `Get-Content` | `cmd.exe /c type` |
| `dir` | `Get-ChildItem` | `cmd.exe /c dir` |
| `del` | `Remove-Item` | `cmd.exe /c del` |
| `copy` | `Copy-Item` | `cmd.exe /c copy` |

Alias availability depends on the PowerShell version.

### Identify Command Resolution

```powershell
Get-Command where -All
```

```powershell
Get-Command sc -All
```

### Explicitly Execute Windows Utilities

```powershell
where.exe cmd.exe
```

```powershell
sc.exe query Spooler
```

```powershell
fc.exe file1.txt file2.txt
```

### Open Command Prompt From PowerShell

```powershell
cmd.exe
```

### Return to PowerShell

```cmd
exit
```

---

## Quick Security Reference

| Administrative Activity | Potential MITRE ATT&CK Classification |
| --- | --- |
| System information enumeration | T1082 — System Information Discovery |
| User enumeration | T1033 — System Owner/User Discovery |
| Account enumeration | T1087 — Account Discovery |
| Group enumeration | T1069 — Permission Groups Discovery |
| Network configuration enumeration | T1016 — System Network Configuration Discovery |
| Network share enumeration | T1135 — Network Share Discovery |
| Process enumeration | T1057 — Process Discovery |
| Service enumeration | T1007 — System Service Discovery |
| Unauthorized service modification | T1543.003 — Windows Service |
| Unauthorized service interruption | T1489 — Service Stop |
| Unauthorized scheduled task activity | T1053.005 — Scheduled Task |
| Registry enumeration | T1012 — Query Registry |
| Unauthorized registry modification | T1112 — Modify Registry |
| PowerShell execution | T1059.001 — PowerShell |
| CMD execution | T1059.003 — Windows Command Shell |

> **Note:** These activities are not inherently malicious. Security classifications depend on authorization, intent, supporting evidence, and surrounding activity.

---

## Official References

- [Microsoft — Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft — PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft — PowerShell Modules](https://learn.microsoft.com/en-us/powershell/module/)
- [Microsoft — Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [Microsoft — Windows Management Instrumentation](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page)
- [Microsoft — Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)
- [Microsoft — Service Control Manager](https://learn.microsoft.com/en-us/windows/win32/services/service-control-manager)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [SS64 — Windows CMD Reference](https://ss64.com/nt/)
- [SS64 — PowerShell Reference](https://ss64.com/ps/)
---

---
