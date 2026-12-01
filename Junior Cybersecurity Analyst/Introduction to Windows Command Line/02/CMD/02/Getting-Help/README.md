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
