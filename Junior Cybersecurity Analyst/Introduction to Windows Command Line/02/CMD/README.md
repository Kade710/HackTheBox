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


---

---

# Getting Help

In the previous section, we were introduced to the general concepts of Command Prompt and how to access it.

This section expands upon those concepts by introducing the built-in `help` functionality, example commands, command output, and additional resources.

## Learning Objectives

- Understand how to utilize the Command Prompt help utility.
- Understand why the help utility is essential.
- Identify additional external resources for assistance.
- Learn useful Command Prompt tips and tricks.
- Understand how to access and manage command history.
- Learn how to interrupt running processes.

---

## How to Get Help

When first accessing Command Prompt, several questions may arise:

- What commands do I have access to?
- How do I use these commands?
- What parameters are available?
- What is the correct command syntax?

Command Prompt provides a built-in `help` utility that allows users to retrieve information about available commands.

### Default Help Usage

```cmd
help
```

### Example Output

```cmd
C:\htb> help

For more information on a specific command, type HELP command-name

ASSOC          Displays or modifies file extension associations.
ATTRIB         Displays or changes file attributes.
BREAK          Sets or clears extended CTRL+C checking.
BCDEDIT        Sets properties in boot database to control boot loading.
CACLS          Displays or modifies access control lists (ACLs) of files.
CALL           Calls one batch program from another.
CD             Displays the name of or changes the current directory.
CHCP           Displays or sets the active code page number.
CHDIR          Displays the name of or changes the current directory.
CHKDSK         Checks a disk and displays a status report.

<snip>
```

The `help` utility provides:

- A list of supported Windows commands.
- A brief description of each command.
- Information about available functionality.
- Assistance with identifying commands appropriate for specific tasks.

---

## Getting Help with Specific Commands

To retrieve detailed information about a specific command, use the following syntax:

```cmd
help <command-name>
```

### Example

```cmd
help time
```

### Example Output

```cmd
C:\htb> help time

Displays or sets the system time.

TIME [/T | time]

Type TIME with no parameters to display the current time setting and a prompt
for a new one. Press ENTER to keep the same time.

If Command Extensions are enabled, the TIME command supports
the /T switch which tells the command to just output the
current time, without prompting for a new time.
```

### Command Breakdown

| Command | Description |
| --- | --- |
| `time` | Displays the current system time and prompts for a new time |
| `time /T` | Displays the current system time without prompting for changes |
| `help time` | Displays documentation for the `time` command |

---

## Alternative Help Methods

Not every command available within Windows is supported directly by the `help` utility.

### Example

```cmd
help ipconfig
```

### Example Output

```cmd
C:\htb> help ipconfig

This command is not supported by the help utility. Try "ipconfig /?".
```

When a command is not supported by the help utility, we can often use the `/?` parameter.

### Alternative Syntax

```cmd
<command-name> /?
```

### Example

```cmd
ipconfig /?
```

This provides information such as:

- Command syntax
- Available parameters
- Supported options
- Command functionality

### Help Command Reference

| Command | Description |
| --- | --- |
| `help` | Displays supported commands |
| `help <command>` | Displays information about a specific supported command |
| `<command> /?` | Displays command-specific help for commands supporting this parameter |

---

## Why Do We Need the Help Utility?

The `help` utility serves as an offline reference manual for CMD and DOS-compatible Windows commands.

It provides functionality similar to the `man` pages found on Linux-based operating systems.

### Advantages

- Does not require Internet access.
- Provides immediate access to command documentation.
- Helps identify command syntax.
- Reduces the need to memorize every command and parameter.
- Supports troubleshooting in restricted environments.
- Improves administrative efficiency.

### Scenario: GreenHorn

Imagine that we are tasked with assisting in an authorized internal penetration testing engagement for a company named `GreenHorn`.

During the engagement, we are provided access to a Command Prompt session within the internal network.

The following restrictions apply:

- External devices are unavailable.
- Outbound network traffic is blocked by the firewall.
- Internet access is unavailable.
- System enumeration must be performed using available resources.

During enumeration, we may encounter a situation where we cannot remember the syntax or parameters of a particular command.

Without Internet access, the built-in help utility becomes an essential resource.

### Importance in Cybersecurity

Security practitioners may encounter environments where network access is:

- Limited
- Restricted
- Monitored
- Completely unavailable

Understanding how to retrieve command documentation locally allows administrators and penetration testers to continue performing authorized tasks without relying on external resources.

---

## Where Can You Find Additional Help?

When Internet access is available, additional online resources can provide detailed information about Windows commands.

### Microsoft Documentation

[Microsoft Windows Command Reference](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)

Provides:

- Windows command documentation
- Command syntax
- Parameter descriptions
- Usage information

### SS64

[SS64 Windows CMD Reference](https://ss64.com/nt/)

Provides command-line references for:

- Windows Command Prompt
- PowerShell
- Bash
- Other command-line environments

### Linux Fundamentals

[Hack The Box Academy - Linux Fundamentals](https://academy.hackthebox.com/module/18/section/67)

Provides additional context regarding Linux command-line documentation and manual pages.

---

## Basic Tips & Tricks

Command Prompt includes several useful features that improve productivity and command-line efficiency.

These include:

- Clearing the terminal screen.
- Viewing command history.
- Reusing previously executed commands.
- Saving command history.
- Interrupting running processes.

---

## Clearing the Screen

During a Command Prompt session, command output can accumulate and make the terminal difficult to read.

The `cls` command clears the terminal screen and provides a clean working environment.

### Command Syntax

```cmd
cls
```

### Benefits

- Removes previous output from the visible terminal.
- Improves readability.
- Reduces visual clutter.
- Makes new command output easier to identify.

> **Note:** Clearing the terminal screen does not delete the current session's command history.

### Demonstration

[Clearing the Command Prompt Screen](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/167/clear_screen.gif)

---

## Command History

Command Prompt maintains a history of previously executed commands during the current active session.

Command history allows users to:

- View previously executed commands.
- Reuse commands without retyping them.
- Modify previous commands.
- Retrieve commands after clearing the screen.
- Save command history for future reference.

### Viewing Command History

The `doskey` utility allows users to interact with previously executed commands.

### Command Syntax

```cmd
doskey /history
```

### Example Output

```cmd
C:\htb> doskey /history

systeminfo
ipconfig /all
cls
ipconfig /all
systeminfo
cls
history
help
doskey /history
ping 8.8.8.8
doskey /history
```

The output displays commands previously executed within the current session.

---

## Useful Keys & Commands for Terminal History

| Key or Command | Description |
| --- | --- |
| `doskey /history` | Displays the current session's command history |
| `Page Up` | Retrieves the first command in the session history |
| `Page Down` | Retrieves the last command in the session history |
| `↑` (Up Arrow) | Navigates backward through command history |
| `↓` (Down Arrow) | Navigates forward through command history |
| `→` (Right Arrow) | Copies characters from the previous command when applicable |
| `←` (Left Arrow) | Moves the cursor to the left |
| `F3` | Retypes the previous command |
| `F5` | Cycles through previously executed commands |
| `F7` | Opens an interactive list of previous commands |
| `F9` | Retrieves a command based on its history entry number |

> **Note:** Function keys `F1` through `F9` provide additional functionality when interacting with Command Prompt history. Some keyboard shortcuts may behave differently during remote sessions.

---

## Saving Command History

Unlike Bash and some other command-line shells, Command Prompt does not maintain persistent command history across sessions by default.

Once the Command Prompt instance is closed, its command history is generally lost.

We can preserve our command history by redirecting the output of `doskey` into a text file.

### Command Syntax

```cmd
doskey /history > command-history.txt
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `doskey` | Windows command history utility |
| `/history` | Displays previously executed commands |
| `>` | Redirects command output to a file |
| `command-history.txt` | Destination file containing the command history |

### Benefits

- Preserves commands for future reference.
- Supports technical documentation.
- Assists with troubleshooting.
- Provides a record of commands executed during lab exercises.
- Allows previous commands to be reviewed after the session ends.

> **Security Note:** Review command history for passwords, credentials, tokens, and other sensitive information before uploading it to a public repository.

---

## Exiting a Running Process

There may be situations where a running command or process needs to be interrupted.

Common reasons include:

- A process becomes unresponsive.
- The required information has already been collected.
- A command is taking longer than expected.
- A command was executed unintentionally.
- The process no longer needs to continue.

To interrupt a running command, use the following keyboard combination:

```text
Ctrl + C
```

### Example

```cmd
C:\htb> ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=22ms TTL=114
Reply from 8.8.8.8: bytes=32 time=25ms TTL=114

Ping statistics for 8.8.8.8:
    Packets: Sent = 2, Received = 2, Lost = 0 (0% loss),

Approximate round trip times in milli-seconds:
    Minimum = 22ms, Maximum = 25ms, Average = 23ms

Control-C
^C
```

### Important Considerations

Interrupting a running process may result in:

- Incomplete command execution.
- Incomplete output.
- Interrupted file operations.
- Unexpected application behavior.
- Loss of unsaved information.

Always consider the purpose of the running process before interrupting it.

---

## Command Reference

| Command | Description |
| --- | --- |
| `help` | Displays supported Windows commands |
| `help time` | Displays help for the `time` command |
| `time /T` | Displays the current system time |
| `ipconfig /?` | Displays help for `ipconfig` |
| `cls` | Clears the terminal screen |
| `doskey /history` | Displays session command history |
| `doskey /history > command-history.txt` | Saves command history to a file |
| `Ctrl + C` | Interrupts a running command or process |

---

## Key Takeaways

- Command Prompt provides a built-in help utility.
- The `help` command can be used without Internet access.
- The `/?` parameter provides command-specific documentation for supported commands.
- Microsoft Documentation and SS64 provide additional command-line references.
- The `cls` command clears the visible terminal screen.
- The `doskey /history` command displays previously executed commands.
- Command Prompt does not maintain persistent command history by default.
- Command history can be redirected into a text file.
- `Ctrl + C` can interrupt a running command or process.
- Understanding offline documentation is valuable for both system administrators and cybersecurity practitioners.

---

## Official References

- [Microsoft - Windows Command Reference](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft - DOSKEY](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/doskey)
- [SS64 - Windows CMD Reference](https://ss64.com/nt/)
- [Hack The Box Academy - Linux Fundamentals](https://academy.hackthebox.com/module/18/section/67)

---

Question 1
If I wanted to view the help documentation for 'ipconfig', what command and/or modifier would I use? (full command string)

- **Answer:** [REDACTED]

Question 2
What CLI equivalent "Help utility" exists on Linux hosts? (one word)

- **Answer:** [REDACTED]
 
Question 3
Which CMD hotkey will open an interactive list of the previous commands we have ran?

- **Answer:** [REDACTED]
---

---

---

# System Navigation

So far, we have covered introductory information to develop a fundamental understanding of the Windows Command Prompt.

In this section, we will focus on navigating and exploring the Windows file system using the Command Prompt.

## Learning Objectives

- Listing directory contents
- Identifying the current working directory
- Navigating using `cd` and `chdir`
- Understanding absolute and relative paths
- Exploring the Windows file system
- Identifying directories of interest
- Understanding Windows environment variables

---

## Listing a Directory

One of the easiest things we can do when initially exploring a Windows host is to list the contents of our current working directory.

This can be accomplished using the `dir` command.

### Command Syntax

```cmd
dir
```

### Example Output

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

The `dir` command provides information including:

- Current directory location
- Volume information
- Volume serial number
- Files and subdirectories
- File modification dates
- File modification times
- File sizes
- Total number of files
- Total number of directories
- Available storage space

### Getting Help with DIR

As discussed in the previous section, we can use the `/?` parameter to retrieve additional information about the command.

```cmd
dir /?
```

This provides information regarding:

- Available parameters
- Command syntax
- File filtering options
- Directory listing options
- Advanced searching capabilities

---

## Finding Our Place

Before performing actions on a Windows host, it is helpful to understand where we are located within the file system.

We can determine our current location using either of the following commands:

```cmd
cd
```

```cmd
chdir
```

### Example Output

```cmd
C:\htb> cd

C:\htb
```

Issuing either command without arguments displays our **current working directory (CWD)**.

### Current Working Directory

The current working directory represents the directory in which we are currently operating.

Understanding our current working directory is important because:

- Relative paths are resolved from this location.
- Many commands operate within this directory by default.
- Files can be referenced without specifying their complete paths.
- It provides a starting point for file system navigation.

---

## Moving Around Using CD/CHDIR

The `cd` and `chdir` commands provide two primary functions:

- Display the current working directory.
- Change the current working directory.

Both commands support:

- Absolute paths
- Relative paths

### Command Syntax

```cmd
cd <directory>
```

```cmd
chdir <directory>
```

---

## Understanding the Root Directory

The root directory is the highest-level directory within a storage volume's file system hierarchy.

On most Windows installations, the primary system drive is designated as:

```text
C:\
```

### Historical Drive Letter Designations

| Drive Letter | Traditional Purpose |
| --- | --- |
| `A:\` | Primary floppy disk drive |
| `B:\` | Secondary floppy disk drive |
| `C:\` | Primary internal hard drive |
| `D:\` and beyond | Additional storage devices, partitions, or mapped drives |

> **Note:** Although `C:\` is commonly the Windows system drive, Windows can be installed on other drive letters. Each drive has its own root directory.

---

## Absolute Paths

An absolute path specifies the complete location of a file or directory, beginning from the root of a drive.

### Example

```cmd
C:\htb> cd C:\Users\htb\Pictures

C:\Users\htb\Pictures>
```

The absolute path in this example is:

```text
C:\Users\htb\Pictures
```

### Path Breakdown

| Component | Description |
| --- | --- |
| `C:\` | Root directory of the C drive |
| `Users` | Directory containing user profiles |
| `htb` | User profile directory |
| `Pictures` | Destination directory |

### Characteristics of Absolute Paths

- Specify the complete directory location.
- Begin from a drive root in this example.
- Do not depend on the current working directory.
- Can be used to navigate directly to a specified location.

---

## Relative Paths

A relative path specifies the location of a file or directory in relation to the current working directory.

### Example

```cmd
C:\Users\htb> cd .\Pictures

C:\Users\htb\Pictures>
```

The relative path in this example is:

```text
.\Pictures
```

The `.` character represents the current working directory.

### Relative Path Symbols

| Symbol | Description |
| --- | --- |
| `.` | Current working directory |
| `..` | Parent directory |
| `.\` | Path beginning from the current directory |
| `..\` | Path beginning from the parent directory |
| `\` | Root of the current drive |

### Characteristics of Relative Paths

- Depend on the current working directory.
- Do not require the complete directory path.
- Can simplify file system navigation.
- Can reference directories above or below the current location.

---

## Navigating the File System

Understanding absolute and relative paths allows us to efficiently move throughout the Windows file system.

### Move Up One Directory

```cmd
cd ..
```

### Move Up Two Directories

```cmd
cd ..\..
```

### Move Up Three Directories

```cmd
cd ..\..\..
```

### Example

```cmd
C:\Users\htb\Pictures> cd ..\..\..\

C:\>
```

This command moves through the following directory hierarchy:

```text
C:\Users\htb\Pictures
        |
        v
C:\Users\htb
        |
        v
C:\Users
        |
        v
C:\
```

### Navigate Directly to the Root Directory

Alternatively, we can navigate directly to the root of the current drive.

```cmd
cd \
```

### Navigate to a Directory Containing Spaces

```cmd
cd "C:\Program Files"
```

### Change Drives and Directories

```cmd
cd /d D:\Documents
```

The `/d` parameter allows us to change both the active drive and the current directory.

### Navigation Command Reference

| Command | Description |
| --- | --- |
| `cd` | Displays the current working directory |
| `chdir` | Displays or changes the current working directory |
| `cd ..` | Moves up one directory |
| `cd ..\..` | Moves up two directories |
| `cd \` | Moves to the root of the current drive |
| `cd .\Pictures` | Moves into the Pictures subdirectory |
| `cd C:\Windows` | Navigates using an absolute path |
| `cd /d D:\Documents` | Changes the active drive and directory |
| `cd /?` | Displays help for the command |

---

## Exploring the File System

Thorough file system exploration is important for both system administrators and cybersecurity practitioners.

Repeatedly changing directories and issuing the `dir` command can become time-consuming.

The `tree` command provides a graphical representation of a directory and its subdirectories directly within the Command Prompt.

### Command Syntax

```cmd
tree
```

### Example Output

```cmd
C:\htb\student> tree

Folder PATH listing
Volume serial number is 26E7-9EE4

C:.
├───3D Objects
├───Contacts
├───Desktop
├───Documents
├───Downloads
├───Favorites
│   └───Links
├───Links
├───Music
├───OneDrive
├───Pictures
│   ├───Camera Roll
│   └───Saved Pictures
├───Saved Games
├───Searches
└───Videos
    └───Captures
```

### Benefits of the TREE Command

- Displays the directory hierarchy.
- Identifies subdirectories.
- Provides a visual representation of the file system.
- Reduces repetitive directory navigation.
- Assists with system inventory and reconnaissance.
- Helps administrators understand directory organization.

---

## Listing Files and Directories Using TREE

By default, the `tree` command displays directories and subdirectories.

The `/F` parameter allows us to display individual files alongside the directory structure.

### Command Syntax

```cmd
tree /F
```

### Example Output

```cmd
C:\htb\student> tree /F

Folder PATH listing
Volume serial number is 26E7-9EE4

C:.
├───3D Objects
├───Contacts
├───Desktop
│       passwords.txt.txt
│       Project plans.txt
│       secrets.txt
│
├───Documents
├───Downloads
├───Favorites
│   │   Bing.URL
│   │
│   └───Links
├───Links
│       Desktop.lnk
│       Downloads.lnk
│
├───Music
├───OneDrive
├───Pictures
│   ├───Camera Roll
│   └───Saved Pictures
├───Saved Games
├───Searches
└───Videos
    └───Captures

<SNIP>
```

### TREE Command Parameters

| Parameter | Description |
| --- | --- |
| `tree` | Displays the directory structure |
| `tree /F` | Displays files and directories |
| `tree /A` | Uses standard ASCII characters instead of graphical characters |
| `tree /F /A` | Displays files and directories using ASCII characters |
| `tree /?` | Displays command documentation |

### Saving TREE Output

The output can also be redirected into a text file for documentation.

```cmd
tree /F /A > directory-tree.txt
```

### Important Considerations

Running the `tree /F` command against a large directory may generate a significant amount of output.

Potential concerns include:

- Excessive terminal output
- Increased execution time
- Difficulty identifying relevant information
- Large output files
- Exposure of sensitive file names in documentation

If necessary, interrupt the running command using:

```text
Ctrl + C
```

> **Security Note:** Review directory listings for sensitive information before publishing them to a public GitHub repository.

---

## Interesting Directories

Understanding common Windows directories is valuable for system administration, penetration testing, and defensive security.

Certain directories may contain:

- Temporary files
- Installed applications
- User-generated files
- Application data
- Configuration information
- Shared resources

### Common Windows Directories

| Environment Variable | Default Location | Description |
| --- | --- | --- |
| `%SYSTEMROOT%\Temp` | `C:\Windows\Temp` | Temporary files associated with Windows and system processes |
| `%TEMP%` | `C:\Users\<user>\AppData\Local\Temp` | Temporary files associated with the current user |
| `%PUBLIC%` | `C:\Users\Public` | Publicly shared user resources |
| `%ProgramFiles%` | `C:\Program Files` | Primary application installation directory, typically containing 64-bit applications on 64-bit Windows |
| `%ProgramFiles(x86)%` | `C:\Program Files (x86)` | Typically contains 32-bit applications on 64-bit Windows |

> **Note:** Directory permissions depend on access control lists (ACLs), system configuration, and user privileges. Access should not be assumed solely from the directory's location.

---

## Windows Environment Variables

Environment variables provide references to commonly used system and user-specific locations.

They allow commands to reference directories without manually specifying their complete paths.

### Viewing Environment Variables

```cmd
echo %SYSTEMROOT%
```

```cmd
echo %TEMP%
```

```cmd
echo %PUBLIC%
```

```cmd
echo %ProgramFiles%
```

```cmd
echo %ProgramFiles(x86)%
```

### Example Output

```cmd
C:\Users\htb> echo %SYSTEMROOT%

C:\Windows
```

### Navigating Using Environment Variables

```cmd
cd %TEMP%
```

```cmd
cd %PUBLIC%
```

```cmd
cd "%ProgramFiles%"
```

```cmd
cd "%ProgramFiles(x86)%"
```

### Benefits of Environment Variables

- Reduce the need to hardcode directory paths.
- Improve script portability.
- Simplify system navigation.
- Support different Windows configurations.
- Provide access to user-specific directory locations.

---

## Security Considerations

Understanding the Windows file system is important for identifying potential security weaknesses during authorized assessments.

Areas of concern include:

- Improper directory permissions
- Unprotected sensitive files
- Plaintext credentials
- Unnecessary shared resources
- Unauthorized file modifications
- Suspicious files within temporary directories

### Defensive Best Practices

- Follow the principle of least privilege.
- Regularly review directory permissions.
- Avoid storing credentials in plaintext files.
- Monitor temporary and publicly accessible directories.
- Restrict access to sensitive configuration files.
- Monitor unauthorized file modifications.
- Review shared directory permissions.

---

## Command Reference

| Command | Description |
| --- | --- |
| `dir` | Lists directory contents |
| `dir /?` | Displays help for the DIR command |
| `cd` | Displays the current working directory |
| `chdir` | Displays or changes the current directory |
| `cd ..` | Moves up one directory |
| `cd ..\..` | Moves up two directories |
| `cd \` | Moves to the root of the current drive |
| `cd /d` | Changes the active drive and directory |
| `tree` | Displays the directory hierarchy |
| `tree /F` | Displays files and directories |
| `tree /A` | Displays the hierarchy using ASCII characters |
| `tree /F /A` | Displays files and directories using ASCII characters |
| `echo %TEMP%` | Displays the current user's temporary directory |
| `echo %SYSTEMROOT%` | Displays the Windows installation directory |
| `Ctrl + C` | Interrupts a running command |

---

## Key Takeaways

- The `dir` command lists directory contents.
- The `cd` and `chdir` commands display or change the current working directory.
- Absolute paths specify complete file system locations.
- Relative paths reference locations based on the current working directory.
- The `.` symbol represents the current directory.
- The `..` symbol represents the parent directory.
- The `tree` command displays the directory hierarchy.
- The `/F` parameter includes files in the directory tree.
- Environment variables simplify navigation to common Windows directories.
- Understanding directory permissions is essential for maintaining system security.
- File system navigation is a foundational skill for system administrators and cybersecurity practitioners.

---

## Official References

- [Microsoft - DIR](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir)
- [Microsoft - CD](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd)
- [Microsoft - CHDIR](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chdir)
- [Microsoft - TREE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tree)
- [Hack The Box Academy - Getting Help](https://academy.hackthebox.com/app/module/167/section/1607)

---

Question 1
What command will give us a listing of all files and folders in a specified path?
- **Answer:** [REDACTED]

Question 2
What command will print my current working directory onto the console?
- **Answer:** [REDACTED]

---

---

---

# Working with Directories and Files - CMD

Now that we can successfully navigate the Windows file system using the Command Prompt, it is time to develop our skills in managing files and directories.

Windows provides several built-in commands that allow us to accomplish these tasks without requiring a graphical user interface (GUI).

## Learning Objectives

- Viewing and listing directories
- Creating directories
- Deleting directories
- Moving and modifying directories
- Utilizing XCOPY and ROBOCOPY
- Viewing file contents
- Creating and modifying files
- Understanding input and output redirection
- Understanding command operators
- Deleting files
- Copying and moving files
- Working with file attributes

---

## Directories

A directory is a folder structure within the Windows file system that contains files and other directories.

We can visualize the Windows file system as a hotel:

- **Hotel:** Storage drive
- **Floors:** Primary directories
- **Hallways:** Subdirectories
- **Rooms:** Additional nested directories
- **Contents of rooms:** Individual files

### Example Directory Structure

```text
C:\
├── Windows
├── Program Files
├── Program Files (x86)
└── Users
    └── htb
        ├── Desktop
        ├── Documents
        ├── Downloads
        └── Pictures
```

Understanding this hierarchy allows us to efficiently navigate and manage the Windows file system.

---

## Viewing & Listing Directories

As discussed in the previous section, several commands allow us to identify our current location and view directory contents.

| Command | Description |
| --- | --- |
| `cd` | Displays the current working directory |
| `chdir` | Displays or changes the current working directory |
| `dir` | Lists files and directories |
| `tree` | Displays the directory hierarchy |
| `tree /F` | Displays files and directories within the hierarchy |

### Examples

```cmd
cd
dir
tree /F
```

These commands can be used together to develop an understanding of the file system.

---

## Creating a New Directory

Windows provides two commands for creating directories:

- `md`
- `mkdir`

Both commands accomplish the same task.

### Using MD

```cmd
C:\Users\htb\Desktop> md new-directory
```

### Using MKDIR

```cmd
C:\Users\htb\Desktop> mkdir yet-another-dir
```

### Validating Directory Creation

```cmd
dir
```

### Abbreviated Example Output

```text
<DIR>          Git-Pulls
<DIR>          new-directory
<DIR>          Notes
<DIR>          Work-Policies
<DIR>          yet-another-dir
```

---

## Deleting Directories

Directories can be removed using either of the following commands:

- `rd`
- `rmdir`

Both commands are designed to remove directories.

### Removing an Empty Directory

```cmd
rd new-directory
```

Alternatively:

```cmd
rmdir new-directory
```

### Attempting to Remove a Non-Empty Directory

```cmd
C:\Users\htb\Desktop> rd Git-Pulls

The directory is not empty.
```

By default, the command will not remove a directory containing files or subdirectories.

### Removing a Directory and Its Contents

The `/S` parameter removes the specified directory and its contents.

```cmd
C:\Users\htb\Desktop> rd /S Git-Pulls

Git-Pulls, Are you sure (Y/N)? Y
```

### RD and RMDIR Parameters

| Parameter | Description |
| --- | --- |
| `/S` | Removes the directory and its contents |
| `/Q` | Quiet mode when used with `/S` |
| `/?` | Displays command documentation |

> **WARNING:** Removing directories using these commands can permanently delete files. Always verify the destination before executing a recursive deletion command.

---

## Modifying Directories

Windows provides several commands for moving, copying, and modifying directory structures.

These include:

- `move`
- `xcopy`
- `robocopy`

---

## Moving a Directory

The `move` command allows us to relocate a directory and its contents from one location to another.

### Command Syntax

```cmd
move <source> <destination>
```

### Inspecting the Source Directory

```cmd
tree example /F
```

### Example Output

```text
EXAMPLE
│   file-1 - Copy.txt
│   file-1.txt
│   file-2.txt
│   file-3.txt
│   file-4.txt
│   file-5.txt
│
└───more stuff
```

### Moving the Directory

```cmd
move example C:\Users\htb\Documents\example
```

### Example Output

```text
1 dir(s) moved.
```

### Validating the Move

```cmd
dir C:\Users\htb\Documents
```

The directory and its contents should now exist within the destination directory.

---

## XCOPY

The `xcopy` command provides additional capabilities for copying files and directories.

Although ROBOCOPY is generally preferred for advanced directory copying, XCOPY remains available on modern Windows systems.

### Command Syntax

```cmd
xcopy <source> <destination> <options>
```

### Copying Files and Subdirectories

```cmd
xcopy C:\Users\htb\Documents\example C:\Users\htb\Desktop\ /E
```

### Example Output

```text
C:\Users\htb\Documents\example\file-1 - Copy.txt
C:\Users\htb\Documents\example\file-1.txt
C:\Users\htb\Documents\example\file-2.txt
C:\Users\htb\Documents\example\file-3.txt
C:\Users\htb\Documents\example\file-5.txt
C:\Users\htb\Documents\example\file-4.txt

6 File(s) copied
```

### XCOPY Parameters

| Parameter | Description |
| --- | --- |
| `/E` | Copies subdirectories, including empty directories |
| `/K` | Retains attributes, including the read-only attribute |
| `/?` | Displays available parameters and command documentation |

### Important Considerations

- XCOPY creates a duplicate of the source files.
- The original files remain in their original location.
- File attributes may require specific parameters to be preserved.
- Copying files requires appropriate access permissions.

---

## ROBOCOPY

ROBOCOPY stands for **Robust File Copy**.

It provides advanced file and directory copying capabilities and is commonly used for backups, migrations, and directory synchronization.

### Capabilities

- Copying files locally
- Copying files between storage drives
- Copying files across networks
- Copying large directory structures
- Synchronizing directories
- Preserving file attributes
- Preserving timestamps
- Preserving ownership and ACLs when configured appropriately
- Generating detailed operation summaries

### Command Syntax

```cmd
robocopy <source> <destination> <options>
```

### Basic ROBOCOPY Usage

```cmd
robocopy C:\Users\htb\Desktop C:\Users\htb\Documents
```

### Abbreviated Example Output

```text
-------------------------------------------------------------------------------
   ROBOCOPY     ::     Robust File Copy for Windows
-------------------------------------------------------------------------------

Source : C:\Users\htb\Desktop\
Dest   : C:\Users\htb\Documents\

Files  : *.*

Options : *.* /DCOPY:DA /COPY:DAT /R:1000000 /W:30

-------------------------------------------------------------------------------

100%        New File                  19        file.txt
100%        New File                  26        normal-file.txt
100%        New File                  97        passwords.txt
100%        New File                  97        Project plans.txt
100%        New File                 114        secrets.txt

-------------------------------------------------------------------------------

               Total    Copied   Skipped  Mismatch    FAILED    Extras
    Dirs :         1         0         1         0         0         3
   Files :         7         7         0         0         0         0
```

### Understanding ROBOCOPY Output

| Field | Description |
| --- | --- |
| Source | Original directory |
| Dest | Destination directory |
| Files | Files selected for copying |
| Options | Parameters used during execution |
| Total | Total number of items processed |
| Copied | Successfully copied items |
| Skipped | Items that were not copied |
| Mismatch | Items with detected mismatches |
| Failed | Items that failed to copy |
| Extras | Items present only in the destination |

---

## ROBOCOPY Backup Mode

ROBOCOPY supports a backup mode that requires appropriate Windows privileges.

### Example

```cmd
robocopy C:\Users\htb\Desktop\example C:\Users\htb\Documents\Backup /E /B /L
```

### Example Error

```text
ERROR : You do not have the Backup and Restore Files user rights.

You need these to perform Backup copies (/B or /ZB).
```

This error indicates that the current user does not possess the required backup and restore privileges.

### Relevant Windows Privileges

- `SeBackupPrivilege`
- `SeRestorePrivilege`

> **Note:** ROBOCOPY does not automatically grant additional privileges or bypass Windows access control restrictions.

---

## ROBOCOPY Directory Mirroring

The `/MIR` parameter synchronizes the destination directory with the source directory.

### Previewing a Mirror Operation

```cmd
robocopy C:\Users\htb\Desktop\notes C:\Users\htb\Documents\Backup /MIR /L
```

The `/L` parameter displays the expected operation without making changes.

### Performing a Mirror Operation

```cmd
robocopy C:\Users\htb\Desktop\notes C:\Users\htb\Documents\Backup /MIR
```

> **WARNING:** The `/MIR` parameter can delete files and directories from the destination if they do not exist within the source. Always preview the operation and verify both paths.

### ROBOCOPY Parameters

| Parameter | Description |
| --- | --- |
| `/S` | Copies subdirectories, excluding empty directories |
| `/E` | Copies subdirectories, including empty directories |
| `/B` | Uses backup mode with appropriate privileges |
| `/ZB` | Uses restartable mode and falls back to backup mode if access is denied |
| `/L` | Lists expected actions without performing them |
| `/MIR` | Mirrors the source directory to the destination |
| `/A-:SH` | Removes system and hidden attributes from copied files |
| `/COPY:DAT` | Copies data, attributes, and timestamps |
| `/R:n` | Specifies the number of retry attempts |
| `/W:n` | Specifies the wait time between retries |
| `/?` | Displays command documentation |

---

## Files

Many of the commands used to administer directories can also be used to manage individual files.

Windows provides built-in utilities for:

- Viewing files
- Reading file contents
- Creating files
- Modifying files
- Renaming files
- Copying files
- Moving files
- Deleting files

---

## Listing Files and Viewing Their Contents

Several commands allow us to inspect files and their contents.

| Command | Description |
| --- | --- |
| `dir` | Lists files and directories |
| `tree /F` | Displays files within a directory hierarchy |
| `more` | Displays text one screen at a time |
| `type` | Displays the contents of text files |
| `openfiles` | Displays information about open files |

---

## MORE

The `more` command displays file contents or command output one screen at a time.

This is particularly useful when working with large amounts of text.

### Command Syntax

```cmd
more <filename>
```

### Example

```cmd
more secrets.txt
```

### Example Output

```text
The TVA has several copies of the Infinity Stones..

Bucky is a good guy. TWS is a Bo$$

The sky isn't blue..

-- More (6%) --
```

### Navigation Controls

| Key | Description |
| --- | --- |
| `Spacebar` | Displays the next screen |
| `Enter` | Displays the next line |
| `Q` | Exits the MORE utility |

---

## MORE /S

The `/S` parameter compresses multiple consecutive blank lines into a single blank line.

### Example

```cmd
more /S secrets.txt
```

### Benefits

- Reduces unnecessary blank space.
- Improves readability.
- Displays more information on each screen.
- Does not modify the original file.

---

## Sending Command Output to MORE

The pipe operator (`|`) allows us to send the output of one command into another command.

### Example

```cmd
ipconfig /all | more
```

This displays network configuration information one screen at a time.

Other examples include:

```cmd
systeminfo | more
```

```cmd
dir | more
```

This is useful when commands generate more output than can comfortably fit within the terminal.

---

## OPENFILES

The `openfiles` command allows administrators to inspect files that are currently open.

### Capabilities

- View open files.
- Identify users accessing shared files.
- Inspect open files on supported remote hosts.
- Disconnect supported open-file sessions.

### Example

```cmd
openfiles /query
```

### Important Considerations

- Administrative privileges are generally required.
- Local open-file tracking is not enabled by default.
- Disconnecting open files may interrupt legitimate user activity.

---

## TYPE

The `type` command displays the contents of text files directly within the Command Prompt.

### Command Syntax

```cmd
type <filename>
```

### Example

```cmd
type bio.txt
```

The contents of `bio.txt` are printed directly to the terminal.

### Viewing Multiple Files

```cmd
type file1.txt file2.txt
```

### Redirecting TYPE Output

The `type` command can also be combined with output redirection.

```cmd
type passwords.txt >> secrets.txt
```

### Validating the Result

```cmd
type secrets.txt
```

### Example Output

```text
The TVA has several copies of the Infinity Stones..
Bucky is a good guy. TWS is a Bo$$
The sky isn't blue..

[REDACTED]
```

The `>>` operator appends the contents of the first file to the second file.

> **Security Note:** Never publish actual passwords, authentication tokens, or sensitive file contents to a public repository.

---

## Creating and Modifying Files

Windows provides several commands for creating and modifying files.

These include:

- `echo`
- `fsutil`
- `ren`
- `rename`
- `replace`

---

## ECHO

The `echo` command displays text and can be combined with output redirection to create or modify files.

### Creating a File

```cmd
echo Check out this text > demo.txt
```

### Viewing the File

```cmd
type demo.txt
```

### Example Output

```text
Check out this text
```

### Appending Additional Content

```cmd
echo More text for our demo file >> demo.txt
```

### Validating the Result

```cmd
type demo.txt
```

### Example Output

```text
Check out this text
More text for our demo file
```

### Redirection Differences

| Operator | Description |
| --- | --- |
| `>` | Creates a file or overwrites existing contents |
| `>>` | Appends content to an existing file or creates a new file |

---

## FSUTIL

The `fsutil` utility provides advanced file system management capabilities.

In this example, we will use it to create a file of a specified size.

### Command Syntax

```cmd
fsutil file createnew <filename> <size-in-bytes>
```

### Example

```cmd
fsutil file createnew for-sure.txt 222
```

### Example Output

```text
File C:\Users\htb\Desktop\for-sure.txt is created
```

This creates a file with a size of 222 bytes.

### Writing Content to the File

```cmd
echo My super cool text file from fsutil > for-sure.txt
```

### Viewing the File

```cmd
type for-sure.txt
```

### Example Output

```text
My super cool text file from fsutil
```

> **Note:** Some FSUTIL operations require administrative privileges. Redirecting text with `>` replaces the original file contents and may change its size.

---

## REN and RENAME

The `ren` and `rename` commands allow us to change the name of a file.

Both commands provide the same functionality.

### Command Syntax

```cmd
ren <original-name> <new-name>
```

### Example

```cmd
ren demo.txt superdemo.txt
```

### Alternative Command

```cmd
rename demo.txt superdemo.txt
```

### Validating the Change

```cmd
dir
```

The original file should now appear under its new name.

---

## Input / Output (I/O)

Input and output redirection allows us to control where commands receive their input and where their results are sent.

Command Prompt provides several operators for redirecting information and controlling command execution.

### Operator Reference

| Operator | Description |
| --- | --- |
| `>` | Redirects output to a file, overwriting existing contents |
| `>>` | Appends output to a file |
| `<` | Redirects file contents into a command as input |
| `\|` | Pipes output from one command into another |
| `&` | Executes commands sequentially regardless of success |
| `&&` | Executes the next command only if the previous command succeeds |
| `\|\|` | Executes the next command only if the previous command fails |

---

## Redirecting Output to a File

The `>` operator allows us to save command output into a file.

### Example

```cmd
ipconfig /all > details.txt
```

### Validating File Creation

```cmd
dir
```

### Viewing Saved Output

```cmd
type details.txt
```

### Abbreviated Example Output

```text
Windows IP Configuration

Host Name             : [REDACTED]
Primary DNS Suffix    :
Node Type             : Hybrid
IP Routing Enabled    : No
WINS Proxy Enabled    : No
DNS Suffix Search List: [REDACTED]

Ethernet adapter Ethernet0:

Physical Address      : [REDACTED]
IPv4 Address          : [REDACTED]
Subnet Mask           : 255.255.255.0
Default Gateway       : [REDACTED]
```

### Common Uses

- Saving system information
- Recording network configurations
- Generating troubleshooting logs
- Documenting lab exercises
- Preserving command output for later analysis

---

## Appending Output to a File

The `>>` operator appends information without removing existing file contents.

### Creating the File

```cmd
echo a b c d e > test.txt
```

### Appending Information

```cmd
echo f g h i j k see how this works now? >> test.txt
```

### Viewing the Result

```cmd
type test.txt
```

### Example Output

```text
a b c d e
f g h i j k see how this works now?
```

---

## Redirecting Input into a Command

The `<` operator allows us to provide file contents as input to another command.

### Example

```cmd
find /i "see" < test.txt
```

### Example Output

```text
f g h i j k see how this works now?
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `find` | Searches for a specified text string |
| `/i` | Performs a case-insensitive search |
| `"see"` | Text string being searched for |
| `<` | Redirects file contents into the command |
| `test.txt` | Source file |

---

## Piping Output Between Commands

The pipe operator (`|`) sends the output of one command directly into another command.

### Example

```cmd
ipconfig /all | find /i "IPv4"
```

### Example Output

```text
IPv4 Address. . . . . . . . . . . : [REDACTED]
```

### Execution Flow

```text
ipconfig /all
      |
      v
find /i "IPv4"
      |
      v
Filtered Output
```

### Benefits

- Filters large amounts of command output.
- Reduces unnecessary information.
- Allows commands to work together.
- Improves command-line efficiency.

---

## Sequential Command Execution

The `&` operator executes multiple commands sequentially regardless of whether the previous command succeeds or fails.

### Example

```cmd
ping 8.8.8.8 & type test.txt
```

### Execution Flow

```text
Command A
    |
    v
Command B
```

Command B executes after Command A regardless of its result.

---

## Conditional Command Execution - AND

The `&&` operator executes the second command only if the first command succeeds.

### Example

```cmd
cd C:\Users\student\Documents\Backup && echo did this work > yes.txt
```

### Validating the Result

```cmd
type yes.txt
```

### Example Output

```text
did this work
```

### Execution Flow

```text
Command A
    |
    ├── Success --> Execute Command B
    |
    └── Failure --> Skip Command B
```

---

## Conditional Command Execution - OR

The `||` operator executes the second command only if the first command fails.

### Example

```cmd
cd C:\NonexistentDirectory || echo Directory not found
```

### Execution Flow

```text
Command A
    |
    ├── Success --> Skip Command B
    |
    └── Failure --> Execute Command B
```

### Command Operator Comparison

| Operator | Execution Condition |
| --- | --- |
| `&` | Always executes the next command |
| `&&` | Executes the next command on success |
| `\|\|` | Executes the next command on failure |
| `\|` | Sends output into another command |

---

## Deleting Files

Windows provides two primary commands for deleting files:

- `del`
- `erase`

Both commands provide the same basic functionality.

### Deleting a Single File

```cmd
del file-1
```

### Deleting Multiple Files

```cmd
erase file-3 file-5
```

### Validating File Removal

```cmd
dir
```

---

## DEL and ERASE Parameters

### Viewing Command Documentation

```cmd
help del
```

### Command Syntax

```cmd
DEL [/P] [/F] [/S] [/Q] [/A[[:]attributes]] names

ERASE [/P] [/F] [/S] [/Q] [/A[[:]attributes]] names
```

### Available Parameters

| Parameter | Description |
| --- | --- |
| `/P` | Prompts for confirmation before deleting each file |
| `/F` | Forces deletion of read-only files |
| `/S` | Deletes specified files from subdirectories |
| `/Q` | Quiet mode |
| `/A` | Selects files based on attributes |

> **WARNING:** DEL and ERASE can permanently delete files without sending them to the Recycle Bin.

---

## Windows File Attributes

Windows files can have different attributes that affect their behavior and visibility.

### Attribute Reference

| Attribute | Description |
| --- | --- |
| `R` | Read-only |
| `H` | Hidden |
| `S` | System |
| `A` | Archive |
| `I` | Not content indexed |
| `L` | Reparse point |
| `O` | Offline |
| `-` | Negates the specified attribute |

---

## Viewing Read-Only Files

The `dir` command can filter files based on their attributes.

### Example

```cmd
dir /A:R
```

### Abbreviated Example Output

```text
06/16/2021  02:00 PM                 5 file-66

1 File(s)              5 bytes
```

This identifies files containing the read-only attribute.

### Removing a Read-Only File

```cmd
del /F /P file-66
```

The `/F` parameter forces deletion of the read-only file, while `/P` requests confirmation.

---

## Viewing Hidden Files

Hidden files are not normally displayed by standard directory listings.

### Example

```cmd
dir /A:H
```

### Abbreviated Example Output

```text
06/16/2021  02:00 PM                 5 file-99

1 File(s)              5 bytes
```

### Removing a Hidden File

```cmd
del /A:H /P file-99
```

### Validating Removal

```cmd
dir /A:H
```

### Example Output

```text
File Not Found
```

> **Note:** The hidden attribute does not encrypt a file or prevent authorized users from accessing it.

---

## Copying and Moving Files

Windows provides several built-in commands for copying and moving files.

The most common commands include:

- `copy`
- `move`
- `xcopy`
- `robocopy`

---

## COPY

The `copy` command creates a duplicate of one or more files.

### Command Syntax

```cmd
copy <source> <destination>
```

### Example

```cmd
copy secrets.txt C:\Users\student\Downloads\not-secrets.txt
```

### Example Output

```text
1 file(s) copied.
```

The original file remains in its original location.

### Validating the Copy

```cmd
dir C:\Users\student\Downloads
```

---

## COPY Validation

The `/V` parameter enables verification that files are written correctly.

### Example

```cmd
copy C:\Windows\System32\calc.exe C:\Users\student\Downloads\copied-calc.exe /V
```

### Example Output

```text
Overwrite copied-calc.exe? (Yes/No/All): A

1 file(s) copied.
```

> **Note:** COPY verification is not equivalent to cryptographic hash verification.

---

## MOVE

The `move` command relocates files and directories.

Unlike COPY, MOVE removes the original item from its previous location after a successful move.

### Command Syntax

```cmd
move <source> <destination>
```

### Example

```cmd
move C:\Users\student\Desktop\bio.txt C:\Users\student\Downloads
```

### Example Output

```text
1 file(s) moved.
```

### Validating the Move

```cmd
dir C:\Users\student\Downloads
```

---

## File and Directory Command Comparison

| Command | Primary Function |
| --- | --- |
| `md` | Creates directories |
| `mkdir` | Creates directories |
| `rd` | Removes directories |
| `rmdir` | Removes directories |
| `copy` | Copies files |
| `move` | Moves files and directories |
| `xcopy` | Copies files and directory structures |
| `robocopy` | Advanced file copying and directory synchronization |
| `type` | Displays file contents |
| `more` | Displays text one screen at a time |
| `echo` | Displays or redirects text |
| `fsutil` | Performs advanced file system operations |
| `ren` | Renames files or directories |
| `rename` | Renames files or directories |
| `replace` | Replaces files |
| `del` | Deletes files |
| `erase` | Deletes files |
| `openfiles` | Displays information about open files |
| `find` | Searches for text strings |

---

## Security Considerations

File and directory management is an essential skill for system administrators and cybersecurity practitioners.

Potential security concerns include:

- Improper file permissions
- Unauthorized file modifications
- Plaintext credentials
- Accidental file deletion
- Unauthorized file copying
- Unprotected backup directories
- Exposure of sensitive information
- Misconfigured access control lists

### Defensive Best Practices

- Follow the principle of least privilege.
- Regularly review file and directory permissions.
- Maintain reliable backups.
- Monitor unauthorized file modifications.
- Avoid storing credentials in plaintext.
- Verify source and destination paths before copying files.
- Preview directory mirroring operations before execution.
- Redact sensitive information before publishing documentation.
- Perform penetration testing only within authorized environments.

---

## Key Takeaways

- `md` and `mkdir` create directories.
- `rd` and `rmdir` remove directories.
- `copy` duplicates files.
- `move` relocates files and directories.
- `xcopy` supports directory copying.
- `robocopy` provides advanced copying and synchronization capabilities.
- `more` displays text one screen at a time.
- `type` displays file contents.
- `echo` can create and modify text files.
- `fsutil` provides advanced file system functionality.
- `ren` and `rename` rename files and directories.
- `del` and `erase` delete files.
- File attributes can be used to filter directory listings.
- Input and output redirection allows commands to interact with files.
- Pipes allow commands to exchange information.
- Conditional operators control command execution.
- Understanding file management is fundamental to Windows administration and cybersecurity.

---

## Official References

- [Microsoft - MKDIR](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mkdir)
- [Microsoft - RMDIR](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rmdir)
- [Microsoft - MOVE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/move)
- [Microsoft - XCOPY](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/xcopy)
- [Microsoft - ROBOCOPY](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)
- [Microsoft - MORE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/more)
- [Microsoft - TYPE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/type)
- [Microsoft - FSUTIL](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil)
- [Microsoft - DEL](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/del)
- [Microsoft - COPY](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/copy)
- [Microsoft - OPENFILES](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/openfiles)

**Source:** Hack The Box Academy — Introduction to Windows Command Line

---

Question 1

What command can display the contents of a file and redirect the contents of the file into another file or to the console?
- **Answer:** [REDACTED]

Question 2

What command can be used to make the 'apples' directory? (full command as answer, not the alias)
- **Answer:** [REDACTED]

---


