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
