---

---

# Working With Scheduled Tasks

Scheduled tasks allow Windows administrators to automate operations without requiring manual intervention.

Scheduled tasks are useful for system administration, maintenance, application management, and security monitoring. However, unauthorized scheduled tasks may also be associated with persistence and privilege escalation.

## Learning Objectives

- Understand Windows Task Scheduler.
- Understand scheduled task triggers and actions.
- Enumerate existing scheduled tasks.
- Interpret scheduled task properties.
- Create scheduled tasks.
- Modify existing scheduled tasks.
- Execute scheduled tasks manually.
- Enable and disable scheduled tasks.
- Delete scheduled tasks.
- Understand scheduled task permissions.
- Identify suspicious scheduled task activity.

---

## What Are Scheduled Tasks?

Windows Task Scheduler is an operating system component that allows programs, scripts, and administrative operations to execute automatically when predefined conditions are satisfied.

These conditions are known as triggers.

### Common Administrative Uses

- Automated backups.
- System maintenance.
- Application maintenance.
- Network connectivity checks.
- Diagnostic reporting.
- Log collection.
- Temporary file cleanup.
- Scheduled application execution.

### Scheduled Task Architecture

```text
Task Scheduler
      |
      v
Monitor Trigger Conditions
      |
      v
Trigger Condition Satisfied
      |
      v
Evaluate Task Conditions
      |
      v
Execute Configured Action
      |
      v
Record Execution Result
```

---

## Scheduled Task Components

A scheduled task consists of several configurable components.

| Component | Description |
| --- | --- |
| Task Name | Identifier associated with the scheduled task |
| Trigger | Condition that initiates task execution |
| Action | Program, script, or operation to execute |
| Principal | Account and security context used for execution |
| Conditions | Additional requirements for execution |
| Settings | Configuration governing task behavior |
| History | Recorded task execution activity |

---

## Scheduled Task Triggers

Triggers determine when a scheduled task becomes eligible for execution.

| Trigger | Description |
| --- | --- |
| Event | Executes when a specified system event occurs |
| Time | Executes at a specified date and time |
| Daily | Executes according to a daily schedule |
| Weekly | Executes according to a weekly schedule |
| Monthly | Executes according to a monthly schedule |
| Monthly Day of Week | Executes on specified weekdays within a month |
| Idle | Executes when the computer meets idle conditions |
| Registration | Executes when a task is registered or updated |
| Startup | Executes when the operating system starts |
| Logon | Executes when a user logs on |
| Session State Change | Executes when a user session changes state |

Not every trigger available through Task Scheduler is directly configurable through the basic SCHTASKS command-line scheduling parameters.

---

## Scheduled Task Actions

Actions determine what operation is performed when a task executes.

Common actions include:

- Executing a program.
- Executing a batch file.
- Executing a script.
- Running an administrative utility.
- Performing application maintenance.

### Trigger and Action Relationship

```text
Trigger: Scheduled Time
           |
           v
Action: Execute Maintenance Script
           |
           v
Result: Maintenance Completed
```

A trigger determines when an action occurs, while the action determines what occurs.

---

## Windows Task Scheduler

The Windows Task Scheduler service manages registered scheduled tasks.

### Service Name

```text
Schedule
```

### Display Name

```text
Task Scheduler
```

### Querying the Task Scheduler Service

```cmd
sc query Schedule
```

### Opening the Task Scheduler Interface

```cmd
taskschd.msc
```

The graphical Task Scheduler interface provides access to:

- Task Scheduler Library.
- Registered scheduled tasks.
- Task triggers.
- Task actions.
- Task conditions.
- Task settings.
- Task execution history.

---

## SCHTASKS

The SCHTASKS utility is a Windows command-line tool used to manage scheduled tasks on local and authorized remote Windows systems.

### Executable

```text
schtasks.exe
```

### Typical Location

```text
C:\Windows\System32\schtasks.exe
```

### General Syntax

```cmd
schtasks /ACTION [parameters]
```

### Displaying Help

```cmd
schtasks /?
```

### Primary SCHTASKS Operations

| Operation | Description |
| --- | --- |
| `/query` | Displays registered scheduled tasks |
| `/create` | Registers a new scheduled task |
| `/change` | Modifies an existing scheduled task |
| `/delete` | Removes a registered scheduled task |
| `/run` | Requests immediate task execution |
| `/end` | Requests termination of a running task |

---

## Querying Scheduled Tasks

The `/query` operation displays information about registered scheduled tasks.

### Basic Query

```cmd
schtasks /query
```

### Abbreviated Example Output

```text
TaskName                    Next Run Time       Status
=========================== =================== ========
Check Network Access        N/A                 Ready
Example Maintenance         12/02/2026 09:00 AM Ready
```

The information returned depends on the permissions of the account executing the command.

A standard user may not be able to enumerate every scheduled task registered on the system.

---

## SCHTASKS Query Parameters

| Parameter | Description |
| --- | --- |
| `/query` | Queries registered scheduled tasks |
| `/tn` | Specifies a particular task name |
| `/fo` | Specifies the output format |
| `/v` | Displays verbose task information |
| `/nh` | Removes column headers from supported output formats |
| `/s` | Specifies an authorized remote computer |
| `/u` | Specifies an account for remote command execution |
| `/p` | Specifies the password associated with the remote account |
| `/xml` | Displays task definitions in XML format |

The `/u` and `/p` parameters are associated with remote command execution using `/s`.

They should not be confused with `/ru` and `/rp`, which configure the account associated with task execution.

---

## Scheduled Task Output Formats

SCHTASKS supports several output formats.

| Format | Description |
| --- | --- |
| `TABLE` | Displays results in a table |
| `LIST` | Displays individual task properties vertically |
| `CSV` | Displays comma-separated values |
| `XML` | Displays task definitions in XML when using `/xml` |

### Table Format

```cmd
schtasks /query /fo TABLE
```

### List Format

```cmd
schtasks /query /fo LIST
```

### CSV Format

```cmd
schtasks /query /fo CSV
```

### CSV Without Column Headers

```cmd
schtasks /query /fo CSV /nh
```

---

## Verbose Scheduled Task Enumeration

The `/v` parameter displays additional information about scheduled tasks.

### Command

```cmd
schtasks /query /v /fo LIST
```

### Abbreviated Example Output

```text
Folder: \
HostName:                 [REDACTED]
TaskName:                 \Check Network Access
Next Run Time:            N/A
Status:                   Ready
Logon Mode:               Interactive only
Last Run Time:            11/30/1999 12:00:00 AM
Last Result:              267011
Author:                   [REDACTED]
Task To Run:              [Configured Network Check]
Start In:                 N/A
Comment:                  Network connectivity check
Scheduled Task State:     Enabled
Idle Time:                Disabled
Power Management:         Stop On Battery Mode
Run As User:              [REDACTED]
Schedule Type:            At system start up
```

Verbose output provides more information than a standard scheduled task query.

---

## Understanding Scheduled Task Properties

| Property | Description |
| --- | --- |
| `Folder` | Task Scheduler folder containing the task |
| `HostName` | Computer associated with the task |
| `TaskName` | Registered task name |
| `Next Run Time` | Next expected scheduled execution |
| `Status` | Current operational state |
| `Logon Mode` | Configured task logon behavior |
| `Last Run Time` | Most recent recorded execution time |
| `Last Result` | Result of the previous execution or scheduler status |
| `Author` | Author recorded in the task definition |
| `Task To Run` | Configured executable, script, or command |
| `Start In` | Working directory associated with the action |
| `Comment` | Description associated with the task |
| `Scheduled Task State` | Whether the task is enabled or disabled |
| `Idle Time` | Idle-related execution conditions |
| `Power Management` | Battery and power-related conditions |
| `Run As User` | Account configured for task execution |
| `Schedule Type` | Configured scheduling behavior |
| `Start Time` | Configured execution start time |
| `Start Date` | Configured scheduling start date |
| `End Date` | Configured scheduling end date |

The author field alone does not establish which account actually created or modified a task.

---

## Querying Individual Scheduled Tasks

The `/tn` parameter allows a specific scheduled task to be queried.

### Command Syntax

```cmd
schtasks /query /tn "TASK_NAME"
```

### Example

```cmd
schtasks /query /tn "Check Network Access"
```

### Display Detailed Information

```cmd
schtasks /query /tn "Check Network Access" /v /fo LIST
```

### Querying Tasks Within Folders

Scheduled tasks may be organized into folders.

```cmd
schtasks /query /tn "\Microsoft\Windows\Defrag\ScheduledDefrag"
```

The specified task must exist on the system, and the current account must have sufficient permissions to query it.

---

## Scheduled Task States

Scheduled tasks may exist in several operational states.

| State | Description |
| --- | --- |
| `Unknown` | Current task state cannot be determined |
| `Disabled` | Task is disabled |
| `Queued` | Task is waiting for execution |
| `Ready` | Task is registered and available for execution |
| `Running` | Task is currently executing |

A task in the `Ready` state is not necessarily executing.

An enabled task may also have conditions that prevent immediate execution.

---

## Scheduled Task Result Codes

Scheduled task result codes can provide information about previous execution attempts and scheduler conditions.

| Result Code | Description |
| --- | --- |
| `0x0` | Operation reported successful completion |
| `0x41300` | Task is ready to run |
| `0x41301` | Task is currently running |
| `0x41302` | Task is disabled |
| `0x41303` | Task has not yet run |
| `0x41304` | No more scheduled runs |
| `0x41305` | Task is not scheduled |
| `0x41306` | Task was terminated |

### Decimal and Hexadecimal Representation

The original course material displays the following result:

```text
Last Result: 267011
```

Decimal `267011` is equivalent to hexadecimal `0x41303`.

This indicates that the scheduled task has not yet run.

Applications may also return their own exit codes, so a result should be interpreted within the context of the configured task action.

---

## Exporting Scheduled Task Information

Scheduled task information can be redirected into files for documentation and authorized security investigations.

### Export as Text

```cmd
schtasks /query /v /fo LIST > scheduled-tasks.txt
```

### Export as CSV

```cmd
schtasks /query /v /fo CSV > scheduled-tasks.csv
```

### Export an Individual Task Definition

```cmd
schtasks /query /tn "Check Network Access" /xml > task-definition.xml
```

### Export Workflow

```text
Enumerate Scheduled Tasks
           |
           v
Select Output Format
           |
           v
Redirect Output to File
           |
           v
Review and Document Results
```

Review exported files for sensitive information before publishing or sharing them.

---

## Creating Scheduled Tasks

The `/create` operation registers a new scheduled task.

For basic command-line task creation, the schedule, task name, and action must be specified.

### Required Parameters

| Parameter | Description |
| --- | --- |
| `/create` | Registers a scheduled task |
| `/sc` | Specifies the schedule type |
| `/tn` | Specifies the task name |
| `/tr` | Specifies the action to execute |

### General Syntax

```cmd
schtasks /create /sc SCHEDULE /tn "TASK_NAME" /tr "ACTION"
```

Additional parameters can configure execution timing, account context, and other task behavior.

---

## SCHTASKS Create Parameters

| Parameter | Description |
| --- | --- |
| `/sc` | Specifies the schedule type |
| `/tn` | Specifies the task name |
| `/tr` | Specifies the executable, script, or command to run |
| `/mo` | Modifies the schedule frequency |
| `/st` | Specifies the scheduled start time |
| `/sd` | Specifies the scheduled start date |
| `/ed` | Specifies the scheduled end date |
| `/d` | Specifies applicable days |
| `/m` | Specifies applicable months |
| `/s` | Specifies an authorized remote computer |
| `/u` | Specifies an account for remote command execution |
| `/p` | Specifies the remote account password |
| `/ru` | Specifies the account used for task execution |
| `/rp` | Specifies the password for the task execution account |
| `/rl` | Specifies the requested task run level |
| `/z` | Deletes the task after its schedule completes |
| `/f` | Suppresses applicable creation confirmation prompts |
| `/xml` | Creates a task using an XML task definition |

Available parameters and valid combinations depend on the selected schedule type.

---

## SCHTASKS Schedule Types

| Schedule Type | Description |
| --- | --- |
| `MINUTE` | Executes according to a minute-based schedule |
| `HOURLY` | Executes according to an hourly schedule |
| `DAILY` | Executes according to a daily schedule |
| `WEEKLY` | Executes according to a weekly schedule |
| `MONTHLY` | Executes according to a monthly schedule |
| `ONCE` | Executes once at a specified time |
| `ONSTART` | Executes when the system starts |
| `ONLOGON` | Executes when a user logs on |
| `ONIDLE` | Executes when applicable idle conditions are satisfied |
| `ONEVENT` | Executes when a specified event occurs |

### Schedule Modifier

The `/mo` parameter modifies the frequency or behavior of supported schedule types.

| Schedule | Modifier | Result |
| --- | --- | --- |
| `MINUTE` | `15` | Every 15 minutes |
| `HOURLY` | `2` | Every two hours |
| `DAILY` | `2` | Every two days |
| `WEEKLY` | `1` | Every week |
| `MONTHLY` | `1` | Every month |

---

## Creating an Authorized Scheduled Task

The following example creates a harmless scheduled task that opens Notepad.

This example is intended for an authorized Windows testing environment.

### Command

```cmd
schtasks /create /sc DAILY /st 09:00 /tn "Example Lab Task" /tr "C:\Windows\System32\notepad.exe"
```

### Expected Output

```text
SUCCESS: The scheduled task "Example Lab Task" has successfully been created.
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `schtasks` | Scheduled task management utility |
| `/create` | Registers a new task |
| `/sc DAILY` | Configures a daily schedule |
| `/st 09:00` | Specifies the scheduled start time |
| `/tn "Example Lab Task"` | Assigns the task name |
| `/tr` | Specifies the action |
| `notepad.exe` | Application associated with the task |

### Verify Task Creation

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

Whether an application window is visible depends on the task's execution account and session configuration.

---

## Scheduled Task Execution Accounts

Scheduled tasks execute under a configured security context.

The execution account determines which resources and operations are available to the task.

| Account Type | Description |
| --- | --- |
| Current User | Executes using the configured user's security context |
| Local User | Executes using a specified local account |
| Domain User | Executes using a specified domain account |
| LocalService | Built-in service account with limited local privileges |
| NetworkService | Built-in service account with limited local privileges and computer identity on the network |
| LocalSystem | Highly privileged built-in system account |

Scheduled tasks do not automatically provide administrative privileges.

Task registration and execution remain subject to account permissions, task configuration, and operating system security controls.

---

## Scheduled Task Run Levels

The `/rl` parameter determines the requested execution run level.

| Run Level | Description |
| --- | --- |
| `LIMITED` | Requests execution without elevation |
| `HIGHEST` | Requests the highest privileges available to the configured account |

The default run level is generally `LIMITED`.

Requesting the highest available run level does not grant privileges that the configured account does not already possess.

---

## Remote Credentials vs. Execution Credentials

SCHTASKS distinguishes between credentials used to manage a remote task and credentials associated with the task itself.

| Parameter | Purpose |
| --- | --- |
| `/s` | Identifies the remote computer |
| `/u` | Identifies the account used for remote management |
| `/p` | Supplies the remote management account password |
| `/ru` | Identifies the account used for task execution |
| `/rp` | Supplies the task execution account password when required |

### Credential Relationship

```text
Management Account
        |
        v
Task Registration or Modification
        |
        v
Configured Task Execution Account
        |
        v
Task Action
```

The management account and execution account may be different.

> **Security Note:** Avoid placing plaintext passwords directly into command-line arguments. They may be exposed through command history, process inspection, or logging.

---

## Modifying Scheduled Tasks

The `/change` operation modifies an existing scheduled task.

### General Syntax

```cmd
schtasks /change /tn "TASK_NAME" [parameters]
```

### Common Change Parameters

| Parameter | Description |
| --- | --- |
| `/tn` | Identifies the task to modify |
| `/tr` | Modifies the configured action |
| `/st` | Modifies the start time |
| `/sd` | Modifies the start date |
| `/ed` | Modifies the end date |
| `/ru` | Modifies the configured execution account |
| `/rp` | Updates the execution account password when required |
| `/rl` | Modifies the requested run level |
| `/ENABLE` | Enables the scheduled task |
| `/DISABLE` | Disables the scheduled task |

Not every task property can be modified using SCHTASKS `/change`.

More advanced modifications may require the graphical Task Scheduler interface, PowerShell, or an updated task definition.

---

## Modifying a Task Action

The following example modifies the previously created authorized lab task.

### Review Existing Configuration

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

### Modify the Action

```cmd
schtasks /change /tn "Example Lab Task" /tr "C:\Windows\System32\calc.exe"
```

### Expected Output

```text
SUCCESS: The parameters of scheduled task "Example Lab Task" have been changed.
```

### Verify the Modification

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

Review the `Task To Run` property to confirm the configured action.

---

## Modifying a Task Start Time

The start time of a supported scheduled task can be modified.

### Example

```cmd
schtasks /change /tn "Example Lab Task" /st 10:00
```

### Verify the Change

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

---

## Disabling Scheduled Tasks

Disabling a scheduled task prevents its normal scheduled execution without deleting its registered definition.

### Command Syntax

```cmd
schtasks /change /tn "TASK_NAME" /DISABLE
```

### Example

```cmd
schtasks /change /tn "Example Lab Task" /DISABLE
```

### Verify Task State

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

Expected property:

```text
Scheduled Task State: Disabled
```

Disabling a task does not necessarily terminate an instance that is already running.

---

## Enabling Scheduled Tasks

A disabled task can be enabled without recreating its definition.

### Command Syntax

```cmd
schtasks /change /tn "TASK_NAME" /ENABLE
```

### Example

```cmd
schtasks /change /tn "Example Lab Task" /ENABLE
```

### Verify Task State

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

Expected property:

```text
Scheduled Task State: Enabled
```

---

## Executing Scheduled Tasks Manually

The `/run` operation requests immediate execution of an existing scheduled task.

### Command Syntax

```cmd
schtasks /run /tn "TASK_NAME"
```

### Example

```cmd
schtasks /run /tn "Example Lab Task"
```

### Expected Output

```text
SUCCESS: Attempted to run the scheduled task "Example Lab Task".
```

A successful execution request does not guarantee that the configured action completed successfully.

### Verify Execution

```cmd
schtasks /query /tn "Example Lab Task" /v /fo LIST
```

Review the following properties:

- Status.
- Last Run Time.
- Last Result.
- Task To Run.

### Manual Execution Workflow

```text
Registered Scheduled Task
            |
            v
Manual Execution Request
            |
            v
Task Scheduler Evaluates Request
            |
            v
Execute Configured Action
            |
            v
Review Execution Result
```

---

## Ending Scheduled Tasks

The `/end` operation requests termination of a running scheduled task.

### Command Syntax

```cmd
schtasks /end /tn "TASK_NAME"
```

### Example

```cmd
schtasks /end /tn "Example Lab Task"
```

Ending a task does not delete its registered definition.

Depending on the configured action, associated child processes may require separate investigation.

---

## Deleting Scheduled Tasks

The `/delete` operation removes a scheduled task from Task Scheduler.

### Delete Parameters

| Parameter | Description |
| --- | --- |
| `/delete` | Removes a registered scheduled task |
| `/tn` | Identifies the task to delete |
| `/s` | Specifies an authorized remote computer |
| `/u` | Specifies the remote management account |
| `/p` | Specifies the remote management password |
| `/f` | Suppresses the confirmation prompt |

### Command Syntax

```cmd
schtasks /delete /tn "TASK_NAME"
```

### Example

```cmd
schtasks /delete /tn "Example Lab Task"
```

### Confirmation Prompt

```text
WARNING: Are you sure you want to remove the task "Example Lab Task" (Y/N)?
```

Entering `Y` confirms the deletion.

### Suppressing Confirmation

The `/f` parameter suppresses the confirmation prompt.

```cmd
schtasks /delete /tn "Example Lab Task" /f
```

> **Warning:** Always verify the task name before deleting a scheduled task. Removing legitimate operating system or application tasks may disrupt normal functionality.

### Verify Removal

```cmd
schtasks /query /tn "Example Lab Task"
```

The command should report that the specified task cannot be found if it has been successfully removed.

Deleting a task does not necessarily terminate an already running action.

---

## Scheduled Task Management Lifecycle

```text
Create Task
     |
     v
Query Configuration
     |
     v
Modify if Required
     |
     v
Execute Task
     |
     v
Verify Execution
     |
     v
Disable or Delete When No Longer Required
```

Administrators should verify task configurations and execution results throughout the task lifecycle.

---

## Scheduled Task Storage Locations

Windows maintains scheduled task definitions and associated registration information in multiple locations.

### Task Definition Directory

```text
C:\Windows\System32\Tasks
```

### Task Scheduler Registry Location

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache
```

### Storage Reference

| Location | Purpose |
| --- | --- |
| `%SYSTEMROOT%\System32\Tasks` | Stores scheduled task definition files |
| `TaskCache\Tree` | Contains task registration and hierarchy information |
| `TaskCache\Tasks` | Contains task registration information associated with task identifiers |

These locations may be useful during authorized forensic investigations.

Administrators should use supported task management interfaces rather than directly modifying Task Scheduler files or registry entries.

---

## PowerShell Scheduled Task Enumeration

PowerShell provides modern cmdlets for querying and managing scheduled tasks.

### Display Registered Scheduled Tasks

```powershell
Get-ScheduledTask
```

### Display a Specific Task

```powershell
Get-ScheduledTask -TaskName "Example Lab Task"
```

### Display Task Execution Information

```powershell
Get-ScheduledTaskInfo -TaskName "Example Lab Task"
```

### Display Running Tasks

```powershell
Get-ScheduledTask |
    Where-Object {$_.State -eq "Running"}
```

### Display Disabled Tasks

```powershell
Get-ScheduledTask |
    Where-Object {$_.State -eq "Disabled"}
```

### Display Selected Properties

```powershell
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, State
```

---

## CMD vs. PowerShell

| Operation | CMD | PowerShell |
| --- | --- | --- |
| List tasks | `schtasks /query` | `Get-ScheduledTask` |
| Query a specific task | `schtasks /query /tn "Example Lab Task"` | `Get-ScheduledTask -TaskName "Example Lab Task"` |
| Review execution information | `schtasks /query /v /fo LIST` | `Get-ScheduledTaskInfo` |
| Execute a task | `schtasks /run` | `Start-ScheduledTask` |
| End a task | `schtasks /end` | `Stop-ScheduledTask` |
| Enable a task | `schtasks /change /ENABLE` | `Enable-ScheduledTask` |
| Disable a task | `schtasks /change /DISABLE` | `Disable-ScheduledTask` |
| Delete a task | `schtasks /delete` | `Unregister-ScheduledTask` |
| Create a task | `schtasks /create` | `Register-ScheduledTask` |
| Modify a task | `schtasks /change` | `Set-ScheduledTask` |

PowerShell provides structured objects that can be filtered, sorted, and exported for administrative and security investigations.

---

## Security Implications of Scheduled Tasks

Scheduled tasks are legitimate operating system functionality.

However, attackers may abuse scheduled tasks to execute unauthorized programs or maintain access to a compromised system.

### Potential Security Risks

- Unauthorized persistence.
- Privilege escalation through misconfigured task permissions.
- Repeated execution of malicious programs.
- Unauthorized network connections.
- Execution under privileged accounts.
- Unauthorized modification of legitimate tasks.
- Interference with administrative maintenance.

The original course material discusses a penetration testing scenario involving startup-triggered network callbacks and unauthorized persistence.

From a defensive perspective, this demonstrates why scheduled task triggers, actions, execution accounts, and associated network activity should be monitored together.

A scheduled task alone does not guarantee elevated privileges or remote shell access.

---

## Suspicious Scheduled Task Indicators

Security analysts should investigate scheduled tasks that deviate from an organization's approved configuration.

| Indicator | Security Concern |
| --- | --- |
| Unexpected startup trigger | Possible unauthorized persistence |
| Unexpected logon trigger | Possible repeated unauthorized execution |
| Unknown executable | Potential unauthorized software |
| Executable in a user-writable directory | Increased risk of unauthorized modification |
| Unexpected privileged execution account | Possible privilege misuse |
| Unrecognized task author | Requires verification against administrative records |
| Unexpected external network activity | Possible unauthorized communications |
| Recently modified legitimate task | Potential task tampering |
| Unexpected script execution | Requires review of script contents and purpose |
| Unusual execution frequency | Possible automated malicious activity |
| Missing or misleading description | Requires additional investigation |

These indicators are not independently sufficient to establish malicious activity.

Legitimate applications may use similar task configurations.

---

## Scheduled Task Investigation

A security analyst should collect evidence and establish context before classifying a scheduled task as malicious.

### Information to Collect

| Evidence | Purpose |
| --- | --- |
| Task Name | Identifies the affected task |
| Task Path | Identifies its registered location |
| Task Definition | Preserves configured properties |
| Trigger | Establishes when execution occurs |
| Action | Identifies what is executed |
| Execution Account | Establishes the configured security context |
| Author | Provides recorded attribution information |
| Creation Time | Helps establish an investigation timeline |
| Modification History | Identifies configuration changes |
| Last Run Time | Identifies previous execution activity |
| Last Result | Provides execution status information |
| Executable Hash | Supports file identification and comparison |
| Process Activity | Establishes actual execution behavior |
| Network Activity | Identifies associated communications |
| Event Logs | Provides supporting historical evidence |

### Investigation Workflow

```text
Scheduled Task Alert
          |
          v
Identify Registered Task
          |
          v
Preserve Task Definition
          |
          v
Review Trigger and Action
          |
          v
Review Execution Account
          |
          v
Correlate Process and Network Activity
          |
          v
Review Creation and Modification Events
          |
          v
Compare Against Approved Configuration
          |
          v
Classify and Document Findings
```

---

## Windows Event Logs

Windows event logs can provide evidence of scheduled task creation, modification, deletion, and execution.

### Task Scheduler Operational Log

```text
Event Viewer
│
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── TaskScheduler
                └── Operational
```

### Security Log

```text
Event Viewer
│
└── Windows Logs
    └── Security
```

### Opening Event Viewer

```cmd
eventvwr.msc
```

---

## Scheduled Task Security Event IDs

| Event ID | Description |
| --- | --- |
| `4698` | A scheduled task was created |
| `4699` | A scheduled task was deleted |
| `4700` | A scheduled task was enabled |
| `4701` | A scheduled task was disabled |
| `4702` | A scheduled task was updated |

These events depend on the applicable Windows security auditing configuration.

---

## Task Scheduler Operational Event IDs

| Event ID | Description |
| --- | --- |
| `100` | Task execution started |
| `101` | Task failed to start |
| `102` | Task execution completed |
| `106` | Task registered |
| `140` | Task registration updated |
| `141` | Task registration deleted |
| `200` | Task action started |
| `201` | Task action completed |

Event availability depends on Windows version, logging configuration, and task behavior.

---

## Querying Task Scheduler Event Logs

The `wevtutil` utility allows Windows event logs to be queried from the command line.

### Display Recent Task Scheduler Events

```cmd
wevtutil qe Microsoft-Windows-TaskScheduler/Operational /c:20 /rd:true /f:text
```

### Command Breakdown

| Parameter | Description |
| --- | --- |
| `qe` | Queries events |
| `/c:20` | Limits output to 20 events |
| `/rd:true` | Displays events in reverse chronological order |
| `/f:text` | Formats results as text |

### PowerShell Alternative

```powershell
Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" -MaxEvents 20
```

Event queries require appropriate permissions, and the requested log must be available.

---

## MITRE ATT&CK Mapping

Scheduled task activity may correspond to different MITRE ATT&CK techniques depending on the purpose and surrounding activity.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1053 | Scheduled Task/Job | Abuse of automated task execution mechanisms |
| T1053.005 | Scheduled Task/Job: Scheduled Task | Unauthorized use of Windows scheduled tasks |
| T1059.001 | Command and Scripting Interpreter: PowerShell | Unauthorized PowerShell execution through task actions |
| T1059.003 | Command and Scripting Interpreter: Windows Command Shell | Unauthorized CMD execution through task actions |
| T1112 | Modify Registry | Unauthorized modification of task-related registry information |

The Windows Scheduled Task sub-technique may be associated with execution, persistence, and privilege escalation.

> **Note:** Scheduled task creation and execution are not inherently malicious. Classification requires supporting evidence and operational context.

---

## Defensive Best Practices

- Apply the principle of least privilege.
- Restrict unauthorized scheduled task creation.
- Review task execution accounts.
- Monitor newly registered scheduled tasks.
- Monitor modifications to existing tasks.
- Review unexpected startup and logon triggers.
- Investigate executable paths in user-writable directories.
- Monitor associated process and network activity.
- Maintain approved scheduled task baselines.
- Enable appropriate Windows security auditing.
- Preserve evidence before removing suspicious tasks.
- Avoid exposing credentials through command-line arguments.
- Remove temporary administrative tasks when no longer required.
- Avoid modifying legitimate operating system tasks without authorization.

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `schtasks /?` | Displays SCHTASKS help |
| `schtasks /query` | Lists registered scheduled tasks |
| `schtasks /query /v /fo LIST` | Displays detailed scheduled task information |
| `schtasks /query /fo TABLE` | Displays tasks in table format |
| `schtasks /query /fo CSV` | Displays tasks in CSV format |
| `schtasks /query /fo CSV /nh` | Displays CSV output without headers |
| `schtasks /query /tn "TASK_NAME"` | Queries a specific scheduled task |
| `schtasks /query /tn "TASK_NAME" /v /fo LIST` | Displays detailed task information |
| `schtasks /query /tn "TASK_NAME" /xml` | Displays a task definition in XML |
| `schtasks /create /?` | Displays task creation parameters |
| `schtasks /change /?` | Displays task modification parameters |
| `schtasks /change /tn "TASK_NAME" /ENABLE` | Enables an authorized task |
| `schtasks /change /tn "TASK_NAME" /DISABLE` | Disables an authorized task |
| `schtasks /run /tn "TASK_NAME"` | Requests immediate task execution |
| `schtasks /end /tn "TASK_NAME"` | Requests termination of a running task |
| `schtasks /delete /tn "TASK_NAME"` | Deletes a registered task |
| `schtasks /delete /tn "TASK_NAME" /f` | Deletes a task without confirmation |
| `schtasks /query /v /fo CSV > tasks.csv` | Exports detailed task information |
| `sc query Schedule` | Queries the Task Scheduler service |
| `taskschd.msc` | Opens Windows Task Scheduler |
| `eventvwr.msc` | Opens Windows Event Viewer |

---

## Key Takeaways

- Scheduled tasks automate operating system and application operations.
- Triggers determine when scheduled tasks execute.
- Actions determine what operations are performed.
- SCHTASKS provides command-line scheduled task management.
- Scheduled tasks can be queried, created, modified, executed, and deleted.
- Verbose queries provide additional configuration information.
- Scheduled task information can be exported for documentation.
- Scheduled tasks execute within a configured security context.
- Remote management credentials differ from task execution credentials.
- Requesting an elevated run level does not automatically grant administrative privileges.
- Scheduled tasks may be enabled or disabled without deleting their definitions.
- Successful task execution requests do not guarantee successful action completion.
- Scheduled tasks may be abused for unauthorized persistence.
- Windows event logs provide evidence of task creation and modification.
- Security analysts should correlate scheduled task configurations with process and network activity.
- Suspicious tasks should be investigated before classification or removal.
- PowerShell provides modern scheduled task management alternatives.

---

## Official References

- [Microsoft - SCHTASKS](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft - SCHTASKS Query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-query)
- [Microsoft - SCHTASKS Create](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create)
- [Microsoft - SCHTASKS Change](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-change)
- [Microsoft - SCHTASKS Delete](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-delete)
- [Microsoft - SCHTASKS Run](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-run)
- [Microsoft - Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)
- [Microsoft - Task Scheduler Error and Success Constants](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-error-and-success-constants)
- [Microsoft - Get-ScheduledTask](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtask)
- [Microsoft - Event ID 4698](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4698)
- [MITRE ATT&CK - Scheduled Task/Job](https://attack.mitre.org/techniques/T1053/)
- [MITRE ATT&CK - Windows Scheduled Task](https://attack.mitre.org/techniques/T1053/005/)

---
Question 1
True or False: A scheduled task can be set to run when a user logs onto a host?
- **Answer:** [REDACTED]

Question 2
Access the target host and take some time to practice working with Scheduled Tasks. Type COMPLETE as the answer when you are ready to move on.
COMPLETE
---
