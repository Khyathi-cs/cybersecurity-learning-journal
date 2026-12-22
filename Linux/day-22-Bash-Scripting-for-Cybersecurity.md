# Day 22 – Bash Scripting for Cybersecurity

## 1. Introduction

Security automation means using scripts and tools to perform repetitive security tasks automatically.

Examples:
- Checking authentication logs.
- Counting failed login attempts.
- Collecting system information.
- Generating security reports.

Bash scripting helps Linux users automate tasks using commands.

## 2. Commands Learned

| Command | Purpose |
|---|---|
| `grep` | Searches for matching text |
| `grep -c` | Counts matching lines |
| `whoami` | Displays current username |
| `hostname` | Displays system hostname |
| `date` | Displays date and time |
| `echo` | Prints text |
| `if` | Checks a condition |

## 3. Variables and Command Substitution

A variable stores a value.

```bash
FAILED=3
echo "$FAILED"
```

Command substitution stores the output of a command:

```bash
FAILED=$(grep -c "Failed password" auth.log)
```

Here, the number of matching log lines is stored in `FAILED`.

## 4. Conditions in Security Scripts

```bash
if [ "$FAILED" -ge 3 ]
then
    echo "WARNING: Multiple failed login attempts detected!"
else
    echo "No major warning detected."
fi
```

The `-ge` operator means greater than or equal to.

Other comparison operators:
- `-eq`: Equal to
- `-ne`: Not equal to
- `-gt`: Greater than
- `-lt`: Less than
- `-ge`: Greater than or equal to
- `-le`: Less than or equal to

## 5. Security Automation Project

**Project:** Basic Failed Login Detection Script

Sample authentication log:

```text
Dec 22 10:10:01 server sshd: Failed password for user1 from 192.168.1.10
Dec 22 10:11:02 server sshd: Accepted password for user1 from 192.168.1.10
Dec 22 10:12:03 server sshd: Failed password for admin from 192.168.1.20
Dec 22 10:13:04 server sshd: Failed password for root from 192.168.1.20
Dec 22 10:14:05 server sshd: Accepted password for user2 from 192.168.1.30
```

Create the script `security-check.sh`:

```bash
#!/bin/bash

echo "===== SECURITY REPORT ====="

echo "Username:"
whoami

echo "Hostname:"
hostname

echo "Date and Time:"
date

echo "Checking failed login attempts..."

FAILED=$(grep -c "Failed password" auth.log)

echo "Failed login attempts: $FAILED"

if [ "$FAILED" -ge 3 ]
then
    echo "WARNING: Multiple failed login attempts detected!"
else
    echo "Status: No major warning detected."
fi

echo "===== REPORT COMPLETE ====="
```

Run the script:

```bash
bash security-check.sh
```

Expected failed login count: `3`.

## 6. How the Script Works

1. Displays a security report heading.
2. Collects the current username.
3. Displays the hostname.
4. Displays the date and time.
5. Searches `auth.log` for failed password entries.
6. Counts the matching lines.
7. Checks whether the count is at least 3.
8. Displays a warning or a normal status message.

The threshold of 3 is only for this practice exercise. Real security investigations require more context.

## 7. Why This Is Important in Cybersecurity

SOC analysts investigate authentication logs to identify suspicious login activity.

Bash scripts can help automate repetitive tasks, save time, and make basic log analysis easier.

This project demonstrates a beginner-level example of security automation.

## 8. What I Learned

- What security automation means.
- How Bash scripts can help cybersecurity professionals.
- How to use variables and command substitution.
- How to count failed login attempts using `grep -c`.
- How to use conditions in a security script.
- How to create a basic security report.
- How automation can support SOC operations.

## 9. Day 22 Status

**Topic:** Bash Scripting for Cybersecurity

**Practical:** Basic Failed Login Detection Script

**Status:** Completed after understanding the lesson, running the practical, and reviewing the script.
