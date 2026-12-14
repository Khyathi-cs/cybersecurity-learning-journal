
# Day 15 – Linux File Permissions and Ownership

## 1. What are Linux File Permissions?

File permissions control who can access files and directories and what actions they can perform.

Linux has three permission categories:

- User (u) – File owner.
- Group (g) – Members of the file's group.
- Others (o) – Everyone else.

## 2. Three Basic Permissions

| Permission | Meaning | Number |
|---|---|---|
| Read (r) | View file contents | 4 |
| Write (w) | Modify file contents | 2 |
| Execute (x) | Execute a file | 1 |

For directories:
- Read: List directory entries.
- Write: Create, delete or rename entries.
- Execute: Enter or traverse the directory.

## 3. Understanding ls -l

Command:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 alice developers 120 Dec 14 10:30 notes.txt
```

Permission breakdown:

- First character: File type.
- Next three characters: Owner permissions.
- Next three characters: Group permissions.
- Last three characters: Others permissions.

File types:
- `-` Regular file.
- `d` Directory.
- `l` Symbolic link.

## 4. Permission Numbers

| Permission | Number |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

Examples:

- 7 = rwx (4+2+1)
- 6 = rw- (4+2)
- 5 = r-x (4+1)
- 4 = r--
- 0 = ---

## 5. Understanding chmod

`chmod` means Change Mode. It changes file permissions.

Examples:

### Give owner full permissions
```bash
chmod 700 notes.txt
```

### Give owner read/write and others read
```bash
chmod 644 notes.txt
```

### Give everyone full permissions
```bash
chmod 777 notes.txt
```

This is generally unsafe for sensitive files.

### Symbolic permissions

```bash
chmod u+x script.sh
```
Adds execute permission to the owner.

```bash
chmod g-w notes.txt
```
Removes group write permission.

```bash
chmod o-r notes.txt
```
Removes read permission from others.

## 6. Understanding chown

`chown` means Change Owner.

It changes the owner or group of a file.

### Change owner
```bash
chown alice notes.txt
```

### Change owner and group
```bash
chown alice:developers notes.txt
```

Administrative privileges may be required.

## 7. What is sudo?

`sudo` means Superuser Do.

It allows an authorised user to execute commands with elevated privileges.

Example:

```bash
sudo apt update
```

It is commonly used for administrative tasks.

## 8. What is Privilege Escalation?

Privilege escalation occurs when a user or attacker gains higher permissions than they originally had.

Example:
- An attacker gains access to an ordinary user account.
- The attacker attempts to obtain administrator privileges.
- This could allow access to sensitive system resources.

## 9. Practical Exercises

Practised using OverTheWire Bandit:

- Checked the current user using `whoami`.
- Checked user and group information using `id`.
- Created a temporary workspace using `mktemp -d`.
- Created files using `touch`.
- Added content using `echo`.
- Checked permissions using `ls -l`.
- Changed permissions using `chmod`.
- Practised numeric permissions such as 600 and 644.
- Practised symbolic permissions using `u+x` and `u-x`.
- Created a private directory using `mkdir`.
- Changed directory permissions using `chmod 700`.

## 10. Cybersecurity Importance

Linux permissions are important because:

- They prevent unauthorised file access.
- They protect sensitive information.
- They restrict modification of important files.
- They help enforce least privilege.
- Incorrect permissions can expose confidential data.
- Permission misconfigurations can contribute to security vulnerabilities.

## 11. Important Commands Summary

| Command | Purpose |
|---|---|
| ls -l | View file permissions |
| ls -ld folder | View directory permissions |
| whoami | Display current username |
| id | Display user and group IDs |
| chmod | Change file permissions |
| chown | Change file ownership |
| sudo | Execute authorised commands with elevated privileges |
| mktemp -d | Create temporary directory |

## 12. What I Learned Today

- Linux file permissions.
- Read, Write and Execute permissions.
- Users, groups and others.
- Understanding ls -l output.
- Numeric permission values.
- chmod command.
- chown command.
- sudo and administrative privileges.
- Privilege escalation.
- Importance of access control in cybersecurity.

## Day 15 Status

Linux File Permissions and Ownership – Practised.
