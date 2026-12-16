---

---

# User and Group Management

## Overview

User and group management is an essential skill for system administrators, penetration testers, and cybersecurity analysts.

User accounts provide access to system resources, while groups simplify permission management by organizing accounts according to their roles and responsibilities.

Improperly configured users and groups can introduce security vulnerabilities, excessive permissions, unauthorized access, and privilege escalation opportunities.

## Learning Objectives

- Understand Windows user account types.
- Identify built-in Windows accounts.
- Understand local and domain users.
- Understand Active Directory fundamentals.
- Understand user groups and group membership.
- Enumerate local users and groups.
- Create and modify local user accounts.
- Manage local group membership.
- Install the ActiveDirectory PowerShell module.
- Enumerate and manage domain users.
- Identify user and group security misconfigurations.

---

## Windows User Accounts

User accounts provide an identity through which individuals, applications, and services interact with system resources.

Windows environments commonly contain four account categories:

| Account Type | Description |
| --- | --- |
| Service Accounts | Accounts used by applications and system services |
| Built-in Accounts | Accounts provided by the operating system |
| Local Users | Accounts managed by an individual computer |
| Domain Users | Accounts centrally managed through Active Directory |

### Account Architecture

```text
Windows User Accounts
│
├── Built-in Accounts
├── Service Accounts
├── Local User Accounts
└── Domain User Accounts
```

Each account operates according to its assigned permissions, group memberships, and applicable security policies.

---

## Default Local User Accounts

Windows provides several built-in accounts for system administration and operating system functionality.

| Account | Description |
| --- | --- |
| `Administrator` | Built-in account used for local administrative operations |
| `DefaultAccount` | System-managed account used by certain Windows components |
| `Guest` | Limited-access account intended for temporary users |
| `WDAGUtilityAccount` | System-managed account associated with Windows Defender Application Guard |

Account availability and default configuration may vary depending on the Windows version and installed features.

The built-in Guest account is normally disabled and should remain disabled unless an approved operational requirement exists.

### Security Considerations

- Avoid unnecessary use of the built-in Administrator account.
- Keep unused accounts disabled.
- Review administrative account permissions.
- Monitor unexpected account activation.
- Avoid shared administrative credentials.
- Follow the principle of least privilege.

---

## Introduction to Active Directory

Active Directory (AD) is a directory service that provides centralized identity and resource management within Windows enterprise environments.

Active Directory can manage:

- Users.
- Computers.
- Groups.
- Network resources.
- Organizational units.
- Group policies.
- Printers.
- File shares.
- Authentication.
- Domain trusts.
- Resource permissions.

### Active Directory Architecture

```text
Active Directory Domain
│
├── Domain Controllers
│   ├── Authentication
│   ├── Directory Services
│   └── Policy Management
│
├── Users
├── Computers
├── Groups
├── Organizational Units
├── Group Policies
└── Network Resources
```

Active Directory allows organizations to manage large numbers of users and computers from a centralized environment.

Domain membership does not automatically grant unrestricted access to domain resources. Access remains subject to authentication, authorization, permissions, and applicable policies.

---

## Local Users vs. Domain Users

Local and domain accounts differ primarily in where their identities are stored and how their access is managed.

| Feature | Local User | Domain User |
| --- | --- | --- |
| Account Management | Individual computer | Active Directory |
| Authentication | Local system | Domain infrastructure |
| Account Scope | Specific computer | Domain environment |
| Centralized Management | No | Yes |
| Group Policy | Local policies | Domain and local policies |
| Network Resource Access | Subject to authentication and permissions | Subject to domain authentication and permissions |
| Account Administration | Local administrator | Authorized domain administrator or delegated administrator |

### Local Account Example

```text
COMPUTERNAME\ExampleUser
```

### Domain Account Example

```text
EXAMPLE\ExampleUser
```

### User Principal Name Example

```text
ExampleUser@example.com
```

Domain users may authenticate to multiple domain resources, provided they have the necessary permissions and logon rights.

---

## Authentication vs. Authorization

Authentication and authorization are separate security concepts.

| Concept | Description |
| --- | --- |
| Authentication | Verifies the identity of a user or service |
| Authorization | Determines which resources and operations the authenticated identity may access |

### Authentication and Authorization Workflow

```text
User Requests Access
         |
         v
Authentication
         |
         v
Identity Verified
         |
         v
Authorization
         |
         v
Permissions Evaluated
         |
         v
Access Granted or Denied
```

Successful authentication does not necessarily mean that access to a particular resource will be granted.

---

## User Groups

Groups organize accounts according to their roles, responsibilities, and required permissions.

Instead of assigning permissions individually to hundreds of users, administrators can assign permissions to groups and manage access through group membership.

### Example

```text
Security Department
│
├── Security Analysts
├── Security Engineers
└── Security Administrators
```

Each group can receive permissions appropriate to its responsibilities.

### Benefits of Group-Based Management

- Simplifies permission management.
- Reduces administrative overhead.
- Supports role-based access control.
- Improves consistency.
- Supports least privilege.
- Simplifies security auditing.
- Reduces individual permission assignments.

---

## Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions according to organizational roles.

### Example

```text
User Account
     |
     v
Group Membership
     |
     v
Assigned Permissions
     |
     v
Authorized Resource Access
```

When a user's responsibilities change, administrators can modify the user's group memberships rather than individually changing every resource permission.

---

## Common Windows Local Groups

Windows includes several built-in groups with different responsibilities and access privileges.

| Group | Description |
| --- | --- |
| Administrators | Provides extensive administrative privileges |
| Users | Provides standard user access |
| Guests | Provides limited guest access |
| Backup Operators | Provides permissions associated with backup and restoration operations |
| Cryptographic Operators | Permits certain cryptographic operations |
| Device Owners | Permits certain system-wide configuration operations |
| Distributed COM Users | Permits authorized Distributed COM operations |
| Event Log Readers | Permits access to applicable Windows event logs |
| Hyper-V Administrators | Provides extensive Hyper-V administration permissions |
| IIS_IUSRS | Supports Internet Information Services functionality |
| Network Configuration Operators | Permits certain network configuration operations |
| Performance Log Users | Permits performance logging operations |
| Performance Monitor Users | Permits performance monitoring operations |
| Power Users | Legacy compatibility group |
| Remote Desktop Users | Supports authorized Remote Desktop access |
| Remote Management Users | Supports certain remote management operations |
| Replicator | Supports legacy replication functionality |
| System Managed Accounts Group | Contains accounts managed by the operating system |
| Access Control Assistance Operators | Supports remote authorization-related queries |

Membership in a group does not necessarily guarantee access to every associated service. Additional policies, permissions, and service configurations may apply.

---

## PowerShell Local Account Management

PowerShell provides native cmdlets for managing local users and groups.

These commands are provided through the following module:

```text
Microsoft.PowerShell.LocalAccounts
```

### Check Module Availability

```powershell
Get-Module -Name Microsoft.PowerShell.LocalAccounts -ListAvailable
```

### Display Available Commands

```powershell
Get-Command -Module Microsoft.PowerShell.LocalAccounts
```

### Discover User-Related Commands

```powershell
Get-Command *User*
```

### Discover Group-Related Commands

```powershell
Get-Command *Group*
```

---

## Common PowerShell Account Management Verbs

| Verb | Purpose |
| --- | --- |
| `Get` | Retrieves information |
| `New` | Creates an object |
| `Set` | Modifies an existing object |
| `Add` | Adds an object or membership |
| `Remove` | Removes an object or membership |
| `Enable` | Enables an account |
| `Disable` | Disables an account |
| `Rename` | Changes an object's name |

PowerShell uses consistent naming conventions across local and domain account management.

---

## Enumerating Local Users

The `Get-LocalUser` cmdlet retrieves information about local user accounts.

### Command

```powershell
Get-LocalUser
```

### Example Output

```text
Name               Enabled Description
----               ------- -----------
Administrator      False   Built-in administrative account
DefaultAccount     False   System-managed account
DLarusso           True    High kick specialist
Guest              False   Built-in guest account
sshd               True
WDAGUtilityAccount False   System-managed account
```

### Output Properties

| Property | Description |
| --- | --- |
| Name | Local account name |
| Enabled | Indicates whether the account is enabled |
| Description | Administrative description of the account |

---

## Retrieving a Specific Local User

### Command

```powershell
Get-LocalUser -Name "Administrator"
```

### Display All Available Properties

```powershell
Get-LocalUser -Name "Administrator" | Format-List *
```

### Display Selected Properties

```powershell
Get-LocalUser |
    Select-Object Name, Enabled, SID, LastLogon, Description
```

### Display Enabled Accounts

```powershell
Get-LocalUser |
    Where-Object { $_.Enabled -eq $true }
```

### Display Disabled Accounts

```powershell
Get-LocalUser |
    Where-Object { $_.Enabled -eq $false }
```

---

## Creating Local User Accounts

The `New-LocalUser` cmdlet creates local user accounts.

### Display Command Documentation

```powershell
Get-Help New-LocalUser
```

### Display Command Examples

```powershell
Get-Help New-LocalUser -Examples
```

### Prompt for a Password

```powershell
$Password = Read-Host -Prompt "Enter Account Password" -AsSecureString
```

### Create a Local User

```powershell
New-LocalUser -Name "JLawrence" -Password $Password
```

### Example Output

```text
Name      Enabled Description
----      ------- -----------
JLawrence True
```

### Create a User With Additional Properties

```powershell
New-LocalUser `
    -Name "ExampleUser" `
    -Password $Password `
    -FullName "Example User" `
    -Description "Authorized laboratory account"
```

The backtick character allows a PowerShell command to continue onto another line.

---

## New-LocalUser Parameters

| Parameter | Description |
| --- | --- |
| `-Name` | Specifies the account name |
| `-Password` | Specifies a password represented as a SecureString |
| `-NoPassword` | Creates an account without a password |
| `-FullName` | Specifies the user's full name |
| `-Description` | Specifies an account description |
| `-Disabled` | Creates the account in a disabled state |
| `-AccountExpires` | Specifies an account expiration date |
| `-AccountNeverExpires` | Specifies that the account does not expire |
| `-PasswordNeverExpires` | Specifies that the password does not expire |
| `-UserMayNotChangePassword` | Prevents the user from changing their password |

The original course demonstrates the `-NoPassword` parameter.

Passwordless local accounts can introduce security risks and should not be created without an approved operational requirement.

Creating a local account without a password does not automatically convert it into a Microsoft online account.

---

## SecureString Password Input

PowerShell supports password input through the `Read-Host` cmdlet.

### Command

```powershell
$Password = Read-Host -AsSecureString
```

### Example Input

```text
****************
```

### Command Breakdown

| Component | Description |
| --- | --- |
| `$Password` | Variable containing the returned value |
| `Read-Host` | Accepts interactive user input |
| `-AsSecureString` | Returns the input as a SecureString |

This approach avoids placing a plaintext password directly into the command string.

SecureString should not be treated as a complete credential-management or encryption solution.

---

## Modifying Local User Accounts

The `Set-LocalUser` cmdlet modifies an existing local account.

### Set a Password and Description

```powershell
$Password = Read-Host -AsSecureString

Set-LocalUser `
    -Name "JLawrence" `
    -Password $Password `
    -Description "CEO EagleFang"
```

### Verify Changes

```powershell
Get-LocalUser -Name "JLawrence"
```

### Example Output

```text
Name      Enabled Description
----      ------- -----------
JLawrence True    CEO EagleFang
```

### Modify an Account Description

```powershell
Set-LocalUser `
    -Name "JLawrence" `
    -Description "Updated account description"
```

---

## Set-LocalUser Parameters

| Parameter | Description |
| --- | --- |
| `-Name` | Identifies the account to modify |
| `-Password` | Updates the account password |
| `-Description` | Updates the account description |
| `-FullName` | Updates the user's full name |
| `-AccountExpires` | Updates the account expiration date |
| `-AccountNeverExpires` | Configures account expiration behavior |
| `-PasswordNeverExpires` | Configures password expiration behavior |
| `-UserMayChangePassword` | Configures whether the user may change their password |

Administrative privileges are generally required to modify other local user accounts.

---

## Local Account Lifecycle Management

### Disable an Account

```powershell
Disable-LocalUser -Name "ExampleUser"
```

### Enable an Account

```powershell
Enable-LocalUser -Name "ExampleUser"
```

### Rename an Account

```powershell
Rename-LocalUser `
    -Name "ExampleUser" `
    -NewName "ExampleUser2"
```

### Remove an Account

```powershell
Remove-LocalUser -Name "ExampleUser2" -Confirm
```

### Account Lifecycle

```text
Create Account
      |
      v
Configure Account
      |
      v
Assign Approved Permissions
      |
      v
Enable Account
      |
      v
Monitor Account Activity
      |
      v
Disable When No Longer Required
      |
      v
Remove According to Policy
```

Removing an account does not necessarily remove its associated Windows user profile or files.

Account deletion should follow applicable retention and administrative requirements.

---

## Enumerating Local Groups

The `Get-LocalGroup` cmdlet retrieves local group information.

### Command

```powershell
Get-LocalGroup
```

### Abbreviated Example Output

```text
Name                    Description
----                    -----------
Administrators          Administrative privileges
Backup Operators        Backup and restoration operations
Event Log Readers       Event log access
Guests                  Limited guest access
Remote Desktop Users    Remote Desktop access
Remote Management Users Remote management access
Users                   Standard user access
```

### Retrieve a Specific Group

```powershell
Get-LocalGroup -Name "Users"
```

### Display Group Properties

```powershell
Get-LocalGroup -Name "Users" | Format-List *
```

---

## Enumerating Local Group Membership

The `Get-LocalGroupMember` cmdlet identifies members of a specified local group.

### Command

```powershell
Get-LocalGroupMember -Name "Users"
```

### Example Output

```text
ObjectClass Name                            PrincipalSource
----------- ----                            ---------------
User        [HOSTNAME]\demo                 Local
User        [HOSTNAME]\JLawrence            Local
Group       NT AUTHORITY\Authenticated Users Unknown
Group       NT AUTHORITY\INTERACTIVE         Unknown
```

### Output Properties

| Property | Description |
| --- | --- |
| ObjectClass | Identifies whether the member is a user or group |
| Name | Identifies the security principal |
| PrincipalSource | Identifies the source of the security principal |

### Review Administrative Membership

```powershell
Get-LocalGroupMember -Name "Administrators"
```

### Review Remote Desktop Membership

```powershell
Get-LocalGroupMember -Name "Remote Desktop Users"
```

### Review Remote Management Membership

```powershell
Get-LocalGroupMember -Name "Remote Management Users"
```

These commands are useful during system administration, access reviews, and authorized security assessments.

---

## Creating Local Groups

The `New-LocalGroup` cmdlet creates a local group.

### Command

```powershell
New-LocalGroup `
    -Name "ExampleLabGroup" `
    -Description "Authorized laboratory group"
```

### Verify Group Creation

```powershell
Get-LocalGroup -Name "ExampleLabGroup"
```

Creating a group does not automatically grant it administrative privileges or resource permissions.

---

## Adding Members to Local Groups

The `Add-LocalGroupMember` cmdlet adds an account or another supported security principal to a local group.

### General Syntax

```powershell
Add-LocalGroupMember -Group "<GROUP>" -Member "<ACCOUNT>"
```

### Example

```powershell
Add-LocalGroupMember `
    -Group "ExampleLabGroup" `
    -Member "JLawrence"
```

### Verify Membership

```powershell
Get-LocalGroupMember -Name "ExampleLabGroup"
```

### Example Output

```text
ObjectClass Name                 PrincipalSource
----------- ----                 ---------------
User        [HOSTNAME]\JLawrence Local
```

### Command Breakdown

| Parameter | Description |
| --- | --- |
| `-Group` | Identifies the destination local group |
| `-Member` | Identifies the account or security principal being added |

The original course demonstrates adding a user to the Remote Desktop Users group.

Membership in that group is security-sensitive and should only be assigned when remote access is authorized.

---

## Removing Local Group Membership

The `Remove-LocalGroupMember` cmdlet removes a member from a local group.

### Example

```powershell
Remove-LocalGroupMember `
    -Group "ExampleLabGroup" `
    -Member "JLawrence" `
    -Confirm
```

### Verify Removal

```powershell
Get-LocalGroupMember -Name "ExampleLabGroup"
```

Removing a group membership does not delete the associated user account.

---

## Modifying and Removing Local Groups

### Modify a Group Description

```powershell
Set-LocalGroup `
    -Name "ExampleLabGroup" `
    -Description "Updated laboratory group"
```

### Rename a Group

```powershell
Rename-LocalGroup `
    -Name "ExampleLabGroup" `
    -NewName "ExampleLabGroup2"
```

### Remove a Group

```powershell
Remove-LocalGroup -Name "ExampleLabGroup2" -Confirm
```

Changes to groups may affect users, applications, and resources that depend on their assigned permissions.

---

## Security Identifiers

A Security Identifier (SID) is a unique identifier associated with a Windows security principal.

Windows uses SIDs internally when evaluating account and group permissions.

### Display the Current User's SID

```powershell
whoami /user
```

### Display Local User SIDs

```powershell
Get-LocalUser | Select-Object Name, SID
```

### Display Local Group SIDs

```powershell
Get-LocalGroup | Select-Object Name, SID
```

### Common Well-Known SIDs

| SID | Description |
| --- | --- |
| `S-1-5-18` | Local System |
| `S-1-5-19` | Local Service |
| `S-1-5-20` | Network Service |
| `S-1-5-32-544` | Built-in Administrators group |
| `S-1-5-32-545` | Built-in Users group |
| `S-1-5-32-546` | Built-in Guests group |
| `S-1-5-32-555` | Built-in Remote Desktop Users group |

SIDs are useful when account names have been changed or localized.

---

## Current User and Security Context

Windows provides commands for examining the current user's security context.

### Display Current User

```powershell
whoami
```

### Display User SID

```powershell
whoami /user
```

### Display Group Memberships

```powershell
whoami /groups
```

### Display Assigned Privileges

```powershell
whoami /priv
```

### Display Complete Security Context

```powershell
whoami /all
```

These commands were previously introduced in the Command Prompt section and can also be executed from PowerShell.

Group membership and assigned privileges should be evaluated together when reviewing a user's effective access.

---

## Managing Domain Users and Groups

Active Directory administration requires access to the appropriate management tools, domain infrastructure, and authorized permissions.

The official PowerShell module is:

```text
ActiveDirectory
```

The module provides functionality for managing:

- Domain users.
- Domain groups.
- Computer accounts.
- Organizational units.
- Group memberships.
- Directory objects.
- Domain information.
- Directory attributes.

---

## Remote Server Administration Tools

Remote Server Administration Tools (RSAT) provide administrative tools for managing Windows Server roles and features from supported Windows systems.

The Active Directory Domain Services and Lightweight Directory Services tools include the official ActiveDirectory PowerShell module.

### Display Available RSAT Features

```powershell
Get-WindowsCapability -Name RSAT* -Online
```

### Display RSAT Feature Names and Installation States

```powershell
Get-WindowsCapability -Name RSAT* -Online |
    Select-Object Name, State
```

### Install Active Directory Administration Tools

```powershell
Add-WindowsCapability `
    -Online `
    -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
```

### Example Output

```text
Path          :
Online        : True
RestartNeeded : False
```

Administrative privileges are generally required to install Windows capabilities.

RSAT availability depends on the Windows edition and operating system version.

---

## Installing All RSAT Features

The original course demonstrates installing every available RSAT feature.

```powershell
Get-WindowsCapability -Name RSAT* -Online |
    Add-WindowsCapability -Online
```

Installing all RSAT features may consume unnecessary storage and installation time.

Installing only the required Active Directory tools is generally preferable when additional RSAT functionality is not needed.

---

## Locating the ActiveDirectory Module

### Check Module Availability

```powershell
Get-Module -Name ActiveDirectory -ListAvailable
```

### Example Output

```text
ModuleType Version Name
---------- ------- ----
Manifest   1.0.1.0 ActiveDirectory
```

### Import the Module

```powershell
Import-Module ActiveDirectory
```

### Verify the Module Is Loaded

```powershell
Get-Module -Name ActiveDirectory
```

### Display Available Commands

```powershell
Get-Command -Module ActiveDirectory
```

### Display User Management Commands

```powershell
Get-Command -Module ActiveDirectory -Noun ADUser
```

### Display Group Management Commands

```powershell
Get-Command -Module ActiveDirectory -Noun ADGroup
```

Installing the module does not automatically provide domain administrative permissions.

---

## Active Directory Object Types

Active Directory stores information as directory objects.

| Object Type | Description |
| --- | --- |
| User | Represents a user identity |
| Group | Represents a collection of security principals or other supported objects |
| Computer | Represents a computer account |
| Organizational Unit | Organizes directory objects |
| Contact | Represents contact information |
| Group Policy Object | Contains centrally managed policy settings |

Each directory object contains attributes that describe its identity and configuration.

---

## Enumerating Active Directory Users

The `Get-ADUser` cmdlet retrieves domain user information.

### Retrieve All Domain Users

```powershell
Get-ADUser -Filter *
```

### Abbreviated Example Output

```text
DistinguishedName : CN=TSilver,CN=Users,DC=example,DC=com
Enabled           : True
GivenName         :
Name              : TSilver
ObjectClass       : user
ObjectGUID        : [REDACTED]
SamAccountName    : TSilver
SID               : [REDACTED]
Surname           :
UserPrincipalName :
```

### Filter Parameter

The following parameter retrieves all user objects matching the unrestricted filter:

```powershell
-Filter *
```

Large Active Directory environments may contain thousands of user accounts.

Targeted queries are generally more efficient when searching for specific accounts.

---

## Active Directory User Attributes

| Attribute | Description |
| --- | --- |
| DistinguishedName | Identifies the object's location within the directory hierarchy |
| Enabled | Indicates whether the account is enabled |
| GivenName | User's first name |
| Surname | User's last name |
| Name | Object name |
| ObjectClass | Identifies the directory object type |
| ObjectGUID | Globally unique object identifier |
| SamAccountName | Traditional Windows account logon name |
| SID | Security identifier |
| UserPrincipalName | User's principal logon name |
| Description | Administrative description |
| EmailAddress | User's email address |
| Office | Assigned office information |
| Title | User's organizational title |
| Department | User's department |

Not every attribute is returned by default.

Additional attributes can be requested using the `-Properties` parameter.

An enabled account is not necessarily able to authenticate successfully. Account lockout, expiration, logon restrictions, and other policies may still apply.

---

## Distinguished Names

A Distinguished Name (DN) identifies an object's location within the Active Directory hierarchy.

### Example

```text
CN=TSilver,CN=Users,DC=example,DC=com
```

### Distinguished Name Breakdown

| Component | Description |
| --- | --- |
| `CN=TSilver` | Common Name of the user object |
| `CN=Users` | Common Name of the containing directory container |
| `DC=example` | Domain Component |
| `DC=com` | Domain Component |

### Additional Example

```text
CN=ExampleUser,OU=Security,DC=example,DC=com
```

| Component | Description |
| --- | --- |
| `CN` | Common Name |
| `OU` | Organizational Unit |
| `DC` | Domain Component |

### Directory Relationship

```text
example.com
│
├── Users
│   └── TSilver
│
└── Security (OU)
    └── ExampleUser
```

A Distinguished Name may change when an object is renamed or moved within the directory.

---

## Retrieving a Specific Domain User

The `-Identity` parameter identifies a specific Active Directory user.

### Command

```powershell
Get-ADUser -Identity TSilver
```

### Supported Identity Types

| Identity Type | Description |
| --- | --- |
| Distinguished Name | Directory object path |
| GUID | Globally unique object identifier |
| SID | Security identifier |
| SamAccountName | Traditional account logon name |

### Example Output

```text
DistinguishedName : CN=TSilver,CN=Users,DC=example,DC=com
Enabled           : True
Name              : TSilver
ObjectClass       : user
ObjectGUID        : [REDACTED]
SamAccountName    : TSilver
SID               : [REDACTED]
```

---

## Retrieving Additional User Properties

### Retrieve All Available Properties

```powershell
Get-ADUser -Identity TSilver -Properties *
```

### Retrieve Specific Additional Properties

```powershell
Get-ADUser `
    -Identity TSilver `
    -Properties Description, EmailAddress, Department
```

### Display Selected Properties

```powershell
Get-ADUser `
    -Identity TSilver `
    -Properties Description, EmailAddress, Department |
    Select-Object Name, Enabled, Description, EmailAddress, Department
```

### Properties vs. Select-Object

| Component | Purpose |
| --- | --- |
| `-Properties` | Requests additional attributes from Active Directory |
| `Select-Object` | Selects properties from returned PowerShell objects |
| `Format-Table` | Formats returned information for terminal display |
| `Format-List` | Displays properties in list format |

Requesting only necessary properties is generally more efficient than retrieving every available attribute.

---

## Filtering Active Directory Users

The `-Filter` parameter allows administrators to search for users according to specific attributes.

### Retrieve Enabled Users

```powershell
Get-ADUser -Filter { Enabled -eq $true }
```

### Retrieve Disabled Users

```powershell
Get-ADUser -Filter { Enabled -eq $false }
```

### Search by Email Address

```powershell
Get-ADUser `
    -Filter { EmailAddress -like '*@example.com' } `
    -Properties EmailAddress
```

### Search by Account Name

```powershell
Get-ADUser -Filter { SamAccountName -like 'Example*' }
```

### Search by Department

```powershell
Get-ADUser `
    -Filter { Department -eq 'Security' } `
    -Properties Department
```

### Display Filtered Results

```powershell
Get-ADUser `
    -Filter { Department -eq 'Security' } `
    -Properties Department |
    Format-Table Name, Enabled, Department
```

---

## Common Filtering Operators

| Operator | Description |
| --- | --- |
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-like` | Matches a wildcard pattern |
| `-notlike` | Does not match a wildcard pattern |
| `-gt` | Greater than |
| `-ge` | Greater than or equal to |
| `-lt` | Less than |
| `-le` | Less than or equal to |
| `-and` | Logical AND |
| `-or` | Logical OR |
| `-not` | Logical negation |

Active Directory filters support a defined set of operators and syntax rules.

Not every general PowerShell expression is supported by the Active Directory filter language.

---

## Creating Active Directory Users

The `New-ADUser` cmdlet creates a new Active Directory user object.

Creating domain accounts requires appropriate delegated permissions and compliance with organizational account-management policies.

### Display Command Documentation

```powershell
Get-Help New-ADUser
```

### Display Command Examples

```powershell
Get-Help New-ADUser -Examples
```

### Original Course-Based Example

```powershell
New-ADUser `
    -Name "MTanaka" `
    -SamAccountName "MTanaka" `
    -Surname "Tanaka" `
    -GivenName "Mori" `
    -Office "Security" `
    -OtherAttributes @{
        'title' = "Sensei"
        'mail'  = "MTanaka@example.com"
    } `
    -AccountPassword (
        Read-Host -AsSecureString "AccountPassword"
    ) `
    -Enabled $true
```

### Command Breakdown

| Parameter | Description |
| --- | --- |
| `-Name` | Specifies the directory object's name |
| `-SamAccountName` | Explicitly specifies the account logon name |
| `-Surname` | Specifies the user's last name |
| `-GivenName` | Specifies the user's first name |
| `-Office` | Specifies office information |
| `-OtherAttributes` | Specifies additional directory attributes |
| `-AccountPassword` | Specifies the account password |
| `-Enabled` | Specifies whether the account is enabled |

The password must satisfy applicable domain password requirements before the account can be enabled successfully.

---

## PowerShell Hashtables

The previous command introduces a PowerShell hashtable.

### Syntax

```powershell
@{
    Key1 = "Value1"
    Key2 = "Value2"
}
```

### Example

```powershell
@{
    'title' = "Sensei"
    'mail'  = "MTanaka@example.com"
}
```

A hashtable stores information as key-value pairs.

### Hashtable Structure

```text
Hashtable
│
├── title → Sensei
└── mail  → MTanaka@example.com
```

Hashtables are frequently used in PowerShell for configuration data, parameter collections, and structured attributes.

---

## Verifying Domain Account Creation

### Retrieve the New User

```powershell
Get-ADUser -Identity MTanaka
```

### Retrieve Additional Attributes

```powershell
Get-ADUser `
    -Identity MTanaka `
    -Properties Title, Office, Mail
```

### Format the Results

```powershell
Get-ADUser `
    -Identity MTanaka `
    -Properties Title, Office, Mail |
    Format-Table Name, Enabled, GivenName, Surname, Title, Office, Mail
```

### Example Output

```text
Name    Enabled GivenName Surname Title  Office   Mail
----    ------- --------- ------- -----  ------   ----
MTanaka True    Mori      Tanaka  Sensei Security MTanaka@example.com
```

Verification is an important part of account administration.

Administrators should confirm that account attributes, permissions, and enabled states match the intended configuration.

---

## Understanding the PowerShell Pipeline

The pipe character passes objects from one PowerShell command to another.

### Example

```powershell
Get-ADUser -Identity MTanaka -Properties * |
    Format-Table Name, Enabled, GivenName, Surname
```

### Pipeline Workflow

```text
Get-ADUser
     |
     v
Active Directory User Object
     |
     v
PowerShell Pipeline
     |
     v
Format-Table
     |
     v
Formatted Terminal Output
```

Unlike traditional CMD pipelines, PowerShell pipelines commonly transfer structured objects rather than plain text.

---

## Modifying Active Directory Users

The `Set-ADUser` cmdlet modifies existing Active Directory user objects.

### Modify a User Description

```powershell
Set-ADUser `
    -Identity MTanaka `
    -Description "Security department account"
```

### Verify the Modification

```powershell
Get-ADUser -Identity MTanaka -Properties Description
```

### Example Output

```text
Description       : Security department account
DistinguishedName : CN=MTanaka,CN=Users,DC=example,DC=com
Enabled           : True
GivenName         : Mori
Name              : MTanaka
ObjectClass       : user
ObjectGUID        : [REDACTED]
SamAccountName    : MTanaka
SID               : [REDACTED]
Surname           : Tanaka
```

### Modify Additional Attributes

```powershell
Set-ADUser `
    -Identity MTanaka `
    -Department "Security" `
    -Office "Security Operations"
```

### Verify Selected Attributes

```powershell
Get-ADUser `
    -Identity MTanaka `
    -Properties Department, Office |
    Select-Object Name, Department, Office
```

---

## Active Directory Account Lifecycle

### Disable a Domain Account

```powershell
Disable-ADAccount -Identity MTanaka
```

### Enable a Domain Account

```powershell
Enable-ADAccount -Identity MTanaka
```

### Verify Account Status

```powershell
Get-ADUser -Identity MTanaka |
    Select-Object Name, Enabled
```

### Remove a Domain Account

```powershell
Remove-ADUser -Identity MTanaka -Confirm
```

These operations require appropriate authorization.

Disabling an account before permanent removal may be preferable when organizational retention or investigation requirements apply.

---

## Active Directory Groups

Active Directory groups simplify centralized resource access and permission management.

Groups can contain supported directory objects, including:

- User accounts.
- Computer accounts.
- Other groups.
- Service account identities.

### Group Categories

| Category | Description |
| --- | --- |
| Security | Used to assign permissions and access rights |
| Distribution | Primarily used for email distribution |

### Group Scopes

| Scope | General Purpose |
| --- | --- |
| Domain Local | Commonly used to assign permissions to resources within a domain |
| Global | Commonly used to organize accounts from the same domain |
| Universal | Commonly used to organize supported objects across domains within a forest |

Group membership rules depend on the group scope, domain relationships, and directory configuration.

---

## Enumerating Active Directory Groups

The `Get-ADGroup` cmdlet retrieves Active Directory group objects.

### Retrieve All Groups

```powershell
Get-ADGroup -Filter *
```

### Retrieve a Specific Group

```powershell
Get-ADGroup -Identity "Domain Users"
```

### Display Group Information

```powershell
Get-ADGroup -Filter * |
    Select-Object Name, GroupCategory, GroupScope
```

### Display Security Groups

```powershell
Get-ADGroup -Filter { GroupCategory -eq 'Security' }
```

### Display Distribution Groups

```powershell
Get-ADGroup -Filter { GroupCategory -eq 'Distribution' }
```

---

## Enumerating Domain Group Membership

The `Get-ADGroupMember` cmdlet retrieves members of an Active Directory group.

### Command

```powershell
Get-ADGroupMember -Identity "Domain Users"
```

### Display Selected Member Properties

```powershell
Get-ADGroupMember -Identity "Domain Users" |
    Select-Object Name, SamAccountName, ObjectClass
```

### Review Administrative Group Membership

```powershell
Get-ADGroupMember -Identity "Domain Admins"
```

### Retrieve Nested Group Members

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

Recursive enumeration helps identify members reached through nested groups.

It does not necessarily provide every intermediate group relationship or every form of effective permission.

---

## Enumerating a User's Domain Group Memberships

### Command

```powershell
Get-ADPrincipalGroupMembership -Identity MTanaka
```

### Display Selected Properties

```powershell
Get-ADPrincipalGroupMembership -Identity MTanaka |
    Select-Object Name, GroupCategory, GroupScope
```

### Alternative Attribute Query

```powershell
Get-ADUser -Identity MTanaka -Properties MemberOf |
    Select-Object -ExpandProperty MemberOf
```

The `MemberOf` attribute does not normally include the user's primary group and does not represent every transitive group membership.

---

## Nested Group Membership

Active Directory groups may contain other groups.

This can cause users to inherit access through indirect group relationships.

### Example

```text
Security Resource Access
│
└── Security Department
    │
    └── Security Analysts
        │
        ├── Analyst01
        ├── Analyst02
        └── Analyst03
```

In this example, the analyst accounts may receive permissions assigned to the parent group through nested membership.

### Security Risks

- Excessive inherited permissions.
- Unnecessary administrative access.
- Difficult-to-audit permission relationships.
- Unauthorized access to sensitive resources.
- Privilege accumulation over time.

Administrators should review both direct and indirect group memberships.

---

## AGDLP Permission Management

AGDLP is a common Active Directory permission-management model.

```text
Accounts
    |
    v
Global Groups
    |
    v
Domain Local Groups
    |
    v
Permissions
```

### Component Breakdown

| Component | Description |
| --- | --- |
| A | Accounts |
| G | Global Groups |
| DL | Domain Local Groups |
| P | Permissions |

### Example

```text
Security Analyst Account
          |
          v
Global Group: Security Analysts
          |
          v
Domain Local Group: Security Share Readers
          |
          v
Read Permission: Security File Share
```

This approach separates organizational roles from resource permissions and can simplify access management.

---

## Local vs. Domain Management Commands

| Operation | Local Accounts | Active Directory |
| --- | --- | --- |
| Retrieve Users | `Get-LocalUser` | `Get-ADUser` |
| Create User | `New-LocalUser` | `New-ADUser` |
| Modify User | `Set-LocalUser` | `Set-ADUser` |
| Enable Account | `Enable-LocalUser` | `Enable-ADAccount` |
| Disable Account | `Disable-LocalUser` | `Disable-ADAccount` |
| Remove User | `Remove-LocalUser` | `Remove-ADUser` |
| Retrieve Groups | `Get-LocalGroup` | `Get-ADGroup` |
| Create Group | `New-LocalGroup` | `New-ADGroup` |
| Modify Group | `Set-LocalGroup` | `Set-ADGroup` |
| Remove Group | `Remove-LocalGroup` | `Remove-ADGroup` |
| Retrieve Members | `Get-LocalGroupMember` | `Get-ADGroupMember` |
| Add Members | `Add-LocalGroupMember` | `Add-ADGroupMember` |
| Remove Members | `Remove-LocalGroupMember` | `Remove-ADGroupMember` |

---

## CMD vs. PowerShell Account Enumeration

| Operation | CMD | PowerShell |
| --- | --- | --- |
| Current User | `whoami` | `whoami` |
| Local Users | `net user` | `Get-LocalUser` |
| Local Groups | `net localgroup` | `Get-LocalGroup` |
| Local Group Members | `net localgroup Administrators` | `Get-LocalGroupMember -Name "Administrators"` |
| Domain Users | `net user /domain` | `Get-ADUser -Filter *` |
| Domain Groups | `net group /domain` | `Get-ADGroup -Filter *` |
| Current User Groups | `whoami /groups` | `whoami /groups` |
| Current User Privileges | `whoami /priv` | `whoami /priv` |

PowerShell provides structured objects that can be filtered, selected, sorted, and exported.

---

## Why User and Group Enumeration Is Important

User and group enumeration helps administrators and security professionals understand the identity and permission structure of an environment.

Common security misconfigurations include:

- Excessive user permissions.
- Unnecessary administrative memberships.
- Weak or missing passwords.
- Unused enabled accounts.
- Excessive nested group memberships.
- Improperly configured service accounts.
- Unnecessary remote access permissions.
- Accounts with inappropriate password expiration settings.
- Privileges retained after organizational role changes.

These misconfigurations may increase the risk of unauthorized access, privilege escalation, and lateral movement.

---

## Principle of Least Privilege

The principle of least privilege requires users, services, and applications to receive only the permissions necessary to perform their authorized responsibilities.

### Example

```text
Standard User
      |
      v
Required Business Permissions
      |
      v
Authorized Resources Only
```

### Excessive Permission Example

```text
Standard User
      |
      v
Unnecessary Administrative Membership
      |
      v
Excessive System Access
      |
      v
Increased Security Risk
```

Permissions should be periodically reviewed and adjusted according to current operational requirements.

---

## BloodHound and Active Directory Analysis

BloodHound is a graphical security analysis tool used to examine relationships within identity environments.

It can assist authorized security professionals with identifying:

- Nested group relationships.
- Excessive administrative permissions.
- Privileged account relationships.
- Potential attack paths.
- Complex access-control relationships.
- Identity security misconfigurations.

### Conceptual Relationship

```text
Active Directory Objects
           |
           v
Authorized Relationship Collection
           |
           v
BloodHound Analysis
           |
           v
Permission Relationship Graph
           |
           v
Security Findings
           |
           v
Remediation
```

### Project Repository

[BloodHound](https://github.com/BloodHoundAD/BloodHound)

---

## Security Monitoring and User Management

Security analysts should monitor account and group changes because unauthorized modifications may indicate account compromise, persistence, or privilege escalation.

### Suspicious Account Activity

| Activity | Potential Security Concern |
| --- | --- |
| Unexpected account creation | Unauthorized account or persistence |
| Unexpected account activation | Unauthorized access |
| Administrative group modification | Potential privilege escalation |
| Unapproved password reset | Possible account takeover |
| Unexpected account deletion | Unauthorized modification or disruption |
| Unusual remote access membership | Unauthorized remote access |
| Unexpected service account changes | Potential service account compromise |
| Unapproved directory attribute modification | Unauthorized directory changes |

These activities require investigation and are not independently proof of malicious behavior.

---

## Windows Security Event IDs

Windows Security logs can provide evidence of account and group management operations.

### User Account Management Events

| Event ID | Description |
| --- | --- |
| `4720` | User account created |
| `4722` | User account enabled |
| `4723` | Attempt to change an account password |
| `4724` | Attempt to reset an account password |
| `4725` | User account disabled |
| `4726` | User account deleted |
| `4738` | User account changed |
| `4740` | User account locked out |
| `4767` | User account unlocked |
| `4781` | Account name changed |

### Security Group Management Events

| Event ID | Description |
| --- | --- |
| `4727` | Security-enabled global group created |
| `4728` | Member added to a security-enabled global group |
| `4729` | Member removed from a security-enabled global group |
| `4730` | Security-enabled global group deleted |
| `4731` | Security-enabled local group created |
| `4732` | Member added to a security-enabled local group |
| `4733` | Member removed from a security-enabled local group |
| `4734` | Security-enabled local group deleted |
| `4735` | Security-enabled local group changed |
| `4737` | Security-enabled global group changed |
| `4754` | Security-enabled universal group created |
| `4755` | Security-enabled universal group changed |
| `4756` | Member added to a security-enabled universal group |
| `4757` | Member removed from a security-enabled universal group |
| `4758` | Security-enabled universal group deleted |

### Authentication and Privilege Events

| Event ID | Description |
| --- | --- |
| `4624` | Successful account logon |
| `4625` | Failed account logon |
| `4634` | Account logoff |
| `4648` | Logon attempted using explicit credentials |
| `4672` | Special privileges assigned to a new logon |
| `4768` | Kerberos authentication ticket requested |
| `4769` | Kerberos service ticket requested |
| `4771` | Kerberos pre-authentication failed |
| `4776` | Credential validation attempted |

Event availability depends on the applicable audit policy, account type, and system role.

Domain account management events are generally recorded on the domain controller processing the operation.

---

## Investigating Account Creation Events

### Query Event ID 4720

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4720
}
```

### Retrieve Recent Account Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    ID        = 4720
    StartTime = (Get-Date).AddDays(-7)
}
```

This query retrieves account creation events recorded within the previous seven days, provided the events are available and the current user has permission to read them.

---

## Investigating Group Membership Changes

### Query Local Security Group Additions

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4732
}
```

### Query Global Security Group Additions

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4728
}
```

### Query Multiple Group Membership Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4728, 4729, 4732, 4733, 4756, 4757
}
```

### Display Selected Event Information

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID      = 4732
} |
    Select-Object TimeCreated, Id, MachineName, Message
```

---

## SOC Investigation Workflow

When investigating unexpected user or group changes, analysts should collect evidence and determine whether the activity was authorized.

```text
Account or Group Change Detected
               |
               v
Identify Affected Account
               |
               v
Identify Account Performing Change
               |
               v
Identify Modified Group or Attribute
               |
               v
Review Timestamp and Source System
               |
               v
Correlate Authentication Events
               |
               v
Review Approved Change Records
               |
               v
Determine Security Impact
               |
               v
Classify and Document Findings
```

### Evidence to Collect

| Evidence | Purpose |
| --- | --- |
| Target Account | Identifies the affected account |
| Subject Account | Identifies the account performing the operation |
| Security Identifier | Identifies the security principal |
| Group Name | Identifies the affected group |
| Event ID | Identifies the operation type |
| Timestamp | Establishes when the operation occurred |
| Source System | Identifies the system recording the event |
| Logon ID | Supports event correlation |
| Change Authorization | Establishes whether the activity was approved |
| Effective Permissions | Helps determine potential security impact |

---

## MITRE ATT&CK Mapping

Unauthorized user and group activity may correspond to the following MITRE ATT&CK techniques.

| Technique ID | Technique | Relevant Activity |
| --- | --- | --- |
| T1087 | Account Discovery | Account enumeration |
| T1087.001 | Local Account | Local account discovery |
| T1087.002 | Domain Account | Domain account discovery |
| T1069 | Permission Groups Discovery | Group and permission discovery |
| T1069.001 | Local Groups | Local group enumeration |
| T1069.002 | Domain Groups | Domain group enumeration |
| T1136 | Create Account | Unauthorized account creation |
| T1136.001 | Local Account | Unauthorized local account creation |
| T1136.002 | Domain Account | Unauthorized domain account creation |
| T1098 | Account Manipulation | Unauthorized account modification |
| T1098.007 | Additional Local or Domain Groups | Unauthorized group membership changes |
| T1078 | Valid Accounts | Unauthorized use of legitimate accounts |
| T1078.002 | Domain Accounts | Unauthorized use of domain accounts |
| T1078.003 | Local Accounts | Unauthorized use of local accounts |

Legitimate administrative operations may produce similar activity.

Security classifications require supporting evidence, authorization context, and investigation.

---

## Defensive Best Practices

- Enforce the principle of least privilege.
- Review privileged group memberships regularly.
- Disable unused accounts.
- Remove unnecessary remote access permissions.
- Monitor account creation and modification.
- Monitor administrative group changes.
- Enforce appropriate password policies.
- Implement multifactor authentication where supported.
- Separate administrative and standard user accounts.
- Review service account permissions.
- Audit nested group memberships.
- Document approved account and permission changes.
- Review account activity during employee role changes.
- Remove access according to approved offboarding procedures.
- Centralize security logs where appropriate.
- Investigate unexpected account-management activity.

---

## Command Reference Cheat Sheet

### Local User Management

| Command | Description |
| --- | --- |
| `Get-LocalUser` | Displays local user accounts |
| `Get-LocalUser -Name <USER>` | Retrieves a specific local user |
| `New-LocalUser` | Creates a local user |
| `Set-LocalUser` | Modifies a local user |
| `Enable-LocalUser` | Enables a local account |
| `Disable-LocalUser` | Disables a local account |
| `Rename-LocalUser` | Renames a local account |
| `Remove-LocalUser` | Removes a local account |
| `Read-Host -AsSecureString` | Prompts for SecureString input |

### Local Group Management

| Command | Description |
| --- | --- |
| `Get-LocalGroup` | Displays local groups |
| `Get-LocalGroupMember` | Displays local group members |
| `New-LocalGroup` | Creates a local group |
| `Set-LocalGroup` | Modifies a local group |
| `Rename-LocalGroup` | Renames a local group |
| `Remove-LocalGroup` | Removes a local group |
| `Add-LocalGroupMember` | Adds a local group member |
| `Remove-LocalGroupMember` | Removes a local group member |

### Active Directory Module Management

| Command | Description |
| --- | --- |
| `Get-WindowsCapability -Name RSAT* -Online` | Displays available RSAT capabilities |
| `Add-WindowsCapability -Online -Name <NAME>` | Installs a Windows capability |
| `Get-Module -Name ActiveDirectory -ListAvailable` | Checks ActiveDirectory module availability |
| `Import-Module ActiveDirectory` | Imports the ActiveDirectory module |
| `Get-Command -Module ActiveDirectory` | Displays ActiveDirectory commands |

### Domain User Management

| Command | Description |
| --- | --- |
| `Get-ADUser -Filter *` | Retrieves all domain users |
| `Get-ADUser -Identity <USER>` | Retrieves a specific domain user |
| `Get-ADUser -Identity <USER> -Properties *` | Retrieves additional user properties |
| `New-ADUser` | Creates a domain user |
| `Set-ADUser` | Modifies a domain user |
| `Enable-ADAccount` | Enables a domain account |
| `Disable-ADAccount` | Disables a domain account |
| `Remove-ADUser` | Removes a domain user |

### Domain Group Management

| Command | Description |
| --- | --- |
| `Get-ADGroup -Filter *` | Retrieves domain groups |
| `Get-ADGroup -Identity <GROUP>` | Retrieves a specific domain group |
| `Get-ADGroupMember -Identity <GROUP>` | Retrieves group members |
| `Get-ADGroupMember -Identity <GROUP> -Recursive` | Retrieves nested group members |
| `Get-ADPrincipalGroupMembership -Identity <USER>` | Retrieves group membership information |
| `New-ADGroup` | Creates a domain group |
| `Set-ADGroup` | Modifies a domain group |
| `Add-ADGroupMember` | Adds a domain group member |
| `Remove-ADGroupMember` | Removes a domain group member |
| `Remove-ADGroup` | Removes a domain group |

### Security Context and Monitoring

| Command | Description |
| --- | --- |
| `whoami` | Displays the current user |
| `whoami /user` | Displays the current user's SID |
| `whoami /groups` | Displays current security group memberships |
| `whoami /priv` | Displays assigned privileges |
| `whoami /all` | Displays complete security context |
| `Get-WinEvent` | Retrieves Windows event records |
| `Get-Command *User*` | Discovers user-related commands |
| `Get-Command *Group*` | Discovers group-related commands |

---

## Key Takeaways

- Windows supports local, domain, built-in, and service accounts.
- Active Directory provides centralized identity and resource management.
- Authentication verifies identity.
- Authorization determines permitted access.
- Domain membership does not automatically grant unrestricted access.
- Groups simplify permission management.
- Group membership supports role-based access control.
- Nested groups can introduce indirect permission relationships.
- Get-LocalUser enumerates local user accounts.
- Get-LocalGroup enumerates local groups.
- Get-LocalGroupMember displays local group membership.
- New-LocalUser creates local accounts.
- Set-LocalUser modifies local accounts.
- Read-Host -AsSecureString avoids placing passwords directly into command strings.
- RSAT provides official Active Directory administration tools.
- The ActiveDirectory module provides domain administration commands.
- Get-ADUser retrieves domain user information.
- The Identity parameter identifies a specific directory object.
- The Filter parameter searches directory objects by attributes.
- The Properties parameter retrieves additional attributes.
- New-ADUser creates domain users.
- Set-ADUser modifies domain user attributes.
- Get-ADGroup retrieves domain group information.
- Get-ADGroupMember retrieves domain group memberships.
- SIDs uniquely identify security principals.
- Excessive permissions increase security risks.
- Windows Security logs provide account and group management evidence.
- BloodHound can help visualize complex identity relationships.
- Account and permission changes should follow approved administrative procedures.

---

## Official References

### Microsoft Documentation

- [Windows Local Accounts](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
- [Microsoft.PowerShell.LocalAccounts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/)
- [Get-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser)
- [New-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser)
- [Set-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/set-localuser)
- [Get-LocalGroup](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroup)
- [Get-LocalGroupMember](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember)
- [Remote Server Administration Tools](https://learn.microsoft.com/en-us/windows-server/remote/remote-server-administration-tools)
- [ActiveDirectory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Active Directory Naming Properties](https://learn.microsoft.com/en-us/windows/win32/ad/naming-properties)
- [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser)
- [New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser)
- [Set-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-aduser)
- [Get-ADGroup](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroup)
- [Get-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember)
- [Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)

### Hack The Box Academy

- [Introduction to Active Directory](https://academy.hackthebox.com/course/preview/introduction-to-active-directory)
- [Active Directory Enumeration and Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks)
- [Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)

### Security References

- [BloodHound](https://github.com/BloodHoundAD/BloodHound)
- [MITRE ATT&CK - Account Discovery](https://attack.mitre.org/techniques/T1087/)
- [MITRE ATT&CK - Permission Groups Discovery](https://attack.mitre.org/techniques/T1069/)
- [MITRE ATT&CK - Create Account](https://attack.mitre.org/techniques/T1136/)
- [MITRE ATT&CK - Account Manipulation](https://attack.mitre.org/techniques/T1098/)
- [MITRE ATT&CK - Valid Accounts](https://attack.mitre.org/techniques/T1078/)

---
Question 1
What resource can provide Windows environments with directory services to manage users, computers, and more? (full name not abbreviation)
- **Answer:** [REDACTED]


Question 2
What PowerShell Cmdlet will display all LOCAL users on a host?
- **Answer:** [REDACTED]


Question 3
Connect to the target host and search for a domain user with the given name of Robert. What is this users Surname?
- **Answer:** [REDACTED]
---
