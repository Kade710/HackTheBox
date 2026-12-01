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
