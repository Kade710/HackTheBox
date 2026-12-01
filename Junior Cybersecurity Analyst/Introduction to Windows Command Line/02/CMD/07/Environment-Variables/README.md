---

---

# Environment Variables

Environment variables are an important component of operating systems, application execution, and scripting.

They allow applications, scripts, and users to reference stored values without repeatedly specifying the same information.

Environment variables are available across multiple operating systems, including:

- Windows
- Linux
- macOS

Although the concept remains similar across operating systems, the syntax and methods used to manage environment variables differ.

## Learning Objectives

- Understand environment variables.
- Understand variable scope.
- Identify Windows environment variable storage locations.
- Display existing environment variables.
- Create temporary and persistent variables.
- Modify existing environment variables.
- Remove environment variables.
- Understand commonly used Windows environment variables.
- Understand the security implications of environment variables.

---

## What Is an Environment Variable?

An environment variable is a named value that stores information accessible to processes, applications, and scripts within their environment.

Environment variables can contain information such as:

- File paths
- Directory locations
- Usernames
- Operating system information
- Application configurations
- Network information
- Custom configuration values

Windows environment variable names are not case-sensitive.

### Naming Conventions

Environment variables are commonly written using:

- Uppercase letters
- Underscores between words
- Descriptive names

### Example

```cmd
%SUPER_IMPORTANT_VARIABLE%
```

The percentage symbols instruct CMD to expand the variable into its stored value.

### Variable Structure

```text
%VARIABLE_NAME%
        |
        v
    Stored Value
```

### Example

```cmd
echo %WINDIR%
```

Output:

```text
C:\Windows
```

---

## Variable Scope

Scope determines where a variable can be accessed or referenced.

Two general programming concepts associated with variable scope are global and local variables.

| Scope | Description |
| --- | --- |
| Global | Accessible throughout the applicable program or environment |
| Local | Accessible only within the context in which it was defined |

Windows environment variables have more specific scopes, which will be discussed below.

---

## Global Variables

Global variables are accessible throughout their applicable environment.

Consider two users, Alice and Bob, who are logged into the same Windows computer.

### Alice's Command Prompt

```cmd
C:\Users\alice> echo %WINDIR%
```

Output:

```text
C:\Windows
```

### Bob's Command Prompt

```cmd
C:\Users\bob> echo %WINDIR%
```

Output:

```text
C:\Windows
```

Both users can access the `%WINDIR%` environment variable because it is normally defined at the system level and inherited by their respective processes.

---

## Local Variables

Local variables are accessible within the environment in which they were defined.

### Alice's Command Prompt

```cmd
C:\Users\alice> set SECRET=[REDACTED]
```

Displaying the variable:

```cmd
echo %SECRET%
```

Output:

```text
[REDACTED]
```

### Bob's Command Prompt

```cmd
C:\Users\bob> echo %SECRET%
```

Output:

```text
%SECRET%
```

Attempting to locate the variable:

```cmd
set SECRET
```

Output:

```text
Environment variable SECRET not defined
```

Alice created a process-scoped environment variable within her current CMD session.

Bob cannot reference the variable from his separate CMD session because it was not defined within his process environment.

> **Note:** Process scope does not provide secure secret storage. Environment variables may still be accessible to child processes or appropriately privileged applications.

---

## Windows Environment Variable Scopes

Windows environment variables can be separated into three primary scopes.

| Scope | Description | Persistence |
| --- | --- | --- |
| System (Machine) | Variables defined for the entire system | Persistent |
| User | Variables associated with a specific user account | Persistent |
| Process | Variables associated with a running process | Temporary |

### Scope Hierarchy

```text
Windows Environment Variables
│
├── System Scope
│   ├── Machine-wide configuration
│   ├── Available to user environments
│   └── Persistent storage
│
├── User Scope
│   ├── User-specific configuration
│   ├── Associated with a user account
│   └── Persistent storage
│
└── Process Scope
    ├── Current process environment
    ├── Inherited environment variables
    ├── Temporary modifications
    └── Stored in process memory
```

---

## System Scope

System environment variables are defined at the machine level.

These variables are generally available to users and applications running on the system.

### Characteristics

- Machine-wide configuration.
- Persistent across system restarts.
- Commonly inherited by user processes.
- Administrative privileges are generally required to modify them.
- Used by Windows and installed applications.

### Registry Location

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
```

### Common Examples

```cmd
%SYSTEMROOT%
%WINDIR%
%OS%
```

Standard users can normally read inherited system environment variables without administrative privileges.

---

## User Scope

User environment variables are associated with a specific Windows user account.

### Characteristics

- Associated with an individual user.
- Persistent across logon sessions.
- Can generally be modified by the corresponding user.
- Commonly inherited by processes launched under that user's account.
- Separate from other users' environment configurations.

### Registry Location

```text
HKEY_CURRENT_USER\Environment
```

### Common Examples

```cmd
%USERPROFILE%
%TEMP%
%TMP%
```

User-specific environment variables can provide information about the current user's configuration and directory locations.

---

## Process Scope

Process environment variables exist within the environment of a running process.

### Characteristics

- Stored in process memory.
- Temporary by nature.
- Inherited from the parent process when a child process is created.
- May contain inherited system and user variables.
- Can be modified independently of persistent registry values.
- Changes normally disappear when the process terminates.

### Registry Location

```text
None - Stored in process memory
```

### Process Inheritance

```text
System Variables
       |
       v
User Environment
       |
       v
Parent Process
       |
       v
Child Process
```

Child processes generally receive a copy of their parent's environment when they are created.

Changes made within a child process do not automatically modify the environment of its parent process.

---

## Environment Variable Scope Reference

| Scope | Storage Location | Modification Permissions | Lifetime |
| --- | --- | --- | --- |
| System | `HKEY_LOCAL_MACHINE` | Generally requires administrative privileges | Persistent |
| User | `HKEY_CURRENT_USER` | Current user or appropriately privileged administrator | Persistent |
| Process | Process memory | Current process or appropriately authorized access | Process lifetime |

---

## Viewing Environment Variables

Windows Command Prompt provides two primary commands for viewing environment variables.

| Command | Description |
| --- | --- |
| `set` | Displays and manages process environment variables |
| `echo` | Displays expanded variable values |

---

## SET

The `set` command allows users to display, create, modify, and remove environment variables within the current CMD session.

### Displaying All Environment Variables

```cmd
set
```

### Abbreviated Example Output

```text
COMPUTERNAME=[REDACTED]
OS=Windows_NT
PATH=C:\Windows\System32;C:\Windows
SYSTEMROOT=C:\Windows
TEMP=C:\Users\htb\AppData\Local\Temp
USERNAME=htb
USERPROFILE=C:\Users\htb
WINDIR=C:\Windows
```

The command displays environment variables available to the current process.

---

## Displaying Specific Variables Using SET

To display a specific variable, provide its name without percentage symbols.

### Example

```cmd
set SYSTEMROOT
```

Output:

```text
SystemRoot=C:\Windows
```

### Incorrect Usage

```cmd
set %SYSTEMROOT%
```

Output:

```text
Environment variable C:\Windows not defined
```

This occurs because CMD expands `%SYSTEMROOT%` into its stored value before executing SET.

### Execution Flow

```text
set %SYSTEMROOT%
        |
        v
set C:\Windows
        |
        v
Environment variable not defined
```

### Correct Usage

```cmd
set SYSTEMROOT
```

> **Note:** When provided with a name or prefix, SET displays environment variables whose names begin with that value.

---

## ECHO

The `echo` command displays text or expanded environment variable values.

Unlike SET, ECHO does not directly create or modify environment variables.

### Command Syntax

```cmd
echo %VARIABLE_NAME%
```

### Displaying the PATH Variable

```cmd
echo %PATH%
```

Illustrative output:

```text
C:\Windows\System32;C:\Windows
```

### Displaying the Current Username

```cmd
echo %USERNAME%
```

Output:

```text
htb
```

### Displaying the Windows Directory

```cmd
echo %WINDIR%
```

Output:

```text
C:\Windows
```

### Displaying the User Profile Directory

```cmd
echo %USERPROFILE%
```

Output:

```text
C:\Users\htb
```

---

## SET vs. ECHO

| Feature | SET | ECHO |
| --- | --- | --- |
| Displays environment variables | Yes | Yes |
| Displays all variables | Yes | No |
| Displays variable names and values | Yes | No |
| Creates variables | Yes | No |
| Modifies variables | Yes | No |
| Removes process variables | Yes | No |
| Requires percentage symbols for variable expansion | No | Yes |

---

## Managing Environment Variables

Windows provides two primary command-line utilities for managing environment variables.

- `set`
- `setx`

Although both commands can assign values to environment variables, their behavior and persistence differ significantly.

---

## SET vs. SETX

| Feature | SET | SETX |
| --- | --- | --- |
| Creates environment variables | Yes | Yes |
| Modifies environment variables | Yes | Yes |
| Displays existing variables | Yes | No |
| Removes process variables | Yes | No |
| Modifies persistent registry values | No | Yes |
| Immediately affects the current CMD session | Yes | No |
| Persists across independent CMD sessions | No | Yes |
| Supports machine-level modifications | No | Yes |
| Supports remote configuration | No | Yes |

SET is primarily used for temporary process-level changes.

SETX is used to create or modify persistent user or system environment variables.

---

## Creating Temporary Environment Variables

The SET command creates environment variables within the current CMD session.

### Command Syntax

```cmd
set VARIABLE_NAME=value
```

### Example

Create a variable named `DCIP` to store an example Domain Controller IP address.

```cmd
set DCIP=192.0.2.10
```

The command does not normally produce output when the variable is successfully assigned.

### Validating the Variable

```cmd
echo %DCIP%
```

Output:

```text
192.0.2.10
```

Alternatively:

```cmd
set DCIP
```

Output:

```text
DCIP=192.0.2.10
```

### Variable Lifetime

```text
Open CMD Session
       |
       v
Create Variable Using SET
       |
       v
Variable Available
       |
       v
Close CMD Session
       |
       v
Process Environment Ends
```

The variable is temporary and is not automatically saved to the registry.

---

## Recommended SET Syntax

When assigning values, quotation marks can help prevent accidental trailing spaces.

### Example

```cmd
set "DCIP=192.0.2.10"
```

### Assigning a Value Containing Spaces

```cmd
set "PROJECTDIR=C:\My Projects"
```

### Displaying the Variable

```cmd
echo %PROJECTDIR%
```

Output:

```text
C:\My Projects
```

The surrounding quotation marks are not included in the stored value.

---

## Creating Persistent Environment Variables

The SETX command creates or modifies persistent environment variables.

### Command Syntax

```cmd
setx VARIABLE_NAME value
```

### Example

```cmd
setx DCIP 192.0.2.10
```

Output:

```text
SUCCESS: Specified value was saved.
```

By default, SETX stores the variable within the current user's persistent environment configuration.

### Validating the Variable

Open a new CMD session and execute:

```cmd
echo %DCIP%
```

Output:

```text
192.0.2.10
```

> **Important:** SETX does not update the environment of the currently running CMD session.

A newly launched process must receive the updated environment before the new value becomes available.

---

## Creating System Environment Variables

The `/M` parameter allows SETX to create or modify machine-level environment variables.

### Command Syntax

```cmd
setx VARIABLE_NAME value /M
```

### Example

```cmd
setx PROJECTDIR "C:\Projects" /M
```

Output:

```text
SUCCESS: Specified value was saved.
```

Administrative privileges are generally required to modify machine-level environment variables.

### SETX Storage Locations

| Command | Scope | Registry Location |
| --- | --- | --- |
| `setx VARIABLE value` | User | `HKEY_CURRENT_USER\Environment` |
| `setx VARIABLE value /M` | System | `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` |

---

## Modifying Environment Variables

Existing environment variables can be modified by assigning a new value to the same variable name.

---

## Modifying Temporary Variables

### Original Value

```cmd
set "DCIP=192.0.2.10"
```

### Updated Value

```cmd
set "DCIP=192.0.2.20"
```

### Validating the Change

```cmd
echo %DCIP%
```

Output:

```text
192.0.2.20
```

The modification takes effect immediately within the current CMD session.

---

## Modifying Persistent Variables

### Original Value

```cmd
setx DCIP 192.0.2.10
```

### Updated Value

```cmd
setx DCIP 192.0.2.20
```

Output:

```text
SUCCESS: Specified value was saved.
```

### Validating the Change

Open a new CMD session that receives the updated environment.

```cmd
echo %DCIP%
```

Output:

```text
192.0.2.20
```

The updated value replaces the previous persistent value.

---

## Removing Environment Variables

The method used to remove an environment variable depends on its scope.

| Scope | Removal Method |
| --- | --- |
| Process | Clear the variable using SET |
| User | Remove the corresponding persistent registry value |
| System | Remove the corresponding machine-level registry value with appropriate permissions |

---

## Removing Temporary Variables

A process environment variable can be removed by assigning an empty value using SET.

### Example

```cmd
set DCIP=
```

### Recommended Syntax

```cmd
set "DCIP="
```

### Verifying Removal

```cmd
set DCIP
```

Output:

```text
Environment variable DCIP not defined
```

Alternatively:

```cmd
echo %DCIP%
```

Output:

```text
%DCIP%
```

The variable is no longer defined within the current CMD session.

---

## Clearing Persistent Variables

The original course material demonstrates clearing a persistent variable using SETX.

```cmd
setx DCIP ""
```

However, SETX is not a dedicated environment variable deletion utility.

Depending on the environment, clearing a variable using SETX may leave an empty registry value rather than completely deleting the persistent variable.

To remove the persistent registry entry itself, use the Windows environment variable management interface or the appropriate registry command.

---

## Removing Persistent User Variables

The `reg delete` command can remove a specific environment variable from the current user's registry configuration.

### Example

```cmd
reg delete "HKCU\Environment" /v DCIP
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `reg delete` | Deletes a registry key or value |
| `HKCU\Environment` | Current user's environment configuration |
| `/v DCIP` | Specifies the individual registry value to delete |

The command normally requests confirmation before deleting the specified value.

### Verifying Removal

After starting a session with the refreshed environment:

```cmd
set DCIP
```

Expected output:

```text
Environment variable DCIP not defined
```

> **Warning:** Registry modifications can affect application and operating system functionality. Only modify variables that you created or are authorized to manage.

---

## Important Environment Variables

Windows provides numerous built-in environment variables that contain information about the operating system, user accounts, and application configurations.

| Variable | Description |
| --- | --- |
| `%PATH%` | Directories searched when locating executable programs |
| `%OS%` | Operating system family identifier |
| `%SYSTEMROOT%` | Windows installation directory |
| `%WINDIR%` | Windows directory |
| `%LOGONSERVER%` | Server associated with the current user's logon |
| `%USERPROFILE%` | Current user's profile directory |
| `%ProgramFiles%` | Default Program Files directory for the process environment |
| `%ProgramFiles(x86)%` | Default 32-bit Program Files directory on 64-bit Windows |
| `%USERNAME%` | Current username |
| `%USERDOMAIN%` | Domain or computer associated with the current user |
| `%COMPUTERNAME%` | Current computer name |
| `%TEMP%` | Temporary file directory |
| `%TMP%` | Temporary file directory |
| `%APPDATA%` | Current user's roaming application data directory |
| `%LOCALAPPDATA%` | Current user's local application data directory |
| `%PUBLIC%` | Public user profile directory |
| `%COMSPEC%` | Path to the command interpreter |
| `%PATHEXT%` | File extensions recognized during executable command searches |
| `%SYSTEMDRIVE%` | Drive containing the Windows installation |
| `%HOMEDRIVE%` | Drive associated with the user's home directory |
| `%HOMEPATH%` | Path associated with the user's home directory |
| `%NUMBER_OF_PROCESSORS%` | Number of logical processors reported to the environment |
| `%PROCESSOR_ARCHITECTURE%` | Processor architecture reported to the current process |

---

## PATH Environment Variable

The `%PATH%` environment variable contains a semicolon-separated list of directories used when searching for executable programs.

### Viewing PATH

```cmd
echo %PATH%
```

### Illustrative Output

```text
C:\Windows\System32;C:\Windows;C:\Windows\System32\Wbem
```

### PATH Structure

```text
PATH
│
├── C:\Windows\System32
├── C:\Windows
└── C:\Windows\System32\Wbem
```

When an executable is invoked without its full path, CMD can search directories listed within PATH.

### Example

```cmd
where calc.exe
```

Output:

```text
C:\Windows\System32\calc.exe
```

This connects directly to the previous section covering the WHERE command.

---

## Temporarily Modifying PATH

Additional directories can be appended to the current CMD session's PATH variable.

### Example

```cmd
set "PATH=%PATH%;C:\Tools"
```

### Verifying the Change

```cmd
echo %PATH%
```

The existing PATH value is preserved, and `C:\Tools` is appended.

### Execution Flow

```text
Existing PATH
      |
      v
Append C:\Tools
      |
      v
Updated Process PATH
```

This modification only affects the current process environment and processes that subsequently inherit it.

> **Warning:** Avoid unnecessarily modifying the persistent PATH variable. Incorrect changes can prevent applications and system utilities from functioning correctly.

---

## SETX Limitations

SETX has several limitations that should be considered before modifying persistent environment variables.

- Changes do not immediately affect the current CMD session.
- Existing processes may retain outdated environment values.
- References to other environment variables may be expanded when saved.
- SETX has a documented assignment limit of 1,024 characters.
- Values exceeding the supported length may be truncated.
- Incorrectly modifying PATH can remove important directory references.

These limitations are particularly important when working with large PATH values.

---

## SYSTEMROOT and WINDIR

The `%SYSTEMROOT%` and `%WINDIR%` variables normally identify the Windows installation directory.

### Examples

```cmd
echo %SYSTEMROOT%
```

```cmd
echo %WINDIR%
```

Typical output:

```text
C:\Windows
```

### Navigating to the Windows Directory

```cmd
cd /d "%SYSTEMROOT%"
```

### Common Directory Locations

```text
C:\Windows
│
├── System32
├── SysWOW64
├── Temp
├── Logs
└── WinSxS
```

These variables allow scripts to reference Windows directories without hardcoding the installation path.

---

## OS Environment Variable

The `%OS%` variable identifies the operating system family.

### Example

```cmd
echo %OS%
```

Typical output:

```text
Windows_NT
```

This variable does not provide the specific Windows edition or build number.

For more detailed operating system information, use:

```cmd
ver
```

Or:

```cmd
systeminfo
```

---

## LOGONSERVER Environment Variable

The `%LOGONSERVER%` variable identifies the server associated with the current user's logon.

### Example

```cmd
echo %LOGONSERVER%
```

Illustrative output:

```text
\\[REDACTED]
```

This information may provide insight into:

- Domain authentication.
- Local authentication.
- Active Directory environments.
- User logon configuration.

The value alone does not conclusively establish whether a computer is domain-joined.

---

## USERPROFILE Environment Variable

The `%USERPROFILE%` variable identifies the current user's profile directory.

### Example

```cmd
echo %USERPROFILE%
```

Output:

```text
C:\Users\htb
```

### Navigating to the User Profile

```cmd
cd /d "%USERPROFILE%"
```

### Navigating to Downloads

```cmd
cd /d "%USERPROFILE%\Downloads"
```

### Navigating to Documents

```cmd
cd /d "%USERPROFILE%\Documents"
```

### Searching the Current User's Directory

```cmd
where /R "%USERPROFILE%" *.txt
```

Using environment variables allows commands and scripts to work across different user accounts without requiring hardcoded usernames.

---

## Program Files Environment Variables

Windows uses environment variables to identify default application installation directories.

### Viewing Program Files

```cmd
echo %ProgramFiles%
```

Typical output from a native 64-bit process:

```text
C:\Program Files
```

### Viewing Program Files (x86)

```cmd
echo %ProgramFiles(x86)%
```

Typical output on 64-bit Windows:

```text
C:\Program Files (x86)
```

### Directory Comparison

| Variable | Typical Location | Purpose |
| --- | --- | --- |
| `%ProgramFiles%` | `C:\Program Files` | Default native application directory |
| `%ProgramFiles(x86)%` | `C:\Program Files (x86)` | Default 32-bit application directory on 64-bit Windows |
| `%ProgramW6432%` | `C:\Program Files` | Native 64-bit Program Files directory when available |

> **Note:** Environment variable values can differ depending on operating system architecture and whether the current process is 32-bit or 64-bit.

---

## Temporary Directory Variables

Windows applications frequently use temporary directories to store intermediate files.

### Viewing TEMP

```cmd
echo %TEMP%
```

### Viewing TMP

```cmd
echo %TMP%
```

Typical output:

```text
C:\Users\htb\AppData\Local\Temp
```

### Navigating to the Temporary Directory

```cmd
cd /d "%TEMP%"
```

### Viewing Directory Contents

```cmd
dir "%TEMP%"
```

Temporary directories may contain:

- Application temporary files
- Installation files
- Cached data
- Diagnostic information
- Temporary application output

---

## Application Data Variables

Windows provides environment variables for accessing application-specific user data.

### APPDATA

```cmd
echo %APPDATA%
```

Typical output:

```text
C:\Users\htb\AppData\Roaming
```

### LOCALAPPDATA

```cmd
echo %LOCALAPPDATA%
```

Typical output:

```text
C:\Users\htb\AppData\Local
```

### Comparison

| Variable | Purpose |
| --- | --- |
| `%APPDATA%` | Application data associated with the roaming user profile |
| `%LOCALAPPDATA%` | Application data associated with the local user profile |
| `%TEMP%` | Temporary application and user files |

### Directory Structure

```text
C:\Users\htb\AppData
│
├── Local
│   ├── Temp
│   ├── Application Data
│   └── Cached Data
│
├── LocalLow
│
└── Roaming
    └── Application Configuration
```

---

## CMD vs. PowerShell Environment Variables

Environment variable syntax differs between Command Prompt and PowerShell.

| Operation | CMD | PowerShell |
| --- | --- | --- |
| Display all variables | `set` | `Get-ChildItem Env:` |
| Display PATH | `echo %PATH%` | `$env:PATH` |
| Display username | `echo %USERNAME%` | `$env:USERNAME` |
| Display user profile | `echo %USERPROFILE%` | `$env:USERPROFILE` |
| Create temporary variable | `set "TEST=value"` | `$env:TEST = "value"` |
| Remove temporary variable | `set "TEST="` | `Remove-Item Env:TEST` |

### CMD Example

```cmd
echo %USERPROFILE%
```

### PowerShell Example

```powershell
$env:USERPROFILE
```

Both commands display the corresponding environment variable, but each uses syntax specific to its command-line interpreter.

---

## Security Considerations

Environment variables provide valuable information about a system and its configuration.

They are useful to system administrators, developers, penetration testers, and security analysts.

### Security Applications

| Information | Security Application |
| --- | --- |
| PATH | Reviewing executable search locations |
| USERPROFILE | Identifying user profile locations |
| USERNAME | Identifying the current user |
| USERDOMAIN | Reviewing user authentication context |
| LOGONSERVER | Investigating logon infrastructure |
| TEMP | Reviewing temporary file activity |
| APPDATA | Investigating application configurations |
| SYSTEMROOT | Identifying operating system locations |
| Custom Variables | Reviewing application and process configurations |

---

## Sensitive Information in Environment Variables

Environment variables may contain sensitive application configuration information.

Examples include:

- API keys
- Authentication tokens
- Database connection strings
- Application credentials
- Internal server addresses
- Service configuration values

Environment variables are not inherently encrypted or designed to function as a dedicated secrets management system.

Sensitive values may be exposed through:

- Process inspection
- Diagnostic output
- Application logging
- Child process inheritance
- Registry access
- Improperly protected scripts

### Defensive Best Practices

- Avoid storing plaintext credentials in persistent environment variables.
- Use dedicated secrets management solutions.
- Restrict administrative access.
- Review unexpected environment variable modifications.
- Protect sensitive application configurations.
- Audit machine-level environment variables.
- Review executable search paths.
- Redact sensitive information before publishing documentation.
- Avoid exposing complete environment dumps in public repositories.

---

## MITRE ATT&CK Mapping

Environment variable discovery and modification may be associated with different MITRE ATT&CK techniques depending on the purpose and context of the activity.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1082 | System Information Discovery | Reviewing operating system and system configuration variables |
| T1033 | System Owner/User Discovery | Reviewing username and user domain information |
| T1016 | System Network Configuration Discovery | Reviewing relevant network configuration information |
| T1574.007 | Path Interception by PATH Environment Variable | Unauthorized manipulation of executable search paths |
| T1112 | Modify Registry | Unauthorized modification of persistent registry values |

> **Note:** Viewing or modifying environment variables is not inherently malicious. Security analysts must evaluate the surrounding activity and operational context.

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `set` | Displays all current environment variables |
| `set VARIABLE` | Displays variables matching the specified name or prefix |
| `echo %VARIABLE%` | Displays an expanded variable value |
| `set "VARIABLE=value"` | Creates a temporary environment variable |
| `set "VARIABLE=newvalue"` | Modifies a temporary environment variable |
| `set "VARIABLE="` | Removes a temporary environment variable |
| `setx VARIABLE value` | Creates or modifies a persistent user variable |
| `setx VARIABLE value /M` | Creates or modifies a persistent system variable |
| `reg delete "HKCU\Environment" /v VARIABLE` | Removes a persistent user registry value |
| `echo %PATH%` | Displays executable search directories |
| `echo %OS%` | Displays the operating system family |
| `echo %SYSTEMROOT%` | Displays the Windows installation directory |
| `echo %WINDIR%` | Displays the Windows directory |
| `echo %USERNAME%` | Displays the current username |
| `echo %USERDOMAIN%` | Displays the current user's domain or computer context |
| `echo %USERPROFILE%` | Displays the current user's profile directory |
| `echo %LOGONSERVER%` | Displays logon server information |
| `echo %COMPUTERNAME%` | Displays the computer name |
| `echo %TEMP%` | Displays the temporary directory |
| `echo %APPDATA%` | Displays the roaming application data directory |
| `echo %LOCALAPPDATA%` | Displays the local application data directory |
| `set /?` | Displays SET documentation |
| `setx /?` | Displays SETX documentation |

---

## Key Takeaways

- Environment variables store reusable configuration values.
- Windows environment variable names are not case-sensitive.
- CMD references environment variables using `%VARIABLE%`.
- Environment variables can exist within System, User, and Process scopes.
- System and User environment variables are persistently stored in the registry.
- Process environment variables are stored in process memory.
- Child processes generally inherit their parent's environment.
- SET displays and modifies the current process environment.
- ECHO displays expanded environment variable values.
- SETX creates or modifies persistent environment variables.
- SETX does not immediately update the current CMD session.
- Administrative privileges are generally required to modify machine-level variables.
- Clearing a persistent variable is not necessarily equivalent to deleting its registry entry.
- PATH determines directories used during executable searches.
- Environment variables can simplify scripting and system navigation.
- Environment variables may contain sensitive configuration information.
- CMD and PowerShell use different environment variable syntax.
- Sensitive values should be redacted before publishing technical documentation.

---

## Official References

- [Microsoft - SET](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set_1)
- [Microsoft - SETX](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setx)
- [Microsoft - ECHO](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/echo)
- [Microsoft - REG DELETE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-delete)
- [Microsoft - Environment Variables](https://learn.microsoft.com/en-us/windows/win32/procthread/environment-variables)
- [Microsoft - PowerShell Environment Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables)
- [MITRE ATT&CK - System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK - System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
- [MITRE ATT&CK - Path Interception by PATH Environment Variable](https://attack.mitre.org/techniques/T1574/007/)
- [MITRE ATT&CK - Modify Registry](https://attack.mitre.org/techniques/T1112/)

**Source:** Hack The Box Academy — Introduction to Windows Command Line

---
Question 1
What variable scope allows for universal access?
- **Answer:** [REDACTED]
---
