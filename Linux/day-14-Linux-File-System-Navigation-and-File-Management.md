
# Day 14 – Linux File System Navigation and File Management

## 1. Linux File Paths

A path specifies the location of a file or directory.

### Absolute Path
- Gives the complete location starting from the root directory.
- Example: `/home/bandit0/Documents`

### Relative Path
- Specifies a location relative to the current directory.
- Example: `cd Documents`

## 2. Important Linux Path Symbols

| Symbol | Meaning |
|---|---|
| / | Root directory |
| . | Current directory |
| .. | Parent directory |
| ~ | Current user's home directory |

## 3. Directory Navigation Commands

| Command | Purpose |
|---|---|
| pwd | Shows current directory |
| ls | Lists files and directories |
| ls -l | Displays detailed file information |
| ls -a | Displays hidden files |
| cd Documents | Enters Documents directory |
| cd .. | Moves to parent directory |
| cd ~ | Returns to home directory |

## 4. Creating Files and Directories

### Create a directory
```bash
mkdir cybersecurity
```

### Create a file
```bash
touch notes.txt
```

### Create multiple directories
```bash
mkdir logs reports evidence
```

### Create nested directories
```bash
mkdir -p investigations/incident1/logs
```

## 5. Copying Files

The `cp` command copies files.

### Copy a file
```bash
cp notes.txt backup.txt
```

### Copy a file into another directory
```bash
cp notes.txt reports/
```

## 6. Moving and Renaming Files

The `mv` command moves or renames files.

### Move a file
```bash
mv notes.txt reports/
```

### Rename a file
```bash
mv notes.txt incident-report.txt
```

## 7. Deleting Files and Directories

| Command | Purpose |
|---|---|
| rm file.txt | Deletes a file |
| rmdir folder | Deletes an empty directory |
| rm -r folder | Deletes a directory and its contents |

Important: Always verify the file or directory path before deleting anything.

## 8. Viewing File Information

### Check file type
```bash
file notes.txt
```

### View detailed file information
```bash
ls -l
```

### Display hidden files
```bash
ls -a
```

Linux hidden files generally begin with a dot.

Example:
- `.secret`
- `.config`
- `.hidden`

## 9. Writing Content into Files

### Write content into a file
```bash
echo "Hello Linux" > notes.txt
```

The `>` operator writes content and replaces existing file content.

### Read file contents
```bash
cat notes.txt
```

## 10. Practical Exercises

Practised using OverTheWire Bandit:

- Created a temporary workspace using `mktemp -d`.
- Navigated directories using `cd`.
- Created folders using `mkdir`.
- Created files using `touch`.
- Added content using `echo`.
- Read files using `cat`.
- Copied files using `cp`.
- Renamed files using `mv`.
- Identified hidden files using `ls -a`.
- Deleted files using `rm`.

## 11. Cybersecurity Importance

Linux file management is useful in cybersecurity because:

- Security analysts inspect system files and directories.
- Hidden files may require investigation.
- Log files help identify suspicious activity.
- File copies can help preserve investigation material.
- Directory navigation helps analysts locate important evidence.

## 12. Important Commands Summary

| Command | Function |
|---|---|
| pwd | Current directory |
| ls | List files |
| ls -l | Detailed listing |
| ls -a | Show hidden files |
| cd | Change directory |
| mkdir | Create directory |
| touch | Create file |
| cp | Copy file |
| mv | Move or rename |
| rm | Delete file |
| rmdir | Delete empty directory |
| rm -r | Delete directory recursively |
| file | Identify file type |
| cat | Read file |
| echo | Display or write text |
| mktemp -d | Create temporary directory |

## 13. What I Learned Today

- Absolute and relative paths.
- Linux directory navigation.
- Creating files and directories.
- Copying files.
- Moving and renaming files.
- Deleting files and directories.
- Identifying hidden files.
- Checking file information.
- Writing and reading file contents.

## Day 14 Status

Linux File System Navigation and File Management – Practised.
