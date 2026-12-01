# Finding Files and Directories

Now that we understand how to create, modify, move, and delete files and directories, we can begin exploring another fundamental concept known as **Enumeration**.

File and directory enumeration is an essential skill for system administrators, penetration testers, and cybersecurity professionals.

Windows Command Prompt provides several built-in utilities that allow us to locate, search, compare, and sort files without requiring a graphical user interface (GUI).

## Learning Objectives

- Locate files and applications using CMD.
- Perform recursive file searches.
- Utilize wildcard search patterns.
- Search for specific strings within files.
- Understand basic regular expressions.
- Compare files and identify differences.
- Sort datasets and remove duplicate entries.
- Understand the importance of file enumeration.

---

## Searching With CMD

Windows provides several commands for locating files and searching their contents.

| Command | Description |
| --- | --- |
| `where` | Locates files matching a specified search pattern |
| `find` | Searches for specific text strings |
| `findstr` | Performs advanced text and pattern searches |
| `comp` | Compares the contents of two files byte by byte |
| `fc` | Compares files and displays their differences |
| `sort` | Sorts text and datasets |

---

## WHERE

The `where` command searches for files matching a specified name or pattern.

By default, WHERE searches the current working directory and directories defined within the `%PATH%` environment variable.

### Command Syntax

```cmd
where <filename>
```

### Locating an Executable

```cmd
C:\Users\student\Desktop> where calc.exe
```

### Example Output

```text
C:\Windows\System32\calc.exe
```

The command successfully locates `calc.exe` because the System32 directory is included within the system's PATH environment variable.

### Searching for a File Outside PATH

```cmd
C:\Users\student\Desktop> where bio.txt
```

### Example Output

```text
INFO: Could not find files for the given pattern(s).
```

This search fails because the file is not located within the current working directory or directories included in PATH.

To locate files outside these directories, we can perform a recursive search.

---

## Recursive WHERE

The `/R` parameter allows WHERE to recursively search a specified directory and its subdirectories.

### Command Syntax

```cmd
where /R <directory> <filename>
```

### Example

```cmd
C:\Users\student\Desktop> where /R C:\Users\student\ bio.txt
```

### Example Output

```text
C:\Users\student\Downloads\bio.txt
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `where` | File location utility |
| `/R` | Performs a recursive search |
| `C:\Users\student\` | Starting directory |
| `bio.txt` | File being searched for |

### Search Structure

```text
C:\Users\student\
│
├── Desktop
├── Documents
├── Downloads
│   └── bio.txt
├── Pictures
└── Videos
```

The recursive search examines accessible subdirectories until matching files are identified.

---

## Searching Using Wildcards

Wildcards allow us to search for files without knowing their complete filenames.

### Wildcard Reference

| Wildcard | Description |
| --- | --- |
| `*` | Matches zero or more characters |
| `?` | Generally matches a single character in a filename pattern |

### Searching for CSV Files

```cmd
C:\Users\student\Desktop> where /R C:\Users\student\ *.csv
```

### Example Output

```text
C:\Users\student\AppData\Local\live-hosts.csv
```

### Additional Search Examples

| Command | Description |
| --- | --- |
| `where /R C:\Users\student *.txt` | Searches for text files |
| `where /R C:\Users\student *.csv` | Searches for CSV files |
| `where /R C:\Users\student *.log` | Searches for log files |
| `where /R C:\Users\student *.md` | Searches for Markdown files |
| `where /R C:\Users\student *.ps1` | Searches for PowerShell scripts |
| `where /R C:\Users\student report*` | Searches for filenames beginning with report |

### WHERE Parameters

| Parameter | Description |
| --- | --- |
| `/R` | Recursively searches a specified directory |
| `/Q` | Returns an exit code without displaying search results |
| `/F` | Displays matching filenames in quotation marks |
| `/T` | Displays file size and modification information |
| `/?` | Displays command documentation |

> **Note:** Recursive searches may take longer when performed against large directory structures. Results also depend on available file system permissions.

---

## FIND

The `find` command searches for specific text strings within files or command output.

Unlike WHERE, which searches for filenames, FIND searches the contents of files.

### Command Syntax

```cmd
find "search-string" filename
```

### Basic Example

```cmd
C:\Users\student\Desktop> find "password" "C:\Users\student\not-passwords.txt"
```

The command displays lines containing the specified text string.

### Common Uses

- Searching configuration files.
- Reviewing application logs.
- Filtering command output.
- Locating specific error messages.
- Searching technical documentation.
- Identifying relevant information within text files.

---

## FIND Modifiers

The FIND utility provides several parameters that modify its search behavior.

| Parameter | Description |
| --- | --- |
| `/V` | Displays lines that do not contain the specified string |
| `/N` | Displays matching line numbers |
| `/I` | Performs a case-insensitive search |
| `/C` | Displays the number of matching lines |
| `/?` | Displays command documentation |

### Case-Insensitive Search

```cmd
find /I "error" application.log
```

This searches for matching strings regardless of capitalization.

### Displaying Line Numbers

```cmd
find /N "error" application.log
```

### Counting Matching Lines

```cmd
find /C "error" application.log
```

### Excluding Matching Lines

```cmd
find /V "error" application.log
```

This displays lines that do not contain the specified string.

### Combining FIND Parameters

```cmd
C:\Users\student\Desktop> find /N /I /V "IP Address" example.txt
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `find` | Text search utility |
| `/N` | Displays line numbers |
| `/I` | Ignores capitalization |
| `/V` | Excludes matching lines |
| `"IP Address"` | Search string |
| `example.txt` | File being searched |

---

## Searching Command Output

FIND can also receive information from another command through the pipe operator.

### Example

```cmd
ipconfig /all | find /I "IPv4"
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
find /I "IPv4"
      |
      v
Filtered Output
```

This allows us to filter large amounts of command output and display only relevant information.

---

## FINDSTR

The `findstr` command provides more advanced text searching capabilities than FIND.

FINDSTR supports:

- Literal string searches.
- Pattern matching.
- Basic regular expressions.
- Case-insensitive searches.
- Recursive file searches.
- Line number identification.
- Searching multiple files.

For users familiar with Linux, FINDSTR provides functionality similar to the `grep` utility.

### Command Syntax

```cmd
findstr [options] "pattern" filename
```

### Basic Example

```cmd
findstr "error" application.log
```

### Viewing Command Documentation

```cmd
findstr /?
```

---

## FINDSTR Parameters

| Parameter | Description |
| --- | --- |
| `/I` | Ignores case sensitivity |
| `/S` | Searches matching files within subdirectories |
| `/N` | Displays matching line numbers |
| `/M` | Displays only filenames containing matches |
| `/V` | Displays lines that do not contain a match |
| `/R` | Interprets search strings as regular expressions |
| `/L` | Interprets search strings literally |
| `/C:"string"` | Searches for the specified string as a single search expression |
| `/B` | Matches patterns at the beginning of a line |
| `/E` | Matches patterns at the end of a line |
| `/X` | Matches entire lines |
| `/?` | Displays command documentation |

### Searching Without Case Sensitivity

```cmd
findstr /I "error" application.log
```

### Displaying Line Numbers

```cmd
findstr /N "error" application.log
```

### Searching Multiple Files

```cmd
findstr /I "error" *.log
```

### Recursively Searching Files

```cmd
findstr /S /I /N "error" *.log
```

### Displaying Matching Filenames Only

```cmd
findstr /S /I /M "error" *.log
```

### Searching for an Exact Phrase

```cmd
findstr /L /C:"Access Denied" application.log
```

---

## Basic Regular Expressions

Regular expressions, commonly referred to as **Regex**, allow us to search for text based on patterns rather than exact strings.

FINDSTR supports a limited set of regular expression features.

### Regular Expression Reference

| Expression | Description |
| --- | --- |
| `.` | Matches any single character |
| `*` | Matches zero or more occurrences of the preceding character or expression |
| `^` | Matches the beginning of a line |
| `$` | Matches the end of a line |
| `[abc]` | Matches any character within the brackets |
| `[^abc]` | Matches any character not listed within the brackets |
| `[0-9]` | Matches a numeric character |
| `[a-z]` | Matches a lowercase character within the specified range |
| `\` | Escapes supported special characters |

### Matching the Beginning of a Line

```cmd
findstr /R "^Error" application.log
```

### Matching the End of a Line

```cmd
findstr /R "failed$" application.log
```

### Searching for Numeric Characters

```cmd
findstr /R "[0-9]" example.txt
```

> **Note:** FINDSTR does not support every regular expression feature available in modern regex engines.

---

## WHERE vs. FIND vs. FINDSTR

| Feature | WHERE | FIND | FINDSTR |
| --- | --- | --- | --- |
| Searches filenames | Yes | No | No |
| Searches file contents | No | Yes | Yes |
| Recursive searches | Yes | No | Yes |
| Filename wildcards | Yes | No | Yes |
| Regular expressions | No | No | Limited |
| Case-insensitive text searches | N/A | Yes | Yes |
| Displays matching line numbers | No | Yes | Yes |
| Filters command output | No | Yes | Yes |

---

## Evaluating and Sorting Files

In addition to locating files and searching their contents, Windows provides utilities for evaluating, comparing, and sorting information.

These utilities include:

- `comp`
- `fc`
- `sort`

These commands are useful for identifying changes, organizing datasets, and investigating differences between files.

---

## COMP

The `comp` command compares the contents of two files or sets of files byte by byte.

It identifies differences between files and displays information about mismatched data.

### Command Syntax

```cmd
comp <file1> <file2>
```

### Comparing Identical Files

```cmd
C:\Users\student\Desktop> comp .\file-1.md .\file-2.md
```

### Example Output

```text
Comparing .\file-1.md and .\file-2.md...

Files compare OK
```

This indicates that the compared files contain identical data.

### Common Uses

- Comparing configuration files.
- Identifying changes to scripts.
- Comparing backup files.
- Verifying copied files.
- Investigating unexpected file modifications.

---

## Comparing Different Files

We can demonstrate COMP by creating two files containing identical information.

### Creating the Files

```cmd
echo a>file-1.md
echo a>file-2.md
```

### Comparing the Files

```cmd
comp file-1.md file-2.md /A
```

### Example Output

```text
Comparing file-1.md and file-2.md...

Files compare OK
```

### Modifying the Second File

```cmd
echo b>file-2.md
```

### Comparing the Modified Files

```cmd
comp file-1.md file-2.md /A
```

### Illustrative Output

```text
Comparing file-1.md and file-2.md...

Compare error at OFFSET 0

file1 = a
file2 = b
```

The comparison identifies the difference between the two files.

The `/A` parameter displays mismatched characters in ASCII format.

---

## COMP Parameters

| Parameter | Description |
| --- | --- |
| `/D` | Displays differences in decimal format |
| `/A` | Displays differences as ASCII characters |
| `/L` | Displays line numbers for differences |
| `/N=number` | Compares only the specified number of lines |
| `/C` | Ignores the case of ASCII letters |
| `/?` | Displays command documentation |

> **Note:** COMP performs direct file comparisons. It is not a substitute for cryptographic integrity verification when comparing files against trusted reference hashes.

---

## FC

FC stands for **File Compare**.

The `fc` command compares two files or sets of files and displays their differences.

Unlike a basic byte-by-byte comparison, FC can perform text-based comparisons and display groups of differing lines.

### Command Syntax

```cmd
fc <file1> <file2>
```

### Viewing Command Documentation

```cmd
fc /?
```

### Comparing Text Files

```cmd
fc file-1.txt file-2.txt
```

### Comparing Files With Line Numbers

```cmd
fc passwords.txt modded.txt /N
```

### Abbreviated Example Output

```text
Comparing files passwords.txt and MODDED.TXT

***** passwords.txt
    1:  [REDACTED]
    2:  [REDACTED]

***** MODDED.TXT
    1:  [REDACTED]
    2:
    3:  [REDACTED]
*****

***** passwords.txt
    5:  [REDACTED]
    6:  [REDACTED]

***** MODDED.TXT
    6:  [REDACTED]
    7:  Additional text inserted into the file.
    8:  [REDACTED]
*****
```

The output identifies differences between the two files, including:

- Added lines.
- Removed lines.
- Modified text.
- Blank lines.
- Changes in line positions.

---

## FC Parameters

| Parameter | Description |
| --- | --- |
| `/A` | Displays only the first and last lines of each set of differences |
| `/B` | Performs a binary comparison |
| `/C` | Ignores letter case |
| `/L` | Compares files as ASCII text |
| `/LBn` | Sets the maximum consecutive mismatched lines |
| `/N` | Displays line numbers during ASCII comparisons |
| `/OFFLINE` | Includes files with the offline attribute |
| `/T` | Prevents tabs from being expanded into spaces |
| `/U` | Compares files as Unicode text |
| `/W` | Compresses whitespace during comparison |
| `/nnnn` | Specifies the number of consecutive matching lines required after a mismatch |
| `/?` | Displays command documentation |

### Binary Comparison

```cmd
fc /B file-1.exe file-2.exe
```

### Case-Insensitive Comparison

```cmd
fc /C file-1.txt file-2.txt
```

### Comparison With Line Numbers

```cmd
fc /N file-1.txt file-2.txt
```

### Unicode Comparison

```cmd
fc /U file-1.txt file-2.txt
```

### Ignoring Whitespace Differences

```cmd
fc /W file-1.txt file-2.txt
```

---

## COMP vs. FC

| Feature | COMP | FC |
| --- | --- | --- |
| Byte-by-byte comparison | Yes | Yes, using `/B` |
| Text-based comparison | Limited | Yes |
| Displays differing lines | Limited | Yes |
| Displays line numbers | Yes | Yes |
| Case-insensitive comparison | Yes | Yes |
| Unicode text comparison | No dedicated mode | Yes |
| Whitespace comparison options | No | Yes |
| Binary file comparison | Yes | Yes |

Both commands provide useful comparison functionality.

COMP is useful for straightforward byte-level comparisons, while FC provides additional options for examining text-based differences.

---

## SORT

The `sort` command reads text input, sorts it, and displays or saves the resulting information.

SORT can receive input from:

- The command console.
- Text files.
- Input redirection.
- Other commands through pipelines.

### Command Syntax

```cmd
sort <filename>
```

### Example File Contents

```cmd
C:\Users\student\Desktop> type file-1.md
```

### Example Output

```text
a
b
d
h
w
a
q
h
g
```

The file contains an unsorted list of characters, including duplicate entries.

---

## Sorting File Contents

The `/O` parameter allows SORT to write its results to a specified output file.

### Example

```cmd
sort file-1.md /O sort-1.md
```

### Viewing the Sorted File

```cmd
type sort-1.md
```

### Example Output

```text
a
a
b
d
g
h
h
q
w
```

The original data has been sorted alphabetically and written to a new file.

### Execution Flow

```text
file-1.md
    |
    v
   SORT
    |
    v
sort-1.md
```

---

## Removing Duplicate Entries

The `/UNIQUE` parameter allows SORT to display only unique entries.

### Original Sorted Data

```text
a
a
b
d
g
h
h
q
w
```

### Command

```cmd
sort sort-1.md /UNIQUE
```

### Example Output

```text
a
b
d
g
h
q
w
```

Duplicate entries have been removed from the displayed results.

### Saving Unique Results

```cmd
sort sort-1.md /UNIQUE /O unique-results.txt
```

### Data Comparison

| Property | Original Data | Unique Data |
| --- | --- | --- |
| Total entries | 9 | 7 |
| Duplicate entries | 2 | 0 |
| Alphabetically sorted | Yes | Yes |

---

## SORT Parameters

| Parameter | Description |
| --- | --- |
| `/R` | Reverses the sort order |
| `/O filename` | Writes results to a specified output file |
| `/UNIQUE` | Displays only unique entries |
| `/+n` | Begins comparisons at the specified character position |
| `/M` | Specifies the maximum memory used for sorting |
| `/T` | Specifies a directory for temporary storage |
| `/REC` | Specifies the maximum record length |
| `/?` | Displays command documentation |

### Reverse Sorting

```cmd
sort file-1.md /R
```

### Sorting Using Input Redirection

```cmd
sort < file-1.md
```

### Sorting Using Output Redirection

```cmd
sort file-1.md > sorted-results.txt
```

### Sorting Command Output

```cmd
type file-1.md | sort
```

### Sorting and Removing Duplicates

```cmd
type file-1.md | sort /UNIQUE
```

---

## Combining Search and Sort Commands

Windows command-line utilities can be combined using pipes and redirection operators.

### Searching and Sorting Log Entries

```cmd
findstr /I "error" application.log | sort
```

### Searching and Removing Duplicate Entries

```cmd
findstr /I "error" application.log | sort /UNIQUE
```

### Saving Filtered Results

```cmd
findstr /I "error" application.log | sort /UNIQUE > results.txt
```

### Execution Flow

```text
application.log
       |
       v
    FINDSTR
       |
       v
      SORT
       |
       v
Remove Duplicates
       |
       v
   results.txt
```

Combining commands allows us to process larger amounts of information more efficiently.

---

## Preparing Files for Comparison

When comparing datasets where the order of entries is not important, sorting the files first can help identify meaningful differences.

### Sorting the First File

```cmd
sort file-1.txt /O sorted-file-1.txt
```

### Sorting the Second File

```cmd
sort file-2.txt /O sorted-file-2.txt
```

### Comparing the Sorted Files

```cmd
fc /N sorted-file-1.txt sorted-file-2.txt
```

### Comparison Workflow

```text
file-1.txt             file-2.txt
     |                      |
     v                      v
    SORT                   SORT
     |                      |
     v                      v
sorted-file-1.txt    sorted-file-2.txt
     |                      |
     +----------+-----------+
                |
                v
               FC
                |
                v
        Comparison Results
```

> **Note:** Sorting is not appropriate when the original order of information is significant, such as source code, chronological logs, or structured configuration files.

---

## File Enumeration Methodology

A structured approach to file enumeration helps organize information and reduce unnecessary searching.

### Stage 1 - Locate Files

```cmd
where /R C:\Users\student *.txt
```

### Stage 2 - Search File Contents

```cmd
findstr /S /I /N "error" *.log
```

### Stage 3 - Filter Relevant Information

```cmd
find /I "failed" application.log
```

### Stage 4 - Organize Results

```cmd
sort results.txt /O sorted-results.txt
```

### Stage 5 - Remove Duplicate Entries

```cmd
sort sorted-results.txt /UNIQUE /O unique-results.txt
```

### Stage 6 - Compare Files

```cmd
fc /N file-1.txt file-2.txt
```

### Stage 7 - Document Findings

- Record relevant filenames.
- Document file locations.
- Identify meaningful differences.
- Review unexpected modifications.
- Preserve relevant evidence.
- Redact sensitive information before publishing documentation.

---

## Security Considerations

File enumeration and comparison are important skills for both offensive and defensive cybersecurity professionals.

### Security Applications

| Activity | Application |
| --- | --- |
| File enumeration | Identifying files and directory structures |
| Text searching | Investigating logs and configuration files |
| File comparison | Identifying unauthorized modifications |
| Binary comparison | Identifying differences between executable files |
| Sorting | Organizing collected information |
| Duplicate removal | Reducing redundant data |
| Log filtering | Identifying relevant security events |

### Defensive Security Applications

System administrators and SOC analysts can utilize these commands to:

- Investigate suspicious files.
- Review application logs.
- Identify unexpected configuration changes.
- Compare files against known-good copies.
- Investigate unauthorized modifications.
- Organize incident response findings.
- Identify repeated error messages.
- Review system inventory information.

### Defensive Best Practices

- Restrict access to sensitive directories.
- Follow the principle of least privilege.
- Monitor unauthorized file modifications.
- Maintain trusted file integrity baselines.
- Protect configuration files.
- Avoid storing credentials in plaintext.
- Maintain reliable backups.
- Protect collected incident response evidence.
- Redact sensitive information before publishing documentation.

---

## MITRE ATT&CK Mapping

Some of the activities covered within this section may be associated with the Discovery tactic of the MITRE ATT&CK framework.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1083 | File and Directory Discovery | Locating files and directories using `where` |
| T1552.001 | Unsecured Credentials: Credentials In Files | Searching files for exposed credentials |

> **Note:** These classifications depend on the purpose and context of the activity. File searching, comparison, and sorting are also legitimate administrative functions.

---

## Command Reference Cheat Sheet

| Command | Description |
| --- | --- |
| `where calc.exe` | Locates the specified executable |
| `where /R C:\Users\student bio.txt` | Recursively searches for a specified file |
| `where /R C:\Users\student *.csv` | Recursively searches for CSV files |
| `where /?` | Displays WHERE documentation |
| `find "error" file.txt` | Searches for a text string |
| `find /I "error" file.txt` | Performs a case-insensitive search |
| `find /N "error" file.txt` | Displays matching line numbers |
| `find /V "error" file.txt` | Excludes matching lines |
| `find /C "error" file.txt` | Counts matching lines |
| `findstr "error" file.txt` | Searches for matching text or patterns |
| `findstr /S /I "error" *.log` | Recursively searches log files |
| `findstr /N "error" file.txt` | Displays matching line numbers |
| `findstr /M "error" *.log` | Displays matching filenames |
| `findstr /R "^Error" file.txt` | Performs a regular expression search |
| `comp file1.txt file2.txt` | Compares two files byte by byte |
| `comp file1.txt file2.txt /A` | Displays differences as ASCII characters |
| `fc file1.txt file2.txt` | Displays differences between files |
| `fc /N file1.txt file2.txt` | Compares files with line numbers |
| `fc /B file1.exe file2.exe` | Performs a binary comparison |
| `fc /W file1.txt file2.txt` | Compresses whitespace during comparison |
| `sort file.txt` | Sorts file contents |
| `sort file.txt /R` | Sorts contents in reverse order |
| `sort file.txt /UNIQUE` | Displays unique entries |
| `sort file.txt /O results.txt` | Saves sorted results |
| `type file.txt \| sort` | Sorts piped file contents |
| `Ctrl + C` | Interrupts a running command |

---

## Key Takeaways

- File enumeration is a fundamental cybersecurity and system administration skill.
- WHERE searches for filenames and applications.
- The `/R` parameter enables recursive WHERE searches.
- Wildcards allow searches without complete filenames.
- FIND searches for specific text strings.
- FINDSTR supports advanced pattern matching and basic regular expressions.
- COMP performs byte-by-byte file comparisons.
- FC provides detailed text and binary comparison capabilities.
- SORT organizes text and datasets.
- The `/UNIQUE` parameter removes duplicate entries from sorted results.
- Pipes and redirection allow multiple commands to work together.
- Sorting datasets can improve comparisons when entry order is irrelevant.
- File comparison assists with identifying unexpected modifications.
- Sensitive information should be redacted before publishing technical documentation.
- All penetration testing activities must remain within authorized environments.

---

## Official References

- [Microsoft - WHERE](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/where)
- [Microsoft - FIND](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/find)
- [Microsoft - FINDSTR](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr)
- [Microsoft - COMP](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/comp)
- [Microsoft - FC](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fc)
- [Microsoft - SORT](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sort)
- [MITRE ATT&CK - File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK - Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)

---

Question 1
What command can be used to search for regular expression strings from command prompt?
findstr
- **Answer:** [REDACTED]


Question 2
Using the skills acquired in this and previous sections, access the target host and search for the file named 'waldo.txt'. Submit the flag found within the file.
- **Answer:** [REDACTED]

---

