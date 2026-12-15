---

---

# Finding & Filtering Content

## Overview

Finding, searching, and filtering information is an essential skill when working with command-line interfaces.

Unlike traditional text-based shells, PowerShell primarily works with structured objects. This allows users to filter, sort, group, and manipulate information based on object properties.

## Learning Objectives

- Understand PowerShell objects, classes, properties, and methods.
- Enumerate object properties using Get-Member.
- Select specific object properties.
- Sort and group objects.
- Filter objects using Where-Object.
- Understand comparison and logical operators.
- Understand the PowerShell pipeline.
- Understand pipeline chain operators.
- Search for files and directories.
- Search file contents using Select-String.
- Understand security implications of sensitive data storage.

---

## Understanding PowerShell Objects

PowerShell primarily uses objects rather than unstructured text to represent information.

### Object Components

| Component | Description |
| --- | --- |
| Object | An individual instance of a class |
| Class | A blueprint defining an object's structure and behavior |
| Property | Data or attributes associated with an object |
| Method | An operation or function associated with an object |

### Computer Analogy

A computer can be used to demonstrate the relationship between classes, objects, properties, and methods.

| Component | Example |
| --- | --- |
| Class | Computer blueprint |
| Object | An individual computer |
| Properties | Processor, memory, storage, operating system |
| Methods | Processing data, starting applications, performing calculations |

### Object Architecture

```text
Class
│
└── Object
    │
    ├── Properties
    │   ├── Name
    │   ├── Description
    │   └── Status
    │
    └── Methods
        ├── GetType()
        ├── ToString()
        └── Equals()
```

Understanding object structure allows users to interact with specific information instead of manually parsing terminal output.

---

## Discovering Object Properties and Methods

The `Get-Member` cmdlet displays the properties, methods, and type information associated with PowerShell objects.

### Command

```powershell
Get-LocalUser Administrator | Get-Member
```

### Abbreviated Example Output

```text
TypeName: Microsoft.PowerShell.Commands.LocalUser

Name                   MemberType Definition
----                   ---------- ----------
Clone                  Method     LocalUser Clone()
Equals                 Method     bool Equals()
GetHashCode            Method     int GetHashCode()
GetType                Method     type GetType()
ToString               Method     string ToString()
AccountExpires         Property   DateTime
Description            Property   String
Enabled                Property   Boolean
FullName               Property   String
LastLogon              Property   DateTime
Name                   Property   String
PasswordLastSet        Property   DateTime
PasswordRequired       Property   Boolean
SID                    Property   SecurityIdentifier
UserMayChangePassword  Property   Boolean
```

### Output Components

| Component | Description |
| --- | --- |
| TypeName | Identifies the object's type |
| Name | Identifies a property or method |
| MemberType | Identifies the type of member |
| Definition | Describes the member's data type or signature |

### Common Member Types

| Member Type | Description |
| --- | --- |
| Property | Data associated with an object |
| Method | Operation associated with an object |
| NoteProperty | Additional property containing a value |
| AliasProperty | Alternative name for an existing property |
| ScriptProperty | Property whose value is determined by a script |

---

## Filtering Get-Member Results

### Display Properties

```powershell
Get-LocalUser Administrator |
    Get-Member -MemberType Properties
```

### Display Methods

```powershell
Get-LocalUser Administrator |
    Get-Member -MemberType Methods
```

### Get-Member Alias

```powershell
gm
```

### Example

```powershell
Get-Service | gm
```

Get-Member is particularly useful when working with unfamiliar cmdlets and object types.

---

## Selecting Object Properties

The `Select-Object` cmdlet selects objects or specific properties from objects.

### Display All Properties

```powershell
Get-LocalUser Administrator |
    Select-Object -Property *
```

### Example Output

```text
AccountExpires         :
Description            : Built-in administrative account
Enabled                : False
FullName               :
PasswordChangeableDate :
PasswordExpires        :
UserMayChangePassword  : True
PasswordRequired       : True
PasswordLastSet        :
LastLogon              : 1/20/2021 5:39:14 PM
Name                   : Administrator
SID                    : [REDACTED]
PrincipalSource        : Local
ObjectClass            : User
```

### Common User Properties

| Property | Description |
| --- | --- |
| AccountExpires | Account expiration date |
| Description | Account description |
| Enabled | Account enabled status |
| FullName | User's full name |
| LastLogon | Last recorded logon |
| Name | Account name |
| PasswordChangeableDate | Date when the password may be changed |
| PasswordExpires | Password expiration date |
| PasswordLastSet | Date when the password was last set |
| PasswordRequired | Indicates whether a password is required |
| PrincipalSource | Source of the security principal |
| SID | Security Identifier |
| ObjectClass | Type of security principal |
| UserMayChangePassword | Indicates whether the user may change their password |

---

## Selecting Specific Properties

Rather than displaying every available property, PowerShell can select only the information required.

### Command

```powershell
Get-LocalUser * |
    Select-Object -Property Name,PasswordLastSet
```

### Example Output

```text
Name               PasswordLastSet
----               ---------------
Administrator
DefaultAccount
Guest
MTanaka            1/27/2021 2:39:55 PM
WDAGUtilityAccount 1/18/2021 7:40:22 AM
```

An empty property does not necessarily indicate that an account has no password.

### Additional Example

```powershell
Get-LocalUser |
    Select-Object Name,Enabled,LastLogon
```

### Common Select-Object Parameters

| Parameter | Description |
| --- | --- |
| `-Property` | Selects specified properties |
| `-First` | Returns the first specified number of objects |
| `-Last` | Returns the last specified number of objects |
| `-Skip` | Skips a specified number of objects |
| `-Unique` | Returns unique selected objects |
| `-ExpandProperty` | Expands the value of a specified property |

### Select the First Five Objects

```powershell
Get-Process | Select-Object -First 5
```

### Expand a Property

```powershell
Get-LocalUser |
    Select-Object -ExpandProperty Name
```

### Alias

```powershell
select
```

---

## Sorting Objects

The `Sort-Object` cmdlet sorts objects according to their property values.

### Sort Users Alphabetically

```powershell
Get-LocalUser |
    Sort-Object -Property Name
```

### Sort in Descending Order

```powershell
Get-LocalUser |
    Sort-Object -Property Name -Descending
```

### Sort Processes by CPU Usage

```powershell
Get-Process |
    Sort-Object -Property CPU -Descending
```

### Display the First Five Results

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 5
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Property` | Specifies the property used for sorting |
| `-Descending` | Sorts results in descending order |
| `-Unique` | Removes duplicate results according to the sort criteria |
| `-CaseSensitive` | Performs case-sensitive sorting |

### Alias

```powershell
sort
```

---

## Grouping Objects

The `Group-Object` cmdlet groups objects according to shared property values.

### Group Users by Enabled Status

```powershell
Get-LocalUser |
    Group-Object -Property Enabled
```

### Example Output

```text
Count Name  Group
----- ----  -----
4     False {Administrator, DefaultAccount, Guest, WDAGUtilityAccount}
1     True  {MTanaka}
```

### Combining Sorting and Grouping

```powershell
Get-LocalUser * |
    Sort-Object -Property Name |
    Group-Object -Property Enabled
```

### Command Breakdown

| Command | Purpose |
| --- | --- |
| `Get-LocalUser *` | Retrieves local user objects |
| `Sort-Object -Property Name` | Sorts users alphabetically |
| `Group-Object -Property Enabled` | Groups users by account status |

### Grouping Workflow

```text
Retrieve User Objects
         |
         v
Sort by Name
         |
         v
Group by Enabled Property
         |
         ├── Enabled Accounts
         └── Disabled Accounts
```

### Additional Example

Group Windows services according to their current status:

```powershell
Get-Service |
    Group-Object -Property Status
```

### Alias

```powershell
group
```

---

## Why Filtering Results Is Important

Some PowerShell cmdlets return objects containing large numbers of properties.

Displaying every property for every object can make relevant information difficult to identify.

### Unfiltered Service Enumeration

```powershell
Get-Service |
    Select-Object -Property *
```

### Abbreviated Example Output

```text
Name                : AdobeARMservice
RequiredServices    : {}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : True
DisplayName         : Adobe Acrobat Update Service
DependentServices   : {}
MachineName         : .
ServiceName         : AdobeARMservice
ServicesDependedOn  : {}
ServiceHandle       :
Status              : Running
ServiceType         : Win32OwnProcess
StartType           : Automatic
Site                :
Container           :
```

While this information may be useful, not every property is necessary for every investigation.

### Select Relevant Properties

```powershell
Get-Service |
    Select-Object -Property DisplayName,Name,Status
```

### Sort and Format Results

```powershell
Get-Service |
    Select-Object -Property DisplayName,Name,Status |
    Sort-Object DisplayName |
    Format-List
```

### Example Output

```text
DisplayName : ActiveX Installer (AxInstSV)
Name        : AxInstSV
Status      : Stopped

DisplayName : Adobe Acrobat Update Service
Name        : AdobeARMservice
Status      : Running

DisplayName : Adobe Genuine Monitor Service
Name        : AGMService
Status      : Running
```

---

## Formatting PowerShell Output

PowerShell provides formatting cmdlets to improve terminal readability.

| Cmdlet | Alias | Description |
| --- | --- | --- |
| `Format-Table` | `ft` | Displays information in table format |
| `Format-List` | `fl` | Displays information as a property list |
| `Format-Wide` | `fw` | Displays a single property in multiple columns |

### Table Format

```powershell
Get-Service |
    Format-Table Name,DisplayName,Status
```

### List Format

```powershell
Get-Service |
    Format-List Name,DisplayName,Status
```

### Automatically Size Table Columns

```powershell
Get-Service |
    Format-Table Name,DisplayName,Status -AutoSize
```

### Selecting vs. Formatting

| Cmdlet | Purpose |
| --- | --- |
| `Select-Object` | Selects objects or properties for further processing |
| `Format-Table` | Formats information for display |
| `Format-List` | Formats information for display |

Formatting cmdlets should generally appear near the end of a pipeline because they produce formatting information rather than the original objects.

---

## Filtering Objects With Where-Object

The `Where-Object` cmdlet filters objects according to specified conditions.

### General Syntax

```powershell
Where-Object { <CONDITION> }
```

### Simplified Syntax

```powershell
Where-Object <PROPERTY> <OPERATOR> <VALUE>
```

### Aliases

```powershell
where
?
```

### Display Running Services

```powershell
Get-Service |
    Where-Object { $_.Status -eq 'Running' }
```

### Simplified Equivalent

```powershell
Get-Service |
    Where-Object Status -eq 'Running'
```

### Display Stopped Services

```powershell
Get-Service |
    Where-Object Status -eq 'Stopped'
```

### Display Enabled Local Users

```powershell
Get-LocalUser |
    Where-Object { $_.Enabled -eq $true }
```

---

## Understanding the Current Pipeline Object

The `$_` automatic variable represents the current object being processed.

### Example

```powershell
Get-LocalUser |
    Where-Object { $_.Enabled -eq $true }
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `$_` | Current pipeline object |
| `.Enabled` | Property being evaluated |
| `-eq` | Equality comparison operator |
| `$true` | Boolean value representing true |

### Alternative Variable

```powershell
$PSItem
```

### Equivalent Example

```powershell
Get-LocalUser |
    Where-Object { $PSItem.Enabled -eq $true }
```

---

## Enumerating Windows Defender Services

Service filtering can help administrators and security analysts verify the presence and operational status of endpoint protection components.

### Search by Display Name

```powershell
Get-Service |
    Where-Object DisplayName -like '*Defender*'
```

### Example Output

```text
Status   Name      DisplayName
------   ----      -----------
Running  mpssvc    Windows Defender Firewall
Stopped  Sense     Windows Defender Advanced Threat Protection
Running  WdNisSvc  Microsoft Defender Antivirus Network Inspection
Running  WinDefend Microsoft Defender Antivirus Service
```

### Common Defender-Related Services

| Service Name | Description |
| --- | --- |
| `mpssvc` | Windows Defender Firewall |
| `Sense` | Microsoft Defender for Endpoint sensor service |
| `WdNisSvc` | Microsoft Defender Antivirus Network Inspection Service |
| `WinDefend` | Microsoft Defender Antivirus Service |

Service availability and display names may vary depending on the Windows version and installed security products.

### Retrieve Complete Service Properties

```powershell
Get-Service |
    Where-Object DisplayName -like '*Defender*' |
    Select-Object -Property *
```

### Abbreviated Example Output

```text
Name                : mpssvc
RequiredServices    : {mpsdrv, bfe}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : False
DisplayName         : Windows Defender Firewall
MachineName         : .
Status              : Running
ServiceType         : Win32ShareProcess
StartType           : Automatic
```

### Relevant Service Properties

| Property | Description |
| --- | --- |
| Name | Internal service name |
| DisplayName | Human-readable service name |
| Status | Current service state |
| StartType | Configured startup type |
| RequiredServices | Services required by the selected service |
| DependentServices | Services dependent on the selected service |
| CanStop | Indicates whether the service accepts stop controls |
| CanPauseAndContinue | Indicates whether the service accepts pause and continue controls |

The `CanStop` property does not independently establish whether the current user has permission to stop a service.

A running security service also does not independently establish that every protection feature is enabled or correctly configured.

---

## PowerShell Comparison Operators

Comparison operators evaluate values and determine whether specified conditions are satisfied.

### Equality Operators

| Operator | Description |
| --- | --- |
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-ge` | Greater than or equal to |
| `-lt` | Less than |
| `-le` | Less than or equal to |

### Pattern Matching Operators

| Operator | Description |
| --- | --- |
| `-like` | Matches a wildcard pattern |
| `-notlike` | Does not match a wildcard pattern |
| `-match` | Matches a regular expression |
| `-notmatch` | Does not match a regular expression |

### Collection Operators

| Operator | Description |
| --- | --- |
| `-contains` | Collection contains the specified value |
| `-notcontains` | Collection does not contain the specified value |
| `-in` | Specified value exists in a collection |
| `-notin` | Specified value does not exist in a collection |

### Logical Operators

| Operator | Description |
| --- | --- |
| `-and` | Both conditions must be true |
| `-or` | At least one condition must be true |
| `-not` | Negates a Boolean condition |
| `-xor` | Exactly one condition must be true |
| `!` | Alternative logical negation operator |

---

## Equality Comparison Examples

### Equal To

```powershell
10 -eq 10
```

```text
True
```

### Not Equal To

```powershell
10 -ne 20
```

```text
True
```

### Greater Than

```powershell
20 -gt 10
```

```text
True
```

### Greater Than or Equal To

```powershell
20 -ge 20
```

```text
True
```

### Less Than

```powershell
10 -lt 20
```

```text
True
```

---

## Case Sensitivity

PowerShell string comparison operators are generally case-insensitive by default.

### Default Comparison

```powershell
"PowerShell" -eq "powershell"
```

```text
True
```

### Case-Sensitive Comparison

```powershell
"PowerShell" -ceq "powershell"
```

```text
False
```

### Explicitly Case-Insensitive Comparison

```powershell
"PowerShell" -ieq "powershell"
```

```text
True
```

### Common Case-Sensitive Operators

| Operator | Description |
| --- | --- |
| `-ceq` | Case-sensitive equality |
| `-cne` | Case-sensitive inequality |
| `-clike` | Case-sensitive wildcard matching |
| `-cmatch` | Case-sensitive regular expression matching |

---

## Wildcard Matching

The `-like` operator uses wildcard expressions to match values.

### Common Wildcards

| Wildcard | Description |
| --- | --- |
| `*` | Matches zero or more characters |
| `?` | Matches a single character in string wildcard patterns |
| `[abc]` | Matches one character from the specified set |
| `[a-z]` | Matches one character from the specified range |

### Match Text Anywhere in a String

```powershell
"Windows Defender Firewall" -like '*Defender*'
```

```text
True
```

### Match the Beginning of a String

```powershell
"PowerShell" -like 'Power*'
```

### Match the End of a String

```powershell
"Readme.md" -like '*.md'
```

### Exclude a Pattern

```powershell
Get-ChildItem -File |
    Where-Object Name -notlike '*.txt'
```

---

## Collection Membership

The `-contains` operator checks whether a collection contains a specified value.

### Example

```powershell
@('txt','md','csv') -contains 'md'
```

```text
True
```

### Using the In Operator

```powershell
'md' -in @('txt','md','csv')
```

```text
True
```

The `-contains` operator does not perform substring matching.

### Example

```powershell
"Windows Defender" -contains "Defender"
```

```text
False
```

For substring matching, use `-like` or `-match`.

---

## Regular Expression Matching

The `-match` operator evaluates a string against a regular expression.

### Example

```powershell
"file-123.txt" -match '\d+'
```

```text
True
```

### Common Regular Expression Patterns

| Pattern | Description |
| --- | --- |
| `.` | Matches any character except a newline by default |
| `\d` | Matches a digit |
| `\w` | Matches a word character |
| `\s` | Matches whitespace |
| `^` | Matches the beginning of a string |
| `$` | Matches the end of a string |
| `*` | Matches zero or more occurrences |
| `+` | Matches one or more occurrences |
| `\.` | Matches a literal period |
| `[0-9]` | Matches a digit from zero through nine |

### Match a File Extension

```powershell
"Readme.md" -match '\.md$'
```

### Match a Numbered Filename

```powershell
"file-123.txt" -match '^file-\d+\.txt$'
```

### Wildcards vs. Regular Expressions

| Feature | Wildcard | Regular Expression |
| --- | --- | --- |
| Operator | `-like` | `-match` |
| Typical Use | Simple pattern matching | Advanced pattern matching |
| Match Any Text | `*` | `.*` |
| Match One Character | `?` | `.` |
| Example | `*.txt` | `\.txt$` |

---

## Combining Multiple Conditions

Logical operators allow multiple conditions to be evaluated together.

### AND Condition

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq 'Running' -and
        $_.StartType -eq 'Automatic'
    }
```

Both conditions must be true.

### OR Condition

```powershell
Get-ChildItem -File |
    Where-Object {
        $_.Extension -eq '.txt' -or
        $_.Extension -eq '.md'
    }
```

At least one condition must be true.

### NOT Condition

```powershell
Get-LocalUser |
    Where-Object { -not $_.Enabled }
```

This returns disabled accounts.

### Boolean Negation

```powershell
-not $true
```

```text
False
```

The `-not` operator negates the Boolean interpretation of a value. It is not exclusively a test for missing or empty properties.

---

## Understanding the PowerShell Pipeline

The PowerShell pipeline passes output from one command to another.

### Pipeline Operator

```powershell
|
```

Unlike traditional text-oriented pipelines, PowerShell cmdlets commonly pass structured objects.

### General Syntax

```powershell
Command-1 | Command-2 | Command-3
```

### Multiline Syntax

```powershell
Command-1 |
    Command-2 |
    Command-3
```

### Pipeline Architecture

```text
Command 1
    |
    v
Output Objects
    |
    v
Command 2
    |
    v
Processed Objects
    |
    v
Command 3
    |
    v
Final Results
```

Pipeline commands are arranged from left to right. Many cmdlets process objects as they arrive, while some operations, such as sorting, must collect input before producing results.

---

## Pipeline Processing Example

```powershell
Get-Service |
    Where-Object Status -eq 'Running' |
    Sort-Object DisplayName |
    Select-Object Name,DisplayName,Status |
    Format-Table -AutoSize
```

### Command Breakdown

| Stage | Operation |
| --- | --- |
| 1 | Retrieve Windows service objects |
| 2 | Filter for running services |
| 3 | Sort services by display name |
| 4 | Select relevant properties |
| 5 | Format results for display |

### Processing Workflow

```text
Get-Service
     |
     v
Where-Object
     |
     v
Sort-Object
     |
     v
Select-Object
     |
     v
Format-Table
```

---

## Pipeline Parameter Binding

PowerShell attempts to bind pipeline input to compatible parameters of the receiving cmdlet.

Two common forms of pipeline binding are:

| Binding Type | Description |
| --- | --- |
| ByValue | Binds an incoming object based on its compatible type |
| ByPropertyName | Binds an incoming object's property to a matching parameter name or alias |

### Display Parameter Documentation

```powershell
Get-Help Get-Item -Full
```

The command documentation identifies parameters that accept pipeline input.

Not every cmdlet or parameter accepts every type of pipeline object.

---

## Counting Objects

The `Measure-Object` cmdlet calculates counts and other measurements from objects.

### Count Running Processes

```powershell
Get-Process | Measure-Object
```

### Example Output

```text
Count    : 113
Average  :
Sum      :
Maximum  :
Minimum  :
Property :
```

### Retrieve Only the Count

```powershell
(Get-Process | Measure-Object).Count
```

### Count Running Services

```powershell
Get-Service |
    Where-Object Status -eq 'Running' |
    Measure-Object
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Property` | Specifies a property to measure |
| `-Sum` | Calculates the total |
| `-Average` | Calculates the average |
| `-Minimum` | Retrieves the minimum value |
| `-Maximum` | Retrieves the maximum value |
| `-Line` | Counts lines in text input |
| `-Word` | Counts words in text input |
| `-Character` | Counts characters in text input |

### Alias

```powershell
measure
```

---

## Measuring File Sizes

### Command

```powershell
Get-ChildItem -File |
    Measure-Object -Property Length -Sum -Average -Minimum -Maximum
```

### Example Output

```text
Count    : 5
Average  : 2048
Sum      : 10240
Maximum  : 4096
Minimum  : 512
Property : Length
```

The `Length` property represents file size in bytes.

---

## Retrieving Unique Objects

The `Get-Unique` cmdlet removes adjacent duplicate items from sorted input.

### Example

```powershell
Get-Process |
    Select-Object -ExpandProperty ProcessName |
    Sort-Object |
    Get-Unique |
    Measure-Object
```

This counts distinct process names rather than every running process instance.

### Alternative

```powershell
Get-Process |
    Select-Object -ExpandProperty ProcessName |
    Sort-Object -Unique |
    Measure-Object
```

### Process Instances vs. Process Names

| Measurement | Description |
| --- | --- |
| Process Count | Total number of running process instances |
| Unique Process Names | Number of distinct process names |

Multiple instances of the same application may run simultaneously.

### Alias

```powershell
gu
```

---

## Pipeline Chain Operators

PowerShell 7 introduced pipeline chain operators for conditional command execution.

Windows PowerShell 5.1 and earlier do not support these operators in the same manner.

### Supported Operators

| Operator | Description |
| --- | --- |
| `&&` | Executes the next pipeline if the preceding pipeline succeeds |
| `\|\|` | Executes the next pipeline if the preceding pipeline fails |

### Version Verification

```powershell
$PSVersionTable.PSVersion
```

### Windows PowerShell

```powershell
powershell.exe
```

### PowerShell 7

```powershell
pwsh.exe
```

PowerShell 7 can be installed alongside Windows PowerShell 5.1.

---

## Conditional Execution With AND

The `&&` operator executes the following pipeline only when the preceding pipeline succeeds.

### Example

```powershell
Get-Content '.\test.txt' && ping 8.8.8.8
```

### Example Output

```text
pass or fail

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=23ms TTL=118
Reply from 8.8.8.8: bytes=32 time=28ms TTL=118
```

### Execution Flow

```text
Execute Command 1
        |
        v
Did Command 1 Succeed?
        |
        ├── Yes --> Execute Command 2
        |
        └── No  --> Skip Command 2
```

---

## Conditional Execution With OR

The `||` operator executes the following pipeline only when the preceding pipeline fails.

### Successful Initial Command

```powershell
Get-Content '.\test.txt' || ping 8.8.8.8
```

### Example Output

```text
pass or fail
```

The ping command is skipped because the first command succeeds.

### Failed Initial Command

```powershell
Get-Content '.\testss.txt' || ping 8.8.8.8
```

### Example Output

```text
Get-Content: Cannot find path because it does not exist.

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=20ms TTL=118
```

### Execution Flow

```text
Execute Command 1
        |
        v
Did Command 1 Succeed?
        |
        ├── Yes --> Skip Command 2
        |
        └── No  --> Execute Command 2
```

---

## Pipeline vs. Pipeline Chain Operators

| Operator | Purpose |
| --- | --- |
| `\|` | Passes output to another command |
| `&&` | Conditionally executes another pipeline on success |
| `\|\|` | Conditionally executes another pipeline on failure |
| `;` | Separates statements without conditional execution |

### Standard Pipeline

```powershell
Get-Service | Where-Object Status -eq 'Running'
```

### Conditional Pipeline Chain

```powershell
Get-Content .\test.txt && Get-Date
```

### Statement Separation

```powershell
Get-Date; Get-Location
```

The semicolon does not make the second command dependent on the success of the first.

---

## Conditional Execution in Windows PowerShell 5.1

Windows PowerShell 5.1 can use conditional statements instead of pipeline chain operators.

### Success Condition

```powershell
Get-Content .\test.txt

if ($?) {
    Get-Date
}
```

### Failure Condition

```powershell
Get-Content .\test.txt

if (-not $?) {
    Write-Output "Unable to read file."
}
```

### Relevant Automatic Variables

| Variable | Description |
| --- | --- |
| `$?` | Indicates the success status of the previous command |
| `$LASTEXITCODE` | Contains the exit code of the last native program or applicable script |
| `$Error` | Contains recent PowerShell error records |

---

## Finding Files Within Directories

The `Get-ChildItem` cmdlet can recursively enumerate files and directories.

### General Syntax

```powershell
Get-ChildItem -Path <DIRECTORY> -File -Recurse
```

### Search a Documentation Directory

```powershell
Get-ChildItem -Path "$env:USERPROFILE\Documents" -File -Recurse
```

### Example Output

```text
Mode   LastWriteTime        Length Name
----   -------------        ------ ----
-a---  4/26/2022 1:47 PM      1092 demo-notes.md
-a---  4/22/2022 2:20 PM      1074 noteDump.py
-a---  4/22/2022 2:55 PM     61440 plum.sqlite
-a---  4/22/2022 2:20 PM       375 README.md
```

### Relevant Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the starting location |
| `-File` | Returns files only |
| `-Directory` | Returns directories only |
| `-Recurse` | Includes nested directories |
| `-Filter` | Applies a provider-level filter |
| `-Hidden` | Retrieves hidden filesystem items |
| `-Force` | Includes hidden and system items where permitted |
| `-ErrorAction` | Controls handling of non-terminating errors |

---

## Filtering Files by Extension

### Using Where-Object

```powershell
Get-ChildItem -Path "$env:USERPROFILE\Documents" -File -Recurse |
    Where-Object { $_.Name -like '*.txt' }
```

### Using the Extension Property

```powershell
Get-ChildItem -Path "$env:USERPROFILE\Documents" -File -Recurse |
    Where-Object { $_.Extension -eq '.txt' }
```

### Using the Filter Parameter

```powershell
Get-ChildItem `
    -Path "$env:USERPROFILE\Documents" `
    -Filter "*.txt" `
    -File `
    -Recurse
```

Provider-level filtering can be more efficient than retrieving every object and filtering afterward.

---

## Filtering Multiple File Types

PowerShell logical operators allow multiple file extensions to be included in a search.

### Common File Extensions

| Extension | Description |
| --- | --- |
| `.txt` | Plain text file |
| `.md` | Markdown document |
| `.py` | Python source file |
| `.ps1` | PowerShell script |
| `.csv` | Comma-separated values |
| `.log` | Log file |
| `.json` | JavaScript Object Notation |
| `.xml` | Extensible Markup Language |

### Using OR Conditions

```powershell
Get-ChildItem -Path .\Documentation -File -Recurse |
    Where-Object {
        $_.Name -like '*.txt' -or
        $_.Name -like '*.py'  -or
        $_.Name -like '*.ps1' -or
        $_.Name -like '*.md'  -or
        $_.Name -like '*.csv'
    }
```

### Using Collection Membership

```powershell
$Extensions = @('.txt','.py','.ps1','.md','.csv')

Get-ChildItem -Path .\Documentation -File -Recurse |
    Where-Object { $_.Extension -in $Extensions }
```

The collection-based approach is easier to maintain when working with numerous file extensions.

---

## Error Handling During File Enumeration

Recursive searches may encounter inaccessible files or directories.

The `-ErrorAction` parameter controls how PowerShell handles non-terminating errors.

### Example

```powershell
Get-ChildItem `
    -Path .\Documentation `
    -File `
    -Recurse `
    -ErrorAction SilentlyContinue
```

### ErrorAction Values

| Value | Description |
| --- | --- |
| `Continue` | Displays the error and continues processing |
| `SilentlyContinue` | Suppresses the displayed error and continues processing |
| `Stop` | Treats the non-terminating error as terminating |
| `Inquire` | Prompts the user before continuing |
| `Ignore` | Suppresses the error without adding it to the error collection |

Suppressing errors does not bypass filesystem permissions or guarantee that every file was successfully enumerated.

During security investigations, inaccessible locations should be documented as potential limitations.

---

## Searching File Contents

The `Select-String` cmdlet searches text and file contents using pattern matching.

It provides functionality similar to Linux `grep` and Windows `findstr.exe`.

### Command Comparison

| Environment | Command |
| --- | --- |
| Linux / Bash | `grep` |
| Windows CMD | `findstr.exe` |
| PowerShell | `Select-String` |

### Alias

```powershell
sls
```

### General Syntax

```powershell
Select-String -Path <FILE> -Pattern <PATTERN>
```

### Search a File

```powershell
Select-String -Path .\application.log -Pattern "Error"
```

### Example Output

```text
application.log:14:Error loading configuration.
application.log:37:Error connecting to database.
```

### Output Structure

```text
Filename : Line Number : Matching Line
```

By default, Select-String returns MatchInfo objects containing information about each matching line.

---

## Select-String Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies files to search |
| `-LiteralPath` | Treats supplied paths literally |
| `-Pattern` | Specifies the search pattern |
| `-CaseSensitive` | Performs case-sensitive matching |
| `-SimpleMatch` | Treats the pattern as literal text |
| `-AllMatches` | Returns all regex matches within matching lines |
| `-Context` | Includes surrounding lines |
| `-NotMatch` | Returns lines that do not match |
| `-List` | Returns the first matching line from each input file |
| `-Quiet` | Returns Boolean matching results |
| `-Encoding` | Specifies the character encoding |

---

## Searching for Multiple Keywords

### Example

```powershell
Select-String `
    -Path .\application.log `
    -Pattern "Error","Warning","Failed"
```

This searches for lines matching any of the supplied patterns.

### Case-Sensitive Search

```powershell
Select-String `
    -Path .\application.log `
    -Pattern "ERROR" `
    -CaseSensitive
```

Select-String is case-insensitive by default.

---

## Literal Text vs. Regular Expression Searches

Select-String interprets search patterns as regular expressions by default.

### Regular Expression Search

```powershell
Select-String `
    -Path .\application.log `
    -Pattern 'Error\s+\d+'
```

### Literal Text Search

```powershell
Select-String `
    -Path .\application.log `
    -Pattern 'Error [123]' `
    -SimpleMatch
```

### Comparison

| Search Type | Description |
| --- | --- |
| Default | Interprets the pattern as a regular expression |
| `-SimpleMatch` | Treats the pattern as literal text |
| `-CaseSensitive` | Requires matching capitalization |

---

## Retrieving Surrounding Context

The `-Context` parameter includes lines before and after a matching line.

### Command

```powershell
Select-String `
    -Path .\application.log `
    -Pattern "Error" `
    -Context 2,2
```

### Parameter Breakdown

| Value | Description |
| --- | --- |
| First `2` | Includes two preceding lines |
| Second `2` | Includes two following lines |

This is useful when investigating logs because surrounding events may explain why an error occurred.

---

## Searching Multiple Files

The PowerShell pipeline can pass file objects into Select-String.

### Search Text Files

```powershell
Get-ChildItem -Path .\Documentation -Filter "*.txt" -Recurse -File |
    Select-String -Pattern "Configuration","Error","Warning"
```

### Example Output

```text
notes.txt:3:Configuration review required.
setup.txt:12:Warning: configuration incomplete.
report.txt:24:Error identified during testing.
```

### Search Workflow

```text
Get-ChildItem
      |
      v
Enumerate Files
      |
      v
Filter File Types
      |
      v
Select-String
      |
      v
Search File Contents
      |
      v
Return Matching Lines
```

---

## Combining File and Content Filters

File enumeration, object filtering, and content searching can be combined into a single pipeline.

### Command

```powershell
$Extensions = @('.txt','.py','.ps1','.md','.csv')

Get-ChildItem -Path .\Documentation -File -Recurse |
    Where-Object { $_.Extension -in $Extensions } |
    Select-String -Pattern "Configuration","Error","Warning"
```

### Command Breakdown

| Stage | Description |
| --- | --- |
| `$Extensions` | Defines supported file extensions |
| `Get-ChildItem` | Enumerates files recursively |
| `Where-Object` | Filters files by extension |
| `Select-String` | Searches the contents of matching files |

This approach reduces unnecessary file processing and produces more relevant results.

---

## Select-String Output Properties

Select-String returns objects that can be processed further through the pipeline.

### Discover Available Properties

```powershell
Select-String -Path .\application.log -Pattern "Error" |
    Get-Member
```

### Common Properties

| Property | Description |
| --- | --- |
| Filename | Name of the matching file |
| Path | Full path of the matching file |
| LineNumber | Line number containing the match |
| Line | Matching line |
| Pattern | Search pattern |
| Matches | Regular expression match information |
| Context | Surrounding lines when requested |

### Select Relevant Properties

```powershell
Select-String -Path .\application.log -Pattern "Error" |
    Select-Object Filename,LineNumber,Line
```

### Format Results

```powershell
Select-String -Path .\application.log -Pattern "Error" |
    Format-Table Filename,LineNumber,Line -AutoSize
```

---

## Counting and Grouping Search Results

### Count Matching Lines

```powershell
Select-String -Path .\application.log -Pattern "Error" |
    Measure-Object
```

### Group Results by Filename

```powershell
Get-ChildItem -Path .\Logs -Filter "*.log" -File -Recurse |
    Select-String -Pattern "Error" |
    Group-Object -Property Path
```

### Sort by Number of Matching Lines

```powershell
Get-ChildItem -Path .\Logs -Filter "*.log" -File -Recurse |
    Select-String -Pattern "Error" |
    Group-Object -Property Path |
    Sort-Object Count -Descending
```

These operations can help identify files containing unusually large numbers of matching events.

---

## Exporting Filtered Results

PowerShell objects can be exported for documentation, reporting, and further analysis.

### Export to CSV

```powershell
Get-Service |
    Select-Object Name,DisplayName,Status |
    Export-Csv -Path .\services.csv -NoTypeInformation
```

### Export Search Results

```powershell
Select-String -Path .\application.log -Pattern "Error" |
    Select-Object Path,LineNumber,Line |
    Export-Csv -Path .\search-results.csv -NoTypeInformation
```

### Export to a Text File

```powershell
Get-Service |
    Format-Table Name,Status |
    Out-File .\services.txt
```

### Export Formats

| Command | Description |
| --- | --- |
| `Export-Csv` | Exports object properties as CSV |
| `ConvertTo-Json` | Converts objects into JSON |
| `Export-Clixml` | Exports serialized PowerShell objects |
| `Out-File` | Writes formatted output to a file |

Sensitive information should be reviewed and redacted before exported results are published or shared.

---

## Sensitive Data Storage and Security Considerations

The original course discusses how sensitive information may be exposed through insecure storage practices.

Security assessments should evaluate whether organizational information is stored appropriately and protected by suitable access controls.

### Common Areas of Concern

| Location or Component | Security Concern |
| --- | --- |
| Application Data | Configuration files and temporary application data |
| User Profiles | Personal files and application settings |
| Command History | Previously executed commands containing sensitive information |
| Clipboard | Temporarily copied information |
| Scheduled Tasks | Task arguments and insecure configuration practices |
| Documentation | Sensitive information accidentally included in notes |
| Scripts | Hardcoded configuration values or credentials |
| Backup Files | Retained copies of sensitive information |

### Example Sensitive Finding

```text
notes.txt:3:Password: [REDACTED]
```

The presence of plaintext credentials in documentation represents a potential security misconfiguration.

Sensitive values should not be included in public repositories, screenshots, or unprotected assessment reports.

---

## PowerShell History Security

PowerShell may maintain persistent command history through the PSReadLine module.

### Relevant Concepts

| Component | Description |
| --- | --- |
| Session History | Commands associated with the current PowerShell session |
| Persistent History | Commands retained across supported interactive sessions |
| PSReadLine | Module providing interactive editing and history functionality |

### Review History Configuration

```powershell
Get-PSReadLineOption |
    Select-Object HistorySavePath,HistorySaveStyle
```

### Security Considerations

- Avoid entering plaintext credentials into command arguments.
- Avoid placing authentication tokens in command strings.
- Use approved credential-management solutions.
- Protect command history files through appropriate permissions.
- Review history configuration according to organizational policy.
- Redact sensitive information before sharing terminal output.

---

## PowerShell Clipboard Functionality

PowerShell provides cmdlets for interacting with clipboard data.

| Cmdlet | Description |
| --- | --- |
| `Get-Clipboard` | Retrieves clipboard contents |
| `Set-Clipboard` | Places information into the clipboard |

Clipboard contents may contain sensitive information and should be handled according to applicable privacy and security requirements.

---

## Specialized File Analysis Tools

The original course references specialized tools used during authorized Windows security assessments.

| Tool | General Purpose |
| --- | --- |
| Snaffler | Identifies potentially sensitive files and access-control exposures |
| winPEAS | Identifies Windows configuration weaknesses |
| PowerShell | Provides native object enumeration and content-processing capabilities |
| findstr.exe | Provides native Windows text-search functionality |
| grep | Provides text-search functionality on Unix-like systems |

Native PowerShell functionality can support many administrative and security-analysis tasks without requiring additional software.

All security assessment activities must remain within the authorized scope.

---

## Security Monitoring and Investigation

PowerShell filtering and pipelines are particularly useful when investigating large volumes of security-related information.

### Common Applications

- Reviewing Windows service status.
- Identifying disabled or enabled accounts.
- Reviewing filesystem metadata.
- Filtering security event logs.
- Grouping authentication failures.
- Reviewing application errors.
- Identifying configuration inconsistencies.
- Preparing evidence for security reports.

---

## Filtering Windows Event Logs

The `Get-WinEvent` cmdlet retrieves Windows event records.

### Retrieve Failed Logon Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4625
}
```

### Select Relevant Properties

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4625
} |
    Select-Object TimeCreated,Id,MachineName,Message
```

### Filter Recent Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    ID        = 4625
    StartTime = (Get-Date).AddHours(-24)
}
```

### Count Matching Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    ID        = 4625
    StartTime = (Get-Date).AddHours(-24)
} |
    Measure-Object
```

Provider-level event filtering is generally more efficient than retrieving an entire event log and filtering afterward.

---

## Relevant Windows Security Event IDs

| Event ID | Description |
| --- | --- |
| `4624` | Successful account logon |
| `4625` | Failed account logon |
| `4648` | Logon attempted using explicit credentials |
| `4672` | Special privileges assigned to a new logon |
| `4688` | Process creation |
| `4720` | User account creation |
| `4732` | Member added to a security-enabled local group |
| `4103` | PowerShell module logging |
| `4104` | PowerShell script block logging |

Events 4103 and 4104 are commonly associated with the Microsoft-Windows-PowerShell/Operational log rather than the Security log.

Event availability depends on logging configuration, PowerShell version, permissions, and retention policies.

---

## SOC Investigation Workflow

```text
Collect Relevant Information
             |
             v
Identify Available Object Properties
             |
             v
Filter Unnecessary Results
             |
             v
Select Relevant Properties
             |
             v
Sort and Group Information
             |
             v
Identify Significant Events
             |
             v
Correlate Supporting Evidence
             |
             v
Determine Security Impact
             |
             v
Document Findings
```

### Investigation Evidence

| Evidence | Purpose |
| --- | --- |
| Timestamp | Establishes when activity occurred |
| Hostname | Identifies the affected system |
| User Account | Identifies the associated identity |
| Event ID | Identifies the event category |
| Process Name | Identifies associated process activity |
| File Path | Identifies the affected file |
| Matching Line | Provides relevant content evidence |
| Service Status | Identifies service operational state |
| Source Log | Identifies the evidence source |

---

## MITRE ATT&CK Mapping

The techniques below may be relevant when enumeration and content-searching activity is associated with malicious behavior.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1083 | File and Directory Discovery | Filesystem enumeration |
| T1087.001 | Local Account | Local account enumeration |
| T1057 | Process Discovery | Process enumeration |
| T1007 | System Service Discovery | Service enumeration |
| T1518.001 | Security Software Discovery | Identification of security software |
| T1552.001 | Credentials In Files | Exposure of insecurely stored credentials |
| T1115 | Clipboard Data | Unauthorized clipboard collection |
| T1005 | Data from Local System | Unauthorized collection of local data |
| T1059.001 | PowerShell | Malicious PowerShell execution |

Legitimate system administration may involve similar commands and activities.

MITRE ATT&CK classification requires appropriate context and supporting evidence.

---

## CMD, Linux, and PowerShell Comparison

| Operation | Windows CMD | Linux / Bash | PowerShell |
| --- | --- | --- | --- |
| List Files | `dir` | `ls` | `Get-ChildItem` |
| Read Files | `type` | `cat` | `Get-Content` |
| Search Content | `findstr` | `grep` | `Select-String` |
| Find Files | `where /R` | `find` | `Get-ChildItem -Recurse` |
| Sort Results | `sort` | `sort` | `Sort-Object` |
| Unique Results | `sort /unique` | `uniq` | `Get-Unique` |
| Count Lines | `find /c /v ""` | `wc -l` | `Measure-Object -Line` |
| Filter Results | `findstr` | `grep` | `Where-Object` |
| Pipeline | `\|` | `\|` | `\|` |
| Conditional Success | `&&` | `&&` | `&&` in PowerShell 7+ |
| Conditional Failure | `\|\|` | `\|\|` | `\|\|` in PowerShell 7+ |

PowerShell differs from traditional text-oriented shells by supporting structured object processing throughout compatible pipelines.

---

## Common PowerShell Aliases

| Cmdlet | Alias |
| --- | --- |
| `Get-Member` | `gm` |
| `Select-Object` | `select` |
| `Where-Object` | `where`, `?` |
| `Sort-Object` | `sort` |
| `Group-Object` | `group` |
| `Measure-Object` | `measure` |
| `Get-Unique` | `gu` |
| `Select-String` | `sls` |
| `Get-ChildItem` | `gci`, `ls`, `dir` |
| `Get-Content` | `gc`, `cat`, `type` |
| `Format-Table` | `ft` |
| `Format-List` | `fl` |

Alias availability may vary depending on the PowerShell version and operating system.

### Verify an Alias

```powershell
Get-Alias -Name sls
```

### Example Output

```text
CommandType Name
----------- ----
Alias       sls -> Select-String
```

---

## Native Executable Name Conflicts

Some native Windows commands share names with PowerShell aliases.

| Command | PowerShell Interpretation | Native Executable |
| --- | --- | --- |
| `where` | Where-Object | `where.exe` |
| `sort` | Sort-Object | `sort.exe` |
| `sc` | Set-Content in Windows PowerShell | `sc.exe` |
| `fc` | Format-Custom | `fc.exe` |

### Example

```powershell
Get-Command where -All
```

### Execute Native Windows File Search

```powershell
where.exe /R C:\Users example.txt
```

### Execute PowerShell Object Filtering

```powershell
Get-Service | where Status -eq 'Running'
```

Explicitly specifying the `.exe` extension helps avoid command-name conflicts.

---

## Command Reference Cheat Sheet

### Object Discovery and Selection

| Command | Description |
| --- | --- |
| `Get-Member` | Displays object properties and methods |
| `Get-Member -MemberType Properties` | Displays object properties |
| `Get-Member -MemberType Methods` | Displays object methods |
| `Select-Object -Property *` | Selects all available properties |
| `Select-Object -Property Name` | Selects a specified property |
| `Select-Object -First 5` | Returns the first five objects |
| `Select-Object -Last 5` | Returns the last five objects |
| `Select-Object -ExpandProperty Name` | Expands the Name property |

### Filtering and Sorting

| Command | Description |
| --- | --- |
| `Where-Object` | Filters objects |
| `Sort-Object` | Sorts objects |
| `Sort-Object -Descending` | Sorts in descending order |
| `Sort-Object -Unique` | Returns unique sorted results |
| `Group-Object` | Groups objects |
| `Get-Unique` | Removes adjacent duplicate items |
| `Measure-Object` | Counts or measures objects |

### File Enumeration

| Command | Description |
| --- | --- |
| `Get-ChildItem -File` | Retrieves files |
| `Get-ChildItem -Directory` | Retrieves directories |
| `Get-ChildItem -Recurse` | Recursively enumerates items |
| `Get-ChildItem -Hidden` | Retrieves hidden items |
| `Get-ChildItem -Filter "*.txt"` | Filters for text files |
| `-ErrorAction SilentlyContinue` | Suppresses non-terminating error output |

### Content Searching

| Command | Description |
| --- | --- |
| `Select-String` | Searches text and file contents |
| `Select-String -Pattern "Error"` | Searches for a specified pattern |
| `Select-String -CaseSensitive` | Performs case-sensitive matching |
| `Select-String -SimpleMatch` | Performs literal text matching |
| `Select-String -Context 2,2` | Includes surrounding lines |
| `Select-String -AllMatches` | Retrieves all regex matches within matching lines |
| `Select-String -NotMatch` | Returns nonmatching lines |

### Pipeline Operators

| Operator | Description |
| --- | --- |
| `\|` | Passes output to another command |
| `&&` | Executes the next pipeline on success |
| `\|\|` | Executes the next pipeline on failure |
| `;` | Separates statements |
| `$_` | Represents the current pipeline object |
| `$PSItem` | Alternative current pipeline object variable |

---

## Key Takeaways

- PowerShell primarily processes structured objects.
- Classes define object structure and behavior.
- Properties represent object data.
- Methods represent object operations.
- Get-Member identifies available object properties and methods.
- Select-Object selects relevant objects and properties.
- Where-Object filters objects according to conditions.
- Sort-Object organizes objects according to property values.
- Group-Object groups objects with shared property values.
- Measure-Object counts and measures objects.
- Get-Unique removes adjacent duplicate items from sorted input.
- Comparison operators evaluate values.
- PowerShell string comparisons are generally case-insensitive by default.
- Wildcards provide simple pattern matching.
- Regular expressions provide advanced pattern matching.
- PowerShell pipelines pass objects between compatible commands.
- Pipeline chain operators require PowerShell 7 or later.
- Get-ChildItem supports recursive filesystem enumeration.
- Select-String searches text and file contents.
- Select-String returns matching line information.
- ErrorAction controls non-terminating error handling.
- Suppressing errors does not bypass access permissions.
- Filtering improves efficiency when processing large datasets.
- Object processing is valuable for system administration and SOC investigations.
- Sensitive information must be protected and redacted before publication.

---

## Official References

### Microsoft Documentation

- [Get-Member](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-member)
- [Select-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object)
- [Where-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object)
- [Sort-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/sort-object)
- [Group-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/group-object)
- [Measure-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/measure-object)
- [Get-Unique](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-unique)
- [Select-String](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string)
- [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem)
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [PowerShell Comparison Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators)
- [PowerShell Logical Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logical_operators)
- [PowerShell Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines)
- [Pipeline Chain Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipeline_chain_operators)
- [PowerShell Regular Expressions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_regular_expressions)
- [PowerShell Automatic Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables)
- [PowerShell Common Parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters)

### Security References

- [MITRE ATT&CK - File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK - Process Discovery](https://attack.mitre.org/techniques/T1057/)
- [MITRE ATT&CK - System Service Discovery](https://attack.mitre.org/techniques/T1007/)
- [MITRE ATT&CK - Security Software Discovery](https://attack.mitre.org/techniques/T1518/001/)
- [MITRE ATT&CK - Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- [MITRE ATT&CK - Clipboard Data](https://attack.mitre.org/techniques/T1115/)
- [MITRE ATT&CK - PowerShell](https://attack.mitre.org/techniques/T1059/001/)

---

## Knowledge Assessment

### Question 1
**What defines the functions our objects have?**
- **Answer:** `[REDACTED]`

### Question 2
**What Cmdlet can show us the properties and methods of an object?**
- **Answer:** `[REDACTED]`

### Question 3
**If we wanted to look through a directory and all sub-directories for something, what modifier would we use with the Get-ChildItem Cmdlet?**
- **Answer:** `[REDACTED]`

---
