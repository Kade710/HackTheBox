---

---

# Working with Files and Directories - PowerShell

## Overview

PowerShell provides several cmdlets for creating, modifying, copying, moving, renaming, and removing files and directories.

Unlike Command Prompt, PowerShell works primarily with objects, allowing administrators to perform individual and bulk operations through the pipeline.

## Learning Objectives

- Understand PowerShell file and directory management.
- Identify commonly used filesystem cmdlets and aliases.
- Create files and directories.
- Read and modify file contents.
- Copy and move filesystem objects.
- Rename individual and multiple files.
- Remove files and directories.
- Understand Windows filesystem permissions.
- Understand NTFS permission inheritance.

---

## Common File and Directory Management Commands

| Command | Alias | Description |
| --- | --- | --- |
| `Get-Item` | `gi` | Retrieves a specified object |
| `Get-ChildItem` | `ls`, `dir`, `gci` | Lists items within a directory or provider location |
| `New-Item` | `ni` | Creates new objects, including files and directories |
| `Set-Item` | `si` | Changes the value of a supported provider item |
| `Copy-Item` | `copy`, `cp`, `ci` | Copies an object |
| `Move-Item` | `move`, `mv`, `mi` | Moves an object |
| `Rename-Item` | `ren`, `rni` | Renames an object |
| `Remove-Item` | `rm`, `del`, `rmdir` | Removes an object |
| `Get-Content` | `cat`, `type`, `gc` | Retrieves file contents |
| `Add-Content` | `ac` | Appends content to a file |
| `Set-Content` | `sc` | Replaces existing file contents |
| `Clear-Content` | `clc` | Clears file contents without deleting the file |
| `Compare-Object` | `diff`, `compare` | Compares two sets of objects |

> **Note:** Alias availability may vary depending on the operating system and PowerShell version. The `mkdir` and `md` commands also provide directory creation shortcuts in Windows PowerShell.

---

## Identifying the Current Working Directory

The `Get-Location` cmdlet displays the current working location.

### Command

```powershell
Get-Location
```

### Example Output

```text
Path
----
C:\Users\MTanaka
```

### Navigate to Documents

```powershell
Set-Location Documents
```

### Using an Alias

```powershell
cd Documents
```

### Verify Current Location

```powershell
Get-Location
```

### Example Output

```text
C:\Users\MTanaka\Documents
```

---

## Retrieving Files and Directories

### Get-Item

The `Get-Item` cmdlet retrieves a specified filesystem object.

```powershell
Get-Item .\Documents
```

### Get-ChildItem

The `Get-ChildItem` cmdlet lists objects contained within a directory.

```powershell
Get-ChildItem
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the location to examine |
| `-Recurse` | Includes nested directories |
| `-File` | Returns files only |
| `-Directory` | Returns directories only |
| `-Force` | Includes hidden items where permitted |
| `-Filter` | Filters returned items |
| `-Name` | Returns item names |

### List Files Only

```powershell
Get-ChildItem -File
```

### List Directories Only

```powershell
Get-ChildItem -Directory
```

### Recursively List Contents

```powershell
Get-ChildItem -Recurse
```

### Include Hidden Items

```powershell
Get-ChildItem -Force
```

---

## Understanding Directory Output

PowerShell commonly displays filesystem objects using the following properties:

```text
Mode    LastWriteTime         Length Name
----    -------------         ------ ----
d-----  10/05/2022 12:20 PM           SOPs
-a----  11/10/2022 09:12 AM    0     Readme.md
```

### Output Properties

| Property | Description |
| --- | --- |
| Mode | Displays filesystem attribute indicators |
| LastWriteTime | Displays the last modification timestamp |
| Length | Displays file size in bytes |
| Name | Displays the object's name |

### Common Mode Indicators

| Indicator | Description |
| --- | --- |
| `d` | Directory |
| `a` | Archive |
| `r` | Read-only |
| `h` | Hidden |
| `s` | System |
| `l` | Reparse point or link |

Mode indicators may vary depending on the PowerShell version and filesystem.

---

## Creating Files and Directories

The `New-Item` cmdlet creates new objects within supported PowerShell providers.

### General Syntax

```powershell
New-Item -Path <PATH> -ItemType <TYPE>
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the object's location |
| `-Name` | Specifies the object's name |
| `-ItemType` | Specifies the type of object to create |
| `-Value` | Specifies an initial value or content where supported |
| `-Force` | Forces certain operations where supported |

### Common Item Types

| Item Type | Description |
| --- | --- |
| `File` | Creates a file |
| `Directory` | Creates a directory |
| `SymbolicLink` | Creates a symbolic link |
| `HardLink` | Creates a hard link |
| `Junction` | Creates a directory junction |

Available item types depend on the PowerShell provider and operating system.

---

## Creating a Directory

### Command

```powershell
New-Item -Name "SOPs" -ItemType Directory
```

### Example Output

```text
Directory: C:\Users\MTanaka\Documents

Mode    LastWriteTime         Length Name
----    -------------         ------ ----
d-----  10/05/2022 12:20 PM           SOPs
```

### Alternative Command

```powershell
mkdir SOPs
```

### Verify Directory Creation

```powershell
Get-ChildItem -Directory
```

---

## Creating Nested Directories

The original course scenario involves creating a directory structure for security team Standard Operating Procedures (SOPs).

### Required Directory Structure

```text
Documents/
└── SOPs/
    ├── Physical Sec/
    ├── Cyber Sec/
    └── Training/
```

### Navigate to the Parent Directory

```powershell
Set-Location SOPs
```

### Create the Subdirectories

```powershell
mkdir "Physical Sec"
mkdir "Cyber Sec"
mkdir "Training"
```

### Verify Directory Structure

```powershell
Get-ChildItem
```

### Example Output

```text
Mode    LastWriteTime         Length Name
----    -------------         ------ ----
d-----  10/05/2022 09:08 AM           Cyber Sec
d-----  10/05/2022 09:09 AM           Physical Sec
d-----  10/05/2022 09:08 AM           Training
```

Directory names containing spaces should be enclosed in quotation marks.

---

## Creating Files

The `New-Item` cmdlet can also create individual files.

### Create a Markdown File

```powershell
New-Item -Name "Readme.md" -ItemType File
```

### Example Output

```text
Mode    LastWriteTime         Length Name
----    -------------         ------ ----
-a----  11/10/2022 09:12 AM    0     Readme.md
```

A length of zero indicates that the newly created file is empty.

### Create Files Within Subdirectories

```powershell
New-Item -Path ".\Physical Sec\Physical-Sec-draft.md" -ItemType File
```

```powershell
New-Item -Path ".\Cyber Sec\Cyber-Sec-draft.md" -ItemType File
```

```powershell
New-Item -Path ".\Training\Employee-Training-draft.md" -ItemType File
```

### Verify Created Files

```powershell
Get-ChildItem -Recurse -File
```

---

## Displaying Directory Structures

The native Windows `tree` command can also be executed from PowerShell.

### Display Directories

```powershell
tree
```

### Display Directories and Files

```powershell
tree /F
```

### Example Output

```text
SOPs
│   Readme.md
│
├───Cyber Sec
│       Cyber-Sec-draft.md
│
├───Physical Sec
│       Physical-Sec-draft.md
│
└───Training
        Employee-Training-draft.md
```

The `/F` parameter includes files in the directory tree.

---

## Reading File Contents

The `Get-Content` cmdlet retrieves the contents of a file.

### Command

```powershell
Get-Content .\Readme.md
```

### Using Aliases

```powershell
cat .\Readme.md
```

```powershell
type .\Readme.md
```

```powershell
gc .\Readme.md
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the file location |
| `-LiteralPath` | Treats the supplied path literally |
| `-TotalCount` | Retrieves a specified number of initial lines |
| `-Tail` | Retrieves a specified number of final lines |
| `-Wait` | Continues monitoring the file for additional content |
| `-Raw` | Retrieves the contents as a single string |
| `-Encoding` | Specifies the character encoding |

### Read the First Five Lines

```powershell
Get-Content .\Readme.md -TotalCount 5
```

### Read the Last Five Lines

```powershell
Get-Content .\Readme.md -Tail 5
```

### Monitor a Log File

```powershell
Get-Content .\application.log -Tail 10 -Wait
```

Press `Ctrl+C` to stop monitoring.

---

## Adding Content to Files

The `Add-Content` cmdlet appends information to a file without replacing its existing contents.

### General Syntax

```powershell
Add-Content -Path <FILE> -Value <CONTENT>
```

### Add a Single Line

```powershell
Add-Content -Path .\Readme.md -Value "Security Team SOPs"
```

### Add Multiple Lines

```powershell
Add-Content .\Readme.md "Title: Insert Document Title Here
Date: x/x/202x
Author: MTanaka
Version: 0.1 (Draft)"
```

### Verify File Contents

```powershell
Get-Content .\Readme.md
```

### Example Output

```text
Title: Insert Document Title Here
Date: x/x/202x
Author: MTanaka
Version: 0.1 (Draft)
```

The same operation can be performed on the remaining SOP documents.

---

## PowerShell Here-Strings

Here-strings provide a convenient method of storing multiline text.

### Example

```powershell
$Header = @"
Title: Insert Document Title Here
Date: x/x/202x
Author: MTanaka
Version: 0.1 (Draft)
"@
```

### Append the Header to a File

```powershell
Add-Content -Path .\Readme.md -Value $Header
```

### Here-String Types

| Syntax | Description |
| --- | --- |
| `@" ... "@` | Supports variable expansion |
| `@' ... '@` | Treats content literally |

Here-strings are useful when working with documentation, configuration files, scripts, and multiline text.

---

## Replacing File Contents

The `Set-Content` cmdlet replaces the existing contents of a file.

### Command

```powershell
Set-Content -Path .\Readme.md -Value "Updated Security SOP"
```

### Verify Contents

```powershell
Get-Content .\Readme.md
```

### Example Output

```text
Updated Security SOP
```

> **Warning:** Set-Content overwrites existing file contents. Review the destination before executing the command.

---

## Clearing File Contents

The `Clear-Content` cmdlet removes the contents of a file without deleting the file itself.

### Command

```powershell
Clear-Content -Path .\Readme.md
```

### Verify the File Still Exists

```powershell
Get-Item .\Readme.md
```

### Example Output

```text
Mode    LastWriteTime         Length Name
----    -------------         ------ ----
-a----  11/10/2022 09:30 AM    0     Readme.md
```

The file remains present, but its contents have been removed.

---

## File Content Management Comparison

| Command | Operation | Existing Content |
| --- | --- | --- |
| `Get-Content` | Reads content | Preserved |
| `Add-Content` | Appends content | Preserved |
| `Set-Content` | Replaces content | Overwritten |
| `Clear-Content` | Clears content | Removed |
| `Remove-Item` | Deletes the file | Removed with the file |

---

## Copying Files and Directories

The `Copy-Item` cmdlet creates a duplicate of a specified object.

### Copy a File

```powershell
Copy-Item -Path .\Readme.md -Destination .\Readme-backup.md
```

### Copy a File Into Another Directory

```powershell
Copy-Item -Path .\Readme.md -Destination ".\Training\"
```

### Recursively Copy a Directory

```powershell
Copy-Item -Path .\SOPs -Destination .\SOPs-Backup -Recurse
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the source object |
| `-Destination` | Specifies the destination |
| `-Recurse` | Includes nested objects |
| `-Force` | Forces supported copy operations |
| `-WhatIf` | Previews the intended operation |
| `-Confirm` | Requests confirmation |

Copying an object does not normally remove the original.

---

## Moving Files and Directories

The `Move-Item` cmdlet moves an object to another location.

### Move a File

```powershell
Move-Item -Path .\Readme-backup.md -Destination ".\Training\"
```

### Move a Directory

```powershell
Move-Item -Path .\ExampleFolder -Destination .\Archive\
```

### Preview a Move Operation

```powershell
Move-Item -Path .\ExampleFolder -Destination .\Archive\ -WhatIf
```

Unlike copying, moving an object changes its location.

---

## Renaming Files and Directories

The `Rename-Item` cmdlet changes the name of an existing object.

### General Syntax

```powershell
Rename-Item -Path <ORIGINAL_NAME> -NewName <NEW_NAME>
```

### Original Course Scenario

Rename the Cyber Security draft document to an Information Security SOP draft.

### Navigate to the Directory

```powershell
Set-Location ".\Cyber Sec"
```

### Display Existing Files

```powershell
Get-ChildItem
```

### Example Output

```text
Cyber-Sec-draft.md
```

### Rename the File

```powershell
Rename-Item .\Cyber-Sec-draft.md -NewName Infosec-SOP-draft.md
```

### Verify the Modification

```powershell
Get-ChildItem
```

### Example Output

```text
Infosec-SOP-draft.md
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Rename-Item` | Renames the specified object |
| `.\Cyber-Sec-draft.md` | Identifies the original file |
| `-NewName` | Specifies the replacement name |
| `Infosec-SOP-draft.md` | New filename |

---

## Bulk File Renaming

PowerShell allows administrators to perform operations against multiple filesystem objects through the pipeline.

### Example Existing Files

```text
file-1.txt
file-2.txt
file-3.txt
file-4.txt
file-5.txt
```

### Select Text Files

```powershell
Get-ChildItem -Path *.txt -File
```

### Preview Bulk Renaming

```powershell
Get-ChildItem -Path *.txt -File |
    Rename-Item -NewName {
        $_.Name -replace '\.txt$', '.md'
    } -WhatIf
```

### Perform Bulk Renaming

```powershell
Get-ChildItem -Path *.txt -File |
    Rename-Item -NewName {
        $_.Name -replace '\.txt$', '.md'
    }
```

### Example Output After Renaming

```text
file-1.md
file-2.md
file-3.md
file-4.md
file-5.md
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-ChildItem` | Retrieves filesystem objects |
| `*.txt` | Matches filenames ending in `.txt` |
| `-File` | Restricts results to files |
| Pipe operator | Passes objects to the next command |
| `Rename-Item` | Renames each supplied object |
| `-NewName` | Determines the replacement filename |
| `$_` | Represents the current pipeline object |
| `$_.Name` | Retrieves the current object's name |
| `-replace` | Performs a regular expression replacement |
| `\.` | Matches a literal period |
| `$` | Matches the end of the string |
| `.md` | Replacement file extension |

### Execution Workflow

```text
Enumerate Text Files
         |
         v
Pass File Objects Through Pipeline
         |
         v
Retrieve Each Filename
         |
         v
Replace .txt Extension
         |
         v
Rename Each File
```

> **Note:** Changing a file extension does not convert the underlying file format.

---

## Removing Files and Directories

The `Remove-Item` cmdlet deletes objects from supported PowerShell providers.

### Remove a File

```powershell
Remove-Item -Path .\Example.txt
```

### Remove an Empty Directory

```powershell
Remove-Item -Path .\ExampleFolder
```

### Remove a Directory and Its Contents

```powershell
Remove-Item -Path .\ExampleFolder -Recurse
```

### Preview a Removal

```powershell
Remove-Item -Path .\ExampleFolder -Recurse -WhatIf
```

### Request Confirmation

```powershell
Remove-Item -Path .\Example.txt -Confirm
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-Path` | Specifies the object to remove |
| `-LiteralPath` | Treats the path literally |
| `-Recurse` | Includes nested objects |
| `-Force` | Allows removal of certain hidden or read-only items |
| `-WhatIf` | Previews the intended removal |
| `-Confirm` | Requests confirmation |

### Common Aliases

| Alias | Command |
| --- | --- |
| `rm` | Remove-Item |
| `del` | Remove-Item |
| `erase` | Remove-Item |
| `rmdir` | Remove-Item |
| `ri` | Remove-Item |

> **Warning:** Remove-Item generally deletes filesystem objects without sending them to the Recycle Bin. The Force parameter does not bypass NTFS access permissions.

---

## Comparing Files and Objects

The `Compare-Object` cmdlet compares two sets of objects.

### Compare File Contents

```powershell
Compare-Object `
    -ReferenceObject (Get-Content .\file1.txt) `
    -DifferenceObject (Get-Content .\file2.txt)
```

### Example Output

```text
InputObject SideIndicator
----------- -------------
New Entry   =>
Old Entry   <=
```

### Side Indicators

| Indicator | Description |
| --- | --- |
| `<=` | Object exists only in the reference collection |
| `=>` | Object exists only in the difference collection |
| `==` | Object exists in both collections when equal results are included |

### Include Matching Objects

```powershell
Compare-Object `
    -ReferenceObject (Get-Content .\file1.txt) `
    -DifferenceObject (Get-Content .\file2.txt) `
    -IncludeEqual
```

### Common Parameters

| Parameter | Description |
| --- | --- |
| `-ReferenceObject` | Specifies the reference collection |
| `-DifferenceObject` | Specifies the comparison collection |
| `-IncludeEqual` | Includes matching objects |
| `-ExcludeDifferent` | Excludes differing objects |
| `-Property` | Compares specified object properties |
| `-CaseSensitive` | Performs case-sensitive comparison |

Compare-Object can compare file contents when those contents are supplied as objects.

---

## File and Directory Permissions

Windows filesystem permissions determine which users and groups can access an object and what operations they are authorized to perform.

Permissions support granular access control and help protect organizational resources from unauthorized access or modification.

### Permission Architecture

```text
User or Group
      |
      v
Access Control Entry
      |
      v
Assigned Permissions
      |
      v
File or Directory
```

Permissions can be assigned directly or inherited from a parent directory.

---

## NTFS Permission Types

| Permission | Description |
| --- | --- |
| Full Control | Allows extensive access, including modification, deletion, permission changes, and ownership operations |
| Modify | Allows reading, writing, executing, and deleting objects |
| Read & Execute | Allows reading files and executing supported applications |
| List Folder Contents | Allows viewing directory contents and traversing directories |
| Read | Allows reading file contents and associated information |
| Write | Allows writing data and creating files or subdirectories |
| Traverse Folder | Allows traversal through a directory to reach authorized objects |

### Full Control

Provides extensive control over an object, including:

- Reading.
- Writing.
- Executing.
- Modifying.
- Deleting.
- Changing permissions.
- Taking ownership.

### Modify

Allows users to:

- Read files.
- Write files.
- Execute files.
- Modify existing content.
- Delete files and directories.

### Read and Execute

Allows users to:

- Read file contents.
- Execute applications.
- Access permitted directory contents.

### List Folder Contents

Allows users to view and list directory contents.

This permission applies specifically to directories.

### Write

Allows users to:

- Create files.
- Create subdirectories.
- Write or append data where permitted.

### Read

Allows users to:

- View file contents.
- View directory contents.
- Read supported object attributes.

### Traverse Folder

Allows users to navigate through a directory to reach an authorized object without necessarily being permitted to list the intermediate directory's contents.

Effective access also depends on applicable Windows privileges and other permissions.

---

## Access Control Lists

An Access Control List (ACL) contains entries defining access to a securable object.

### ACL Components

| Component | Description |
| --- | --- |
| ACL | Access Control List |
| ACE | Access Control Entry |
| DACL | Discretionary Access Control List |
| SACL | System Access Control List |
| SID | Security Identifier |

### DACL

Determines which security principals are allowed or denied access to an object.

### SACL

Defines which access attempts may generate security audit events when the applicable auditing policies are enabled.

### ACE

An individual entry describing permissions or auditing requirements for a security principal.

### ACL Structure

```text
File or Directory
│
├── Owner
│
├── DACL
│   ├── Access Control Entry
│   ├── Access Control Entry
│   └── Access Control Entry
│
└── SACL
    └── Auditing Entries
```

---

## Permission Inheritance

NTFS supports permission inheritance between parent directories and their child objects.

Permissions assigned to a parent directory may automatically propagate to its files and subdirectories.

### Example Directory Structure

```text
SOPs/
│
├── Readme.md
│
├── Physical Sec/
│   └── Physical-Sec-draft.md
│
├── Cyber Sec/
│   └── Infosec-SOP-draft.md
│
└── Training/
    └── Employee-Training-draft.md
```

### Inheritance Workflow

```text
Parent Directory Permissions
             |
             v
Child Directory Permissions
             |
             v
File Permissions
```

### Permission Assignment Types

| Type | Description |
| --- | --- |
| Explicit | Assigned directly to an object |
| Inherited | Received from a parent directory |

Permission inheritance simplifies administration by reducing the need to configure every file and directory individually.

Inheritance may be disabled when a specific object requires different access controls.

---

## Enumerating File and Directory Permissions

The `Get-Acl` cmdlet retrieves the security descriptor associated with a supported object.

### Retrieve Directory Permissions

```powershell
Get-Acl -Path .\SOPs
```

### Example Output

```text
Path Owner                  Access
---- -----                  ------
SOPs EXAMPLE\Administrator  BUILTIN\Administrators Allow FullControl
```

### Display Detailed Information

```powershell
Get-Acl -Path .\SOPs | Format-List
```

### Display Access Control Entries

```powershell
(Get-Acl -Path .\SOPs).Access
```

### Display Selected Permission Properties

```powershell
(Get-Acl -Path .\SOPs).Access |
    Format-Table IdentityReference,
                 FileSystemRights,
                 AccessControlType,
                 IsInherited
```

### Output Properties

| Property | Description |
| --- | --- |
| IdentityReference | User or group associated with the entry |
| FileSystemRights | Assigned filesystem permissions |
| AccessControlType | Indicates Allow or Deny |
| IsInherited | Indicates whether the entry was inherited |
| InheritanceFlags | Identifies applicable inheritance behavior |
| PropagationFlags | Identifies applicable propagation behavior |

---

## Identifying Object Ownership

Windows filesystem objects have an associated owner.

### Display Directory Owner

```powershell
(Get-Acl -Path .\SOPs).Owner
```

### Display File Owner

```powershell
(Get-Acl -Path .\Readme.md).Owner
```

Ownership is relevant to access control because object owners generally have the ability to manage the object's discretionary permissions, subject to applicable Windows rules.

---

## Identifying Permission Inheritance Status

### Command

```powershell
(Get-Acl -Path .\SOPs).AreAccessRulesProtected
```

### Output Interpretation

| Value | Description |
| --- | --- |
| `True` | The DACL is protected from inheritance |
| `False` | The DACL is not protected from inheritance |

### Display Inherited Entries

```powershell
(Get-Acl -Path .\SOPs).Access |
    Where-Object { $_.IsInherited -eq $true }
```

### Display Explicit Entries

```powershell
(Get-Acl -Path .\SOPs).Access |
    Where-Object { $_.IsInherited -eq $false }
```

---

## Viewing Permissions With ICACLS

The native Windows `icacls.exe` utility can also display NTFS permissions.

### Display Directory Permissions

```powershell
icacls .\SOPs
```

### Display File Permissions

```powershell
icacls .\Readme.md
```

### Common Permission Indicators

| Indicator | Description |
| --- | --- |
| `F` | Full Control |
| `M` | Modify |
| `RX` | Read and Execute |
| `R` | Read |
| `W` | Write |
| `D` | Delete |
| `I` | Inherited permission |
| `OI` | Object Inherit |
| `CI` | Container Inherit |
| `IO` | Inherit Only |
| `NP` | No Propagate Inherit |

---

## NTFS Permissions vs. Share Permissions

Network file shares may be protected by both NTFS and share permissions.

| Permission Type | Description |
| --- | --- |
| NTFS Permissions | Control access to filesystem objects |
| Share Permissions | Control access through a network share |

When accessing files through a Windows network share, access must be permitted by both applicable permission systems.

Local filesystem access does not normally involve network share permissions.

---

## Principle of Least Privilege

The principle of least privilege requires users and groups to receive only the permissions necessary to perform their authorized responsibilities.

### Example Department Structure

```text
Organization
│
├── Human Resources
│   └── Employee Records
│
├── Information Technology
│   └── Infrastructure Documentation
│
├── Security
│   └── Security SOPs
│
└── Sales
    └── Customer Documentation
```

Each department should receive access appropriate to its responsibilities.

### Common Permission Misconfigurations

- Unnecessary Full Control permissions.
- Excessive write permissions.
- Unauthorized access to confidential documents.
- Incorrect permission inheritance.
- Unnecessary access granted to broad user groups.
- Permissions retained after employee role changes.
- Improperly configured file ownership.
- Unnecessary access to application or configuration directories.

---

## Security Implications

Filesystem enumeration and permission analysis are important during authorized penetration testing and defensive security investigations.

Improperly configured permissions may expose:

- Sensitive documents.
- Application configuration files.
- Credentials stored insecurely.
- Confidential organizational information.
- Scripts and executables.
- System logs.
- Backup files.
- Administrative documentation.

Excessive write permissions may also allow unauthorized modification of important files.

The existence of an accessible file does not independently establish that its permissions are inappropriate. Access must be evaluated against the organization's intended security requirements.

---

## Windows Security Event IDs

Windows can record filesystem access and permission changes when the applicable auditing policies and object-level auditing settings are configured.

| Event ID | Description |
| --- | --- |
| `4656` | A handle to an object was requested |
| `4658` | A handle to an object was closed |
| `4660` | An object was deleted |
| `4663` | An attempt was made to access an object |
| `4670` | Permissions on an object were changed |
| `5140` | A network share object was accessed |
| `5145` | A network share object was checked for requested access |

### Query File Access Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4663
}
```

### Query Permission Change Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4670
}
```

### Query Recent Filesystem Security Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    ID        = 4660, 4663, 4670
    StartTime = (Get-Date).AddDays(-7)
}
```

Event availability depends on auditing configuration, log retention, and access permissions.

---

## SOC Investigation Workflow

Unexpected file modifications, deletions, or permission changes may require investigation.

```text
Suspicious Filesystem Activity Detected
                 |
                 v
Identify Affected File or Directory
                 |
                 v
Identify Associated User or Process
                 |
                 v
Review File Metadata
                 |
                 v
Review Ownership and Permissions
                 |
                 v
Review Security Event Logs
                 |
                 v
Correlate Related Activity
                 |
                 v
Determine Authorization and Impact
                 |
                 v
Document Findings
```

### Evidence to Collect

| Evidence | Purpose |
| --- | --- |
| File Path | Identifies the affected object |
| Filename | Identifies the affected file |
| File Size | Supports file identification |
| Creation Time | Provides filesystem timeline information |
| LastWriteTime | Identifies the last recorded modification |
| Owner | Identifies object ownership |
| ACL | Identifies assigned permissions |
| File Hash | Supports file integrity verification |
| Event ID | Identifies recorded security activity |
| User Account | Identifies the associated security principal |
| Process Information | Identifies the associated process |
| Timestamp | Supports event correlation |

### Retrieve File Metadata

```powershell
Get-Item .\Example.txt |
    Select-Object Name,
                  FullName,
                  Length,
                  CreationTime,
                  LastWriteTime,
                  Attributes
```

### Calculate a File Hash

```powershell
Get-FileHash .\Example.txt -Algorithm SHA256
```

File hashes can support integrity verification and evidence identification when compared against a trusted reference.

---

## MITRE ATT&CK Mapping

Filesystem activity may correspond to MITRE ATT&CK techniques when associated with malicious behavior.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1083 | File and Directory Discovery | Unauthorized filesystem enumeration |
| T1005 | Data from Local System | Unauthorized collection of local data |
| T1039 | Data from Network Shared Drive | Unauthorized collection from network shares |
| T1070.004 | File Deletion | Deletion of files to remove evidence |
| T1222.001 | Windows File and Directory Permissions Modification | Unauthorized filesystem permission changes |
| T1059.001 | PowerShell | Malicious PowerShell execution |

Legitimate administrative operations may produce similar activity. Classification requires supporting evidence and operational context.

---

## CMD vs. PowerShell File Management

| Operation | CMD | PowerShell |
| --- | --- | --- |
| Current Directory | `cd` | `Get-Location` |
| Change Directory | `cd` | `Set-Location` |
| List Directory | `dir` | `Get-ChildItem` |
| Create Directory | `mkdir` | `New-Item -ItemType Directory` |
| Create File | `echo` | `New-Item -ItemType File` |
| Read File | `type` | `Get-Content` |
| Append Content | `>>` | `Add-Content` |
| Replace Content | `>` | `Set-Content` |
| Copy File | `copy` | `Copy-Item` |
| Move File | `move` | `Move-Item` |
| Rename File | `ren` | `Rename-Item` |
| Delete File | `del` | `Remove-Item` |
| Delete Directory | `rmdir` | `Remove-Item` |
| Compare File Contents | `fc` | `Compare-Object` |
| Display Permissions | `icacls` | `Get-Acl` |
| Display Directory Tree | `tree /F` | `tree /F` |

PowerShell provides structured objects that can be filtered, selected, compared, and passed through pipelines.

---

## Defensive Best Practices

- Apply the principle of least privilege.
- Review filesystem permissions regularly.
- Avoid unnecessary Full Control assignments.
- Review inherited and explicit permissions.
- Protect sensitive files and directories.
- Monitor unauthorized file modifications.
- Monitor unexpected permission changes.
- Maintain appropriate backups.
- Verify file integrity when required.
- Use WhatIf before performing bulk modifications.
- Verify destination paths before moving or copying files.
- Avoid storing plaintext credentials in documentation.
- Configure appropriate filesystem auditing.
- Document authorized administrative changes.

---

## Command Reference Cheat Sheet

### Navigation and Enumeration

| Command | Description |
| --- | --- |
| `Get-Location` | Displays the current location |
| `Set-Location <PATH>` | Changes the current location |
| `Get-Item <PATH>` | Retrieves a specified object |
| `Get-ChildItem` | Lists directory contents |
| `Get-ChildItem -Recurse` | Lists nested objects |
| `Get-ChildItem -File` | Lists files |
| `Get-ChildItem -Directory` | Lists directories |
| `Get-ChildItem -Force` | Includes hidden objects where permitted |
| `tree /F` | Displays a directory and file tree |

### File and Directory Management

| Command | Description |
| --- | --- |
| `New-Item -ItemType File` | Creates a file |
| `New-Item -ItemType Directory` | Creates a directory |
| `Copy-Item` | Copies an object |
| `Move-Item` | Moves an object |
| `Rename-Item` | Renames an object |
| `Remove-Item` | Removes an object |
| `Remove-Item -Recurse` | Removes nested objects |
| `-WhatIf` | Previews supported operations |
| `-Confirm` | Requests confirmation |

### File Content Management

| Command | Description |
| --- | --- |
| `Get-Content` | Reads file contents |
| `Get-Content -TotalCount 5` | Reads the first five lines |
| `Get-Content -Tail 5` | Reads the last five lines |
| `Get-Content -Wait` | Monitors additional file content |
| `Add-Content` | Appends file contents |
| `Set-Content` | Replaces file contents |
| `Clear-Content` | Clears file contents |
| `Compare-Object` | Compares object collections |

### Permissions and Security

| Command | Description |
| --- | --- |
| `Get-Acl <PATH>` | Retrieves an object's security descriptor |
| `(Get-Acl <PATH>).Access` | Displays access control entries |
| `(Get-Acl <PATH>).Owner` | Displays object ownership |
| `(Get-Acl <PATH>).AreAccessRulesProtected` | Displays DACL inheritance protection status |
| `icacls <PATH>` | Displays NTFS permissions |
| `Get-FileHash <PATH>` | Calculates a file hash |
| `Get-WinEvent` | Retrieves Windows event records |

---

## Key Takeaways

- PowerShell manages filesystem objects through cmdlets.
- Get-Item retrieves a specified object.
- Get-ChildItem enumerates directory contents.
- New-Item creates files and directories.
- Get-Content retrieves file contents.
- Add-Content appends information without replacing existing content.
- Set-Content overwrites existing file contents.
- Clear-Content removes content without deleting the file.
- Copy-Item duplicates objects.
- Move-Item changes an object's location.
- Rename-Item changes an object's name.
- Remove-Item deletes objects.
- Compare-Object compares object collections.
- PowerShell pipelines support bulk filesystem operations.
- Regular expressions can assist with bulk filename modifications.
- Changing a file extension does not convert its underlying format.
- WhatIf previews supported operations before execution.
- NTFS permissions determine authorized filesystem access.
- Access Control Lists contain access control entries.
- Permission inheritance simplifies filesystem administration.
- Get-Acl retrieves security descriptors.
- Excessive filesystem permissions can introduce security vulnerabilities.
- Filesystem metadata and security logs provide valuable investigation evidence.
- The principle of least privilege reduces unnecessary resource access.

---

## Official References

### Microsoft Documentation

- [Get-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-item)
- [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem)
- [New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item)
- [Get-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content)
- [Add-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-content)
- [Set-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-content)
- [Clear-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/clear-content)
- [Copy-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/copy-item)
- [Move-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/move-item)
- [Rename-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/rename-item)
- [Remove-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item)
- [Compare-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/compare-object)
- [Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
- [ICACLS](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Access Control Lists](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists)
- [PowerShell Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines)
- [PowerShell Regular Expressions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_regular_expressions)

### Security References

- [MITRE ATT&CK - File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK - Data from Local System](https://attack.mitre.org/techniques/T1005/)
- [MITRE ATT&CK - Data from Network Shared Drive](https://attack.mitre.org/techniques/T1039/)
- [MITRE ATT&CK - File Deletion](https://attack.mitre.org/techniques/T1070/004/)
- [MITRE ATT&CK - Windows File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/001/)

---

## Knowledge Assessment

### Question 1
**What Cmdlet has an alias of "cat"?**
- **Answer:** `[REDACTED]`

### Question 2
**What Cmdlet can we use to create new files and folders?**
- **Answer:** `[REDACTED]`

### Question 3
**Using the skills discussed in this section, practice creating, editing, and removing files and directories on the target host provided. Type COMPLETE as the answer below when you are ready to move on.**
- **Answer:** `[REDACTED]`

---
