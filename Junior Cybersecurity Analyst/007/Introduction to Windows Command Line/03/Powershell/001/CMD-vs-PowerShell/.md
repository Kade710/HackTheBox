---

---

# CMD vs. PowerShell

## Overview

PowerShell is a modern command-line shell, scripting language, and automation framework developed by Microsoft.

Unlike the traditional Windows Command Prompt (`cmd.exe`), PowerShell supports object-oriented command output, extensible modules, advanced scripting, and cross-platform automation.

## Learning Objectives

- Understand the differences between CMD and PowerShell.
- Understand PowerShell's object-oriented architecture.
- Identify common administrative uses of PowerShell.
- Launch PowerShell using different methods.
- Utilize built-in PowerShell help.
- Navigate the filesystem.
- Discover available commands and cmdlets.
- Understand PowerShell command history.
- Utilize keyboard shortcuts and tab completion.
- Identify and create PowerShell aliases.

---

## Differences Between CMD and PowerShell

| Feature | CMD | PowerShell |
| --- | --- | --- |
| Executable | `cmd.exe` | `powershell.exe` or `pwsh.exe` |
| Language | CMD commands and batch scripting | PowerShell scripting language |
| Command Output | Primarily text | Structured objects and text |
| Pipeline | Text-based | Object-based for PowerShell commands |
| Extensibility | Limited | Supports modules, functions, and .NET |
| Automation | Basic batch scripting | Advanced automation and scripting |
| Parallel Execution | Requires separate processes or other mechanisms | Supports jobs, runspaces, and parallel execution |
| Cross-Platform | Windows | Windows, Linux, and macOS with modern PowerShell |
| Configuration Management | Limited native capabilities | Extensive configuration management capabilities |
| Remote Administration | External utilities | Integrated remoting capabilities |
| Logging | Limited built-in logging | Supports advanced logging and transcription |
| File Extensions | `.bat`, `.cmd` | `.ps1`, `.psm1`, `.psd1` |

PowerShell utilizes .NET to provide access to structured objects, properties, methods, and additional programming capabilities.

---

## Windows PowerShell vs. Modern PowerShell

Windows PowerShell and modern PowerShell are related but distinct implementations.

| Feature | Windows PowerShell | Modern PowerShell |
| --- | --- | --- |
| Version | 5.1 | 7.x |
| Executable | `powershell.exe` | `pwsh.exe` |
| Framework | .NET Framework | Modern .NET |
| Platform | Windows | Windows, Linux, macOS |
| Distribution | Included with modern Windows installations | Separately installed |
| Development | Maintenance-oriented | Actively developed |
| Module Compatibility | Windows-specific modules | Cross-platform and compatible Windows modules |

### Display PowerShell Version Information

```powershell
$PSVersionTable
```

### Abbreviated Example Output

```text
Name                           Value
----                           -----
PSVersion                      5.1
PSEdition                      Desktop
```

Modern PowerShell typically identifies its edition as:

```text
PSEdition                      Core
```

---

## PowerShell Architecture

PowerShell consists of several interconnected components.

```text
PowerShell
│
├── Command-Line Shell
├── Scripting Language
├── Cmdlets
├── Functions
├── Modules
├── Providers
├── Object Pipeline
└── .NET Integration
```

### Component Reference

| Component | Description |
| --- | --- |
| Shell | Interactive command-line environment |
| Cmdlet | Specialized PowerShell command |
| Function | Reusable collection of PowerShell instructions |
| Module | Collection of commands, functions, and supporting resources |
| Provider | Interface for accessing different data stores |
| Pipeline | Transfers command output between commands |
| Object | Structured data containing properties and methods |
| .NET | Framework providing additional programming capabilities |

---

## Text-Based vs. Object-Based Output

One of the most significant differences between CMD and PowerShell is how command output is handled.

### CMD Pipeline

```text
Command 1
    |
    v
Text Output
    |
    v
Command 2
    |
    v
Filtered Text
```

### Example

```cmd
ipconfig /all | find /I "IPv4"
```

CMD passes textual output from `ipconfig` into the `find` utility.

### PowerShell Pipeline

```text
Cmdlet 1
    |
    v
Structured Objects
    |
    v
Cmdlet 2
    |
    v
Filtered Objects
```

### Example

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

PowerShell passes service objects through the pipeline and filters them using their `Status` property.

### Advantages of Object-Based Output

- Direct access to object properties.
- More precise filtering.
- Structured data manipulation.
- Easier sorting and grouping.
- Reduced dependence on text parsing.
- Improved automation capabilities.

Native executables invoked through PowerShell may still return textual output rather than PowerShell objects.

---

## Why Choose PowerShell Over CMD?

PowerShell provides extensive functionality for system administrators, cybersecurity professionals, developers, and infrastructure engineers.

### System Administration

Common administrative uses include:

- Provisioning Windows servers.
- Installing server roles and features.
- Creating Active Directory user accounts.
- Managing Active Directory group permissions.
- Managing user account lifecycle operations.
- Managing file share permissions.
- Creating and managing files and directories.
- Gathering workstation and server information.
- Automating system maintenance.
- Managing Microsoft Exchange.
- Managing Microsoft 365 environments.
- Interacting with Microsoft Azure.
- Managing Microsoft Entra ID, formerly Azure Active Directory.

### Cybersecurity

PowerShell may be used during authorized cybersecurity operations for:

- System enumeration.
- Network configuration analysis.
- User and group enumeration.
- Service enumeration.
- Scheduled task investigation.
- Windows event log analysis.
- Registry inspection.
- Incident response.
- Digital forensic investigations.
- Security configuration auditing.
- Authorized penetration testing.
- Security automation.

### Security Considerations

PowerShell supports extensive logging and auditing capabilities.

Depending on system configuration, PowerShell activity may be recorded through:

- Script block logging.
- Module logging.
- PowerShell transcription.
- Process creation auditing.
- PSReadLine history.
- Endpoint Detection and Response (EDR) platforms.

CMD activity may also be monitored through process auditing, endpoint monitoring, and other security controls.

Neither shell should be assumed to operate without generating security telemetry.

---

## Calling PowerShell

PowerShell can be accessed through several interfaces.

### Windows Search

1. Open the Windows Start menu.
2. Search for `PowerShell`.
3. Select the desired PowerShell application.

### Windows Terminal

Windows Terminal is a terminal emulator developed by Microsoft.

It supports multiple command-line environments, including:

- Command Prompt.
- Windows PowerShell.
- PowerShell 7.
- Windows Subsystem for Linux (WSL).
- Additional configured terminal profiles.

Windows Terminal provides a single interface for managing multiple shell environments.

### Windows PowerShell ISE

The Windows PowerShell Integrated Scripting Environment (ISE) provides an interface for developing and testing Windows PowerShell scripts.

Common features include:

- Script editing.
- Syntax highlighting.
- Interactive console.
- Script debugging.
- Command completion.
- Script execution.

Launch Windows PowerShell ISE:

```cmd
powershell_ise.exe
```

> **Note:** PowerShell ISE is associated with Windows PowerShell 5.1 and does not natively support modern PowerShell 7 development. Visual Studio Code with the PowerShell extension is a modern alternative.

### Launching PowerShell From CMD

Launch Windows PowerShell:

```cmd
powershell.exe
```

Launch modern PowerShell, if installed:

```cmd
pwsh.exe
```

### Launching CMD From PowerShell

```powershell
cmd.exe
```

### Returning to the Previous Shell

```text
exit
```

When one shell is launched from another, `exit` normally closes the child shell and returns to the parent shell.

---

## Understanding the PowerShell Prompt

A typical PowerShell prompt appears as follows:

```powershell
PS C:\Users\ExampleUser>
```

### Prompt Components

| Component | Description |
| --- | --- |
| `PS` | Identifies the PowerShell environment |
| `C:\Users\ExampleUser` | Current working directory |
| `>` | Indicates that the shell is ready to receive input |

### Example Command

```powershell
PS C:\Users\ExampleUser> ipconfig
```

### Abbreviated Example Output

```text
Ethernet adapter Ethernet:

   IPv4 Address. . . . . . . . . . . : [REDACTED]
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : [REDACTED]
```

Many traditional Windows executables can be invoked directly from PowerShell.

However, some CMD commands conflict with PowerShell aliases or require execution through `cmd.exe`.

---

## PowerShell Cmdlets

A cmdlet is a specialized command designed for use within PowerShell.

Most cmdlets follow a Verb-Noun naming convention.

```text
Verb-Noun
```

### Examples

| Cmdlet | Verb | Noun |
| --- | --- | --- |
| `Get-Help` | Get | Help |
| `Get-Service` | Get | Service |
| `Set-Location` | Set | Location |
| `New-Item` | New | Item |
| `Remove-Item` | Remove | Item |
| `Start-Service` | Start | Service |
| `Stop-Service` | Stop | Service |
| `Get-Content` | Get | Content |

### Common PowerShell Verbs

| Verb | Purpose |
| --- | --- |
| `Get` | Retrieves information |
| `Set` | Modifies existing information |
| `New` | Creates an object or resource |
| `Remove` | Removes an object or resource |
| `Start` | Starts an operation |
| `Stop` | Stops an operation |
| `Enable` | Enables functionality |
| `Disable` | Disables functionality |
| `Import` | Imports resources |
| `Export` | Exports resources |
| `Test` | Tests a condition or configuration |
| `Clear` | Clears specified information |
| `Update` | Updates existing information |

### Display Approved PowerShell Verbs

```powershell
Get-Verb
```

Understanding the Verb-Noun convention makes discovering unfamiliar commands easier.

---

## Getting Help

PowerShell provides an integrated help system through the `Get-Help` cmdlet.

### General Syntax

```powershell
Get-Help <COMMAND>
```

### Example

```powershell
Get-Help Test-WSMan
```

### Abbreviated Example Output

```text
NAME
    Test-WSMan

SYNTAX
    Test-WSMan [[-ComputerName] <string>]
    [-Authentication <AuthenticationMechanism>]
    [-Port <int>]
    [-UseSSL]
    [-Credential <pscredential>]
    [<CommonParameters>]

ALIASES
    None

REMARKS
    Additional help files may need to be installed.
```

### Help Output Components

| Component | Description |
| --- | --- |
| NAME | Identifies the command |
| SYNOPSIS | Provides a brief description |
| SYNTAX | Displays supported command syntax |
| DESCRIPTION | Provides additional command information |
| PARAMETERS | Describes supported parameters |
| EXAMPLES | Provides usage examples |
| INPUTS | Describes supported input types |
| OUTPUTS | Describes returned object types |
| ALIASES | Lists associated aliases when available |
| RELATED LINKS | Provides related documentation |
| REMARKS | Provides additional information |

Available sections depend on the installed help content.

---

## Understanding PowerShell Help Syntax

PowerShell help uses several conventions to describe command parameters.

| Syntax | Description |
| --- | --- |
| `[ ]` | Indicates optional syntax |
| `<string>` | Expects a string value |
| `<int>` | Expects an integer value |
| `<pscredential>` | Expects a credential object |
| `{Option1 \| Option2}` | Indicates available parameter values |
| `[<CommonParameters>]` | Indicates support for common PowerShell parameters |

### Example

```text
Test-WSMan [[-ComputerName] <string>]
```

The computer name parameter can be supplied by name or position.

---

## Get-Help Parameters

| Command | Description |
| --- | --- |
| `Get-Help <COMMAND>` | Displays basic help |
| `Get-Help <COMMAND> -Examples` | Displays usage examples |
| `Get-Help <COMMAND> -Detailed` | Displays detailed help |
| `Get-Help <COMMAND> -Full` | Displays complete help information |
| `Get-Help <COMMAND> -Online` | Opens online documentation |
| `Get-Help <COMMAND> -Parameter <NAME>` | Displays information about a specific parameter |
| `Get-Help about_*` | Searches available conceptual help topics |

### Display Command Examples

```powershell
Get-Help Test-WSMan -Examples
```

### Display Detailed Help

```powershell
Get-Help Test-WSMan -Detailed
```

### Display Full Help

```powershell
Get-Help Test-WSMan -Full
```

### Display Parameter Information

```powershell
Get-Help Test-WSMan -Parameter ComputerName
```

### Open Online Documentation

```powershell
Get-Help Test-WSMan -Online
```

Online documentation requires an available network connection and supported browser environment.

---

## Updating PowerShell Help

The `Update-Help` cmdlet downloads and installs updated PowerShell help files.

### Command

```powershell
Update-Help
```

### Update Help for a Specific Module

```powershell
Update-Help -Module Microsoft.PowerShell.Management
```

Some modules may require elevated permissions to update their help files.

Network connectivity is also required when downloading help directly from Microsoft.

### Review Updated Help

```powershell
Get-Help Test-WSMan
```

### Abbreviated Example Output

```text
NAME
    Test-WSMan

SYNOPSIS
    Tests whether the WinRM service is running
    on a local or remote computer.

DESCRIPTION
    Submits a WS-Management identification request
    to determine whether the specified service
    is available.

REMARKS
    Use -Examples for usage examples.
    Use -Detailed for additional information.
    Use -Full for complete documentation.
    Use -Online for online documentation.
```

---

## Conceptual Help Topics

PowerShell provides help topics covering language features and concepts.

### Examples

```powershell
Get-Help about_Variables
```

```powershell
Get-Help about_Pipelines
```

```powershell
Get-Help about_Functions
```

```powershell
Get-Help about_Aliases
```

```powershell
Get-Help about_Operators
```

These topics are useful when learning PowerShell beyond individual cmdlets.

---

## Getting Around in PowerShell

PowerShell provides cmdlets for navigating the filesystem and other supported data stores.

### Basic Navigation Commands

| Cmdlet | Description |
| --- | --- |
| `Get-Location` | Displays the current location |
| `Get-ChildItem` | Lists child objects |
| `Set-Location` | Changes the current location |
| `Get-Content` | Displays file contents |

---

## Get-Location

The `Get-Location` cmdlet displays the current working location.

### Command

```powershell
Get-Location
```

### Example Output

```text
Path
----
C:\Users\ExampleUser
```

### Common Aliases

```powershell
pwd
```

```powershell
gl
```

Both aliases can invoke `Get-Location`.

---

## Get-ChildItem

The `Get-ChildItem` cmdlet displays objects within the current or specified location.

### Command

```powershell
Get-ChildItem
```

### Abbreviated Example Output

```text
Directory: C:\Users\ExampleUser

Mode       LastWriteTime       Length Name
----       -------------       ------ ----
d-----     [DATE]                     Desktop
d-----     [DATE]                     Documents
d-----     [DATE]                     Downloads
d-----     [DATE]                     Favorites
d-----     [DATE]                     Music
d-----     [DATE]                     Pictures
```

### Output Properties

| Property | Description |
| --- | --- |
| Mode | Displays item attributes |
| LastWriteTime | Displays the last modification timestamp |
| Length | Displays file size in bytes |
| Name | Displays the item name |

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the location to enumerate |
| `-Recurse` | Enumerates child locations recursively |
| `-Force` | Includes items normally omitted, such as hidden items |
| `-File` | Returns filesystem files |
| `-Directory` | Returns filesystem directories |
| `-Filter` | Filters results using provider-supported patterns |

### List a Specific Directory

```powershell
Get-ChildItem -Path C:\Users
```

### Display Hidden Items

```powershell
Get-ChildItem -Force
```

### Display Files Only

```powershell
Get-ChildItem -File
```

### Display Directories Only

```powershell
Get-ChildItem -Directory
```

### Recursively Enumerate a Directory

```powershell
Get-ChildItem -Path .\Documents -Recurse
```

### Common Aliases

```powershell
ls
```

```powershell
dir
```

```powershell
gci
```

Alias availability may vary by platform and PowerShell version.

---

## Set-Location

The `Set-Location` cmdlet changes the current working location.

### Relative Path

```powershell
Set-Location .\Documents\
```

### Absolute Path

```powershell
Set-Location C:\Users\ExampleUser\Documents
```

### Verify Current Location

```powershell
Get-Location
```

### Expected Output

```text
Path
----
C:\Users\ExampleUser\Documents
```

### Navigation Examples

| Command | Description |
| --- | --- |
| `Set-Location ..` | Moves to the parent directory |
| `Set-Location .` | References the current directory |
| `Set-Location \` | Moves to the root of the current drive |
| `Set-Location C:\` | Moves to the root of the C drive |
| `Set-Location $HOME` | Moves to the current user's home directory |
| `Set-Location D:\` | Changes to the D drive, if available |

### Common Aliases

```powershell
cd
```

```powershell
sl
```

```powershell
chdir
```

### Navigate to the Downloads Directory

```powershell
Set-Location "$env:USERPROFILE\Downloads"
```

Equivalent shorter command:

```powershell
cd "$HOME\Downloads"
```

---

## Get-Content

The `Get-Content` cmdlet retrieves the contents of a file or another supported provider item.

### Command

```powershell
Get-Content Readme.md
```

### Example Output

```text
# Example README

This file contains project documentation.
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the file path |
| `-TotalCount` | Returns a specified number of initial lines |
| `-Tail` | Returns a specified number of final lines |
| `-Raw` | Returns the file contents as a single string |
| `-Wait` | Waits for additional content to be appended |

### Display a File

```powershell
Get-Content -Path .\Readme.md
```

### Display the First Five Lines

```powershell
Get-Content .\Readme.md -TotalCount 5
```

### Display the Last Five Lines

```powershell
Get-Content .\Readme.md -Tail 5
```

### Monitor an Authorized Log File

```powershell
Get-Content .\application.log -Tail 10 -Wait
```

### Common Aliases

```powershell
cat
```

```powershell
type
```

```powershell
gc
```

---

## PowerShell Providers

PowerShell can navigate data stores beyond the traditional filesystem.

Providers expose different resources through a consistent command interface.

### Display Available Providers

```powershell
Get-PSProvider
```

### Display Available PowerShell Drives

```powershell
Get-PSDrive
```

### Common PowerShell Drives

| Drive | Description |
| --- | --- |
| `C:` | Filesystem drive |
| `Env:` | Environment variables |
| `Alias:` | PowerShell aliases |
| `Function:` | PowerShell functions |
| `Variable:` | PowerShell variables |
| `HKCU:` | Current user registry |
| `HKLM:` | Local machine registry |

Provider availability depends on the operating system and loaded modules.

### Display Environment Variables

```powershell
Get-ChildItem Env:
```

### Display Registry Subkeys

```powershell
Get-ChildItem HKCU:\Software
```

This demonstrates how the same PowerShell navigation cmdlets can operate against different data stores.

---

## Tips and Tricks for PowerShell Usage

PowerShell provides several features that improve command discovery, navigation, and interactive productivity.

---

## Get-Command

The `Get-Command` cmdlet discovers commands available to PowerShell.

### Command

```powershell
Get-Command
```

### Abbreviated Example Output

```text
CommandType     Name              Version    Source
-----------     ----              -------    ------
Alias           Add-AppPackage
Cmdlet          Get-Acl
Cmdlet          Get-Alias
Cmdlet          Get-ChildItem
Cmdlet          Get-Command
Cmdlet          Get-Content
Cmdlet          Get-Service
```

### Output Properties

| Property | Description |
| --- | --- |
| CommandType | Identifies the command category |
| Name | Displays the command name |
| Version | Displays associated version information |
| Source | Identifies the associated module or command source |

### Common Command Types

| Command Type | Description |
| --- | --- |
| Alias | Alternate command name |
| Function | Reusable PowerShell instructions |
| Cmdlet | PowerShell command |
| Application | External executable |
| ExternalScript | External script file |
| Filter | Specialized PowerShell function |

---

## Filtering Get-Command by Verb

The `-Verb` parameter filters commands by their verb.

### Command

```powershell
Get-Command -Verb Get
```

### Abbreviated Example Output

```text
CommandType     Name
-----------     ----
Cmdlet          Get-Acl
Cmdlet          Get-Alias
Cmdlet          Get-ChildItem
Cmdlet          Get-Content
Cmdlet          Get-Location
Cmdlet          Get-Service
```

### Search Using a Wildcard

```powershell
Get-Command Get-*
```

### Discover Modification Commands

```powershell
Get-Command -Verb Set
```

### Discover Creation Commands

```powershell
Get-Command -Verb New
```

---

## Filtering Get-Command by Noun

The `-Noun` parameter filters commands by their noun.

### Command

```powershell
Get-Command -Noun Windows*
```

### Abbreviated Example Output

```text
CommandType     Name
-----------     ----
Function        Get-WindowsUpdateLog
Cmdlet          Add-WindowsCapability
Cmdlet          Add-WindowsDriver
Cmdlet          Add-WindowsImage
Cmdlet          Add-WindowsPackage
Cmdlet          Enable-WindowsOptionalFeature
```

### Discover Service Commands

```powershell
Get-Command -Noun Service
```

### Discover Scheduled Task Commands

```powershell
Get-Command -Noun ScheduledTask*
```

### Discover Event Log Commands

```powershell
Get-Command -Noun *Event*
```

---

## Filtering Get-Command by Command Type

### Display Cmdlets

```powershell
Get-Command -CommandType Cmdlet
```

### Display Aliases

```powershell
Get-Command -CommandType Alias
```

### Display Functions

```powershell
Get-Command -CommandType Function
```

### Display External Applications

```powershell
Get-Command -CommandType Application
```

---

## Get-Command and Get-Help Workflow

The combination of `Get-Command` and `Get-Help` allows users to discover unfamiliar commands without memorizing every available cmdlet.

```text
Identify Required Operation
           |
           v
Search Using Get-Command
           |
           v
Identify Relevant Cmdlet
           |
           v
Review Get-Help
           |
           v
Review Examples and Parameters
           |
           v
Execute Authorized Command
           |
           v
Validate Results
```

### Example

Discover commands related to services:

```powershell
Get-Command -Noun Service
```

Review the selected command:

```powershell
Get-Help Get-Service -Examples
```

Execute the command:

```powershell
Get-Service
```

---

## PowerShell Command History

PowerShell maintains command history through two separate mechanisms.

| History Mechanism | Description |
| --- | --- |
| Session History | Maintains commands from the current PowerShell session |
| PSReadLine History | May persist interactive command history between sessions |

These mechanisms have separate settings and storage behavior.

---

## Session History

The `Get-History` cmdlet displays commands executed during the current session.

### Command

```powershell
Get-History
```

### Example Output

```text
Id CommandLine
-- -----------
 1 Get-Command
 2 Clear-Host
 3 Get-Command -Verb Set
 4 Get-Command -Verb Get
 5 Get-Module
 6 Get-History
 7 ipconfig /all
 8 arp -a
 9 Get-Help
10 Get-Help Get-Module
```

### Display a Specific History Entry

```powershell
Get-History -Id 8
```

### Display Recent History Entries

```powershell
Get-History -Count 5
```

### Reexecute a Previous Command

```powershell
Invoke-History -Id 8
```

### Alias

```powershell
r 8
```

Always review the selected history entry before executing it again.

---

## Session History Configuration

The `$MaximumHistoryCount` variable controls the maximum number of entries retained in PowerShell session history.

### Display Current Configuration

```powershell
$MaximumHistoryCount
```

A commonly encountered default is:

```text
4096
```

### Modify the Current Session History Limit

```powershell
$MaximumHistoryCount = 8192
```

This setting does not control the separate PSReadLine persistent history limit.

Session history normally disappears when the associated PowerShell session terminates.

---

## PSReadLine

PSReadLine is a PowerShell module that provides enhanced interactive command-line functionality.

### Features

- Command-line editing.
- Syntax highlighting.
- Command history.
- Searchable history.
- Keyboard shortcuts.
- Command prediction.
- Persistent history storage.
- Configurable editing behavior.

### Check Whether PSReadLine Is Loaded

```powershell
Get-Module PSReadLine
```

### Display Available PSReadLine Modules

```powershell
Get-Module -Name PSReadLine -ListAvailable
```

### Display PSReadLine Configuration

```powershell
Get-PSReadLineOption
```

---

## PSReadLine Persistent History

On Windows, PSReadLine history is commonly stored within the user's application data directory.

### Typical Directory

```text
%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine
```

### Typical History Filename

```text
ConsoleHost_history.txt
```

### Typical Full Path

```text
C:\Users\ExampleUser\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

The filename and storage location may vary depending on the host application, platform, and configuration.

### Determine the Actual History File Location

```powershell
(Get-PSReadLineOption).HistorySavePath
```

### Display History From the Current User's Configured History File

```powershell
Get-Content (Get-PSReadLineOption).HistorySavePath
```

### Abbreviated Example Output

```text
Get-Module
Get-ChildItem Env:
Get-ExecutionPolicy
Clear-Host
Get-Service
Get-Location
```

### Display History Configuration Properties

```powershell
Get-PSReadLineOption |
    Select-Object HistorySavePath,
                  HistorySaveStyle,
                  MaximumHistoryCount
```

---

## Session History vs. PSReadLine History

| Feature | Session History | PSReadLine History |
| --- | --- | --- |
| Primary Command | `Get-History` | `Get-PSReadLineOption` |
| Scope | Current session | Configured user and host history |
| Persistent Storage | Normally no | Depending on configuration |
| Storage Location | Session memory | Configured history file |
| Command Recall | `Invoke-History` | Interactive history navigation |
| Configuration | `$MaximumHistoryCount` | PSReadLine options |
| Sensitive Data Filtering | No equivalent automatic filtering | Version-dependent filtering |

PSReadLine history should not be interpreted as a complete record of all PowerShell activity on a host.

---

## Sensitive Information in PowerShell History

Modern PSReadLine versions attempt to prevent certain sensitive commands from being saved to persistent history.

Examples of potentially sensitive terms include:

- `password`
- `asplaintext`
- `token`
- `apikey`
- `secret`

However, filtering behavior depends on the PSReadLine version and command structure.

It should not be relied upon as a guarantee that credentials or other sensitive information will never be recorded.

### Security Considerations

- Avoid entering plaintext credentials directly into commands.
- Avoid exposing API keys and authentication tokens.
- Review history before sharing terminal output.
- Redact confidential information from documentation.
- Preserve relevant history during authorized investigations.
- Do not treat missing history entries as proof that commands were never executed.

---

## Clear Screen

The `Clear-Host` cmdlet clears the visible terminal display.

### Command

```powershell
Clear-Host
```

### Common Aliases

```powershell
clear
```

```powershell
cls
```

Clearing the screen does not remove:

- Session variables.
- Loaded modules.
- Functions.
- PowerShell objects.
- Command history.
- Persistent history files.
- Windows event logs.

It only clears the current terminal display.

---

## PowerShell Hotkeys

Keyboard shortcuts improve productivity when operating within a command-line environment.

| Hotkey | Description |
| --- | --- |
| `Ctrl+C` | Interrupts an operation or cancels input |
| `Ctrl+R` | Searches command history backward |
| `Ctrl+L` | Clears the terminal display |
| `Ctrl+Alt+Shift+?` | Displays key bindings in supported configurations |
| `Escape` | Clears or cancels current input in supported configurations |
| `Up Arrow` | Navigates backward through command history |
| `Down Arrow` | Navigates forward through command history |
| `Tab` | Cycles through command completion suggestions |
| `Shift+Tab` | Cycles backward through completion suggestions |
| `F7` | Displays interactive history in supported console configurations |
| `Home` | Moves the cursor to the beginning of the line |
| `End` | Moves the cursor to the end of the line |

Keyboard shortcuts depend on the terminal host, PSReadLine version, editing mode, and configured key bindings.

### Display Configured PSReadLine Key Bindings

```powershell
Get-PSReadLineKeyHandler
```

### Display a Specific Key Binding

```powershell
Get-PSReadLineKeyHandler -Chord Ctrl+r
```

---

## Tab Completion

PowerShell supports interactive completion of commands, parameters, paths, and other supported values.

### Completion Examples

Typing:

```powershell
Get-Serv
```

Then pressing `Tab` may complete the command to:

```powershell
Get-Service
```

Typing:

```powershell
Get-Service -Na
```

Then pressing `Tab` may complete the parameter to:

```powershell
Get-Service -Name
```

### Path Completion

Typing:

```powershell
Set-Location C:\Users\
```

Then pressing `Tab` cycles through available completion suggestions.

### Completion Controls

| Key | Description |
| --- | --- |
| `Tab` | Cycles forward through completion options |
| `Shift+Tab` | Cycles backward through completion options |

Tab completion reduces typing errors and assists with discovering valid command parameters.

---

## PowerShell Aliases

An alias is an alternate name associated with a command, cmdlet, function, or executable.

Aliases provide shorter command names and can make interactive PowerShell usage more efficient.

### Display Available Aliases

```powershell
Get-Alias
```

### Abbreviated Example Output

```text
CommandType     Name
-----------     ----
Alias           % -> ForEach-Object
Alias           ? -> Where-Object
Alias           ac -> Add-Content
Alias           cat -> Get-Content
Alias           cd -> Set-Location
Alias           chdir -> Set-Location
Alias           clc -> Clear-Content
Alias           clear -> Clear-Host
Alias           cls -> Clear-Host
Alias           compare -> Compare-Object
Alias           copy -> Copy-Item
Alias           cp -> Copy-Item
Alias           del -> Remove-Item
Alias           diff -> Compare-Object
Alias           dir -> Get-ChildItem
```

### Get-Alias Alias

The `Get-Alias` cmdlet itself has an alias:

```powershell
gal
```

### Query a Specific Alias

```powershell
Get-Alias -Name cd
```

### Example Output

```text
CommandType     Name
-----------     ----
Alias           cd -> Set-Location
```

### Find Aliases Associated With a Cmdlet

```powershell
Get-Alias -Definition Get-ChildItem
```

---

## Creating PowerShell Aliases

The `Set-Alias` cmdlet creates or modifies an alias.

### General Syntax

```powershell
Set-Alias -Name <ALIAS> -Value <COMMAND>
```

### Example

```powershell
Set-Alias -Name gh -Value Get-Help
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Set-Alias` | Creates or modifies an alias |
| `-Name gh` | Specifies the alias name |
| `-Value Get-Help` | Specifies the associated command |

### Verify the Alias

```powershell
Get-Alias -Name gh
```

### Example Output

```text
CommandType     Name
-----------     ----
Alias           gh -> Get-Help
```

### Execute the Alias

```powershell
gh Get-Service
```

This is equivalent to:

```powershell
Get-Help Get-Service
```

Aliases created during an interactive session are normally temporary unless configured through a PowerShell profile or another persistence mechanism.

> **Note:** Check for existing command names before creating aliases. For example, `gh` may already refer to the GitHub CLI executable.

---

## Common PowerShell Aliases

| Alias | Associated Cmdlet | Description |
| --- | --- | --- |
| `pwd` | `Get-Location` | Displays the current location |
| `gl` | `Get-Location` | Displays the current location |
| `ls` | `Get-ChildItem` | Lists child objects |
| `dir` | `Get-ChildItem` | Lists child objects |
| `gci` | `Get-ChildItem` | Lists child objects |
| `cd` | `Set-Location` | Changes location |
| `sl` | `Set-Location` | Changes location |
| `chdir` | `Set-Location` | Changes location |
| `cat` | `Get-Content` | Displays content |
| `type` | `Get-Content` | Displays content |
| `gc` | `Get-Content` | Displays content |
| `clear` | `Clear-Host` | Clears the display |
| `cls` | `Clear-Host` | Clears the display |
| `gal` | `Get-Alias` | Displays aliases |
| `gcm` | `Get-Command` | Discovers commands |
| `gmi` | `Get-Member` | Displays object properties and methods |
| `fl` | `Format-List` | Formats output as a list |
| `ft` | `Format-Table` | Formats output as a table |
| `sls` | `Select-String` | Searches text |
| `?` | `Where-Object` | Filters objects |
| `%` | `ForEach-Object` | Processes individual objects |
| `r` | `Invoke-History` | Executes a history entry |
| `cp` | `Copy-Item` | Copies objects |
| `mv` | `Move-Item` | Moves objects |
| `rm` | `Remove-Item` | Removes objects |

### Version-Dependent Aliases

| Alias | Possible Associated Command |
| --- | --- |
| `curl` | `Invoke-WebRequest` |
| `wget` | `Invoke-WebRequest` |
| `sc` | `Set-Content` |
| `man` | `help` |

Some aliases are associated with Windows PowerShell 5.1 and may not exist in modern PowerShell versions.

Use `Get-Alias` or `Get-Command` to verify how a command resolves on the current system.

---

## CMD and PowerShell Command Conflicts

Some Windows executables share names with PowerShell aliases.

This may cause unexpected behavior when executing traditional Windows commands from PowerShell.

| CMD Command | Possible PowerShell Alias | Explicit Windows Executable |
| --- | --- | --- |
| `where` | `Where-Object` | `where.exe` |
| `sc` | `Set-Content` | `sc.exe` |
| `fc` | `Format-Custom` | `fc.exe` |
| `sort` | `Sort-Object` | `sort.exe` |
| `curl` | `Invoke-WebRequest` | `curl.exe` |

### Example: WHERE Command

Executing the following command in PowerShell may invoke `Where-Object` rather than the Windows WHERE utility:

```powershell
where /R C:\ example.txt
```

Explicitly invoke the Windows executable:

```powershell
where.exe /R C:\ example.txt
```

### Example: Service Controller

Explicitly invoke the Windows Service Controller:

```powershell
sc.exe query Spooler
```

### Example: File Comparison

```powershell
fc.exe file1.txt file2.txt
```

### Identify Command Resolution

```powershell
Get-Command where -All
```

```powershell
Get-Command sc -All
```

```powershell
Get-Command curl -All
```

Using explicit executable names helps prevent unintended command execution.

---

## PowerShell Command Precedence

When multiple commands share the same name, PowerShell generally resolves them according to command precedence.

```text
Alias
  |
  v
Function
  |
  v
Cmdlet
  |
  v
External Executable
```

Specifying an explicit executable name or full path can help resolve command ambiguity.

### Example

```powershell
Get-Command where -All
```

This displays available commands matching the specified name.

---

## PowerShell Security Monitoring

PowerShell activity can provide valuable evidence during authorized security investigations.

### Potential Evidence Sources

| Evidence Source | Purpose |
| --- | --- |
| Session History | Reviews commands from an available session |
| PSReadLine History | Reviews configured persistent interactive history |
| Script Block Logging | Records script block content when configured |
| Module Logging | Records supported module and pipeline activity |
| Transcription | Records supported interactive session activity |
| Process Creation Logs | Identifies PowerShell process execution |
| EDR Telemetry | Correlates process, file, and network activity |

### Windows PowerShell Operational Log

```text
Event Viewer
│
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── PowerShell
                └── Operational
```

Modern PowerShell may use a separate PowerShellCore operational log.

### Common Security-Relevant Event IDs

| Event ID | Log Source | Description |
| --- | --- | --- |
| `4103` | PowerShell Operational | Module logging and pipeline execution details |
| `4104` | PowerShell Operational | Script block logging |
| `4688` | Windows Security | New process creation |

Event availability depends on PowerShell version, auditing configuration, and applicable logging policies.

### Query Recent Windows PowerShell Events

```powershell
Get-WinEvent `
    -LogName "Microsoft-Windows-PowerShell/Operational" `
    -MaxEvents 10
```

### Query Script Block Logging Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    ID = 4104
}
```

Appropriate permissions and logging configuration are required.

---

## MITRE ATT&CK Mapping

PowerShell and CMD activity may correspond to MITRE ATT&CK techniques when associated with malicious behavior.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1059 | Command and Scripting Interpreter | Abuse of command interpreters |
| T1059.001 | PowerShell | Unauthorized PowerShell execution |
| T1059.003 | Windows Command Shell | Unauthorized CMD execution |
| T1082 | System Information Discovery | System information enumeration |
| T1083 | File and Directory Discovery | Filesystem enumeration |
| T1007 | System Service Discovery | Service enumeration |
| T1016 | System Network Configuration Discovery | Network configuration enumeration |

PowerShell execution alone does not establish malicious activity.

Security classifications require supporting evidence, authorization context, and investigation of surrounding behavior.

---

## CMD vs. PowerShell Command Reference

| Operation | CMD | PowerShell |
| --- | --- | --- |
| Display current directory | `cd` | `Get-Location` |
| List directory contents | `dir` | `Get-ChildItem` |
| Change directory | `cd` | `Set-Location` |
| Display file contents | `type` | `Get-Content` |
| Create directory | `mkdir` | `New-Item -ItemType Directory` |
| Copy file | `copy` | `Copy-Item` |
| Move file | `move` | `Move-Item` |
| Delete file | `del` | `Remove-Item` |
| Rename file | `ren` | `Rename-Item` |
| Clear screen | `cls` | `Clear-Host` |
| Search text | `findstr` | `Select-String` |
| Display command history | `doskey /history` | `Get-History` |
| Display help | `help` | `Get-Help` |
| Discover commands | `where.exe` | `Get-Command` |
| Display environment variables | `set` | `Get-ChildItem Env:` |
| Query services | `sc query` | `Get-Service` |
| Query scheduled tasks | `schtasks /query` | `Get-ScheduledTask` |
| Query event logs | `wevtutil qe` | `Get-WinEvent` |

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `powershell.exe` | Launches Windows PowerShell |
| `pwsh.exe` | Launches modern PowerShell |
| `cmd.exe` | Launches Command Prompt |
| `$PSVersionTable` | Displays PowerShell version information |
| `Get-Help` | Displays PowerShell help |
| `Get-Help <COMMAND> -Examples` | Displays command examples |
| `Get-Help <COMMAND> -Detailed` | Displays detailed help |
| `Get-Help <COMMAND> -Full` | Displays complete help |
| `Get-Help <COMMAND> -Online` | Opens online documentation |
| `Update-Help` | Updates installed help files |
| `Get-Location` | Displays the current location |
| `Get-ChildItem` | Lists child objects |
| `Set-Location <PATH>` | Changes the current location |
| `Get-Content <FILE>` | Displays file contents |
| `Get-Command` | Discovers available commands |
| `Get-Command -Verb Get` | Filters commands by verb |
| `Get-Command -Noun Service` | Filters commands by noun |
| `Get-Command <NAME> -All` | Displays matching command definitions |
| `Get-Verb` | Displays approved PowerShell verbs |
| `Get-History` | Displays session history |
| `Invoke-History -Id <ID>` | Executes a previous command |
| `$MaximumHistoryCount` | Displays the session history limit |
| `Get-PSReadLineOption` | Displays PSReadLine configuration |
| `Get-PSReadLineKeyHandler` | Displays configured keyboard shortcuts |
| `(Get-PSReadLineOption).HistorySavePath` | Displays persistent history location |
| `Clear-Host` | Clears the terminal display |
| `Get-Alias` | Displays available aliases |
| `Set-Alias -Name <NAME> -Value <COMMAND>` | Creates or modifies an alias |
| `Get-PSProvider` | Displays available providers |
| `Get-PSDrive` | Displays available PowerShell drives |
| `Get-Module` | Displays loaded modules |
| `Get-Module -ListAvailable` | Displays available modules |

---

## Key Takeaways

- CMD and PowerShell are distinct command-line environments.
- PowerShell is both a command-line shell and scripting language.
- Modern PowerShell supports Windows, Linux, and macOS.
- PowerShell utilizes .NET and structured objects.
- CMD pipelines primarily transfer textual output.
- PowerShell cmdlets generally follow a Verb-Noun convention.
- Get-Help provides integrated command documentation.
- Get-Command assists with discovering unfamiliar commands.
- PowerShell providers expose multiple types of data stores.
- Get-Location, Get-ChildItem, and Set-Location support navigation.
- Get-Content retrieves file contents.
- Session history and PSReadLine history are separate mechanisms.
- PSReadLine may preserve interactive history between sessions.
- Clearing the terminal does not erase command history.
- Tab completion improves command-line productivity.
- Aliases provide alternate command names.
- Some PowerShell aliases conflict with Windows executables.
- Explicit executable names help resolve command conflicts.
- PowerShell logging provides valuable security investigation evidence.
- Understanding command functionality is more important than memorizing every available command.

---

## Official References

- [Microsoft - PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft - What Is PowerShell?](https://learn.microsoft.com/en-us/powershell/scripting/overview)
- [Microsoft - Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help)
- [Microsoft - Update-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/update-help)
- [Microsoft - Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command)
- [Microsoft - Get-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location)
- [Microsoft - Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem)
- [Microsoft - Set-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location)
- [Microsoft - Get-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content)
- [Microsoft - Get-History](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-history)
- [Microsoft - PSReadLine](https://learn.microsoft.com/en-us/powershell/module/psreadline/)
- [Microsoft - Get-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-alias)
- [Microsoft - Set-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/set-alias)
- [Microsoft - Command Precedence](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence)
- [GitHub - PowerShell](https://github.com/PowerShell/PowerShell)
- [GitHub - Windows Terminal](https://github.com/microsoft/terminal)
- [MITRE ATT&CK - PowerShell](https://attack.mitre.org/techniques/T1059/001/)
- [MITRE ATT&CK - Windows Command Shell](https://attack.mitre.org/techniques/T1059/003/)

---

Question 1
What command string can we use to view the help documentation for the command Get-Location? (full string)
- **Answer:** [REDACTED]

Question 2
What command can we use to show us our current location on the host system?
- **Answer:** [REDACTED]

Question 3
What hotkey can be used to clear our input line completely?
- **Answer:** [REDACTED]

---
