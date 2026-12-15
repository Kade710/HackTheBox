# Working with Services

---

## Overview

Windows service administration is essential for managing
hosts, maintaining system functionality, and protecting
an organization's security posture.

PowerShell provides several cmdlets for querying,
starting, stopping, modifying, and managing services
on local and remote Windows hosts.

### Learning Objectives

- Understand Windows services and processes.
- Query services using PowerShell.
- Filter service information.
- Start, stop, and restart services.
- Modify service startup configurations.
- Understand service permissions.
- Interact with services on remote hosts.
- Identify potentially suspicious service modifications.

---

## Windows Services

A Windows service is a background component responsible
for managing processes and other components required
by applications and the operating system.

Services generally operate without direct user
interaction and do not require a graphical interface.

A single service can manage multiple process instances.

### Services vs. Processes

| Component | Description |
| --- | --- |
| Service | A background component that manages processes and application functionality. |
| Process | A temporary execution environment used by an application or user to perform tasks. |

### Windows Service Categories

| Category | Description |
| --- | --- |
| Local Services | Services operating within the local service context. |
| Network Services | Services operating within the network service context. |
| System Services | Services supporting operating system functionality. |

---

## PowerShell Service Management

PowerShell provides service management cmdlets through
the following module:

```powershell
Microsoft.PowerShell.Management
```

### Getting Help

The built-in PowerShell help system can be used to
identify available service management cmdlets.

```powershell
Get-Help *-Service
```

### Available Service Cmdlets

| Cmdlet | Description |
| --- | --- |
| `Get-Service` | Retrieves information about Windows services. |
| `New-Service` | Creates a Windows service. |
| `Remove-Service` | Removes a Windows service. |
| `Restart-Service` | Restarts a Windows service. |
| `Resume-Service` | Resumes a suspended service. |
| `Set-Service` | Modifies service properties and configuration. |
| `Start-Service` | Starts a stopped service. |
| `Stop-Service` | Stops a running service. |
| `Suspend-Service` | Suspends a running service. |

---

## Service Permissions

Querying services generally requires fewer permissions
than creating, modifying, or deleting services.

Service administration may require:

- Local administrator privileges.
- Appropriate domain group permissions.
- Delegated service management permissions.
- An elevated PowerShell session.

> [!IMPORTANT]
> Ensure that the appropriate permissions and
> authorization are available before modifying
> Windows services.

### Security Considerations

Misconfigured service permissions are a common
privilege escalation vector on Windows systems.

Administrators should ensure that service management
permissions are appropriately restricted.

---

## Service Status and Startup Types

Windows services have an operational status and
a configured startup type.

### Service Status

| Status | Description |
| --- | --- |
| `Running` | The service is currently operating. |
| `Stopped` | The service is not currently operating. |
| `Paused` | The service is temporarily suspended. |

### Service Startup Types

| Startup Type | Description |
| --- | --- |
| Automatic | Starts automatically during system startup. |
| Automatic (Delayed Start) | Starts automatically after a delay following system startup. |
| Manual | Starts when requested or required. |
| Disabled | Prevents the service from starting until its configuration is changed. |

> [!NOTE]
> Service status and startup type are separate
> properties. A stopped service may still be
> configured to start automatically.

---

## Administrative Investigation Scenario

A user reports the following symptoms:

- An unexpected command window appeared.
- Windows Defender reported that protection was disabled.
- The host began experiencing performance issues.

The administrator must investigate the host,
identify affected services, restore security
functionality, and investigate suspicious changes.

### Investigation Objectives

- Enumerate Windows services.
- Identify stopped Defender-related services.
- Restore affected security services.
- Investigate suspicious service configurations.
- Contain potentially suspicious services.
- Determine whether other hosts are affected.
- Perform further investigation using event logs.

---

## Investigating Running Services

### Listing Windows Services

```powershell
Get-Service
```

This command retrieves information about services
installed on the local Windows host.

### Formatting Service Output

```powershell
Get-Service | ft DisplayName,Status
```

The pipeline passes service objects to `Format-Table`
and displays only the specified properties.

#### Example Output

```text
DisplayName                              Status
-----------                              ------
Adobe Acrobat Update Service             Running
OpenVPN Agent agent_ovpnconnect          Running
Application Layer Gateway Service        Stopped
Application Identity                     Stopped
Application Information                  Running
Application Management                   Stopped
Windows Audio                            Running
BitLocker Drive Encryption Service       Running
Base Filtering Engine                    Running
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-Service` | Retrieves Windows service objects. |
| `\|` | Passes objects to the next command. |
| `ft` | Alias for `Format-Table`. |
| `DisplayName` | Displays the descriptive service name. |
| `Status` | Displays the current operational status. |

---

## Counting Windows Services

The number of services installed on a host can be
determined using `Measure-Object`.

```powershell
Get-Service | measure
```

### Example Output

```text
Count : 321
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-Service` | Retrieves Windows services. |
| `measure` | Alias for `Measure-Object`. |
| `Count` | Represents the number of returned objects. |

In this example, the host contains 321 services.

Filtering the output allows administrators to
focus on services relevant to their investigation.

---

## Filtering Windows Services

PowerShell allows administrators to filter service
objects based on their properties.

### Identifying Defender-Related Services

```powershell
Get-Service | where DisplayName -like '*Defender*' | ft DisplayName,ServiceName,Status
```

### Example Output

```text
DisplayName                                             ServiceName  Status
-----------                                             -----------  ------
Windows Defender Firewall                               mpssvc       Running
Windows Defender Advanced Threat Protection Service     Sense        Stopped
Microsoft Defender Antivirus Network Inspection Service WdNisSvc     Running
Microsoft Defender Antivirus Service                    WinDefend    Stopped
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `where` | Alias for `Where-Object`. |
| `DisplayName` | Property used to filter service objects. |
| `-like` | Performs wildcard pattern matching. |
| `*Defender*` | Matches display names containing Defender. |
| `ft` | Alias for `Format-Table`. |
| `ServiceName` | Displays the internal service identifier. |
| `Status` | Displays the current service status. |

### Defender-Related Services

| Service Name | Display Name |
| --- | --- |
| `mpssvc` | Windows Defender Firewall |
| `Sense` | Windows Defender Advanced Threat Protection Service |
| `WdNisSvc` | Microsoft Defender Antivirus Network Inspection Service |
| `WinDefend` | Microsoft Defender Antivirus Service |

The investigation identifies that the Microsoft
Defender Antivirus Service is currently stopped.

---

## Starting Windows Services

The `Start-Service` cmdlet starts a stopped
Windows service.

### Syntax

```powershell
Start-Service -Name <ServiceName>
```

### Administrative Example

```powershell
Start-Service WinDefend
```

### Verifying Service Status

```powershell
Get-Service WinDefend
```

### Example Output

```text
Status   Name        DisplayName
------   ----        -----------
Running  WinDefend   Microsoft Defender Antivirus Service
```

The service status confirms that Microsoft Defender
Antivirus is running again.

> [!IMPORTANT]
> Always verify the operational status of a service
> after attempting to start or modify it.

---

## Service Name vs. Display Name

Windows services contain multiple identifying
properties.

| Property | Description | Example |
| --- | --- | --- |
| `Name` | Internal service identifier. | `WinDefend` |
| `ServiceName` | Internal service identifier. | `WinDefend` |
| `DisplayName` | Human-readable service description. | Microsoft Defender Antivirus Service |
| `Status` | Current operational status. | `Running` |
| `StartType` | Configured startup behavior. | `Automatic` |

The internal service name can be used when querying
or managing a specific service.

A modified display name may indicate an unexpected
configuration change that requires investigation.

---

## Identifying Suspicious Services

During service enumeration, an administrator may
discover services with unexpected properties.

### Enumerating Services

```powershell
Get-Service
```

### Example Output

```text
Status   Name         DisplayName
------   ----         -----------
Stopped  SmsRouter    Microsoft Windows SMS Router Service
Stopped  SNMPTrap     SNMP Trap
Stopped  spectrum     Windows Perception Service
Running  Spooler      Totally still used for Print Spooli...
Stopped  sppsvc       Software Protection
Running  SSDPSRV      SSDP Discovery
```

In this scenario, the `Spooler` service has an
unexpected display name.

This configuration change warrants further
investigation by the security team.

### Potential Indicators

- Unexpected service display names.
- Unauthorized service configuration changes.
- Security-related services being stopped.
- Unrecognized services.
- Unexpected service startup configurations.

> [!NOTE]
> An unusual service display name does not
> independently confirm malicious activity.
> Further investigation is required.

---

## Stopping Windows Services

The `Stop-Service` cmdlet stops a running
Windows service.

### Syntax

```powershell
Stop-Service -Name <ServiceName>
```

### Administrative Example

```powershell
Stop-Service Spooler
```

### Verifying Service Status

```powershell
Get-Service Spooler
```

### Example Output

```text
Status   Name      DisplayName
------   ----      -----------
Stopped  Spooler   Totally still used for Print Spooli...
```

In the investigation scenario, the suspicious
service is temporarily stopped pending further
security investigation.

> [!WARNING]
> Stopping Windows services may disrupt applications,
> system functionality, or business operations.
> Evaluate the operational impact before stopping
> a service.

---

## Modifying Windows Services

The `Set-Service` cmdlet modifies Windows
service properties and configuration.

### Querying Service Properties

```powershell
Get-Service Spooler | Select-Object -Property Name,StartType,Status,DisplayName
```

### Example Output

```text
Name     StartType  Status   DisplayName
----     ---------  ------   -----------
Spooler  Automatic  Stopped  Totally still used for Print Spooling...
```

The service is currently stopped but remains
configured to start automatically.

### Modifying the Startup Type

```powershell
Set-Service -Name Spooler -StartType Disabled
```

### Verifying the Startup Type

```powershell
Get-Service -Name Spooler | Select-Object -Property StartType
```

### Example Output

```text
StartType
---------
Disabled
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Set-Service` | Modifies service configuration. |
| `-Name` | Specifies the internal service name. |
| `-StartType` | Specifies the service startup configuration. |
| `Disabled` | Prevents the service from starting. |
| `Select-Object` | Selects specified object properties. |
| `-Property` | Specifies which properties to return. |

The suspicious service is now stopped and
configured not to start automatically while
further investigation is conducted.

---

## PowerShell Version Compatibility

Windows PowerShell and newer versions of PowerShell
provide different service management capabilities.

The HTB lab environment uses Windows PowerShell 5.1
by default.

| Feature | Windows PowerShell 5.1 | PowerShell 7 |
| --- | --- | --- |
| Query Services | Supported | Supported |
| Start Services | Supported | Supported |
| Stop Services | Supported | Supported |
| Modify Services | Supported | Supported |
| `Remove-Service` | Not Available | Supported |
| `Get-Service -ComputerName` | Supported | Not Available |

### Windows Service Control Utility

Windows also provides the following service
management utility:

```powershell
sc.exe
```

The `sc.exe` utility can be used for service
management operations, including service removal,
when the required PowerShell cmdlet is unavailable.

> [!NOTE]
> Check PowerShell version compatibility before
> using service management cmdlets and parameters.

---

## Remote Service Management

PowerShell allows administrators to interact with
services on remote Windows hosts.

Remote service management is particularly useful
within domain environments containing multiple
Windows systems.

### Querying Remote Services

Windows PowerShell 5.1 supports the `-ComputerName`
parameter with service queries.

```powershell
Get-Service -ComputerName ACADEMY-ICL-DC
```

### Example Output

```text
Status   Name        DisplayName
------   ----        -----------
Running  ADWS        Active Directory Web Services
Stopped  AppIDSvc    Application Identity
Stopped  AppMgmt     Application Management
Stopped  AppReadiness App Readiness
Stopped  AppXSvc     AppX Deployment Service
Running  BFE         Base Filtering Engine
Stopped  BITS        Background Intelligent Transfer Service
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Get-Service` | Retrieves Windows service information. |
| `-ComputerName` | Specifies the remote computer. |
| `ACADEMY-ICL-DC` | Example HTB lab hostname. |

---

## Filtering Remote Service Output

PowerShell processes remote command results
as objects, allowing administrators to filter
returned properties through the pipeline.

### Identifying Running Remote Services

```powershell
Get-Service -ComputerName ACADEMY-ICL-DC | Where-Object {$_.Status -eq "Running"}
```

### Example Output

```text
Status   Name         DisplayName
------   ----         -----------
Running  ADWS         Active Directory Web Services
Running  BFE          Base Filtering Engine
Running  COMSysApp    COM+ System Application
Running  CryptSvc     Cryptographic Services
Running  DcomLaunch   DCOM Server Process Launcher
Running  Dfs          DFS Namespace
Running  DFSR         DFS Replication
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Where-Object` | Filters returned PowerShell objects. |
| `$_` | Represents the current pipeline object. |
| `.Status` | References the service status property. |
| `-eq` | Performs an equality comparison. |
| `"Running"` | Specifies the required service status. |
| `{}` | Defines the script block containing the filtering condition. |

Only services with a status of `Running` are
returned.

### Remote Filtering Applications

- Identify running services.
- Identify stopped services.
- Search for specific service names.
- Investigate unexpected display names.
- Compare service configurations across hosts.
- Identify potentially affected systems.

---

## Executing Commands on Remote Hosts

The `Invoke-Command` cmdlet allows administrators
to execute PowerShell commands on local or
remote computers.

It can also execute commands against multiple
hosts within a single operation.

### Syntax

```powershell
Invoke-Command -ComputerName <ComputerName> -ScriptBlock {<Command>}
```

### Querying Multiple Hosts

```powershell
Invoke-Command -ComputerName ACADEMY-ICL-DC,LOCALHOST -ScriptBlock {Get-Service -Name 'windefend'}
```

### Example Output

```text
Status   Name       DisplayName                          PSComputerName
------   ----       -----------                          --------------
Running  windefend  Microsoft Defender Antivirus Service LOCALHOST
Running  windefend  Windows Defender Antivirus Service   ACADEMY-ICL-DC
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `Invoke-Command` | Executes commands on local or remote computers. |
| `-ComputerName` | Specifies one or more computer names. |
| `ACADEMY-ICL-DC,LOCALHOST` | Comma-separated list of target computers. |
| `-ScriptBlock` | Specifies the commands to execute. |
| `{}` | Encloses the commands within the script block. |
| `Get-Service` | Retrieves Windows service information. |
| `-Name` | Specifies the internal service name. |
| `PSComputerName` | Identifies the computer associated with the returned result. |

### Remote Execution Benefits

- Query multiple Windows hosts.
- Compare service status across systems.
- Reduce repetitive administrative tasks.
- Investigate widespread configuration changes.
- Improve administrative efficiency.
- Support security incident investigations.

> [!IMPORTANT]
> Remote command execution requires appropriate
> authorization, permissions, connectivity, and
> remote management configuration.

---

## Security Investigation Across Multiple Hosts

Unexpected service modifications on one host
may indicate that additional systems require
investigation.

Administrators can use remote service queries
to compare service properties across authorized
hosts within their environment.

### Investigation Objectives

- Identify additional affected hosts.
- Compare service display names.
- Compare operational service status.
- Identify unexpected configuration changes.
- Determine the potential scope of an incident.
- Reduce the time required to investigate threats.

### Illustrative Investigation Workflow

```text
       User Reports Suspicious Activity
                      |
                      v
           Enumerate Local Services
                      |
                      v
          Identify Stopped Defender
                      |
                      v
          Restore Security Services
                      |
                      v
        Identify Suspicious Service
                      |
                      v
          Contain Suspicious Service
                      |
                      v
          Investigate Remote Hosts
                      |
                      v
           Determine Incident Scope
                      |
                      v
            Review Windows Logs
```

---

## Security Implications of Windows Services

Windows services are relevant to both system
administrators and penetration testers.

### Defensive Security Perspective

- Maintain secure service configurations.
- Identify unauthorized service modifications.
- Restore affected security services.
- Investigate suspicious background activity.
- Restrict service management permissions.
- Monitor service configurations across hosts.

### Offensive Security Perspective

- Understand service permission misconfigurations.
- Recognize potential privilege escalation vectors.
- Understand the relationship between Windows
  services and persistence.
- Evaluate service configurations during authorized
  security assessments.

---

## PowerShell Command Reference

| Command or Parameter | Purpose |
| --- | --- |
| `Get-Help *-Service` | Discover service-related cmdlets. |
| `Get-Service` | Retrieve service information. |
| `New-Service` | Create a Windows service. |
| `Start-Service` | Start a Windows service. |
| `Stop-Service` | Stop a Windows service. |
| `Restart-Service` | Restart a Windows service. |
| `Resume-Service` | Resume a suspended service. |
| `Suspend-Service` | Suspend a running service. |
| `Set-Service` | Modify service configuration. |
| `Remove-Service` | Remove a service in supported PowerShell versions. |
| `Format-Table` | Format service information into a table. |
| `Measure-Object` | Count returned service objects. |
| `Where-Object` | Filter service objects. |
| `Select-Object` | Select specific service properties. |
| `Invoke-Command` | Execute commands on local or remote computers. |
| `-ComputerName` | Specify remote computers where supported. |
| `-ScriptBlock` | Define commands to execute. |
| `-StartType` | Specify service startup configuration. |
| `sc.exe` | Windows service management utility. |

### PowerShell Aliases

| Alias | Full Cmdlet |
| --- | --- |
| `ft` | `Format-Table` |
| `where` | `Where-Object` |
| `measure` | `Measure-Object` |
| `select` | `Select-Object` |

### Operators and Special Characters

| Operator | Purpose |
| --- | --- |
| `\|` | Passes objects through the pipeline. |
| `-like` | Performs wildcard pattern matching. |
| `-eq` | Performs an equality comparison. |
| `*` | Wildcard matching zero or more characters. |
| `$_` | Represents the current pipeline object. |
| `{}` | Defines a script block. |
| `,` | Separates multiple values or computer names. |

---

## Key Takeaways

- Windows services operate in the background and
  generally do not require direct user interaction.
- A single service can manage multiple processes.
- PowerShell provides service management cmdlets
  through `Microsoft.PowerShell.Management`.
- Windows services have operational statuses and
  startup configurations.
- Service status and startup type are separate
  properties.
- PowerShell pipelines allow service objects to be
  filtered, formatted, and counted.
- Service names and display names are different
  identifying properties.
- Unexpected service modifications may warrant
  security investigation.
- Service management operations may require
  administrative privileges.
- Misconfigured service permissions can create
  privilege escalation opportunities.
- PowerShell version differences affect available
  cmdlets and parameters.
- Remote service management allows administrators
  to investigate multiple Windows hosts.
- Script blocks allow commands to be executed
  through PowerShell remoting.
- Service administration is important for both
  defensive and offensive cybersecurity.
- Service investigations can help identify potential
  security incidents and determine their scope.

---

## Assessment Questions

### Question 1

What Cmdlet will show us the current services of a host?

**Answer:** `[REDACTED]`

---

### Question 2

If we wanted to start the Windows Defender Service, what command would we use?

**Answer:** `[REDACTED]`

---

### Question 3

What Cmdlet will allow us to execute a command on a remote host?

**Answer:** `[REDACTED]`

---
