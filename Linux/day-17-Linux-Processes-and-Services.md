# Day 17 – Linux Processes and Services

## 1. What is a Process?
A process is a program that is currently running on a computer.

Every process has a unique Process ID (PID).

## 2. Parent and Child Processes
- Parent process: Starts another process.
- Child process: A process started by another process.

## 3. Important Process Commands

| Command | Purpose |
|---|---|
| `ps` | Displays processes |
| `ps aux` | Displays detailed process information |
| `top` | Monitors live processes |
| `htop` | Interactive process monitor |
| `pgrep` | Finds processes by name |
| `kill PID` | Sends a signal to a process |
| `kill -9 PID` | Forcefully terminates a process |

## 4. What is a Service?
A service is a program that runs in the background and provides a function to the system or other applications.

Examples:
- SSH service
- Web server
- Database service

## 5. What is systemd?
systemd is a system and service manager used by many Linux distributions.

Important commands:

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Checks SSH service status |
| `systemctl start ssh` | Starts a service |
| `systemctl stop ssh` | Stops a service |
| `systemctl restart ssh` | Restarts a service |
| `systemctl list-units --type=service` | Lists service units |

These commands may require administrator privileges.

## 6. What is a Daemon?
A daemon is a background process that performs tasks or provides services without direct user interaction.

Examples:
- `sshd`
- `cron`
- `systemd`

## 7. Importance in Cybersecurity
- Monitoring running processes.
- Identifying suspicious programs.
- Investigating unusual CPU and memory usage.
- Detecting malware running in the background.
- Investigating suspicious services and persistence.

## 8. What I Learned
- Meaning of processes and PIDs.
- Parent and child processes.
- Process monitoring commands.
- Background processes.
- Services, systemd and daemons.
- How SOC Analysts investigate suspicious processes.

## Day 17 Status
Linux Processes and Services – Learning in Progress.
