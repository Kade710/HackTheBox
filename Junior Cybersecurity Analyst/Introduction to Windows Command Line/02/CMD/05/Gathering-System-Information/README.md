---

# Gathering System Information

Gathering system information, also known as **Host Enumeration**, is a fundamental skill for system administrators, penetration testers, and cybersecurity professionals.

Host enumeration involves collecting information about a system, its configuration, its users, and its surrounding network environment.

## Learning Objectives

- Understand the purpose of host enumeration.
- Identify different categories of system information.
- Gather operating system information.
- Identify network configurations and interfaces.
- Investigate user accounts and privileges.
- Identify local and domain groups.
- Discover shared network resources.
- Understand the defensive applications of host enumeration.
- Develop a structured enumeration methodology.

---

## Red Team vs. Blue Team

Host enumeration provides valuable information to both offensive and defensive cybersecurity professionals.

| Red Team | Blue Team |
| --- | --- |
| Identifies vulnerable systems | Identifies vulnerable configurations |
| Investigates user privileges | Audits user permissions |
| Identifies available network resources | Monitors network resources |
| Investigates potential attack surfaces | Reduces attack surfaces |
| Identifies missing security patches | Verifies patch compliance |
| Evaluates security controls | Strengthens security controls |
| Conducts authorized penetration testing | Detects and responds to threats |

Both teams benefit from understanding the environment in which they operate.

---

## Types of System Information

System information can be divided into four primary categories.

| Category | Description |
| --- | --- |
| General System Information | Operating system, hostname, configuration, build version, and installed patches |
| Networking Information | IP addresses, network interfaces, subnets, DNS servers, known hosts, and network resources |
| Basic Domain Information | Active Directory and domain membership information |
| User Information | User accounts, groups, privileges, environment variables, running tasks, scheduled tasks, and services |

### Information Hierarchy

```text
Host Enumeration
│
├── General System Information
│   ├── Hostname
│   ├── Operating System
│   ├── OS Version
│   ├── OS Build
│   └── Installed Hotfixes
│
├── Networking Information
│   ├── IP Addresses
│   ├── Network Interfaces
│   ├── Subnets
│   ├── DNS Servers
│   ├── Known Hosts
│   └── Network Resources
│
├── Basic Domain Information
│   ├── Domain Name
│   ├── Domain Membership
│   └── Active Directory
│
└── User Information
    ├── User Accounts
    ├── Groups
    ├── Privileges
    ├── Environment Variables
    ├── Running Tasks
    ├── Scheduled Tasks
    └── Services
```

---

## Why Is Host Enumeration Important?

Host enumeration provides situational awareness and helps establish a structured approach to investigating a system.

During enumeration, we should consider the following questions:

- What operating system is running?
- What security patches have been installed?
- What networks is the host connected to?
- What other systems communicate with the host?
- What user account are we currently operating under?
- What groups does the current user belong to?
- What privileges are available?
- What network resources are accessible?
- What tasks and services are running?
- Are there any security misconfigurations?

A fully patched operating system does not necessarily mean that the system is secure.

Security weaknesses can also result from:

- Improper user permissions
- Excessive privileges
- Misconfigured services
- Unprotected network shares
- Improper access controls
- Human configuration errors

Thorough enumeration helps identify these weaknesses.

---

## Gathering General System Information

Windows Command Prompt provides several built-in utilities for gathering information about the operating system.

| Command | Description |
| --- | --- |
| `systeminfo` | Displays comprehensive system information |
| `hostname` | Displays the computer's hostname |
| `ver` | Displays the Windows operating system version |

---

## SYSTEMINFO

The `systeminfo` command provides a comprehensive overview of the Windows operating system and host configuration.

### Command Syntax

```cmd
systeminfo
```

### Example

```cmd
C:\htb> systeminfo
```

### Abbreviated Example Output

```text
Host Name:                 [REDACTED]
OS Name:                   Microsoft Windows 10 Pro
OS Version:                10.0.19042 N/A Build 19042
OS Manufacturer:           Microsoft Corporation
OS Configuration:          Standalone Workstation
OS Build Type:             Multiprocessor Free

[SNIPPED]
```

### Information Available

- Hostname
- Operating system name
- Operating system version
- Operating system build
- System manufacturer
- System configuration
- Processor information
- Physical memory
- Virtual memory
- Domain membership
- Installed hotfixes
- Network adapters
- System boot time

### Security Applications

- Identifying outdated operating systems.
- Reviewing installed security patches.
- Investigating system configurations.
- Establishing a baseline during incident response.
- Identifying potential vulnerabilities during authorized assessments.

---

## HOSTNAME

The `hostname` command displays the name assigned to the computer.

### Example

```cmd
C:\htb> hostname
```

### Example Output

```text
[REDACTED]
```

### Common Uses

- Identifying the current host.
- Documenting systems during troubleshooting.
- Correlating systems with security alerts.
- Identifying devices within a network environment.

---

## VER

The `ver` command displays the current Windows operating system version number.

### Example

```cmd
C:\htb> ver
```

### Example Output

```text
Microsoft Windows [Version 10.0.19042.2006]
```

This provides a quick alternative to running the full `systeminfo` command when only the Windows version is needed.

---

## Gathering Network Information

Understanding a host's network configuration helps identify how it communicates with other systems.

Windows provides several built-in utilities for gathering network information.

| Command | Description |
| --- | --- |
| `ipconfig` | Displays basic TCP/IP configuration |
| `ipconfig /all` | Displays detailed TCP/IP configuration |
| `arp /a` | Displays entries within the ARP cache |

---

## IPCONFIG

The `ipconfig` utility displays the current TCP/IP configuration of network adapters installed on the system.

### Basic Usage

```cmd
C:\htb> ipconfig
```

### Abbreviated Example Output

```text
Windows IP Configuration

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : [REDACTED]
   Link-local IPv6 Address . . . . . : [REDACTED]
   IPv4 Address. . . . . . . . . . . : [REDACTED]
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : [REDACTED]

Ethernet adapter Ethernet 2:

   Connection-specific DNS Suffix  . : [REDACTED]
   Link-local IPv6 Address . . . . . : [REDACTED]
   IPv4 Address. . . . . . . . . . . : [REDACTED]
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : [REDACTED]
```

### Understanding the Output

| Field | Description |
| --- | --- |
| DNS Suffix | DNS suffix associated with the network connection |
| IPv6 Address | IPv6 address assigned to the interface |
| IPv4 Address | IPv4 address assigned to the interface |
| Subnet Mask | Identifies the network and host portions of an IPv4 address |
| Default Gateway | Gateway used to reach destinations outside the local network |

A system may contain multiple network interfaces connected to different networks.

---

## IPCONFIG /ALL

The `/all` parameter provides a more comprehensive view of the system's network configuration.

### Example

```cmd
ipconfig /all
```

### Additional Information Available

- Hostname
- DNS suffixes
- Physical addresses (MAC addresses)
- DHCP configuration
- DHCP servers
- DNS servers
- IPv4 addresses
- IPv6 addresses
- Subnet masks
- Default gateways
- DHCP lease information
- Network adapter descriptions

### Security Applications

- Identifying available network interfaces.
- Investigating network connectivity issues.
- Reviewing DNS configurations.
- Identifying unexpected network connections.
- Investigating unauthorized configuration changes.

---

## ARP

ARP stands for **Address Resolution Protocol**.

ARP is used to associate IPv4 addresses with hardware addresses on a local network.

The `arp` command allows us to inspect the system's ARP cache.

### Command Syntax

```cmd
arp /a
```

### Abbreviated Example Output

```text
Interface: [REDACTED] --- 0x17

Internet Address    Physical Address     Type
[REDACTED]          [REDACTED]           dynamic
[REDACTED]          [REDACTED]           dynamic
[REDACTED]          [REDACTED]           dynamic
[REDACTED]          ff-ff-ff-ff-ff-ff    static

Interface: [REDACTED] --- 0x1a

Internet Address    Physical Address     Type
[REDACTED]          [REDACTED]           dynamic
[REDACTED]          [REDACTED]           dynamic
[REDACTED]          [REDACTED]           dynamic
```

### Understanding ARP Entries

| Field | Description |
| --- | --- |
| Interface | Local network interface associated with the ARP table |
| Internet Address | IPv4 address associated with an entry |
| Physical Address | MAC address associated with an entry |
| Dynamic | Entry learned automatically |
| Static | Entry maintained without normal dynamic learning |

### Security Applications

- Identifying known neighboring devices.
- Investigating local network communication.
- Troubleshooting network connectivity.
- Investigating suspicious ARP entries.
- Supporting network mapping during authorized assessments.

> **Note:** The ARP cache does not represent a complete inventory of every device on a network.

---

## Gathering User Information

Understanding the current user account is an important part of system administration and security assessments.

Windows provides several commands for identifying user accounts, group memberships, and security privileges.

| Command | Description |
| --- | --- |
| `whoami` | Displays the current user |
| `whoami /user` | Displays the current user and SID |
| `whoami /priv` | Displays current user privileges |
| `whoami /groups` | Displays current group memberships |
| `whoami /all` | Displays comprehensive user security information |
| `net user` | Lists local user accounts |

---

## WHOAMI

The `whoami` command identifies the user account associated with the current command session.

### Example

```cmd
C:\htb> whoami
```

### Example Output

```text
[REDACTED]\htb-student
```

### Output Structure

```text
DOMAIN-OR-COMPUTER\USERNAME
```

For local accounts, the computer name is generally displayed instead of a domain name.

---

## Security Identifiers (SIDs)

Windows uses Security Identifiers, commonly referred to as SIDs, to identify security principals.

Security principals include:

- User accounts
- Computer accounts
- Security groups
- Other Windows security identities

### Viewing the Current User SID

```cmd
whoami /user
```

### Example Output

```text
USER INFORMATION
----------------

User Name                 SID
========================= =========================
[REDACTED]\htb-student    [REDACTED]
```

A SID provides a unique identifier that Windows uses when evaluating security permissions.

---

## Investigating User Privileges

The `/priv` parameter displays the security privileges assigned to the current user's access token.

### Example

```cmd
C:\htb> whoami /priv
```

### Example Output

```text
PRIVILEGES INFORMATION
----------------------

Privilege Name                 Description                      State
============================== ================================ ========
SeShutdownPrivilege            Shut down the system             Disabled
SeChangeNotifyPrivilege        Bypass traverse checking          Enabled
SeUndockPrivilege              Remove computer from docking     Disabled
SeIncreaseWorkingSetPrivilege  Increase a process working set   Disabled
SeTimeZonePrivilege            Change the time zone             Disabled
```

### Understanding Windows Privileges

| Privilege | Description |
| --- | --- |
| `SeShutdownPrivilege` | Allows system shutdown |
| `SeChangeNotifyPrivilege` | Allows bypassing traverse checking |
| `SeUndockPrivilege` | Allows removal from a docking station |
| `SeIncreaseWorkingSetPrivilege` | Allows increasing a process working set |
| `SeTimeZonePrivilege` | Allows modification of the system time zone |

### Privilege States

| State | Description |
| --- | --- |
| Enabled | The privilege is currently enabled within the access token |
| Disabled | The privilege exists within the access token but is not currently enabled |

> **Note:** A disabled privilege is not necessarily unavailable. Whether it can be enabled depends on the access token and applicable security restrictions.

### Security Applications

- Reviewing assigned user privileges.
- Identifying excessive permissions.
- Investigating privilege-related security alerts.
- Auditing least-privilege configurations.
- Identifying security misconfigurations.

---

## Investigating Group Memberships

The `/groups` parameter displays security groups associated with the current user's access token.

### Example

```cmd
C:\htb> whoami /groups
```

### Abbreviated Example Output

```text
GROUP INFORMATION
-----------------

Group Name                         SID
================================== =================
Everyone                           S-1-1-0
BUILTIN\Users                      S-1-5-32-545
BUILTIN\Performance Log Users      S-1-5-32-559
NT AUTHORITY\INTERACTIVE           S-1-5-4
CONSOLE LOGON                      S-1-2-1
NT AUTHORITY\Authenticated Users   S-1-5-11
NT AUTHORITY\This Organization     S-1-5-15
NT AUTHORITY\Local account         S-1-5-113
LOCAL                              S-1-2-0
NT AUTHORITY\NTLM Authentication  S-1-5-64-10
Mandatory Label\Medium Mandatory Level
                                   S-1-16-8192
```

### Common Windows Groups

| Group | Description |
| --- | --- |
| Everyone | Broad security group representing users |
| BUILTIN\Users | Standard local users |
| BUILTIN\Administrators | Local administrative users |
| Authenticated Users | Successfully authenticated security principals |
| INTERACTIVE | Users associated with interactive logon sessions |
| Performance Log Users | Users authorized to perform certain performance logging tasks |

Group memberships can provide users with additional permissions and access to system resources.

---

## Windows Integrity Levels

Windows uses integrity levels as part of its Mandatory Integrity Control security mechanism.

| Integrity Level | General Description |
| --- | --- |
| Low | Restricted execution environments |
| Medium | Typical standard user processes |
| High | Elevated administrative processes |
| System | Operating system-level processes |

The previous example contains the following entry:

```text
Mandatory Label\Medium Mandatory Level
S-1-16-8192
```

This indicates that the current access token has a medium integrity level.

---

## WHOAMI /ALL

The `/all` parameter combines multiple categories of user security information into a single command.

### Example

```cmd
whoami /all
```

### Information Provided

- Current username
- User SID
- Group memberships
- Group attributes
- Security privileges
- Privilege states
- Integrity level

### WHOAMI Parameter Reference

| Parameter | Description |
| --- | --- |
| `/user` | Displays user information and SID |
| `/groups` | Displays group memberships |
| `/priv` | Displays security privileges |
| `/all` | Displays comprehensive security information |
| `/?` | Displays command documentation |

---

## Investigating Other User Accounts

Windows provides the `net user` command for viewing and managing user accounts.

---

## NET USER

The `net user` command displays local user accounts and information about individual users.

### Listing User Accounts

```cmd
C:\htb> net user
```

### Example Output

```text
User accounts for \\[REDACTED]

-------------------------------------------------
Administrator
DefaultAccount
Guest
htb-student
WDAGUtilityAccount

The command completed successfully.
```

### Viewing a Specific User

```cmd
net user htb-student
```

### Information Available

- Username
- Account status
- Account expiration
- Password information
- Last logon
- Local group memberships
- Global group memberships
- User comments

### Common Windows Accounts

| Account | Description |
| --- | --- |
| Administrator | Built-in administrative account |
| DefaultAccount | Windows-managed system account |
| Guest | Built-in guest account |
| WDAGUtilityAccount | Account associated with Windows Defender Application Guard |
| htb-student | User account provided within the training environment |

### Security Applications

- Auditing existing user accounts.
- Identifying unexpected accounts.
- Reviewing account configurations.
- Investigating unauthorized account creation.
- Reviewing administrative access.

---

## Investigating Groups

Windows provides two primary NET commands for investigating groups:

- `net group`
- `net localgroup`

---

## NET GROUP

The `net group` command displays and manages global groups within a Windows domain.

### Example

```cmd
C:\htb> net group
```

### Example Output on a Workstation

```text
This command can be used only on a Windows Domain Controller.

More help is available by typing NET HELPMSG 3515.
```

When operating from an appropriately connected domain member, the `/domain` parameter can be used to query domain groups.

```cmd
net group /domain
```

---

## NET LOCALGROUP

The `net localgroup` command displays and manages local security groups.

### Example

```cmd
C:\htb> net localgroup
```

### Example Output

```text
Aliases for \\[REDACTED]

-------------------------------------------------
*__vmware__
*Access Control Assistance Operators
*Administrators
*Backup Operators
*Cryptographic Operators
*Device Owners
*Distributed COM Users
*Event Log Readers
*Guests
*Hyper-V Administrators
*IIS_IUSRS
*Network Configuration Operators
*Performance Log Users
*Performance Monitor Users
*Power Users
*Remote Desktop Users
*Remote Management Users
*Replicator
*System Managed Accounts Group
*Users

The command completed successfully.
```

### Viewing Members of a Specific Group

```cmd
net localgroup Administrators
```

### Common Local Groups

| Group | Description |
| --- | --- |
| Administrators | Users with local administrative permissions |
| Backup Operators | Users with designated backup and restore capabilities |
| Event Log Readers | Users permitted to read certain Windows event logs |
| Guests | Users assigned restricted guest access |
| Hyper-V Administrators | Users with Hyper-V administrative access |
| Remote Desktop Users | Users permitted to use Remote Desktop, subject to policy |
| Remote Management Users | Users permitted to use supported remote management functionality |
| Network Configuration Operators | Users with certain network configuration permissions |
| Users | Standard local users |

### NET GROUP vs. NET LOCALGROUP

| Command | Scope |
| --- | --- |
| `net group` | Global groups on a domain controller |
| `net group /domain` | Global groups within the current domain |
| `net localgroup` | Local security groups |
| `net localgroup Administrators` | Members of the local Administrators group |

---

## Exploring Network Resources

Windows environments frequently utilize shared network resources to provide centralized access to files, printers, and other services.

Common reasons for using network shares include:

- Centralized file storage
- Departmental collaboration
- Document management
- File backups
- Resource sharing
- Administrative management

Windows provides several built-in commands for investigating these resources.

---

## NET SHARE

The `net share` command displays resources shared by the local computer.

### Example

```cmd
C:\htb> net share
```

### Example Output

```text
Share name   Resource                Remark
------------------------------------------------------
C$           C:\                     Default share
IPC$                                 Remote IPC
ADMIN$       C:\Windows              Remote Admin
Records      D:\Important-Files      Records storage

The command completed successfully.
```

### Common Windows Shares

| Share | Description |
| --- | --- |
| `C$` | Administrative share for the C: drive |
| `ADMIN$` | Administrative share associated with the Windows directory |
| `IPC$` | Interprocess communication share |
| `Records` | Example manually configured file share |

### Investigating Network Shares

When reviewing shared resources, consider the following:

- What is the purpose of the share?
- Who is authorized to access it?
- What read permissions are assigned?
- What write permissions are assigned?
- Does it contain sensitive information?
- Are permissions configured appropriately?
- Is access being monitored?

> **Note:** A share appearing in the output does not automatically mean that the current user has permission to access its contents.

---

## NET VIEW

The `net view` command displays available computers or shared resources, depending on the parameters provided.

### Basic Usage

```cmd
net view
```

### Viewing Resources on a Specific Computer

```cmd
net view \\COMPUTERNAME
```

### Viewing Available Domains

```cmd
net view /domain
```

### Common Uses

- Identifying available network computers.
- Investigating shared network resources.
- Troubleshooting resource accessibility.
- Supporting network administration.
- Reviewing available resources during authorized security assessments.

> **Note:** Results depend on network discovery, SMB configuration, connectivity, permissions, and the Windows environment.

---

## Host Enumeration Methodology

A structured enumeration methodology helps organize information and avoid overlooking important system details.

### General Enumeration Workflow

```text
Host Enumeration
        |
        v
Identify the Host
        |
        v
Identify Operating System
        |
        v
Review Network Configuration
        |
        v
Identify Current User
        |
        v
Review User Privileges
        |
        v
Review Group Memberships
        |
        v
Investigate Other Accounts
        |
        v
Investigate Network Resources
        |
        v
Document and Analyze Findings
```

### Stage 1 - General System Information

```cmd
systeminfo
hostname
ver
```

### Stage 2 - Networking Information

```cmd
ipconfig
ipconfig /all
arp /a
```

### Stage 3 - Current User Information

```cmd
whoami
whoami /user
whoami /priv
whoami /groups
whoami /all
```

### Stage 4 - Local Accounts and Groups

```cmd
net user
net localgroup
net localgroup Administrators
```

### Stage 5 - Network Resources

```cmd
net share
net view
```

### Stage 6 - Documentation

- Record relevant findings.
- Identify unusual configurations.
- Document potential security weaknesses.
- Verify findings before drawing conclusions.
- Prioritize findings based on risk.
- Protect sensitive information collected during enumeration.

---

## Defensive Security Considerations

Host enumeration is a legitimate administrative activity. However, unexpected enumeration activity can also indicate that an unauthorized individual is investigating a system.

Security teams should consider the context in which commands are executed.

### Potential Indicators of Suspicious Activity

- Unexpected Command Prompt execution.
- Unusual execution of `net` commands.
- Repeated user and group enumeration.
- Unexpected privilege enumeration.
- Unusual network resource discovery.
- Enumeration performed by unexpected user accounts.
- Multiple discovery commands executed within a short period.

Individual commands are not necessarily evidence of malicious activity.

Security analysts should correlate command execution with other available evidence.

---

## Security Monitoring Technologies

| Technology | Description |
| --- | --- |
| EDR | Endpoint Detection and Response |
| NIDS | Network Intrusion Detection System |
| SIEM | Security Information and Event Management |
| Windows Event Logs | Native Windows event recording |
| Sysmon | System Monitor providing additional system activity telemetry |

These technologies can help security teams identify, investigate, and respond to suspicious activity.

### Defensive Best Practices

- Enable appropriate process creation logging.
- Monitor unusual command-line activity.
- Review account and group membership changes.
- Monitor access to sensitive network shares.
- Maintain operating system security patches.
- Enforce the principle of least privilege.
- Establish normal user activity baselines.
- Investigate unusual enumeration patterns.
- Correlate endpoint and network security events.

---

## MITRE ATT&CK Mapping

Several commands covered within this section are associated with the Discovery tactic of the MITRE ATT&CK framework.

| Technique ID | Technique | Relevant Commands |
| --- | --- | --- |
| T1082 | System Information Discovery | `systeminfo`, `hostname`, `ver` |
| T1016 | System Network Configuration Discovery | `ipconfig`, `arp` |
| T1033 | System Owner/User Discovery | `whoami` |
| T1087.001 | Account Discovery: Local Account | `net user` |
| T1069.001 | Permission Groups Discovery: Local Groups | `net localgroup`, `whoami /groups` |
| T1069.002 | Permission Groups Discovery: Domain Groups | `net group /domain` |
| T1135 | Network Share Discovery | `net share`, `net view` |
| T1018 | Remote System Discovery | `net view` |

> **Note:** MITRE ATT&CK classifications describe behaviors that adversaries may perform. These commands also have legitimate administrative and troubleshooting applications.

---

## Command Reference Cheat Sheet

| Command | Primary Function |
| --- | --- |
| `systeminfo` | Comprehensive system information |
| `hostname` | Computer name |
| `ver` | Windows version |
| `ipconfig` | Basic network configuration |
| `ipconfig /all` | Detailed network configuration |
| `arp /a` | ARP cache entries |
| `whoami` | Current user identity |
| `whoami /user` | Current user and SID |
| `whoami /priv` | Current user privileges |
| `whoami /groups` | Current group memberships |
| `whoami /all` | Comprehensive user security information |
| `net user` | Local user accounts |
| `net user USERNAME` | Specific user account information |
| `net group` | Domain global groups on a domain controller |
| `net group /domain` | Current domain global groups |
| `net localgroup` | Local security groups |
| `net localgroup Administrators` | Local administrator group membership |
| `net share` | Locally shared resources |
| `net view` | Available network computers |
| `net view \\COMPUTERNAME` | Shared resources on a specified computer |
| `net view /domain` | Available domains |

---

## Key Takeaways

- Host enumeration establishes situational awareness.
- Enumeration benefits both red team and blue team professionals.
- `systeminfo` provides comprehensive system information.
- `hostname` identifies the current computer.
- `ver` identifies the Windows operating system version.
- `ipconfig` provides network configuration information.
- `arp /a` displays known IPv4-to-MAC address mappings.
- `whoami` identifies the current user.
- `whoami /priv` displays user privileges.
- `whoami /groups` displays group memberships.
- `net user` identifies local user accounts.
- `net localgroup` identifies local security groups.
- `net group /domain` identifies domain global groups.
- `net share` identifies locally shared resources.
- `net view` assists with network resource discovery.
- Thorough enumeration can identify security misconfigurations.
- Enumeration activity should be evaluated within its operational context.
- All penetration testing must be conducted within authorized environments.

---

## Official References

- [Microsoft - SYSTEMINFO](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/systeminfo)
- [Microsoft - HOSTNAME](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/hostname)
- [Microsoft - VER](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ver)
- [Microsoft - IPCONFIG](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Microsoft - ARP](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/arp)
- [Microsoft - WHOAMI](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Microsoft - NET USER](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-user)
- [Microsoft - Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK - Discovery](https://attack.mitre.org/tactics/TA0007/)
- [Common Vulnerabilities and Exposures](https://www.cve.org/)
- [Exploit Database](https://www.exploit-db.com/)

**Source:** Hack The Box Academy — Introduction to Windows Command Line

---

Question 1
What command will output verbose system information such as OS configuration, security info, hardware info, and more?
systeminfo
- **Answer:** [REDACTED]

Question 2
Access the target host and run the 'hostname' command. What is the hostname?
- **Answer:** [REDACTED]

---
