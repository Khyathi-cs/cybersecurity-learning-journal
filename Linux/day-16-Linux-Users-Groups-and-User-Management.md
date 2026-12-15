Day 16 – Linux Users, Groups and User Management

1. What is a Linux User?

A user is an account that allows someone or a service to access a Linux system.

2. Types of Users

- Root User: Administrator with extensive system privileges.
- Normal User: Used for everyday activities with limited permissions.
- System User: Used by services and applications.

3. UID and GID

- UID: User ID, a unique number assigned to a user.
- GID: Group ID, a number assigned to a group.
- Root user has UID 0.

4. What is a Group?

A group is a collection of users. Groups make it easier to manage permissions for multiple users.

Example: Alice and Bob can belong to a group called "security-team".

5. Important Linux Commands

Command| Purpose
"whoami"| Shows current username
"id"| Shows UID, GID and groups
"groups"| Displays user groups
"cat /etc/passwd"| Displays account information
"cat /etc/group"| Displays group information
"sudo"| Runs an authorised command with elevated privileges
"su"| Switches user
"useradd"| Creates a user
"userdel"| Deletes a user
"groupadd"| Creates a group
"usermod"| Modifies a user

6. Important Linux Files

/etc/passwd

Stores basic user account information.

Example:
"alice:x:1000:1000:Alice:/home/alice:/bin/bash"

/etc/shadow

Stores password hashes and password-related information. Access is restricted.

/etc/group

Stores group information and membership details.

7. Importance in Cybersecurity

- Detecting unexpected user accounts.
- Monitoring administrator group membership.
- Identifying suspicious account changes.
- Understanding privilege escalation.
- Detecting possible attacker persistence.

8. What I Learned

- Types of Linux users.
- Root and normal user differences.
- UID and GID.
- Linux groups.
- Important account-management commands.
- "/etc/passwd", "/etc/shadow" and "/etc/group".

Day 16 Status

Linux Users, Groups and User Management – Learning in Progress.
