# Working with the Registry

---

## Overview

The Windows Registry is a hierarchical database that
stores configuration information required by the
Windows operating system and installed software.

Understanding the Registry is important for both
system administrators and penetration testers.

PowerShell and native Windows utilities provide
methods for navigating, querying, creating, modifying,
and removing Registry entries.

### Learning Objectives

- Understand the Windows Registry structure.
- Understand Registry keys and values.
- Identify predefined Registry root keys.
- Locate Registry hive files.
- Navigate the Registry using PowerShell.
- Query Registry keys and values.
- Search Registry entries using `reg.exe`.
- Create and modify Registry entries.
- Remove Registry properties.
- Understand Registry-related security implications.

---

## What Is the Windows Registry?

The Windows Registry is organized as a hierarchical
tree containing two essential elements:

- Keys.
- Values.

The Registry stores configuration information
associated with the operating system, hardware,
installed applications, and individual users.

### Information Stored in the Registry

| Information | Description |
| --- | --- |
| Operating System Settings | Configuration information associated with Windows. |
| Hardware Configuration | Hardware profiles, device drivers, and system information. |
| Software Configuration | Installed application settings and options. |
| Installation Directories | Paths associated with installed software. |
| User Preferences | Individual user and application preferences. |
| Security Settings | Configuration information associated with security mechanisms. |
| Startup Configuration | Applications configured to execute during user logon. |

### Registry Hierarchy

```text
Windows Registry
|
+-- Root Key
    |
    +-- Key
        |
        +-- Subkey
            |
            +-- Value Name
            +-- Value Type
            +-- Value Data
```

### Security Relevance

The Registry is relevant to several cybersecurity
activities, including:

- System enumeration.
- Software enumeration.
- Security configuration analysis.
- Detection of unauthorized modifications.
- Investigation of persistence mechanisms.
- Host configuration management.

Registry modification is documented within the
MITRE ATT&CK framework.

| Technique | Identifier |
| --- | --- |
| Modify Registry | T1112 |

Reference: [MITRE ATT&CK - Modify Registry](https://attack.mitre.org/techniques/T1112/)

---

## Registry Keys

Registry keys are containers that represent specific
components or configuration areas within Windows.

Keys may contain additional keys, known as subkeys,
and associated Registry values.

### Key Characteristics

- Organized hierarchically.
- May contain additional subkeys.
- May contain multiple values.
- Represent system or application configurations.
- Key names are not case-sensitive.

### Registry Key Visualization

![Registry Keys](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/167/registry.png)

The folders highlighted in green represent Registry
keys and their associated subkeys.

---

## Registry Key Files

Windows stores several Registry hive files within
the following directory:

```text
C:\Windows\System32\Config\
```

Additional Registry hive files may be located
elsewhere on the host.

### Enumerating Registry Hive Files

```powershell
Get-ChildItem C:\Windows\System32\config\
```

### Example Output

```text
Mode     Length       Name
----     ------       ----
d----                 Journal
d----                 RegBack
d----                 systemprofile
d----                 TxR
-a---    786432       BBI
-a---    28672        BCD-Template
-a---    38273024     COMPONENTS
-a---    1048576      DEFAULT
-a---    13463552     DRIVERS
-a---    32768        ELAM
-a---    131072       SAM
-a---    65536        SECURITY
-a---    168034304    SOFTWARE
-a---    29884416     SYSTEM
-a---    1623         VSMIDK
```

### Common Registry Hive Files

| File | Associated Information |
| --- | --- |
| `SAM` | Security Account Manager information. |
| `SECURITY` | System security configuration. |
| `SOFTWARE` | Operating system and installed software configuration. |
| `SYSTEM` | System configuration, services, and hardware information. |
| `DEFAULT` | Configuration associated with the default system user context. |

Reference: [Microsoft - Registry Hives](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-hives)

---

## Registry Values

Registry values represent configuration data
associated with a particular Registry key.

Each Registry value consists of three components.

| Component | Description |
| --- | --- |
| Name | Identifies the Registry value. |
| Type | Specifies the format of the stored data. |
| Data | Contains the actual configuration information. |

### Registry Value Visualization

![Registry Values](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/167/registry-values.png)

The entries highlighted in orange represent
Registry values associated with the Installer key.

### Example Registry Value

| Property | Value |
| --- | --- |
| Name | `DisableMaintenance` |
| Data | `1` |

Windows supports 11 Registry value types, as
described in the referenced Microsoft documentation.

### Common Registry Value Types

| Value Type | Description |
| --- | --- |
| `REG_SZ` | String data. |
| `REG_EXPAND_SZ` | String data containing expandable environment variables. |
| `REG_MULTI_SZ` | Multiple string values. |
| `REG_BINARY` | Binary data. |
| `REG_DWORD` | 32-bit integer. |
| `REG_QWORD` | 64-bit integer. |

Reference: [Microsoft - Registry Value Types](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types)

---

## Registry Root Keys

Windows provides predefined Registry root keys
that organize system and user configuration data.

### Root Key Breakdown

| Name | Abbreviation | Description |
| --- | --- | --- |
| `HKEY_LOCAL_MACHINE` | `HKLM` | Contains computer-wide hardware, operating system, memory, and device driver information. |
| `HKEY_CURRENT_CONFIG` | `HKCC` | Contains information associated with the current hardware profile. |
| `HKEY_CLASSES_ROOT` | `HKCR` | Contains file associations, interface extensions, and compatibility information. |
| `HKEY_CURRENT_USER` | `HKCU` | Contains operating system settings, software settings, and preferences for the current user. |
| `HKEY_USERS` | `HKU` | Contains loaded user configuration profiles and associated settings. |

### Registry Root Key Structure

```text
Windows Registry
|
+-- HKEY_LOCAL_MACHINE  (HKLM)
|
+-- HKEY_CURRENT_CONFIG (HKCC)
|
+-- HKEY_CLASSES_ROOT   (HKCR)
|
+-- HKEY_CURRENT_USER   (HKCU)
|
+-- HKEY_USERS          (HKU)
```

Additional predefined Registry keys may exist
depending on the Windows version and configuration.

Reference: [Microsoft - Predefined Keys](https://learn.microsoft.com/en-us/windows/win32/sysinfo/predefined-keys)

---

## Importance of Registry Information

The Registry provides a centralized location for
accessing a wide range of system configuration
information.

### Offensive Security Perspective

During authorized penetration testing, Registry
information can support:

- Operating system enumeration.
- Installed software identification.
- Security configuration analysis.
- Identification of startup configurations.
- Investigation of potential persistence mechanisms.

### Defensive Security Perspective

System administrators and defensive security
professionals can use Registry information to:

- Investigate unauthorized configuration changes.
- Identify suspicious startup entries.
- Review security-related settings.
- Compare current and previous configurations.
- Maintain configuration backups.
- Identify potentially malicious Registry modifications.

> [!IMPORTANT]
> The size and complexity of the Windows Registry
> can make unauthorized modifications difficult
> to identify without configuration baselines
> and appropriate monitoring.

---

## Accessing the Registry

Windows provides several command-line methods for
interacting with Registry keys and values.

### Registry Management Utilities

| Command | Description |
| --- | --- |
| `reg.exe` | Native Windows Registry management utility. |
| `Get-Item` | Retrieves a specified Registry key. |
| `Get-ChildItem` | Enumerates Registry subkeys. |
| `Get-ItemProperty` | Retrieves Registry values and associated data. |
| `New-Item` | Creates a Registry key. |
| `Set-Item` | Changes an existing item. |
| `New-ItemProperty` | Creates a Registry value. |
| `Set-ItemProperty` | Modifies an existing Registry value. |
| `Remove-ItemProperty` | Removes a Registry value. |

### Registry Path Formats

PowerShell supports provider-qualified Registry
paths and Registry-specific PowerShell drives.

#### Provider-Qualified Path

```powershell
Registry::HKEY_LOCAL_MACHINE\SOFTWARE
```

#### PowerShell Registry Drive

```powershell
HKLM:\SOFTWARE
```

Both formats allow PowerShell to access the
specified Registry location.

---

## Querying Registry Entries

### Get-Item

The `Get-Item` cmdlet retrieves a specified
Registry key.

The returned object can be passed through the
PowerShell pipeline to select particular properties.

```powershell
Get-Item -Path Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run | Select-Object -ExpandProperty Property
```

### Example Output

```text
SecurityHealth
RtkAudUService
WavesSvc
DisplayLinkTrayApp
LogiOptions
Acrobat Assistant 8.0
(default)
Focusrite Notifier
AdobeGCInvoker-1.0
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-Item` | Retrieves the specified Registry key. |
| `-Path` | Specifies the Registry location. |
| `Registry::` | Identifies the PowerShell Registry provider. |
| `Select-Object` | Selects properties from the returned object. |
| `-ExpandProperty` | Expands the specified property. |
| `Property` | Contains the names of Registry values associated with the key. |

The output contains Registry value names associated
with the specified Run key.

> [!NOTE]
> Entries within a Run key identify configured
> startup applications. Their presence does not
> independently confirm that those applications
> are currently running.

---

## Recursive Registry Enumeration

The `Get-ChildItem` cmdlet can enumerate Registry
subkeys.

The `-Recurse` parameter allows enumeration to
continue through nested subkeys.

### Recursive Search

```powershell
Get-ChildItem -Path HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion -Recurse
```

### Abbreviated Example Output

```text
Hive: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths

Name             Property
----             --------
7zFM.exe         (default) : C:\Program Files\7-Zip\7zFM.exe
                 Path      : C:\Program Files\7-Zip\

Acrobat.exe      (default) : C:\Program Files\Adobe\Acrobat DC\Acrobat\Acrobat.exe

AutoHotkey.exe   (default) : C:\Program Files\AutoHotkey\AutoHotkey.exe

chrome.exe       (default) : C:\Program Files\Google\Chrome\Application\chrome.exe

excel.exe        (default) : C:\Program Files\Microsoft Office\Root\Office16\EXCEL.EXE

msedge.exe       (default) : C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe

<SNIP>
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-ChildItem` | Enumerates child items within a Registry key. |
| `-Path` | Specifies the Registry location. |
| `HKLM:` | PowerShell drive associated with HKEY_LOCAL_MACHINE. |
| `-Recurse` | Recursively enumerates nested subkeys. |

### Enumeration Objectives

- Identify nested Registry keys.
- Locate application configuration information.
- Identify installed software paths.
- Examine associated Registry values.
- Investigate system configuration information.

> [!NOTE]
> Recursive enumeration of large Registry locations
> may produce extensive amounts of output.

---

## Get-ItemProperty

The `Get-ItemProperty` cmdlet retrieves Registry
value names and their associated data.

This provides more detailed configuration
information than retrieving value names alone.

### Querying Registry Values

```powershell
Get-ItemProperty -Path Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

### Abbreviated Example Output

```text
SecurityHealth     : C:\Windows\system32\SecurityHealthSystray.exe

DisplayLinkTrayApp : "C:\Program Files\DisplayLink Core Software\DisplayLinkTrayApp.exe" -basicMode

LogiOptions        : C:\Program Files\Logitech\LogiOptions\LogiOptions.exe /noui

Acrobat Assistant 8.0 : "C:\Program Files\Adobe\Acrobat DC\Acrobat\Acrotray.exe"

Focusrite Notifier : "C:\Program Files\Focusriteusb\Focusrite Notifier.exe"

PSChildName        : Run

PSProvider         : Microsoft.PowerShell.Core\Registry
```

### Returned Properties

| Property | Description |
| --- | --- |
| Registry Value Name | Identifies the configured Registry entry. |
| Registry Value Data | Contains the configuration data associated with the value. |
| `PSPath` | Full PowerShell provider path. |
| `PSParentPath` | Path to the parent Registry key. |
| `PSChildName` | Name of the current Registry key. |
| `PSProvider` | Identifies the PowerShell provider. |

### Registry Run Key

The following Registry location contains applications
configured to execute when a user logs in:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

Monitoring this location can help identify
unexpected startup configurations.

---

## Using Reg.exe

`reg.exe` is a native Windows command-line utility
designed for interacting with the Registry.

It provides functionality for querying, searching,
creating, modifying, and removing Registry entries.

### Querying Registry Values

```powershell
reg query HKEY_LOCAL_MACHINE\SOFTWARE\7-Zip
```

### Example Output

```text
HKEY_LOCAL_MACHINE\SOFTWARE\7-Zip
    Path64    REG_SZ    C:\Program Files\7-Zip\
    Path      REG_SZ    C:\Program Files\7-Zip\
```

### Output Breakdown

| Value Name | Value Type | Value Data |
| --- | --- | --- |
| `Path64` | `REG_SZ` | `C:\Program Files\7-Zip\` |
| `Path` | `REG_SZ` | `C:\Program Files\7-Zip\` |

The query identifies two string values containing
the installation directory associated with 7-Zip.

Reference: [Microsoft - Reg Command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg)

---

## Finding Information in the Registry

Registry searches allow administrators and authorized
security researchers to locate configuration
information associated with specific keywords,
applications, and security settings.

The `reg query` command supports recursive searches
and filtering based on Registry value types.

### Reg Query Parameters

| Parameter | Description |
| --- | --- |
| `/f` | Specifies the search pattern. |
| `/t` | Specifies the Registry value type. |
| `/s` | Recursively searches subkeys and values. |
| `/k` | Restricts matching to Registry key names. |

### Searching With Reg Query

The following example searches for configuration
entries associated with Microsoft within the
current user's Registry.

```powershell
REG QUERY HKCU /F "Microsoft" /S /K
```

### Filtering by Value Type

```powershell
REG QUERY HKCU /F "Microsoft" /T REG_SZ /S /K
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `REG QUERY` | Queries Registry information. |
| `HKCU` | Specifies the current user's Registry root key. |
| `/F "Microsoft"` | Defines the search pattern. |
| `/T REG_SZ` | Specifies the string value type. |
| `/S` | Enables recursive searching. |
| `/K` | Restricts matching to key names. |

### Search Applications

- Locate application configurations.
- Identify software-related Registry entries.
- Locate security configuration information.
- Investigate unexpected Registry modifications.
- Identify relevant keys within large Registry trees.

---

## Creating and Modifying Registry Keys and Values

PowerShell provides standard item management
cmdlets for creating and modifying Registry entries.

### Registry Modification Cmdlets

| Cmdlet | Purpose |
| --- | --- |
| `New-Item` | Creates a new Registry key. |
| `Set-Item` | Changes an existing item. |
| `New-ItemProperty` | Creates a new Registry value. |
| `Set-ItemProperty` | Modifies an existing Registry value. |
| `Remove-ItemProperty` | Removes an existing Registry value. |

> [!WARNING]
> Registry modifications can negatively affect
> operating system functionality, installed software,
> and security configurations.
>
> Perform practice exercises within authorized
> lab environments using noncritical test keys.

---

## Registry Run and RunOnce Keys

Windows provides Registry locations associated
with applications configured to execute during
user logon.

### Run vs. RunOnce

| Key | Description |
| --- | --- |
| `Run` | Contains values associated with applications configured to execute during user logon. |
| `RunOnce` | Contains values associated with applications configured for one-time execution during user logon. |

### Registry Locations Discussed

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run

HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
```

### Security Implications

These Registry locations are relevant to the
investigation of persistence mechanisms.

Defensive security professionals should review
unexpected entries and investigate unauthorized
changes to startup configurations.

> [!NOTE]
> Creating an arbitrary subkey beneath RunOnce
> does not automatically cause its contents to
> execute during user logon.
>
> Registry startup behavior depends on the
> placement and configuration of the values.

---

## Creating a Registry Key

The `New-Item` cmdlet creates a Registry key
at a specified location.

For this practice exercise, a non-startup test
key is used to demonstrate Registry modification.

### Creating a Test Key

```powershell
New-Item -Path HKCU:\SOFTWARE\ -Name TestKey
```

### Illustrative Output

```text
Hive: HKEY_CURRENT_USER\SOFTWARE

Name       Property
----       --------
TestKey
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `New-Item` | Creates a new Registry key. |
| `-Path` | Specifies the parent Registry location. |
| `-Name` | Specifies the name of the new key. |
| `TestKey` | Name assigned to the practice key. |

Specifying an absolute Registry path allows the
command to execute without changing the current
PowerShell working location.

---

## Creating a Registry Value

The `New-ItemProperty` cmdlet creates a Registry
value within an existing Registry key.

### Creating a String Value

```powershell
New-ItemProperty -Path HKCU:\SOFTWARE\TestKey -Name "ExampleValue" -PropertyType String -Value "HTB Registry Practice"
```

### Illustrative Output

```text
ExampleValue : HTB Registry Practice
PSPath       : Microsoft.PowerShell.Core\Registry::HKEY_CURRENT_USER\SOFTWARE\TestKey
PSParentPath : Microsoft.PowerShell.Core\Registry::HKEY_CURRENT_USER\SOFTWARE
PSChildName  : TestKey
PSDrive      : HKCU
PSProvider   : Microsoft.PowerShell.Core\Registry
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `New-ItemProperty` | Creates a Registry value. |
| `-Path` | Specifies the destination Registry key. |
| `-Name` | Specifies the Registry value name. |
| `-PropertyType` | Specifies the Registry value type. |
| `String` | Creates a string-based Registry value. |
| `-Value` | Specifies the data stored in the value. |

### Verifying Registry Value Creation

```powershell
Get-ItemProperty -Path HKCU:\SOFTWARE\TestKey
```

### Original HTB Registry Editor Illustration

![Registry TestKey Creation](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/167/testkeys.png)

The original HTB illustration demonstrates the
appearance of a newly created key and its
associated value in Registry Editor.

The practice commands in these notes use a
different, non-startup Registry location.

---

## Modifying an Existing Registry Value

The `Set-ItemProperty` cmdlet modifies the data
associated with an existing Registry value.

### Modifying the Test Value

```powershell
Set-ItemProperty -Path HKCU:\SOFTWARE\TestKey -Name "ExampleValue" -Value "Updated Registry Practice"
```

### Verifying the Modification

```powershell
Get-ItemProperty -Path HKCU:\SOFTWARE\TestKey
```

### Illustrative Output

```text
ExampleValue : Updated Registry Practice
```

---

## Creating Registry Entries With Reg.exe

The `reg add` command provides an alternative
method for creating Registry keys and values.

### Creating a Test Registry Entry

```powershell
reg add "HKEY_CURRENT_USER\Software\TestKey" /v ExampleValue /t REG_SZ /d "HTB Registry Practice"
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `reg add` | Creates or modifies a Registry entry. |
| Registry Path | Specifies the destination Registry key. |
| `/v` | Specifies the Registry value name. |
| `/t` | Specifies the Registry value type. |
| `REG_SZ` | Specifies string data. |
| `/d` | Specifies the data assigned to the value. |

### Verifying the Registry Entry

```powershell
reg query "HKEY_CURRENT_USER\Software\TestKey"
```

### Illustrative Output

```text
HKEY_CURRENT_USER\Software\TestKey
    ExampleValue    REG_SZ    HTB Registry Practice
```

---

## Removing Registry Properties

The `Remove-ItemProperty` cmdlet removes a
specified Registry value from an existing key.

### Removing a Test Value

```powershell
Remove-ItemProperty -Path HKCU:\SOFTWARE\TestKey -Name "ExampleValue"
```

### Verifying Removal

```powershell
Get-ItemProperty -Path HKCU:\SOFTWARE\TestKey
```

The previously created value should no longer
appear in the returned properties.

### Command Breakdown

| Component | Description |
| --- | --- |
| `Remove-ItemProperty` | Removes a Registry value. |
| `-Path` | Specifies the associated Registry key. |
| `-Name` | Specifies the value to remove. |

> [!WARNING]
> Removing Registry values may cause unexpected
> application behavior or operating system issues.
>
> Always verify the purpose of a Registry entry
> before modifying or removing it.

---

## Registry Management Workflow

```text
       Identify Registry Location
                   |
                   v
           Query Registry Key
                   |
                   v
          Review Existing Values
                   |
                   v
       Determine Required Changes
                   |
                   v
        Create or Modify Entry
                   |
                   v
          Verify Configuration
                   |
                   v
       Remove Test Values if Needed
```

### Recommended Administrative Practices

- Verify the Registry path before making changes.
- Understand the purpose of the selected key.
- Review existing values before modifying them.
- Maintain appropriate configuration backups.
- Use noncritical test keys when practicing.
- Verify the results of each modification.
- Avoid unauthorized Registry changes.

---

## PowerShell Command Reference

| Command | Purpose |
| --- | --- |
| `Get-Item` | Retrieve a Registry key. |
| `Get-ChildItem` | Enumerate Registry subkeys. |
| `Get-ItemProperty` | Retrieve Registry values and data. |
| `New-Item` | Create a Registry key. |
| `Set-Item` | Change an existing item. |
| `New-ItemProperty` | Create a Registry value. |
| `Set-ItemProperty` | Modify a Registry value. |
| `Remove-ItemProperty` | Remove a Registry value. |
| `Select-Object` | Select specified object properties. |

### PowerShell Parameters

| Parameter | Purpose |
| --- | --- |
| `-Path` | Specifies the Registry location. |
| `-Name` | Specifies a key or value name. |
| `-Recurse` | Recursively enumerates child items. |
| `-ExpandProperty` | Expands a specified object property. |
| `-PropertyType` | Specifies the Registry value type. |
| `-Value` | Specifies the data assigned to a value. |

### Reg.exe Command Reference

| Command | Purpose |
| --- | --- |
| `reg query` | Query Registry keys and values. |
| `reg add` | Create or modify Registry entries. |

### Reg.exe Parameter Reference

| Parameter | Purpose |
| --- | --- |
| `/f` | Specifies a search pattern. |
| `/t` | Specifies a Registry value type. |
| `/s` | Enables recursive searching. |
| `/k` | Restricts matching to key names. |
| `/v` | Specifies a Registry value name. |
| `/d` | Specifies Registry value data. |

---

## Security Implications of the Windows Registry

The Windows Registry is an important component
of both offensive and defensive cybersecurity.

### Offensive Security Considerations

- System configuration enumeration.
- Installed software identification.
- Security configuration analysis.
- Identification of startup mechanisms.
- Understanding Registry-based persistence.

### Defensive Security Considerations

- Monitoring Registry modifications.
- Investigating suspicious startup entries.
- Identifying unauthorized configuration changes.
- Maintaining configuration backups.
- Reviewing security-related Registry settings.
- Comparing configurations against known baselines.

### MITRE ATT&CK Reference

| Technique | Identifier | Description |
| --- | --- | --- |
| Modify Registry | `T1112` | Modification of Windows Registry entries to alter system or application behavior. |

Reference: [MITRE ATT&CK - T1112](https://attack.mitre.org/techniques/T1112/)

---

## Key Takeaways

- The Windows Registry is a hierarchical database
  containing operating system and software
  configuration information.
- Registry keys function as containers for
  subkeys and values.
- Registry values contain a name, type, and data.
- Windows provides several predefined Registry
  root keys.
- Several Registry hive files are located within
  `C:\Windows\System32\Config\`.
- PowerShell provides native Registry management
  capabilities through its Registry provider.
- Registry keys can be queried using `Get-Item`.
- Registry subkeys can be enumerated using
  `Get-ChildItem`.
- Recursive enumeration is supported through
  the `-Recurse` parameter.
- Registry value data can be retrieved using
  `Get-ItemProperty`.
- The `reg.exe` utility provides an alternative
  method for managing Registry entries.
- Registry searches can be filtered using search
  patterns and value types.
- Registry keys can be created using `New-Item`.
- Registry values can be created using
  `New-ItemProperty`.
- Existing Registry values can be modified using
  `Set-ItemProperty`.
- Registry values can be removed using
  `Remove-ItemProperty`.
- Run and RunOnce keys are associated with
  application execution during user logon.
- Unexpected Registry modifications may indicate
  unauthorized activity.
- Registry modifications should be performed
  carefully and verified after execution.

---

## References

- [Microsoft - Registry Hives](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-hives)
- [Microsoft - Registry Value Types](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types)
- [Microsoft - Predefined Registry Keys](https://learn.microsoft.com/en-us/windows/win32/sysinfo/predefined-keys)
- [Microsoft - Reg Command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg)
- [MITRE ATT&CK - Modify Registry](https://attack.mitre.org/techniques/T1112/)

---

## Assessment Questions

### Question 1

A registry entry is made up of two pieces, a 'Key' and ' '. What is the second piece?

**Answer:** `[REDACTED]`

---

### Question 2

What is the abbreviation for "HKey_Current_User"?

**Answer:** `[REDACTED]`

---

### Question 3

Take some time to practice adding and modifying the registry. Use the target host as a testbed and submit the required answer when you are done.

#### Target Host Credentials

| Credential | Value |
| --- | --- |
| Protocol | SSH |
| Username | `[REDACTED]` |
| Password | `[REDACTED]` |

**Answer:** `[REDACTED]`

---
