# Introduction

---

The built-in command shell `CMD.exe` and PowerShell are two command-line implementations included in modern Windows hosts.

These tools provide users with the ability to:

- Directly access the operating system.
- Automate routine tasks.
- Administer Windows hosts.
- Manage installed applications.
- Maintain granular control over computer resources and configurations.

This module will give us the knowledge, skills, and abilities to effectively administer Windows hosts via the command line.

From a penetration testing perspective, we will learn how to utilize:

- Built-in Windows tools and commands
- Third-party scripts
- Third-party applications

These tools will help with the following activities within authorized Windows penetration testing environments:

- Reconnaissance
- Exploitation
- Data exfiltration

These concepts will be expanded upon as we move into more advanced modules within HTB Academy.

---

## Command Prompt vs. PowerShell

There are some key differences between Windows Command Prompt and PowerShell, which we will see throughout this module.

One key difference is that you can run many Command Prompt commands from a PowerShell console. However, to run PowerShell commands from Command Prompt, you would have to invoke `powershell`.

### Example

```cmd
powershell Get-Alias
```

The following table outlines some other key differences.

| PowerShell | Command Prompt |
| --- | --- |
| Introduced in 2006 | Originated from the DOS command-line environment introduced in 1981 |
| Can run PowerShell cmdlets and invoke batch files | Can run batch commands and external executables |
| Supports command aliases | Supports command macros through `DOSKEY` |
| Supports object-based command piping | Supports text-based command piping |
| Cmdlets typically return objects | Command output is typically text |
| Supports advanced scripting and parallel execution | Supports sequential batch scripting and separate processes |
| Windows PowerShell has an Integrated Scripting Environment (ISE) | Does not have an ISE |
| Can access .NET programming libraries | Does not provide native access to .NET libraries |
| Modern PowerShell supports Windows, Linux, and macOS | `CMD.exe` is native to Windows |

### Key Takeaways

**Command Prompt (`CMD.exe`):**

- Traditional Windows command-line interface
- Primarily text-based output
- Supports batch scripting
- Useful for basic system administration
- Limited advanced scripting capabilities compared to PowerShell

**PowerShell:**

- Powerful command-line shell and scripting language
- Object-oriented command output
- Advanced automation capabilities
- Access to .NET programming libraries
- Supports cmdlets, functions, aliases, and modules
- Capable of creating simple and complex scripts
- Cross-platform support through modern PowerShell

As we can see, Command Prompt is a more traditional way of interacting with the operating system, while PowerShell is a powerful scripting language that can be used for a wide variety of tasks.

---

## Scenario

We will use a scenario throughout this module to help keep the topics in scope and provide insight into how these tools and commands can aid our mission.

### Background

We are a system administrator looking to broaden our horizons and dip our toes into penetration testing.

Before we approach our manager and Internal Red Team Lead to see about apprenticing, we must first practice and gain a fundamental understanding of Windows' primary command-line interfaces:

- PowerShell
- Command Prompt (`CMD.exe`)

### Objectives

- Develop a fundamental understanding of Windows command-line interfaces.
- Improve Windows system administration skills.
- Learn how to utilize native Windows tools.
- Develop foundational penetration testing skills.
- Prepare for an apprenticeship with the Internal Red Team.

Soon they will have no choice but to accept us as a certified `Command Line Ninja` and grant us a seat at the table.

---

## Connection Instructions

For this module, you will have access to several Windows hosts from which you can perform any actions needed to complete the lab exercises.

Since we are working in a pure command-line interface (CLI) module, this challenge will use `SSH` only to connect with the target hosts.

### Connection Requirements

- **Protocol:** Secure Shell (SSH)
- **Username:** `htb-student`
- **Target:** IP address provided by HTB Academy
- **Authentication:** Password provided by HTB Academy

### SSH Command

To connect to the target host as the provided user via SSH, utilize the following format:

```bash
ssh htb-student@<IP-Address>
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `ssh` | Secure Shell client used to establish a remote connection |
| `htb-student` | Username used to authenticate with the target host |
| `@` | Separates the username from the target host |
| `<IP-Address>` | Placeholder for the target machine's IP address |

### Authentication Process

1. Spawn the target machine through HTB Academy.
2. Obtain the target machine's IP address.
3. Open a terminal.
4. Execute the SSH command using the provided IP address.
5. Verify and accept the target host's SSH host key when prompted.
6. Enter the provided user's password.
7. Once authenticated, begin the lab exercises.

> **Note:** Password characters may not appear in the terminal while typing. This is normal behavior when authenticating through SSH.

---
