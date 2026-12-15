# Command Prompt Basics

The first step toward developing our command-line skills is to dive into `cmd.exe` (the Command Prompt application).

In this section, we will cover:

- What `cmd.exe` is
- How to access Command Prompt
- Local and remote access
- Basic command-line usage
- Command Prompt structure
- Windows Recovery Mode

---

## CMD.exe

The Command Prompt, also known as [cmd.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd) or CMD, is the traditional command-line interpreter for the Windows operating system.

Originally based on the `COMMAND.COM` interpreter in DOS, Command Prompt is available across nearly all modern Windows operating systems.

It allows users to input commands that are interpreted and executed by the operating system.

### Common Uses

- Changing user passwords
- Checking network interface status
- Managing files and directories
- Executing scripts
- Performing system administration
- Troubleshooting operating system issues
- Automating routine tasks

### Advantages

- Generally requires fewer system resources than graphical applications.
- Provides direct access to operating system functionality.
- Allows administrators to perform tasks without a graphical user interface.
- Supports legacy Windows commands and applications.
- Provides an alternative when PowerShell is unavailable.

While often overshadowed by its counterpart, [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.2), knowledge of `cmd.exe` and its commands continues to be valuable.

### Quick Story

During penetration testing engagements, assessors may encounter hosts where PowerShell is restricted or made inaccessible through application control solutions such as AppLocker.

Command Prompt may remain available in these environments, demonstrating the importance of understanding legacy Windows tools and properly configuring application control policies.

Modern operating systems still contain legacy software. Administrators and security assessors must understand these tools, their capabilities, and their associated security risks.

---

## Accessing CMD

Before learning the basic usage of Command Prompt, we must answer one fundamental question:

**How do we access the Command Prompt?**

There are multiple ways to access Command Prompt on a Windows system.

The method used depends on:

- Personal preference
- Available resources
- Physical access
- Network connectivity
- System permissions
- Security restrictions

---

## Local Access vs. Remote Access

### Scenario

We are the system administrator at our company.

As part of our daily duties, we must access machines located within:

- The company's main headquarters
- Branch offices
- Other geographical regions

Our responsibilities include:

- Performing general maintenance
- Troubleshooting technical issues
- Assisting users
- Maintaining company systems

When determining how to access a user's machine, we should consider the following questions:

- Is the user located in the same region?
- Is the user located in the same building?
- Is the user's office within reasonable walking distance?
- Is the user actively connected to their machine?
- Is remote access available?

Computer access can generally be categorized into two main categories:

1. Local access
2. Remote access

---

## Local Access

Local access refers to having direct physical access to a machine or direct console access to a virtual machine (VM).

This level of access does not require the machine to be connected to a network.

Local access can be performed using connected peripherals, including:

- Monitor
- Keyboard
- Mouse

### Methods of Accessing Command Prompt

#### Method 1: Windows Run Prompt

1. Press `Windows + R`.
2. Type `cmd`.
3. Press `Enter`.

#### Method 2: Direct Executable Access

Navigate to the following executable:

```text
C:\Windows\System32\cmd.exe
```

Execute `cmd.exe` to open Command Prompt.

### cmd.exe Initial Access

```cmd
Microsoft Windows [Version 10.0.19044.2006]
(c) Microsoft Corporation. All rights reserved.

C:\Users\htb>
```

Once Command Prompt is open, we can perform actions such as:

- Running commands
- Executing scripts
- Navigating directories
- Performing administrative tasks

---

## Remote Access

Remote access refers to accessing a machine over a network without requiring direct physical access.

### Remote Access Requirements

- Network connectivity
- A valid route to the target machine
- An available remote access service
- Valid authentication credentials
- Appropriate permissions

### Remote Access Tools and Protocols

| Tool or Protocol | Description |
| --- | --- |
| Telnet | Unencrypted remote command-line access; insecure and not recommended |
| SSH | Secure Shell; encrypted remote command-line access |
| PsExec | Remote process execution and Windows administration |
| WinRM | Windows Remote Management |
| RDP | Remote Desktop Protocol; graphical remote access |

### Advantages of Remote Access

- Reduces the need for physical access.
- Allows administrators to manage multiple systems.
- Enables troubleshooting across different locations.
- Improves administrative efficiency.
- Supports centralized system management.

### Security Risks

Improperly configured remote access services can introduce security threats into a network.

Potential risks include:

- Unauthorized remote access
- Compromised credentials
- Misconfigured remote access services
- Unauthorized command execution
- Lateral movement within a network
- Exposure of sensitive information

### Security Best Practices

- Use encrypted remote access protocols.
- Enforce strong authentication.
- Restrict remote access permissions.
- Monitor remote access activity.
- Disable unnecessary remote access services.
- Maintain updated systems and applications.
- Follow the principle of least privilege.

Administrators must maintain a proper balance between availability, confidentiality, and integrity to ensure a strong security posture.

---

## Basic Usage

The appearance and navigation of Command Prompt have remained mostly unchanged over the years.

Navigating the Windows file system is similar to walking down a hallway filled with doors.

- Each hallway represents a directory.
- Each door represents a file or another directory.
- Commands allow us to inspect and navigate the file system.

### Using the dir Command

The `dir` command displays the files and directories within the current working directory.

### Command Syntax

```cmd
dir
```

### CMD Prompt Example

```cmd
C:\Users\htb\Desktop> dir

 Volume in drive C has no label.
 Volume Serial Number is DAE9-5896

 Directory of C:\Users\htb\Desktop

06/11/2021  11:59 PM    <DIR>          .
06/11/2021  11:59 PM    <DIR>          ..
06/11/2021  11:57 PM                 0 file1.txt
06/11/2021  11:57 PM                 0 file2.txt
06/11/2021  11:57 PM                 0 file3.txt
04/13/2021  11:24 AM             2,391 Microsoft Teams.lnk
06/11/2021  11:57 PM                 0 super-secret-sauce.txt
06/11/2021  11:59 PM                 0 write-secrets.ps1
               6 File(s)          2,391 bytes
               2 Dir(s)  35,102,117,888 bytes free
```

### Command Prompt Structure

| Component | Example | Description |
| --- | --- | --- |
| Current working directory | `C:\Users\htb\Desktop` | Current location within the file system |
| Command | `dir` | Instruction issued to the command interpreter |
| Command output | Directory listing | Results returned by the operating system |

### Directory Listing Components

| Component | Description |
| --- | --- |
| Volume | Identifies the storage volume |
| Volume Serial Number | Identifier assigned to the volume |
| Directory | Current directory being displayed |
| Date | Date the file or directory was last modified |
| Time | Time the file or directory was last modified |
| `<DIR>` | Indicates a directory |
| `.` | Represents the current directory |
| `..` | Represents the parent directory |
| File Size | Size of the file in bytes |
| File Name | Name of the file or directory |
| File(s) | Total number of files displayed |
| Dir(s) | Total number of directories displayed |
| Bytes Free | Available storage space on the volume |

### Request-Response Model

Command Prompt operates using a basic request-response model.

1. The user enters a command.
2. The command interpreter processes the command.
3. The operating system performs the requested action.
4. The results are returned to the user.

In this example, we requested a directory listing of the current working directory, and the system responded with the appropriate output.

---

## Case Study: Windows Recovery

Windows Recovery Mode provides troubleshooting capabilities when technical issues prevent normal use of a machine.

### Common Uses

- Operating system troubleshooting
- Startup repair
- File system recovery
- System restoration
- Resolving boot failures
- Command-line-based maintenance

Booting from Windows installation media provides access to recovery options, including Command Prompt.

### Demonstration

[Accessing the Command Prompt via Recovery Mode](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/167/RecoveryMode.gif)

### Security Implications

Windows Recovery Mode can introduce security risks when physical access and storage devices are not properly secured.

The module demonstrates a legacy Windows 7 authentication bypass involving the Windows Sticky Keys accessibility executable.

### Associated Windows Executables

| Executable | Description |
| --- | --- |
| `cmd.exe` | Windows Command Prompt |
| `sethc.exe` | Windows Sticky Keys accessibility application |

### Windows SYSTEM Account

```text
NT AUTHORITY\SYSTEM
```

The SYSTEM account is a highly privileged built-in Windows account used by the operating system and its services.

### Potential Security Risks

- Unauthorized file system modifications
- Authentication bypass
- Privilege escalation
- System file tampering
- Unauthorized access to sensitive information

### Mitigation Techniques

- Enable BitLocker drive encryption.
- Restrict unauthorized physical access.
- Secure BIOS and UEFI configurations.
- Enable Secure Boot.
- Restrict unauthorized external boot devices.
- Monitor system file integrity.
- Maintain supported and updated operating systems.

---

## Key Takeaways

- `cmd.exe` is the traditional Windows command-line interpreter.
- Command Prompt can be accessed locally or remotely.
- The default executable location is `C:\Windows\System32\cmd.exe`.
- Remote access requires network connectivity and appropriate permissions.
- The `dir` command displays files and directories.
- Command Prompt operates using a request-response model.
- Windows Recovery Mode provides troubleshooting capabilities.
- Physical security and disk encryption are important for preventing unauthorized offline system modifications.

---

## Official References

- [Microsoft - Windows Command Prompt](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd)
- [Microsoft - PowerShell Overview](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.2)

**Source:** Hack The Box Academy — Introduction to Windows Command Line

---
Question 1
In what directory can the cmd executable be found? (just the folder name as answer)
- **Username:** htb-student
- **Password:** [REDACTED]
- **IP Address:** [REDACTED]
- **Answer:** [REDACTED]
---
