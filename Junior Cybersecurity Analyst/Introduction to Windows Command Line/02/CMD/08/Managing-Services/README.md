---

---

# Managing Services

Monitoring, controlling, and configuring services on a Windows host is an important responsibility for system administrators and cybersecurity professionals.

Windows services are background components that perform specific operating system or application functions.

Understanding how services operate allows administrators and security professionals to:

- Identify running services.
- Identify stopped or inactive services.
- Determine service configurations.
- Identify service process IDs (PIDs).
- Start and stop services.
- Investigate unauthorized service modifications.
- Identify service dependencies.
- Monitor system functionality.

## Learning Objectives

- Understand Windows services.
- Understand the Service Control Manager (SCM).
- Query active and inactive services.
- Interpret service states and configurations.
- Start and stop authorized services.
- Understand service startup types.
- Identify services associated with running processes.
- Understand service permissions and restrictions.
- Recognize suspicious service activity.

---

## Windows Services

A Windows service is a background component that performs a specific function without requiring direct interaction from a user.

Services can operate independently of an interactive user session.

### Common Windows Services

| Service Name | Display Name | Purpose |
| --- | --- | --- |
| `Appinfo` | Application Information | Supports applications requiring elevated privileges |
| `AppXSvc` | AppX Deployment Service | Supports Windows application deployment |
| `Audiosrv` | Windows Audio | Manages Windows audio functionality |
| `BFE` | Base Filtering Engine | Supports firewall and network filtering |
| `BITS` | Background Intelligent Transfer Service | Supports background file transfers |
| `Spooler` | Print Spooler | Manages printing operations |
| `WinDefend` | Microsoft Defender Antivirus Service | Provides antivirus protection |
| `wuauserv` | Windows Update | Supports Windows updates |
| `EventLog` | Windows Event Log | Manages Windows event logging |
| `Schedule` | Task Scheduler | Manages scheduled tasks |
| `Dhcp` | DHCP Client | Supports automatic network configuration |

---

## Service Control Manager (SCM)

The Service Control Manager is a Windows component responsible for managing installed services.

The SCM maintains information regarding:

- Service names.
- Service configurations.
- Service startup types.
- Service dependencies.
- Service security permissions.
- Current service states.

### Service Management Architecture

```text
Administrator / Application
             |
             v
     Service Controller
          sc.exe
             |
             v
  Service Control Manager
             |
             v
      Windows Services
```

The Service Control Manager maintains a database of installed services, with persistent configuration information stored in the Windows registry.

### Registry Location

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services
```

Each installed service generally has an associated registry key containing its configuration.

---

## Service Controller (SC)

The Service Controller, commonly referred to as SC, is a Windows command-line utility used to communicate with the Service Control Manager.

SC supports service management on local and remote Windows systems, subject to appropriate permissions and network accessibility.

### Executable

```text
sc.exe
```

### Typical Location

```text
C:\Windows\System32\sc.exe
```

### Command Syntax

```cmd
sc [server] [command] [service name] [options]
```

### Command Components

| Component | Description |
| --- | --- |
| `sc` | Service Controller utility |
| `server` | Optional remote computer |
| `command` | Requested service operation |
| `service name` | Internal name of the target service |
| `options` | Additional command-specific parameters |

When no remote computer is specified, SC operates against the local computer.

---

## Displaying SC Help

Executing SC without additional parameters displays its available commands and usage information.

```cmd
sc
```

### Common SC Commands

| Command | Description |
| --- | --- |
| `query` | Displays service status information |
| `queryex` | Displays extended service status information |
| `qc` | Displays service configuration information |
| `start` | Sends a start request to a service |
| `stop` | Sends a stop request to a service |
| `pause` | Sends a pause request to a service |
| `continue` | Resumes a paused service |
| `config` | Modifies service configuration |
| `description` | Modifies a service description |
| `enumdepend` | Displays services dependent on a specified service |
| `getkeyname` | Retrieves the internal service name |
| `getdisplayname` | Retrieves the display name of a service |

### Displaying Command-Specific Help

```cmd
sc query
```

To display help for the query command:

```cmd
sc query /?
```

---

## SC Parameter Formatting

The SC utility requires specific formatting when using certain parameters.

A space must be placed after the equal sign.

### Correct Syntax

```cmd
sc query type= service
```

### Incorrect Syntax

```cmd
sc query type=service
```

```cmd
sc query type =service
```

### Parameter Comparison

| Syntax | Valid |
| --- | --- |
| `type= service` | Yes |
| `type=service` | No |
| `type =service` | No |
| `state= all` | Yes |
| `state=all` | No |

Incorrect spacing may cause the command to fail or display help information.

---

## Querying Services

The `sc query` command retrieves information about installed services and their current states.

### Query Active Services

```cmd
sc query type= service
```

### Abbreviated Output

```text
SERVICE_NAME: Appinfo
DISPLAY_NAME: Application Information
        TYPE               : 30  WIN32
        STATE              : 4  RUNNING
        WIN32_EXIT_CODE    : 0  (0x0)
        SERVICE_EXIT_CODE  : 0  (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0

SERVICE_NAME: Audiosrv
DISPLAY_NAME: Windows Audio
        TYPE               : 10  WIN32_OWN_PROCESS
        STATE              : 4  RUNNING
        WIN32_EXIT_CODE    : 0  (0x0)
        SERVICE_EXIT_CODE  : 0  (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

This command enumerates active Windows services.

---

## Querying All Services

To include both active and inactive Windows services:

```cmd
sc query type= service state= all
```

### Query Active Services

```cmd
sc query type= service state= active
```

### Query Inactive Services

```cmd
sc query type= service state= inactive
```

### Query Active Drivers

```cmd
sc query type= driver
```

### Query All Drivers

```cmd
sc query type= driver state= all
```

### Query Parameters

| Parameter | Description |
| --- | --- |
| `type= service` | Enumerates Windows services |
| `type= driver` | Enumerates drivers |
| `type= all` | Enumerates services and drivers |
| `state= active` | Displays active entries |
| `state= inactive` | Displays inactive entries |
| `state= all` | Displays active and inactive entries |
| `bufsize=` | Specifies the enumeration buffer size |
| `ri=` | Specifies the enumeration resume index |
| `group=` | Filters entries by service group |

---

## Understanding Service Query Output

The SC utility provides several fields containing information about the requested service.

| Field | Description |
| --- | --- |
| `SERVICE_NAME` | Internal Windows service name |
| `DISPLAY_NAME` | Human-readable service name |
| `TYPE` | Service or driver classification |
| `STATE` | Current operational state |
| `WIN32_EXIT_CODE` | Windows exit or error code |
| `SERVICE_EXIT_CODE` | Service-specific exit code |
| `CHECKPOINT` | Progress indicator during pending operations |
| `WAIT_HINT` | Estimated time required for a pending operation |
| `PID` | Process identifier when available |
| `FLAGS` | Additional service status flags |

---

## Windows Service States

Windows assigns numeric identifiers to service states.

| State Code | State | Description |
| --- | --- | --- |
| `1` | `STOPPED` | Service is not running |
| `2` | `START_PENDING` | Service is starting |
| `3` | `STOP_PENDING` | Service is stopping |
| `4` | `RUNNING` | Service is operational |
| `5` | `CONTINUE_PENDING` | Service is resuming |
| `6` | `PAUSE_PENDING` | Service is pausing |
| `7` | `PAUSED` | Service is temporarily paused |

### Service State Lifecycle

```text
STOPPED
   |
   v
START_PENDING
   |
   v
RUNNING
   |
   v
STOP_PENDING
   |
   v
STOPPED
```

Services may require time to transition between operational states.

---

## Windows Service Types

Windows services and drivers can operate under different service classifications.

| Type Code (Hexadecimal) | Type | Description |
| --- | --- | --- |
| `0x01` | `KERNEL_DRIVER` | Kernel-mode driver |
| `0x02` | `FILE_SYSTEM_DRIVER` | File system driver |
| `0x10` | `WIN32_OWN_PROCESS` | Service running in its own process |
| `0x20` | `WIN32_SHARE_PROCESS` | Service capable of sharing a process |
| `0x30` | `WIN32` | Combined Win32 service type flags |
| `0x100` | `INTERACTIVE_PROCESS` | Legacy interactive service flag |

Service type values can contain combined flags.

For example:

```text
TYPE : 110 WIN32_OWN_PROCESS (interactive)
```

The hexadecimal value `0x110` combines the own-process and interactive-process flags.

---

## Service Control Flags

Service query output may also indicate which control requests a service currently accepts.

| Flag | Description |
| --- | --- |
| `STOPPABLE` | Service accepts stop requests |
| `NOT_STOPPABLE` | Service does not currently accept stop requests |
| `PAUSABLE` | Service accepts pause requests |
| `NOT_PAUSABLE` | Service does not currently accept pause requests |
| `ACCEPTS_SHUTDOWN` | Service accepts system shutdown notifications |
| `IGNORES_SHUTDOWN` | Service does not accept standard shutdown notifications |
| `ACCEPTS_PRESHUTDOWN` | Service accepts pre-shutdown notifications |

These flags describe service capabilities and current behavior.

They do not independently establish whether the current user has permission to perform the corresponding operation.

---

## Querying Individual Services

Individual services can be queried by specifying their internal service name.

### Command Syntax

```cmd
sc query SERVICE_NAME
```

### Querying the Print Spooler

```cmd
sc query Spooler
```

### Example Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 4 RUNNING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

The output indicates that the Print Spooler service is currently running.

---

## Querying Microsoft Defender Antivirus

Microsoft Defender Antivirus operates through several Windows components, including the `WinDefend` service.

Its service status can be queried for administrative and security monitoring purposes.

```cmd
sc query WinDefend
```

### Example Output

```text
SERVICE_NAME: WinDefend
        TYPE               : 10 WIN32_OWN_PROCESS
        STATE              : 4 RUNNING
                            (NOT_STOPPABLE, NOT_PAUSABLE, ACCEPTS_SHUTDOWN)
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

### Output Interpretation

| Field | Interpretation |
| --- | --- |
| `SERVICE_NAME` | Microsoft Defender Antivirus service |
| `WIN32_OWN_PROCESS` | Service operates within its own process |
| `RUNNING` | Service is currently active |
| `NOT_STOPPABLE` | Service does not currently accept stop requests |
| `NOT_PAUSABLE` | Service does not currently accept pause requests |

A running service does not independently confirm that every antivirus protection feature is enabled.

Additional security configuration information may be required to determine the complete protection status.

---

## Protected Windows Services

Certain Windows services are protected by additional security mechanisms.

These protections help prevent unauthorized modification or interruption of critical operating system and security functionality.

### Protection Mechanisms

- Service access control permissions.
- Administrative privilege requirements.
- Protected service configurations.
- Protected processes.
- Microsoft Defender Tamper Protection.
- Operating system security policies.

The original course material demonstrates that attempts to stop Microsoft Defender Antivirus returned an access-denied error under both standard and administrator accounts.

### Example Error

```text
Access is denied.
```

Administrative privileges do not automatically guarantee unrestricted control over protected services.

### Security Implications

Unauthorized attempts to interrupt protected services may:

- Generate security alerts.
- Be blocked by operating system protections.
- Be recorded by endpoint security products.
- Indicate attempted defense evasion.
- Require investigation by a security operations team.

---

## Extended Service Queries

The `sc queryex` command provides additional service information, including the associated process identifier.

### Command Syntax

```cmd
sc queryex SERVICE_NAME
```

### Example

```cmd
sc queryex Spooler
```

### Illustrative Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 4 RUNNING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
        PID                : 34908
        FLAGS              :
```

### QUERY vs. QUERYEX

| Feature | QUERY | QUERYEX |
| --- | --- | --- |
| Displays service name | Yes | Yes |
| Displays service state | Yes | Yes |
| Displays service type | Yes | Yes |
| Displays exit codes | Yes | Yes |
| Displays process ID | No | Yes |
| Displays additional status flags | No | Yes |

---

## Querying Service Configuration

The `sc qc` command displays the configuration of an installed service.

### Command Syntax

```cmd
sc qc SERVICE_NAME
```

### Example

```cmd
sc qc Spooler
```

### Illustrative Output

```text
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        START_TYPE         : 2 AUTO_START
        ERROR_CONTROL      : 1 NORMAL
        BINARY_PATH_NAME   : C:\Windows\System32\spoolsv.exe
        LOAD_ORDER_GROUP   : SpoolerGroup
        TAG                : 0
        DISPLAY_NAME       : Print Spooler
        DEPENDENCIES       : RPCSS
        SERVICE_START_NAME : LocalSystem
```

Actual configurations may differ between Windows installations.

### Configuration Fields

| Field | Description |
| --- | --- |
| `TYPE` | Service classification |
| `START_TYPE` | Configured startup behavior |
| `ERROR_CONTROL` | Startup error handling behavior |
| `BINARY_PATH_NAME` | Executable path associated with the service |
| `LOAD_ORDER_GROUP` | Service load-order group |
| `TAG` | Load-order tag |
| `DISPLAY_NAME` | Human-readable service name |
| `DEPENDENCIES` | Services or groups required by the service |
| `SERVICE_START_NAME` | Account under which the service runs |

This information is useful when troubleshooting service failures and investigating unauthorized configuration changes.

---

## Service Names vs. Display Names

Windows services generally have two identifiers.

| Identifier | Example |
| --- | --- |
| Service Name | `Spooler` |
| Display Name | `Print Spooler` |

The internal service name is commonly used with SC commands.

### Retrieve the Internal Service Name

```cmd
sc getkeyname "Print Spooler"
```

### Retrieve the Display Name

```cmd
sc getdisplayname Spooler
```

### Example Comparison

| Service Name | Display Name |
| --- | --- |
| `Spooler` | Print Spooler |
| `BITS` | Background Intelligent Transfer Service |
| `wuauserv` | Windows Update |
| `Audiosrv` | Windows Audio |
| `EventLog` | Windows Event Log |
| `WinDefend` | Microsoft Defender Antivirus Service |

---

## Stopping Services

The `sc stop` command sends a stop control request to an existing service.

### Command Syntax

```cmd
sc stop SERVICE_NAME
```

Stopping services generally requires appropriate service control permissions.

Not all services accept stop requests.

Before stopping a service, administrators should consider:

- Service dependencies.
- Active application usage.
- Operational requirements.
- System availability.
- Security implications.
- Whether the service is protected.

---

## Stopping the Print Spooler

The Print Spooler is used in the course material to demonstrate ordinary service management.

Only perform this operation on an authorized system where interrupting printing will not cause operational problems.

### Query the Service

```cmd
sc query Spooler
```

### Stop the Service

```cmd
sc stop Spooler
```

### Example Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 3 STOP_PENDING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x3
        WAIT_HINT          : 0x4e20
```

The `STOP_PENDING` state indicates that the service is currently shutting down.

### Verify the Service State

```cmd
sc query Spooler
```

### Example Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 1 STOPPED
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

### Stop Request Lifecycle

```text
RUNNING
   |
   v
STOP Request
   |
   v
STOP_PENDING
   |
   v
STOPPED
```

---

## Starting Services

The `sc start` command sends a start request to an existing service.

### Command Syntax

```cmd
sc start SERVICE_NAME
```

A service may fail to start for several reasons:

- Insufficient permissions.
- Missing executable files.
- Invalid service configuration.
- Unavailable dependencies.
- Disabled startup configuration.
- Service account authentication failures.

---

## Starting the Print Spooler

```cmd
sc start Spooler
```

### Example Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 2 START_PENDING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x7d0
        PID                : 34908
        FLAGS              :
```

The `START_PENDING` state indicates that the service is initializing.

### Verify the Service State

```cmd
sc query Spooler
```

### Example Output

```text
SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS (interactive)
        STATE              : 4 RUNNING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

### Start Request Lifecycle

```text
STOPPED
   |
   v
START Request
   |
   v
START_PENDING
   |
   v
RUNNING
```

---

## Pausing and Continuing Services

Some Windows services support temporarily pausing their operations.

### Pause a Supported Service

```cmd
sc pause SERVICE_NAME
```

### Resume a Paused Service

```cmd
sc continue SERVICE_NAME
```

Not all services support these operations.

The service must accept the corresponding control request, and the user must have appropriate permissions.

---

## Service Dependencies

Some Windows services depend on other services to function correctly.

Stopping or modifying a required service may affect dependent applications and services.

### Display Service Configuration

```cmd
sc qc Spooler
```

Review the `DEPENDENCIES` field to identify configured dependencies.

### Enumerate Dependent Services

```cmd
sc enumdepend Spooler
```

### Dependency Example

```text
Required Service
       |
       v
Dependent Service
       |
       v
Application Functionality
```

A failure in a required service may prevent dependent services from starting or operating correctly.

---

## Modifying Services

The `sc config` command allows authorized administrators to modify existing service configurations.

Changes may be stored persistently within the Service Control Manager database and Windows registry.

### Configuration Properties

| Property | Description |
| --- | --- |
| Startup Type | Determines how a service is started |
| Binary Path | Identifies the associated service executable |
| Service Account | Determines the account under which the service operates |
| Dependencies | Defines required services or service groups |
| Display Name | Human-readable service name |
| Error Control | Determines startup error handling |

Some configuration changes require the service to be restarted before taking effect.

Other changes, such as startup configuration, may affect subsequent service start requests immediately.

---

## Service Startup Types

Windows services can be configured with different startup behaviors.

| Startup Type | Description |
| --- | --- |
| `boot` | Loads a supported driver during system boot |
| `system` | Loads a supported driver during system initialization |
| `auto` | Starts automatically during system startup |
| `delayed-auto` | Starts automatically after an initial startup delay |
| `demand` | Starts when manually requested or otherwise triggered |
| `disabled` | Prevents the service from starting until reconfigured |

### Startup Configuration Values

| Registry Value | Startup Type |
| --- | --- |
| `0` | Boot |
| `1` | System |
| `2` | Automatic |
| `3` | Manual / Demand |
| `4` | Disabled |

Delayed automatic startup is represented through additional configuration associated with automatic startup.

---

## Configuring an Authorized Service

The following example demonstrates modifying the startup configuration of an authorized, non-security-critical test service.

`ExampleLabService` is a placeholder for an existing service specifically designated for administrative testing.

### Review the Existing Configuration

```cmd
sc qc ExampleLabService
```

### Configure Manual Startup

```cmd
sc config ExampleLabService start= demand
```

### Example Output

```text
[SC] ChangeServiceConfig SUCCESS
```

### Verify the Configuration

```cmd
sc qc ExampleLabService
```

### Configuration Workflow

```text
Review Existing Configuration
              |
              v
Record Original Settings
              |
              v
Apply Authorized Modification
              |
              v
Verify Updated Configuration
              |
              v
Test Service Functionality
```

Administrators should record the original configuration before making changes.

Restoring a service does not necessarily mean configuring it for automatic startup. Its original configuration should be restored.

---

## Windows Update Services

Windows Update relies on multiple operating system components to retrieve and install updates.

The original course material discusses the following services.

| Service Name | Display Name |
| --- | --- |
| `wuauserv` | Windows Update |
| `BITS` | Background Intelligent Transfer Service |

Modern Windows installations may also use additional update-related components.

### Additional Update Components

| Service Name | Display Name |
| --- | --- |
| `UsoSvc` | Update Orchestrator Service |
| `WaaSMedicSvc` | Windows Update Medic Service |
| `DoSvc` | Delivery Optimization |

---

## Reviewing Windows Update Service States

Administrators and security analysts can query update-related services to investigate system configuration and availability.

### Query Windows Update

```cmd
sc query wuauserv
```

### Example Output

```text
SERVICE_NAME: wuauserv
        TYPE               : 30 WIN32
        STATE              : 1 STOPPED
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

### Query Background Intelligent Transfer Service

```cmd
sc query BITS
```

### Example Output

```text
SERVICE_NAME: BITS
        TYPE               : 30 WIN32
        STATE              : 4 RUNNING
        WIN32_EXIT_CODE    : 0 (0x0)
        SERVICE_EXIT_CODE  : 0 (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
```

A stopped update-related service does not necessarily indicate that Windows Update has been disabled.

Some services operate using manual or trigger-based startup configurations.

### Review Persistent Configuration

```cmd
sc qc wuauserv
```

```cmd
sc qc BITS
```

Review the `START_TYPE` field to determine the configured startup behavior.

---

## Security Implications of Update Service Modifications

Unauthorized modification of update-related services may prevent or interfere with the installation of operating system and security updates.

Potential consequences include:

- Delayed security patch installation.
- Increased exposure to known vulnerabilities.
- Failure to meet organizational compliance requirements.
- Interrupted background transfers.
- Reduced operating system reliability.
- Increased incident response requirements.

Security analysts should investigate unexpected changes to update-related service configurations and compare them against an approved system baseline.

---

## Common Service Errors

Service management operations may return Windows error codes.

| Error Code | Description |
| --- | --- |
| `5` | Access is denied |
| `1053` | Service did not respond to the start or control request in a timely fashion |
| `1056` | An instance of the service is already running |
| `1058` | Service cannot be started because it is disabled or has no enabled associated devices |
| `1060` | Specified service does not exist |
| `1061` | Service cannot accept control messages at this time |
| `1062` | Service has not been started |
| `1068` | Dependency service or group failed to start |
| `1069` | Service failed to start because of a logon failure |
| `1072` | Specified service has been marked for deletion |
| `1077` | No attempts to start the service have been made since the last boot |

### Retrieve an Error Description

The `net helpmsg` command can display descriptions associated with Windows error codes.

```cmd
net helpmsg 5
```

Output:

```text
Access is denied.
```

### Additional Example

```cmd
net helpmsg 1058
```

Error descriptions are useful when troubleshooting failed service operations.

---

## Other Methods of Querying Services

Although SC provides extensive service management capabilities, Windows includes additional utilities that can enumerate services.

| Utility | Primary Function |
| --- | --- |
| `sc` | Service management and configuration |
| `tasklist` | Process enumeration and service associations |
| `net start` | Lists started services |
| `wmic` | Retrieves structured service information |
| `Get-Service` | PowerShell service enumeration |
| `Get-CimInstance` | PowerShell management information queries |

---

## TASKLIST

The `tasklist` command displays information about running processes on a Windows system.

The `/svc` parameter displays services associated with each process.

### Command Syntax

```cmd
tasklist /svc
```

### Abbreviated Output

```text
Image Name                     PID Services
========================= ======== ==============================
System Idle Process              0 N/A
System                           4 N/A
Registry                       108 N/A
smss.exe                       412 N/A
csrss.exe                      612 N/A
wininit.exe                    684 N/A
services.exe                   768 N/A
lsass.exe                      796 KeyIso, SamSs, VaultSvc
svchost.exe                    984 BrokerInfrastructure,
                                   DcomLaunch, PlugPlay,
                                   Power, SystemEventsBroker
svchost.exe                    616 RpcEptMapper, RpcSs
svchost.exe                   1352 Schedule
```

### Output Fields

| Field | Description |
| --- | --- |
| `Image Name` | Executable process name |
| `PID` | Process identifier |
| `Services` | Services associated with the process |
| `N/A` | No associated service is listed |

---

## Service Host Processes

The `svchost.exe` process hosts Windows services that are implemented through shared service-host infrastructure.

Multiple instances of `svchost.exe` may exist simultaneously.

### Example Structure

```text
Windows Processes
│
├── services.exe
│
├── svchost.exe (PID 984)
│   ├── BrokerInfrastructure
│   ├── DcomLaunch
│   ├── PlugPlay
│   └── Power
│
├── svchost.exe (PID 616)
│   ├── RpcEptMapper
│   └── RpcSs
│
└── svchost.exe (PID 1352)
    └── Schedule
```

The presence of multiple `svchost.exe` processes is not inherently suspicious.

---

## Filtering TASKLIST Results

TASKLIST supports filtering results to identify specific processes.

### Display Service Host Processes

```cmd
tasklist /svc /fi "IMAGENAME eq svchost.exe"
```

### Display a Specific Process ID

```cmd
tasklist /svc /fi "PID eq 984"
```

### Locate the Print Spooler Process

```cmd
tasklist /svc /fi "IMAGENAME eq spoolsv.exe"
```

Process IDs are dynamically assigned and may change when processes restart.

---

## Correlating Services with Processes

The `sc queryex` and `tasklist` commands can be used together to associate a service with its running process.

### Query Extended Service Information

```cmd
sc queryex Spooler
```

Example PID:

```text
PID : 34908
```

### Locate the Associated Process

```cmd
tasklist /svc /fi "PID eq 34908"
```

### Correlation Workflow

```text
Service Name
     |
     v
SC QUERYEX
     |
     v
Process ID
     |
     v
TASKLIST /SVC
     |
     v
Associated Process and Services
```

This workflow is useful for troubleshooting and security investigations.

---

## NET START

The `net start` command can display a list of currently started Windows services.

### Display Running Services

```cmd
net start
```

### Abbreviated Output

```text
These Windows services are started:

   Application Information
   AppX Deployment Service (AppXSVC)
   Background Tasks Infrastructure Service
   Base Filtering Engine
   Client License Service (ClipSVC)
   CNG Key Isolation
   COM+ Event System
   Credential Manager
   Cryptographic Services
   DCOM Server Process Launcher
   Delivery Optimization
   DHCP Client
```

Unlike SC, NET START primarily provides a straightforward list of started service display names.

---

## Managing Services Using NET

The NET utility also provides commands for controlling authorized services.

| Command | Description |
| --- | --- |
| `net start` | Lists started services |
| `net start SERVICE_NAME` | Starts a service |
| `net stop SERVICE_NAME` | Stops a service |
| `net pause SERVICE_NAME` | Pauses a supported service |
| `net continue SERVICE_NAME` | Resumes a paused service |

### Start the Print Spooler

```cmd
net start Spooler
```

### Stop the Print Spooler

```cmd
net stop Spooler
```

### Using a Display Name

```cmd
net start "Print Spooler"
```

Service names containing spaces should be enclosed in quotation marks.

---

## SC vs. NET START

| Feature | SC | NET START |
| --- | --- | --- |
| Lists active services | Yes | Yes |
| Lists inactive services | Yes | No |
| Displays detailed service states | Yes | Limited |
| Displays process IDs | Yes, with QUERYEX | No |
| Displays service configuration | Yes | No |
| Starts services | Yes | Yes |
| Stops services | Yes | Yes, through NET STOP |
| Modifies service configuration | Yes | No |
| Enumerates drivers | Yes | No |

SC provides more detailed information and configuration capabilities.

NET START is useful for quickly identifying currently started services.

---

## Windows Management Instrumentation Command (WMIC)

WMIC is a legacy command-line interface for Windows Management Instrumentation (WMI).

It allows administrators to retrieve structured information regarding Windows systems.

WMIC can provide information about:

- Services.
- Processes.
- Operating systems.
- Hardware.
- User accounts.
- Storage devices.
- System configurations.

---

## Querying Services Using WMIC

### Command Syntax

```cmd
wmic service list brief
```

### Abbreviated Output

```text
ExitCode  Name                  ProcessId  StartMode  State    Status
1077      AJRouter              0          Manual     Stopped  OK
1077      ALG                   0          Manual     Stopped  OK
0         Appinfo               5016       Manual     Running  OK
1077      AppVClient            0          Disabled   Stopped  OK
0         AppXSvc               9996       Manual     Running  OK
0         AudioEndpointBuilder  2076       Auto       Running  OK
0         Audiosrv              2332       Auto       Running  OK
0         BFE                   2696       Auto       Running  OK
0         BITS                  0          Manual     Stopped  OK
0         BrokerInfrastructure  984        Auto       Running  OK
```

### Output Fields

| Field | Description |
| --- | --- |
| `ExitCode` | Windows service exit code |
| `Name` | Internal service name |
| `ProcessId` | Associated process identifier |
| `StartMode` | Configured startup behavior |
| `State` | Current operational state |
| `Status` | Reported management status |

WMIC can display information about running and stopped services.

A `Status` value of `OK` does not necessarily mean that the service is running.

---

## WMIC Deprecation

Microsoft has deprecated the WMIC command-line utility.

Depending on the Windows version and configuration, WMIC may not be installed or available.

### Possible Error

```text
'wmic' is not recognized as an internal or external command,
operable program or batch file.
```

WMIC deprecation does not mean that Windows Management Instrumentation itself has been deprecated.

Modern PowerShell management commands provide alternatives for retrieving WMI and CIM information.

---

## PowerShell Service Management

PowerShell provides native commands for querying and managing Windows services.

### Display All Services

```powershell
Get-Service
```

### Display a Specific Service

```powershell
Get-Service -Name Spooler
```

### Display Running Services

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### Display Stopped Services

```powershell
Get-Service | Where-Object {$_.Status -eq "Stopped"}
```

### Display Detailed Service Information

```powershell
Get-CimInstance -ClassName Win32_Service
```

### Select Specific Properties

```powershell
Get-CimInstance -ClassName Win32_Service |
    Select-Object Name, ProcessId, StartMode, State, Status
```

This provides a modern alternative to the legacy WMIC service enumeration command.

---

## CMD vs. PowerShell

Command aliases and executable names may behave differently between Command Prompt and PowerShell.

In Windows PowerShell, `sc` may resolve to the `Set-Content` alias rather than the Windows Service Controller.

To explicitly invoke the Service Controller from PowerShell:

```powershell
sc.exe query Spooler
```

### Command Comparison

| Operation | CMD | PowerShell |
| --- | --- | --- |
| List active services | `sc query type= service` | `Get-Service` with status filtering |
| List all services | `sc query type= service state= all` | `Get-Service` |
| Query a specific service | `sc query Spooler` | `Get-Service -Name Spooler` |
| Query extended status | `sc queryex Spooler` | `Get-CimInstance -ClassName Win32_Service` |
| Start Print Spooler | `sc start Spooler` | `Start-Service -Name Spooler` |
| Stop Print Spooler | `sc stop Spooler` | `Stop-Service -Name Spooler` |
| Invoke Service Controller | `sc` | `sc.exe` |

---

## Service Management Permissions

Windows services are protected by access control mechanisms that determine which users and processes can perform specific operations.

| Operation | Typical Permission Requirement |
| --- | --- |
| Query service status | Service query permission |
| Query service configuration | Service configuration query permission |
| Start a service | Service start permission |
| Stop a service | Service stop permission |
| Pause a service | Service pause/continue permission |
| Modify service configuration | Service configuration modification permission |

Administrative privileges are commonly required for service modifications, but individual service permissions determine whether an operation is authorized.

### Common Service Accounts

| Account | Description |
| --- | --- |
| `LocalSystem` | Highly privileged local system account |
| `LocalService` | Built-in account with limited local privileges |
| `NetworkService` | Built-in account with limited local privileges and computer identity on the network |
| Local User | Service operating under a local user account |
| Domain User | Service operating under a domain account |
| Managed Service Account | Managed account designed for service authentication |

Services should operate using the minimum privileges necessary to perform their intended functions.

---

## Security Considerations

Windows services are important components of endpoint security and system availability.

Unauthorized service modifications may indicate:

- Defense evasion.
- Persistence mechanisms.
- Privilege escalation attempts.
- Unauthorized software installation.
- Operating system tampering.
- Attempts to interrupt security monitoring.
- Attempts to interfere with security updates.

Security analysts should distinguish legitimate administrative operations from suspicious activity.

---

## Defensive Service Monitoring

Security analysts can investigate service-related activity by reviewing:

- Newly installed services.
- Unexpected service startup changes.
- Unauthorized service interruptions.
- Modified service executable paths.
- Unexpected service accounts.
- Services running from unusual directories.
- Changes to service registry entries.
- Failures involving protected services.
- Unexpected service dependencies.

### Investigation Workflow

```text
Service-Related Alert
          |
          v
Identify Affected Service
          |
          v
Review Service Configuration
          |
          v
Identify Associated Process
          |
          v
Review User and Account Context
          |
          v
Compare Against Approved Baseline
          |
          v
Determine Whether Activity Is Authorized
          |
          v
Document and Respond
```

---

## Windows Event Logs

Windows event logs may provide information regarding service installation, configuration changes, failures, and operational state changes.

### Common Service-Related Event IDs

| Event ID | Log | Description |
| --- | --- | --- |
| `7000` | System | Service failed to start |
| `7001` | System | Service dependency failure |
| `7009` | System | Service startup timeout |
| `7031` | System | Service terminated unexpectedly |
| `7034` | System | Service terminated unexpectedly |
| `7036` | System | Service entered a new operational state |
| `7040` | System | Service startup type changed |
| `7045` | System | New service installed |
| `4697` | Security | Service installed on the system when applicable auditing is enabled |

Event availability depends on Windows configuration, logging policies, and the activity being performed.

### Open Event Viewer

```cmd
eventvwr.msc
```

### Relevant Log Locations

```text
Event Viewer
│
├── Windows Logs
│   ├── System
│   ├── Security
│   └── Application
│
└── Applications and Services Logs
    └── Microsoft
        └── Windows
```

---

## MITRE ATT&CK Mapping

Service enumeration and unauthorized service modifications may correspond to different MITRE ATT&CK techniques depending on the surrounding activity.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1007 | System Service Discovery | Enumerating installed and running services |
| T1057 | Process Discovery | Identifying processes associated with services |
| T1489 | Service Stop | Unauthorized interruption of services |
| T1543.003 | Create or Modify System Process: Windows Service | Unauthorized service installation or modification |
| T1112 | Modify Registry | Unauthorized modification of service registry configuration |
| T1562.001 | Impair Defenses: Disable or Modify Tools | Attempts to interfere with endpoint security services |

> **Note:** Service enumeration and administration are not inherently malicious. Security analysts must evaluate the intent, permissions, affected services, and surrounding activity.

---

## Defensive Best Practices

- Apply the principle of least privilege.
- Restrict service configuration permissions.
- Monitor unauthorized service installations.
- Monitor changes to service startup types.
- Review unexpected service executable paths.
- Monitor interruptions to security-related services.
- Maintain operating system security updates.
- Record approved service configurations.
- Investigate unexpected service failures.
- Protect critical service registry entries.
- Review service account privileges.
- Restore original service configurations after authorized testing.
- Avoid modifying production services without approval.

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `sc` | Displays Service Controller help |
| `sc query` | Enumerates active services by default |
| `sc query type= service` | Enumerates active Windows services |
| `sc query type= service state= all` | Enumerates active and inactive services |
| `sc query type= service state= inactive` | Enumerates inactive services |
| `sc query type= driver` | Enumerates active drivers |
| `sc query type= driver state= all` | Enumerates active and inactive drivers |
| `sc query SERVICE_NAME` | Displays a specific service's status |
| `sc queryex SERVICE_NAME` | Displays extended service status |
| `sc qc SERVICE_NAME` | Displays service configuration |
| `sc start SERVICE_NAME` | Starts an authorized service |
| `sc stop SERVICE_NAME` | Stops an authorized service |
| `sc pause SERVICE_NAME` | Pauses a supported service |
| `sc continue SERVICE_NAME` | Resumes a paused service |
| `sc enumdepend SERVICE_NAME` | Enumerates dependent services |
| `sc getkeyname "DISPLAY_NAME"` | Retrieves the internal service name |
| `sc getdisplayname SERVICE_NAME` | Retrieves the service display name |
| `sc query WinDefend` | Reviews Defender Antivirus service status |
| `sc query wuauserv` | Reviews Windows Update service status |
| `sc query BITS` | Reviews BITS service status |
| `tasklist /svc` | Displays processes and associated services |
| `tasklist /svc /fi "PID eq 984"` | Displays services associated with a specified PID |
| `net start` | Lists started services |
| `net start SERVICE_NAME` | Starts an authorized service |
| `net stop SERVICE_NAME` | Stops an authorized service |
| `net pause SERVICE_NAME` | Pauses a supported service |
| `net continue SERVICE_NAME` | Resumes a supported service |
| `net helpmsg ERROR_CODE` | Displays a Windows error description |
| `wmic service list brief` | Displays legacy structured service information |
| `eventvwr.msc` | Opens Windows Event Viewer |
| `services.msc` | Opens the Windows Services management console |

---

## Key Takeaways

- Windows services perform background operating system and application functions.
- The Service Control Manager manages installed Windows services.
- SC communicates with the Service Control Manager.
- SC requires specific parameter formatting.
- `sc query` displays service status information.
- `sc queryex` displays extended status information, including process IDs.
- `sc qc` displays service configuration information.
- Services can transition between running, stopped, paused, and pending states.
- Service control permissions determine which operations are authorized.
- Administrative privileges do not guarantee unrestricted access to protected services.
- Service configuration changes may persist across system restarts.
- Service dependencies should be reviewed before modifying service behavior.
- TASKLIST associates running processes with hosted services.
- NET START provides a quick list of started services.
- WMIC provides structured service information but is deprecated.
- PowerShell provides modern alternatives to legacy service management commands.
- Unauthorized service modifications may indicate malicious activity.
- Windows event logs provide valuable service-related investigation information.
- Original service configurations should be recorded before authorized modifications.

---

## Official References

- [Microsoft - SC Query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query)
- [Microsoft - SC Config](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-config)
- [Microsoft - Service Control Manager](https://learn.microsoft.com/en-us/windows/win32/services/service-control-manager)
- [Microsoft - Service Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights)
- [Microsoft - TASKLIST](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist)
- [Microsoft - WMIC](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmic)
- [Microsoft - Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service)
- [Microsoft - Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance)
- [MITRE ATT&CK - System Service Discovery](https://attack.mitre.org/techniques/T1007/)
- [MITRE ATT&CK - Process Discovery](https://attack.mitre.org/techniques/T1057/)
- [MITRE ATT&CK - Service Stop](https://attack.mitre.org/techniques/T1489/)
- [MITRE ATT&CK - Windows Service](https://attack.mitre.org/techniques/T1543/003/)
- [MITRE ATT&CK - Impair Defenses](https://attack.mitre.org/techniques/T1562/001/)


---

Question 1
What command string will stop a service named 'red-light'?
- **Answer:** [REDACTED]

Question 2
What Windows executable will allow us to create, query, and modify services on a host?
- **Answer:** [REDACTED]
---
