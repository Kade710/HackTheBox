---

---

# All About Cmdlets and Modules

## Overview

PowerShell's modular architecture allows administrators and cybersecurity professionals to extend its functionality through cmdlets, functions, scripts, and modules.

Modules provide reusable functionality that can be installed, imported, and shared across PowerShell environments.

## Learning Objectives

- Understand PowerShell cmdlets.
- Understand PowerShell modules.
- Identify PowerShell module components.
- Understand module manifests.
- Enumerate installed and loaded modules.
- Import PowerShell modules.
- Understand PowerShell module search paths.
- Understand execution policies and scopes.
- Discover commands within imported modules.
- Find and install modules from PowerShell Gallery.
- Identify commonly used administrative and cybersecurity modules.

---

## PowerShell Cmdlets

A cmdlet is a specialized PowerShell command designed to perform a specific operation involving PowerShell objects.

Cmdlets generally follow a Verb-Noun naming convention.

```text
Verb-Noun
```

### Example

```powershell
Test-WSMan
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Test` | Verb describing the operation |
| `-` | Separates the verb and noun |
| `WSMan` | Noun identifying the resource or functionality |

The naming convention makes PowerShell commands easier to understand and discover.

### Common Cmdlets

| Cmdlet | Description |
| --- | --- |
| `Get-Command` | Discovers available commands |
| `Get-Help` | Displays command documentation |
| `Get-Member` | Displays object properties and methods |
| `Get-Service` | Retrieves Windows service information |
| `Get-Location` | Displays the current working location |
| `Import-Module` | Imports a PowerShell module |
| `Get-Module` | Retrieves module information |
| `Test-WSMan` | Tests WS-Management availability |

---

## Cmdlets vs. Functions

Cmdlets and functions provide reusable PowerShell functionality but differ in their implementation.

| Feature | Cmdlet | Function |
| --- | --- | --- |
| Implementation | Typically compiled .NET code | PowerShell scripting language |
| Naming Convention | Verb-Noun | Verb-Noun recommended |
| Compilation | Generally compiled | Interpreted by PowerShell |
| Distribution | Binary modules or assemblies | Scripts or script modules |
| Object Support | Yes | Yes |
| Pipeline Support | Yes | Supported when appropriately implemented |
| Reusability | Yes | Yes |

Although cmdlets and functions may appear similar during execution, they are different PowerShell command types.

---

## Identifying Command Types

The `Get-Command` cmdlet identifies available commands and their associated command types.

### Command

```powershell
Get-Command
```

### Example Output

```text
CommandType     Name
-----------     ----
Alias           cd
Cmdlet          Get-Command
Cmdlet          Get-Help
Function        Example-Function
Application     cmd.exe
ExternalScript  Example.ps1
```

### Command Types

| Command Type | Description |
| --- | --- |
| Alias | Alternate command name |
| Cmdlet | Compiled PowerShell command |
| Function | Reusable PowerShell instructions |
| Application | External executable |
| ExternalScript | External PowerShell script |
| Filter | Specialized PowerShell function |

### Identify a Specific Command

```powershell
Get-Command Get-Location
```

### Display Cmdlets Only

```powershell
Get-Command -CommandType Cmdlet
```

### Display Functions Only

```powershell
Get-Command -CommandType Function
```

---

## Examining Cmdlet Functionality

PowerShell provides several methods for examining commands and their returned objects.

### Display Command Documentation

```powershell
Get-Help Get-Location
```

### Display Command Examples

```powershell
Get-Help Get-Location -Examples
```

### Display Complete Documentation

```powershell
Get-Help Get-Location -Full
```

### Examine Returned Object Properties

```powershell
Get-Location | Get-Member
```

### Command Comparison

| Command | Purpose |
| --- | --- |
| `Get-Command` | Identifies available commands and command metadata |
| `Get-Help` | Explains command syntax and functionality |
| `Get-Member` | Examines properties and methods of objects |

`Get-Member` primarily examines objects rather than providing command usage documentation.

---

## PowerShell Modules

A PowerShell module is a reusable collection of functionality that extends the PowerShell environment.

Modules may contain:

- Cmdlets.
- Functions.
- Script files.
- Compiled assemblies.
- Module manifests.
- Help documentation.
- Configuration resources.
- Supporting files.

### Module Architecture

```text
PowerShell Module
│
├── Cmdlets
├── Functions
├── Scripts
├── Assemblies
├── Module Manifest
├── Help Documentation
└── Supporting Resources
```

Modules allow related functionality to be organized and distributed as a single package.

---

## PowerShell Module File Extensions

| Extension | Description |
| --- | --- |
| `.ps1` | PowerShell script file |
| `.psm1` | PowerShell script module |
| `.psd1` | PowerShell data file or module manifest |
| `.dll` | Compiled assembly, potentially containing binary cmdlets |
| `.ps1xml` | PowerShell formatting or type configuration file |

### Example Module Structure

```text
ExampleModule/
│
├── ExampleModule.psd1
├── ExampleModule.psm1
├── Public/
│   └── Get-Example.ps1
├── Private/
│   └── Helper.ps1
├── Tests/
└── README.md
```

Not every module requires all these components.

---

## PowerShell Module Types

| Module Type | Description |
| --- | --- |
| Script | Module implemented using PowerShell scripts |
| Binary | Module containing compiled assemblies |
| Manifest | Module organized through a module manifest |
| Dynamic | Module created dynamically within a PowerShell session |

The module type can be identified using `Get-Module`.

---

## PowerSploit

PowerSploit is a collection of PowerShell tools developed for authorized Windows and Active Directory security assessments.

The project contains several modules and supporting scripts, including PowerView.

### PowerSploit Project

- Repository: [PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit)
- Language: PowerShell
- Primary Environment: Windows
- Project Status: Archived

The original course material uses PowerSploit to demonstrate PowerShell module structure, importing modules, and discovering exported commands.

Because PowerSploit is archived, compatibility and maintenance should be evaluated before use.

---

## PowerShell Module Manifests

A PowerShell module manifest is a data file that describes the configuration, metadata, dependencies, and exported functionality of a module.

### File Extension

```text
.psd1
```

### Example

```text
PowerSploit.psd1
```

### Common Manifest Properties

| Property | Description |
| --- | --- |
| `RootModule` | Identifies the primary module file |
| `ModuleVersion` | Specifies the module version |
| `GUID` | Provides a unique module identifier |
| `Author` | Identifies the module author |
| `CompanyName` | Identifies the associated organization |
| `Copyright` | Specifies copyright information |
| `Description` | Describes the module |
| `PowerShellVersion` | Specifies the required PowerShell version |
| `RequiredModules` | Identifies module dependencies |
| `NestedModules` | Identifies additional modules to load |
| `FunctionsToExport` | Identifies exported functions |
| `CmdletsToExport` | Identifies exported cmdlets |
| `AliasesToExport` | Identifies exported aliases |
| `VariablesToExport` | Identifies exported variables |
| `PrivateData` | Contains additional module metadata |

---

## Example Module Manifest

The following is an illustrative module manifest.

```powershell
@{
    RootModule        = 'ExampleModule.psm1'
    ModuleVersion     = '1.0.0'
    Author            = 'Example Author'
    Description       = 'Example PowerShell module'
    PowerShellVersion = '5.1'
    FunctionsToExport = @('Get-Example')
    CmdletsToExport   = @()
    AliasesToExport   = @()
}
```

### Manifest Relationship

```text
ExampleModule.psd1
        |
        v
Module Metadata and Configuration
        |
        v
ExampleModule.psm1
        |
        v
Exported Functions and Commands
```

The manifest describes how the module should be loaded and what functionality it exposes.

---

## PowerShell Script Modules

A PowerShell script module contains PowerShell code that provides reusable functionality.

### File Extension

```text
.psm1
```

### Example

```text
PowerSploit.psm1
```

Script modules may contain:

- Functions.
- Variables.
- Aliases.
- Module initialization code.
- Additional module imports.
- Exported functionality.

---

## Examining PowerSploit.psm1

The original PowerSploit script module contains the following instruction:

```powershell
Get-ChildItem $PSScriptRoot |
    ? { $_.PSIsContainer -and !('Tests','docs' -contains $_.Name) } |
    % { Import-Module $_.FullName -DisableNameChecking }
```

### Expanded Version

```powershell
Get-ChildItem $PSScriptRoot |
    Where-Object {
        $_.PSIsContainer -and
        -not ('Tests', 'docs' -contains $_.Name)
    } |
    ForEach-Object {
        Import-Module $_.FullName -DisableNameChecking
    }
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-ChildItem` | Enumerates items in the specified directory |
| `$PSScriptRoot` | Identifies the directory containing the executing script |
| `Where-Object` | Filters returned objects |
| `?` | Alias for `Where-Object` |
| `$_` | Represents the current pipeline object |
| `PSIsContainer` | Indicates whether the object is a container |
| `-and` | Logical AND operator |
| `-not` | Logical negation operator |
| `!` | Alternate logical negation operator |
| `-contains` | Tests whether a collection contains a specified value |
| `ForEach-Object` | Processes each remaining pipeline object |
| `%` | Alias for `ForEach-Object` |
| `FullName` | Retrieves the object's full filesystem path |
| `Import-Module` | Imports the selected module |
| `-DisableNameChecking` | Suppresses warnings about unapproved verbs and prohibited command-name characters |

### Execution Workflow

```text
Identify Script Directory
           |
           v
Enumerate Directory Contents
           |
           v
Filter for Directories
           |
           v
Exclude Tests and docs
           |
           v
Process Remaining Directories
           |
           v
Import Associated Modules
```

This demonstrates how a parent module can automatically load several associated modules.

> **Note:** `-DisableNameChecking` suppresses naming-convention warnings. It does not prevent command-name collisions.

---

## PowerShell Automatic Variables

The PowerSploit example introduces several important PowerShell automatic variables.

| Variable | Description |
| --- | --- |
| `$PSScriptRoot` | Directory containing the executing script |
| `$PSCommandPath` | Full path of the executing script |
| `$_` | Current pipeline object |
| `$PSItem` | Alternative to `$_` |
| `$HOME` | Current user's home directory |
| `$PROFILE` | PowerShell profile path |
| `$PSVersionTable` | PowerShell version information |

### Display the Current User's Home Directory

```powershell
$HOME
```

### Display PowerShell Version Information

```powershell
$PSVersionTable
```

### Display the PowerShell Profile Path

```powershell
$PROFILE
```

---

## Using PowerShell Modules

Before using a module, determine whether it is:

- Already loaded into the current session.
- Installed and available for import.
- Stored locally outside the standard module directories.
- Available through PowerShell Gallery.
- Available through an external source such as GitHub.

---

## Get-Module

The `Get-Module` cmdlet retrieves information about PowerShell modules.

### Display Currently Loaded Modules

```powershell
Get-Module
```

### Abbreviated Example Output

```text
ModuleType Version    Name
---------- -------    ----
Script     0.0        chocolateyProfile
Manifest   3.1.0.0    Microsoft.PowerShell.Management
Manifest   3.1.0.0    Microsoft.PowerShell.Utility
Script     0.7.3.1    posh-git
Script     2.0.0      PSReadLine
```

### Output Properties

| Property | Description |
| --- | --- |
| `ModuleType` | Identifies the module implementation type |
| `Version` | Displays the module version |
| `Name` | Identifies the module |
| `ExportedCommands` | Displays commands exported by the module |

---

## Listing Available Modules

The `-ListAvailable` parameter identifies modules available through PowerShell's configured module search paths.

### Command

```powershell
Get-Module -ListAvailable
```

### Abbreviated Example Output

```text
ModuleType Version    Name
---------- -------    ----
Script     1.1.0      PSSQLite
Script     1.0.1      Microsoft.PowerShell.Operation.Validation
Binary     1.0.0.1    PackageManagement
Script     3.4.0      Pester
Script     1.0.0.1    PowerShellGet
Script     2.0.0      PSReadLine
```

### Loaded vs. Available Modules

| Command | Description |
| --- | --- |
| `Get-Module` | Displays modules currently loaded into the session |
| `Get-Module -ListAvailable` | Displays discoverable modules, including loaded and unloaded modules |
| `Get-Module -Name <NAME>` | Displays information about a specified loaded module |
| `Get-Module -Name <NAME> -ListAvailable` | Searches for a specified available module |

### Search for a Specific Module

```powershell
Get-Module -Name ActiveDirectory -ListAvailable
```

### Display Module Paths

```powershell
Get-Module -ListAvailable |
    Select-Object Name, Version, Path
```

---

## Import-Module

The `Import-Module` cmdlet adds module functionality to the current PowerShell session.

### General Syntax

```powershell
Import-Module <MODULE_NAME>
```

### Import an Installed Module

```powershell
Import-Module Microsoft.PowerShell.Management
```

### Import a Local Script Module

```powershell
Import-Module .\ExampleModule.psm1
```

### Import a Module Manifest

```powershell
Import-Module .\ExampleModule.psd1
```

### Display Import-Module Documentation

```powershell
Get-Help Import-Module
```

### Display Usage Examples

```powershell
Get-Help Import-Module -Examples
```

---

## Import-Module Parameters

| Parameter | Description |
| --- | --- |
| `-Name` | Specifies the module name or path |
| `-Assembly` | Imports commands from a specified assembly |
| `-Force` | Forces the module to be reimported |
| `-Global` | Imports the module into the global session state |
| `-Scope` | Specifies the import scope |
| `-PassThru` | Returns an object representing the imported module |
| `-Prefix` | Adds a prefix to imported command nouns |
| `-NoClobber` | Prevents importing commands that would hide existing commands |
| `-DisableNameChecking` | Suppresses command naming warnings |
| `-RequiredVersion` | Specifies an exact module version |
| `-MinimumVersion` | Specifies a minimum module version |
| `-MaximumVersion` | Specifies a maximum module version |
| `-Function` | Selects functions to import |
| `-Cmdlet` | Selects cmdlets to import |
| `-Alias` | Selects aliases to import |
| `-Variable` | Selects variables to import |

### Import and Display Module Information

```powershell
Import-Module ExampleModule -PassThru
```

### Import a Specific Version

```powershell
Import-Module ExampleModule -RequiredVersion 1.0.0
```

### Reimport a Modified Module

```powershell
Import-Module .\ExampleModule.psm1 -Force
```

The example module must exist before these commands can execute successfully.

---

## Importing PowerSploit

The original course material demonstrates importing a locally available PowerSploit module within an authorized HTB laboratory environment.

### Import the Module Manifest

```powershell
Import-Module .\PowerSploit.psd1
```

### Verify the Module Was Loaded

```powershell
Get-Module -Name PowerSploit
```

### Discover Exported Commands

```powershell
Get-Command -Module PowerSploit
```

### Local Group Enumeration Example

```powershell
Get-NetLocalGroup
```

### Abbreviated Example Output

```text
ComputerName GroupName
------------ ---------
[REDACTED]   Administrators
[REDACTED]   Backup Operators
[REDACTED]   Event Log Readers
[REDACTED]   Guests
[REDACTED]   Remote Desktop Users
[REDACTED]   Remote Management Users
[REDACTED]   Users
```

Before importing the module, its exported functions may not be recognized by PowerShell.

After importing the module, the exported functionality becomes available to the current session.

### Native PowerShell Alternative

```powershell
Get-LocalGroup
```

The native command provides local group information without requiring PowerSploit.

---

## PowerShell Module Search Paths

PowerShell uses the `PSModulePath` environment variable to identify directories containing available modules.

### Display PSModulePath

```powershell
$env:PSModulePath
```

### Example Windows PowerShell Output

```text
C:\Users\ExampleUser\Documents\WindowsPowerShell\Modules;
C:\Program Files\WindowsPowerShell\Modules;
C:\Windows\System32\WindowsPowerShell\v1.0\Modules
```

The original environment variable contains a semicolon-separated list on Windows.

### Display Each Path Separately

```powershell
$env:PSModulePath -split ';'
```

### Cross-Platform Alternative

```powershell
$env:PSModulePath -split [IO.Path]::PathSeparator
```

---

## Common Module Directories

### Windows PowerShell 5.1

| Scope | Typical Directory |
| --- | --- |
| Current User | `$HOME\Documents\WindowsPowerShell\Modules` |
| All Users | `$env:ProgramFiles\WindowsPowerShell\Modules` |
| Built-in Modules | `$PSHOME\Modules` |

### PowerShell 7 on Windows

| Scope | Typical Directory |
| --- | --- |
| Current User | `$HOME\Documents\PowerShell\Modules` |
| All Users | `$env:ProgramFiles\PowerShell\Modules` |
| Built-in Modules | `$PSHOME\Modules` |

Actual locations may vary due to operating system configuration, redirected document folders, and PowerShell installation settings.

Use `$env:PSModulePath` to identify the actual configured directories.

---

## Module Discovery and Import Workflow

```text
Identify Required Functionality
             |
             v
Check Loaded Modules
             |
             v
Check Available Modules
             |
             v
Locate or Install Required Module
             |
             v
Review Module Contents
             |
             v
Import Module
             |
             v
Discover Exported Commands
             |
             v
Review Command Documentation
             |
             v
Execute Authorized Operation
```

---

## Automatic Module Loading

Modern PowerShell environments generally support automatic module loading.

When a command belonging to a discoverable module is executed, PowerShell may automatically import the associated module.

### Example

```powershell
Get-Service
```

PowerShell may automatically load the module providing `Get-Service` if it is not already loaded.

### Automatic Loading Configuration

```powershell
$PSModuleAutoLoadingPreference
```

### Configuration Values

| Value | Description |
| --- | --- |
| `All` | Automatically imports discoverable modules when needed |
| `ModuleQualified` | Automatically imports modules when module-qualified commands are used |
| `None` | Disables automatic module importing |

An undefined preference normally results in the default automatic loading behavior.

Modules stored outside configured search paths generally require explicit importing.

---

## Module-Qualified Commands

PowerShell allows a command to be invoked by specifying its associated module.

### Syntax

```text
ModuleName\CommandName
```

### Example

```powershell
Microsoft.PowerShell.Management\Get-Service
```

Module-qualified commands are useful when multiple modules export commands with identical names.

---

## Removing Modules From a Session

The `Remove-Module` cmdlet removes imported module functionality from the current session.

### Command

```powershell
Remove-Module ExampleModule
```

### Verify Removal

```powershell
Get-Module -Name ExampleModule
```

### Import vs. Remove vs. Uninstall

| Operation | Command | Purpose |
| --- | --- | --- |
| Import | `Import-Module` | Loads module functionality into the session |
| Remove | `Remove-Module` | Removes loaded module functionality from the session |
| Install | `Install-Module` | Installs a module on the system |
| Uninstall | `Uninstall-Module` | Removes a module installed through supported package-management mechanisms |

Removing a module from a session does not necessarily uninstall its files or reverse every action performed during its initialization.

---

## PowerShell Execution Policy

PowerShell execution policy is a safety feature that determines the conditions under which PowerShell loads configuration files and runs scripts.

Microsoft does not classify execution policy as a complete security boundary.

Execution policy should be considered alongside other security mechanisms, including:

- Windows Defender Application Control.
- AppLocker.
- Endpoint Detection and Response.
- Group Policy.
- Code signing.
- Filesystem permissions.
- PowerShell logging.

---

## Execution Policy Restrictions

A restrictive execution policy may prevent a PowerShell script or script module from loading.

### Example Error

```text
Import-Module : File ExampleModule.psm1 cannot be loaded
because running scripts is disabled on this system.

CategoryInfo          : SecurityError
FullyQualifiedErrorId : UnauthorizedAccess
```

This error indicates that script execution is restricted by the applicable policy.

It does not necessarily indicate that the module is corrupted or missing.

---

## Checking Execution Policy

The `Get-ExecutionPolicy` cmdlet retrieves PowerShell execution policy information.

### Display Effective Execution Policy

```powershell
Get-ExecutionPolicy
```

### Example Output

```text
Restricted
```

### Display All Execution Policy Scopes

```powershell
Get-ExecutionPolicy -List
```

### Example Output

```text
Scope          ExecutionPolicy
-----          ---------------
MachinePolicy  Undefined
UserPolicy     Undefined
Process        Undefined
CurrentUser    RemoteSigned
LocalMachine   Restricted
```

In this example, `RemoteSigned` is the effective policy because `CurrentUser` takes precedence over `LocalMachine`.

---

## Execution Policy Types

| Policy | Description |
| --- | --- |
| `Restricted` | Permits individual commands but restricts script execution |
| `AllSigned` | Requires scripts and configuration files to be signed by a trusted publisher |
| `RemoteSigned` | Requires downloaded scripts to be signed unless appropriately unblocked |
| `Unrestricted` | Permits unsigned scripts, with warnings under certain conditions |
| `Bypass` | Does not apply execution policy warnings or restrictions |
| `Undefined` | Indicates that no execution policy is configured at the specified scope |
| `Default` | Applies the default execution policy for the applicable Windows environment |

Execution policy behavior may differ between operating systems and PowerShell versions.

> **Important:** `Undefined` does not mean unrestricted execution. It removes the explicitly configured policy at that scope, allowing another applicable scope or the default policy to determine behavior.

---

## Execution Policy Scopes

Execution policies can be configured at different levels.

| Scope | Description |
| --- | --- |
| `MachinePolicy` | Policy configured through computer Group Policy |
| `UserPolicy` | Policy configured through user Group Policy |
| `Process` | Policy associated with the current PowerShell process |
| `CurrentUser` | Persistent policy associated with the current user |
| `LocalMachine` | Persistent policy associated with the local computer |

### Policy Precedence

```text
Highest Precedence
        |
        v
MachinePolicy
        |
        v
UserPolicy
        |
        v
Process
        |
        v
CurrentUser
        |
        v
LocalMachine
        |
        v
Lowest Precedence
```

Higher-precedence configured policies override lower-precedence policies.

Group Policy settings cannot be overridden simply by changing a lower-precedence execution policy scope.

---

## Execution Policy Management

The `Set-ExecutionPolicy` cmdlet manages execution policy configuration.

### Display Command Documentation

```powershell
Get-Help Set-ExecutionPolicy
```

### Display Supported Parameters

```powershell
Get-Help Set-ExecutionPolicy -Full
```

### Review Scope Documentation

```powershell
Get-Help Set-ExecutionPolicy -Parameter Scope
```

### Authorized Configuration Example

Configure a signed-script requirement for the current user:

```powershell
Set-ExecutionPolicy -ExecutionPolicy AllSigned -Scope CurrentUser
```

### Verify Configuration

```powershell
Get-ExecutionPolicy -List
```

### Administrative Considerations

- Record existing execution policy settings before making changes.
- Obtain authorization before modifying organizational policies.
- Understand the precedence of Group Policy.
- Avoid unnecessarily weakening script execution requirements.
- Review scripts and modules before executing them.
- Restore the original approved configuration after authorized testing.

The original course material also discusses process-level policy changes.

A process-scoped execution policy is temporary and normally disappears when the associated PowerShell process terminates.

Temporary policy changes may still generate security telemetry.

---

## Execution Policy Troubleshooting

```text
Script or Module Fails to Load
              |
              v
Review Error Message
              |
              v
Check Effective Execution Policy
              |
              v
Review All Policy Scopes
              |
              v
Verify Script Source and Signature
              |
              v
Review Organizational Requirements
              |
              v
Use Approved Configuration
              |
              v
Retry and Verify Results
```

Execution policy errors should be investigated rather than automatically treated as a reason to disable security safeguards.

---

## Reviewing Script Signatures

PowerShell provides the `Get-AuthenticodeSignature` cmdlet for examining digital signatures associated with files.

### Command

```powershell
Get-AuthenticodeSignature .\ExampleModule.psm1
```

### Common Signature Statuses

| Status | Description |
| --- | --- |
| `Valid` | Signature verification succeeded |
| `NotSigned` | File does not contain an applicable signature |
| `HashMismatch` | File contents do not match the signed hash |
| `NotTrusted` | Signature or publisher is not trusted |
| `UnknownError` | Signature verification encountered an unspecified error |

A valid signature does not independently establish that a script is safe or appropriate for execution.

---

## Reviewing File Integrity

The `Get-FileHash` cmdlet calculates a cryptographic hash of a file.

### Command

```powershell
Get-FileHash .\ExampleModule.psm1 -Algorithm SHA256
```

### Example Output

```text
Algorithm Hash          Path
--------- ----          ----
SHA256    [FILE HASH]   C:\Example\ExampleModule.psm1
```

A file hash can be compared against a trusted published hash to help verify file integrity.

A hash alone does not establish whether the file contains malicious functionality.

---

## Calling Commands From Within a Module

The `Get-Command` cmdlet can enumerate commands associated with a particular module.

### General Syntax

```powershell
Get-Command -Module <MODULE_NAME>
```

### Example

```powershell
Get-Command -Module PowerSploit
```

### Abbreviated Example Output

```text
CommandType Name                  Version Source
----------- ----                  ------- ------
Alias       Invoke-ShareFinder    3.0.0.0 PowerSploit
Function    Find-InterestingFile  3.0.0.0 PowerSploit
Function    Get-NetLocalGroup     3.0.0.0 PowerSploit
```

### Enumerate Functions From a Module

```powershell
Get-Command -Module PowerSploit -CommandType Function
```

### Enumerate Cmdlets From a Module

```powershell
Get-Command -Module Microsoft.PowerShell.Management -CommandType Cmdlet
```

### Display Selected Command Properties

```powershell
Get-Command -Module Microsoft.PowerShell.Management |
    Select-Object Name, CommandType, Version, Source
```

---

## PowerShell Gallery

PowerShell Gallery is an online repository containing PowerShell modules, scripts, and related resources.

### Official Website

[https://www.powershellgallery.com/](https://www.powershellgallery.com/)

PowerShell Gallery provides access to resources developed by Microsoft and third-party contributors.

### Common Uses

- Discovering administrative modules.
- Installing PowerShell modules.
- Downloading scripts.
- Updating existing modules.
- Publishing custom modules.
- Managing reusable automation tools.

Packages published to PowerShell Gallery should be reviewed before installation or execution.

---

## PowerShellGet

PowerShellGet is a module that provides functionality for discovering, installing, updating, and publishing PowerShell resources.

### Display Available Commands

```powershell
Get-Command -Module PowerShellGet
```

### Common PowerShellGet Commands

| Command | Description |
| --- | --- |
| `Find-Command` | Searches repositories for commands |
| `Find-Module` | Searches repositories for modules |
| `Find-Script` | Searches repositories for scripts |
| `Find-DscResource` | Searches for Desired State Configuration resources |
| `Find-RoleCapability` | Searches for role capability resources |
| `Get-InstalledModule` | Displays modules installed through PowerShellGet |
| `Get-InstalledScript` | Displays scripts installed through PowerShellGet |
| `Get-PSRepository` | Displays registered repositories |
| `Install-Module` | Installs a module |
| `Install-Script` | Installs a script |
| `Save-Module` | Downloads a module without installing it |
| `Save-Script` | Downloads a script without installing it |
| `Update-Module` | Updates an installed module |
| `Update-Script` | Updates an installed script |
| `Uninstall-Module` | Uninstalls a supported installed module |
| `Uninstall-Script` | Uninstalls a supported installed script |
| `Register-PSRepository` | Registers a repository |
| `Unregister-PSRepository` | Removes a repository registration |
| `Set-PSRepository` | Modifies repository configuration |
| `Publish-Module` | Publishes a module |
| `Publish-Script` | Publishes a script |
| `New-ScriptFileInfo` | Creates a script with metadata |
| `Test-ScriptFileInfo` | Validates script metadata |
| `Update-ScriptFileInfo` | Updates script metadata |
| `Update-ModuleManifest` | Updates a module manifest |

Command availability depends on the installed PowerShellGet version.

---

## Registered PowerShell Repositories

### Display Registered Repositories

```powershell
Get-PSRepository
```

### Example Output

```text
Name       InstallationPolicy SourceLocation
----       ------------------ --------------
PSGallery  Untrusted          https://www.powershellgallery.com/api/v2
```

### Repository Properties

| Property | Description |
| --- | --- |
| Name | Repository identifier |
| InstallationPolicy | Determines whether installation confirmation is required |
| SourceLocation | Repository package source |
| PublishLocation | Repository publishing endpoint, when configured |

A repository's installation policy does not guarantee the security of every package it contains.

---

## Finding PowerShell Modules

The `Find-Module` command searches registered repositories for available modules.

### General Syntax

```powershell
Find-Module -Name <MODULE_NAME>
```

### Example

```powershell
Find-Module -Name AdminToolbox
```

### Original Course Example Output

```text
Version Name         Repository Description
------- ----         ---------- -----------
11.0.8  AdminToolbox PSGallery  Master module for a collection...
```

The displayed version originates from the course material and may not represent the current available version.

### Search Using Wildcards

```powershell
Find-Module -Name Admin*
```

### Search a Specific Repository

```powershell
Find-Module -Name AdminToolbox -Repository PSGallery
```

### Display Detailed Package Information

```powershell
Find-Module -Name AdminToolbox | Format-List *
```

---

## AdminToolbox

AdminToolbox is a collection of PowerShell modules designed to assist system administrators.

### Common Administrative Areas

- Active Directory.
- Microsoft Exchange.
- Network management.
- Virtualization.
- File management.
- Storage management.
- General system administration.

### PowerShell Gallery

[AdminToolbox](https://www.powershellgallery.com/packages/AdminToolbox/11.0.8)

---

## Installing PowerShell Modules

The `Install-Module` command installs modules from registered PowerShell repositories.

### General Syntax

```powershell
Install-Module -Name <MODULE_NAME>
```

### Install for the Current User

```powershell
Install-Module -Name AdminToolbox -Scope CurrentUser
```

Current-user installation generally does not require administrative privileges.

### Install for All Users

```powershell
Install-Module -Name AdminToolbox -Scope AllUsers
```

All-user installation generally requires administrative privileges.

### Installation Scope Comparison

| Scope | Description | Administrative Rights |
| --- | --- | --- |
| `CurrentUser` | Installs the module for the current user | Generally not required |
| `AllUsers` | Installs the module for all users | Generally required |

Default installation scope depends on the installed PowerShellGet version.

---

## Installing Modules Through the Pipeline

PowerShell supports passing module search results directly into an installation command.

### Example

```powershell
Find-Module -Name AdminToolbox |
    Install-Module -Scope CurrentUser
```

### Execution Workflow

```text
Find-Module
     |
     v
Module Search Result
     |
     v
PowerShell Pipeline
     |
     v
Install-Module
     |
     v
Installed Module
```

Although this approach is convenient, reviewing the package information before installation is recommended.

---

## Saving Modules Without Installing Them

The `Save-Module` command downloads module files to a specified location without performing a standard module installation.

### Create a Review Directory

```powershell
New-Item -Path .\ModuleReview -ItemType Directory
```

### Download the Module

```powershell
Save-Module -Name AdminToolbox -Path .\ModuleReview
```

### Review Downloaded Files

```powershell
Get-ChildItem .\ModuleReview -Recurse
```

This approach allows administrators to inspect module files before installation or execution.

---

## Verifying Installed Modules

### Display Installed Modules

```powershell
Get-InstalledModule
```

### Display a Specific Installed Module

```powershell
Get-InstalledModule -Name AdminToolbox
```

### Verify Module Discoverability

```powershell
Get-Module -Name AdminToolbox -ListAvailable
```

### Verify Loaded Module

```powershell
Get-Module -Name AdminToolbox
```

### Command Comparison

| Command | Purpose |
| --- | --- |
| `Find-Module` | Searches registered repositories |
| `Get-InstalledModule` | Displays modules installed through PowerShellGet |
| `Get-Module -ListAvailable` | Displays discoverable local modules |
| `Get-Module` | Displays currently loaded modules |

---

## Updating PowerShell Modules

### Update a Specific Module

```powershell
Update-Module -Name AdminToolbox
```

### Review Installed Version

```powershell
Get-InstalledModule -Name AdminToolbox
```

Before updating modules in production environments, review:

- Release notes.
- Compatibility requirements.
- Dependency changes.
- Breaking changes.
- Security advisories.
- Existing automation dependencies.

---

## Uninstalling PowerShell Modules

### Remove a Module From the Current Session

```powershell
Remove-Module AdminToolbox
```

### Uninstall the Module

```powershell
Uninstall-Module -Name AdminToolbox
```

### Verify Removal

```powershell
Get-Module -Name AdminToolbox -ListAvailable
```

Multiple installed versions and dependent modules may affect the uninstall operation.

---

## Modern PowerShell Package Management

Newer PowerShell environments may provide the `Microsoft.PowerShell.PSResourceGet` module as a modern package-management alternative.

### Check Availability

```powershell
Get-Module -Name Microsoft.PowerShell.PSResourceGet -ListAvailable
```

### PowerShellGet vs. PSResourceGet

| Operation | PowerShellGet | PSResourceGet |
| --- | --- | --- |
| Search | `Find-Module` | `Find-PSResource` |
| Install | `Install-Module` | `Install-PSResource` |
| List Installed | `Get-InstalledModule` | `Get-InstalledPSResource` |
| Save | `Save-Module` | `Save-PSResource` |
| Update | `Update-Module` | `Update-PSResource` |
| Uninstall | `Uninstall-Module` | `Uninstall-PSResource` |
| List Repositories | `Get-PSRepository` | `Get-PSResourceRepository` |

The original HTB course material primarily uses PowerShellGet.

PSResourceGet is included here as a supplemental reference for modern PowerShell environments.

---

## PowerShell Modules From GitHub

GitHub provides access to open-source PowerShell scripts, modules, and administrative tools.

Unlike PowerShell Gallery packages, GitHub projects may require manual downloading, dependency installation, and module importing.

### General Workflow

```text
Identify Required Repository
             |
             v
Review Project Documentation
             |
             v
Review License and Maintenance Status
             |
             v
Download Required Files
             |
             v
Review Source Code
             |
             v
Verify Dependencies
             |
             v
Import Module
             |
             v
Validate Functionality
```

### Import a Downloaded Module

```powershell
Import-Module .\ExampleModule\ExampleModule.psd1
```

### Review Exported Commands

```powershell
Get-Command -Module ExampleModule
```

### Security Considerations

- Review the repository's maintenance status.
- Review source code before execution.
- Verify the identity of the publisher.
- Review dependencies.
- Check applicable software licenses.
- Avoid executing unreviewed downloaded scripts.
- Use authorized testing environments.
- Verify published hashes or signatures when available.

---

## PowerShell Profiles

A PowerShell profile is a script that can execute when a PowerShell session starts.

Profiles may be used to configure:

- Environment variables.
- Custom aliases.
- Functions.
- Module imports.
- Interactive shell preferences.
- Administrative shortcuts.

### Display Current Profile Path

```powershell
$PROFILE
```

### Display Available Profile Paths

```powershell
$PROFILE | Select-Object *
```

### Profile Scopes

| Profile | Description |
| --- | --- |
| All Users, All Hosts | Applies to all users and supported hosts |
| All Users, Current Host | Applies to all users of the current host |
| Current User, All Hosts | Applies to the current user across supported hosts |
| Current User, Current Host | Applies to the current user and current host |

### Display Individual Profile Paths

```powershell
$PROFILE.AllUsersAllHosts
```

```powershell
$PROFILE.AllUsersCurrentHost
```

```powershell
$PROFILE.CurrentUserAllHosts
```

```powershell
$PROFILE.CurrentUserCurrentHost
```

### Check Whether the Current Profile Exists

```powershell
Test-Path $PROFILE
```

### Review an Existing Profile

```powershell
Get-Content $PROFILE
```

PowerShell profiles should be reviewed carefully because they may automatically execute configured instructions when a session starts.

---

## PowerShell Tools and Modules

The original course material identifies several tools relevant to system administration and authorized cybersecurity assessments.

| Tool | Primary Purpose |
| --- | --- |
| AdminToolbox | General system administration |
| ActiveDirectory | Active Directory administration |
| PowerSploit | Windows and Active Directory security assessments |
| PowerView | Active Directory enumeration and security assessment |
| Empire | Authorized adversary emulation and security testing |
| Inveigh | Network authentication security testing and spoofing assessments |
| BloodHound | Active Directory relationship and attack-path analysis |
| SharpHound | Data collection for BloodHound |

These tools have different capabilities, requirements, and security implications.

---

## ActiveDirectory Module

The ActiveDirectory module provides PowerShell commands for administering Active Directory environments.

### Common Administrative Functions

- User account management.
- Group management.
- Computer account management.
- Organizational unit management.
- Domain information retrieval.
- Group membership enumeration.
- Directory configuration management.

### Check Module Availability

```powershell
Get-Module -Name ActiveDirectory -ListAvailable
```

### Import the Module

```powershell
Import-Module ActiveDirectory
```

### Display Available Commands

```powershell
Get-Command -Module ActiveDirectory
```

### Official Documentation

[Microsoft - ActiveDirectory Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)

---

## Empire

Empire is a framework used in authorized adversary emulation and security assessments.

The original course material references its situational awareness scripts for understanding Windows hosts and Active Directory environments.

### Project

[BC Security - Empire](https://github.com/BC-SECURITY/Empire)

From a defensive perspective, understanding such frameworks can assist analysts with recognizing suspicious scripting, process activity, and network communications.

---

## Inveigh

Inveigh is a network security assessment tool associated with authentication testing, network spoofing, and man-in-the-middle assessment techniques.

### Project

[Inveigh GitHub Repository](https://github.com/Kevin-Robertson/Inveigh)

### Defensive Relevance

- Identifying insecure name-resolution configurations.
- Investigating unexpected authentication activity.
- Recognizing network spoofing attempts.
- Evaluating authentication protocol exposure.

---

## BloodHound and SharpHound

BloodHound provides graphical analysis of relationships within identity environments, including Active Directory.

SharpHound is a data collector associated with BloodHound.

### Relationship

```text
Active Directory Environment
             |
             v
Authorized Data Collection
             |
             v
SharpHound
             |
             v
Collected Relationship Data
             |
             v
BloodHound
             |
             v
Graphical Security Analysis
```

### Common Security Uses

- Reviewing privileged account relationships.
- Identifying excessive permissions.
- Understanding group membership relationships.
- Identifying potential attack paths.
- Prioritizing identity security improvements.

### Project

[BloodHound GitHub Repository](https://github.com/BloodHoundAD/BloodHound)

---

## PowerShell Module Security Considerations

PowerShell modules may execute code during import.

Importing an untrusted module may therefore introduce security risks even before an exported command is explicitly executed.

### Potential Risks

| Risk | Description |
| --- | --- |
| Malicious Module | Contains unauthorized or harmful functionality |
| Supply Chain Compromise | Trusted package or dependency becomes compromised |
| Command Shadowing | Imported command hides an existing command |
| Excessive Privileges | Module executes with unnecessary permissions |
| Unauthorized Network Activity | Module communicates with unexpected destinations |
| Sensitive Data Exposure | Module accesses or exposes confidential information |
| Profile Modification | Module modifies automatic session initialization |
| Untrusted Dependencies | Module loads additional unreviewed resources |
| Outdated Software | Archived modules may contain unresolved security issues |

---

## Module Review Checklist

Before importing or installing an unfamiliar module:

- Verify the source repository.
- Review the module manifest.
- Review the root module file.
- Review imported dependencies.
- Review exported functions.
- Verify applicable signatures.
- Compare trusted file hashes when available.
- Review requested permissions.
- Review network-related functionality.
- Review maintenance status.
- Test within an authorized isolated environment.
- Confirm compatibility with the installed PowerShell version.

---

## PowerShell Module Investigation

Security analysts may investigate unexpected PowerShell modules during incident response.

### Evidence Sources

| Evidence | Purpose |
| --- | --- |
| Module Name | Identifies the loaded or installed module |
| Module Version | Identifies the associated release |
| Module Path | Identifies its filesystem location |
| Module Manifest | Provides configuration and dependency information |
| Script Module | Provides executable PowerShell instructions |
| Exported Commands | Identifies available functionality |
| File Hash | Supports file identification |
| Digital Signature | Provides signature verification information |
| PowerShell Logs | Provides historical execution evidence |
| Process Telemetry | Identifies associated process activity |
| Network Telemetry | Identifies associated network communications |

### Display Loaded Module Information

```powershell
Get-Module |
    Select-Object Name, Version, ModuleType, Path
```

### Display Available Module Information

```powershell
Get-Module -ListAvailable |
    Select-Object Name, Version, ModuleType, Path
```

### Review Exported Commands

```powershell
Get-Command -Module ExampleModule
```

### Investigation Workflow

```text
Identify Unexpected Module
            |
            v
Determine Module Path and Version
            |
            v
Preserve Module Files
            |
            v
Review Manifest and Source Code
            |
            v
Review Dependencies and Signatures
            |
            v
Correlate PowerShell Logs
            |
            v
Correlate Process and Network Activity
            |
            v
Classify and Document Findings
```

Loaded or installed modules are not inherently malicious.

Classification requires supporting evidence and operational context.

---

## PowerShell Security Event IDs

| Event ID | Log Source | Description |
| --- | --- | --- |
| `4103` | PowerShell Operational | Module logging and pipeline execution details |
| `4104` | PowerShell Operational | Script block logging |
| `4688` | Windows Security | New process creation |

Event availability depends on the applicable PowerShell version and auditing configuration.

### Query PowerShell Module Logging Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    ID = 4103
}
```

### Query Script Block Logging Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    ID = 4104
}
```

---

## MITRE ATT&CK Mapping

PowerShell module activity may correspond to MITRE ATT&CK techniques when associated with malicious behavior.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1059.001 | PowerShell | Unauthorized PowerShell execution |
| T1105 | Ingress Tool Transfer | Unauthorized transfer of tools to a system |
| T1546.013 | PowerShell Profile | Unauthorized modification of PowerShell profiles |
| T1087 | Account Discovery | Unauthorized account enumeration |
| T1069 | Permission Groups Discovery | Unauthorized group enumeration |
| T1083 | File and Directory Discovery | Unauthorized filesystem enumeration |

The use of PowerShell or a cybersecurity module does not independently establish malicious activity.

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `Get-Command` | Discovers available commands |
| `Get-Help <COMMAND>` | Displays command documentation |
| `Get-Member` | Displays object properties and methods |
| `Get-Module` | Displays loaded modules |
| `Get-Module -ListAvailable` | Displays discoverable modules |
| `Get-Module -Name <NAME>` | Queries a specific loaded module |
| `Import-Module <NAME>` | Imports a module |
| `Import-Module .\Module.psd1` | Imports a module manifest |
| `Import-Module .\Module.psm1` | Imports a script module |
| `Import-Module <NAME> -Force` | Forces module reimport |
| `Import-Module <NAME> -PassThru` | Imports and returns module information |
| `Remove-Module <NAME>` | Removes a loaded module from the session |
| `Get-Command -Module <NAME>` | Displays commands associated with a module |
| `$env:PSModulePath` | Displays module search paths |
| `$PSScriptRoot` | Identifies the executing script directory |
| `$PROFILE` | Displays the current PowerShell profile path |
| `Get-ExecutionPolicy` | Displays the effective execution policy |
| `Get-ExecutionPolicy -List` | Displays execution policies by scope |
| `Get-Help Set-ExecutionPolicy` | Displays execution policy management documentation |
| `Get-AuthenticodeSignature <FILE>` | Reviews file signature information |
| `Get-FileHash <FILE> -Algorithm SHA256` | Calculates a SHA-256 file hash |
| `Get-PSRepository` | Displays registered repositories |
| `Find-Module -Name <NAME>` | Searches repositories for a module |
| `Install-Module -Name <NAME> -Scope CurrentUser` | Installs a module for the current user |
| `Get-InstalledModule` | Displays modules installed through PowerShellGet |
| `Save-Module -Name <NAME> -Path <PATH>` | Downloads a module for review |
| `Update-Module -Name <NAME>` | Updates an installed module |
| `Uninstall-Module -Name <NAME>` | Uninstalls a supported installed module |

---

## Key Takeaways

- Cmdlets generally follow the Verb-Noun naming convention.
- Cmdlets and functions are different PowerShell command types.
- Get-Command discovers available commands.
- Get-Help provides command documentation.
- Get-Member examines object properties and methods.
- Modules extend PowerShell functionality.
- Module manifests use the `.psd1` file extension.
- Script modules use the `.psm1` file extension.
- PowerShell modules may contain multiple supporting modules.
- Get-Module displays currently loaded modules.
- Get-Module -ListAvailable displays discoverable modules.
- Import-Module loads module functionality into a session.
- Remove-Module removes loaded functionality without necessarily uninstalling files.
- PSModulePath identifies module search directories.
- PowerShell supports automatic module loading.
- Execution policy is a safety feature rather than a complete security boundary.
- Execution policy scopes follow a defined precedence.
- Undefined execution policy does not mean unrestricted execution.
- PowerShell Gallery provides access to reusable modules and scripts.
- PowerShellGet supports module discovery, installation, updating, and publishing.
- Current-user module installations generally do not require administrator privileges.
- GitHub provides additional PowerShell modules and scripts.
- Untrusted modules may execute code during import.
- Module source code and dependencies should be reviewed before execution.
- PowerShell logging provides valuable evidence during security investigations.

---

## Official References

### Microsoft Documentation

- [PowerShell Cmdlets](https://learn.microsoft.com/en-us/powershell/scripting/lang-spec/chapter-13)
- [Understanding PowerShell Modules](https://learn.microsoft.com/en-us/powershell/scripting/developer/module/understanding-a-windows-powershell-module)
- [PowerShell Module Manifests](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_module_manifests)
- [Get-Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-module)
- [Import-Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/import-module)
- [Remove-Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/remove-module)
- [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command)
- [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
- [PowerShell Profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles)
- [PowerShell Module Paths](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_psmodulepath)
- [PowerShellGet](https://learn.microsoft.com/en-us/powershell/module/powershellget/)
- [PSResourceGet](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.psresourceget/)
- [PowerShell Gallery](https://www.powershellgallery.com/)

### Projects and Tools

- [PowerSploit](https://github.com/PowerShellMafia/PowerSploit)
- [AdminToolbox](https://www.powershellgallery.com/packages/AdminToolbox/11.0.8)
- [ActiveDirectory](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Empire](https://github.com/BC-SECURITY/Empire)
- [Inveigh](https://github.com/Kevin-Robertson/Inveigh)
- [BloodHound](https://github.com/BloodHoundAD/BloodHound)

### Security References

- [MITRE ATT&CK - PowerShell](https://attack.mitre.org/techniques/T1059/001/)
- [MITRE ATT&CK - Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/)
- [MITRE ATT&CK - PowerShell Profile](https://attack.mitre.org/techniques/T1546/013/)

---
Question 1
What cmdlet can help us find modules that are loaded into our session?
- **Answer:** [REDACTED]


Question 2
What module provides us with cmdlets built to manage package installation from the PowerShell Gallery?
- **Answer:** [REDACTED]


Question 3
Take a moment to practice installing and loading modules on the target host. Answer "COMPLETE" when done.
- **Answer:** [REDACTED]
---
