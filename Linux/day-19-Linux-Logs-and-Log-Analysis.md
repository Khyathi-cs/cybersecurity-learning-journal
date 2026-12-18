# Day 19 – Linux Logs and Log Analysis

## 1. What is a Log?
A log is a record of events that happen in a computer system.

Examples:
- User login activity.
- Failed login attempts.
- Service start and stop events.
- Application errors.
- System errors.

## 2. Importance of Logs in Cybersecurity
Logs help SOC Analysts:
- Detect failed login attempts.
- Investigate suspicious user activity.
- Identify system errors.
- Monitor services.
- Investigate security incidents.

## 3. Important Linux Log Locations

| Log File | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication events on Debian/Ubuntu |
| `/var/log/secure` | Authentication events on some RHEL systems |
| `/var/log/syslog` | General system messages on Debian/Ubuntu |
| `/var/log/messages` | General system messages on some RHEL systems |
| `/var/log/kern.log` | Kernel-related messages where configured |

## 4. Important Log Commands

| Command | Purpose |
|---|---|
| `cat filename` | Displays file contents |
| `less filename` | Reads a file page by page |
| `tail filename` | Displays last 10 lines |
| `tail -n 20 filename` | Displays last 20 lines |
| `tail -f filename` | Monitors new log entries |
| `grep "failed" filename` | Searches for matching text |
| `grep -i "failed" filename` | Searches without case sensitivity |
| `grep -n "error" filename` | Displays matching line numbers |

## 5. What is journalctl?
journalctl is a command used to view logs collected by systemd-journald.

Important commands:
- `journalctl`
- `journalctl -n 20`
- `journalctl -b`
- `journalctl -u ssh`
- `journalctl -f`

## 6. What is a Brute-force Attack?
A brute-force attack is an attempt to guess a password by trying many possible combinations.

Repeated failed login attempts may indicate a brute-force attempt and should be investigated.

## 7. Importance in SOC
- Monitoring authentication logs.
- Detecting repeated failed logins.
- Investigating suspicious activity.
- Identifying unusual system events.
- Collecting evidence during security incidents.

## 8. What I Learned
- Meaning and importance of logs.
- Linux log locations.
- Reading logs using cat and less.
- Monitoring logs using tail.
- Searching logs using grep.
- Viewing system journal using journalctl.
- Basic login investigation.

## Day 19 Status
Linux Logs and Log Analysis – Learning in Progress.
